Broker scenarios now support executing commands directly on the **local machine** — the same host where Broker is running. All changes are **100% backward compatible** - existing scenarios continue to work without modification.

## 🎯 New Features

### 1. `local_exec` Action — Run Commands Locally

Execute shell commands on the local machine and capture the output for use in subsequent steps. The result has the same structure as the `ssh` action: a `Result` object with `.stdout`, `.stderr`, and `.status` attributes.

**Basic usage:**

```yaml
steps:
  - name: "Get local hostname"
    action: local_exec
    arguments:
      command: "hostname"
    capture:
      as: local_host
```

**Access the result in later steps:**

```yaml
  - name: "Print result"
    action: output
    arguments:
      content: "Running on: {{ local_host.stdout | trim }}"
      destination: stdout

  - name: "Check it succeeded"
    action: assert
    arguments:
      that: "{{ local_host.status == 0 }}"
      fail_msg: "hostname command failed"
```

---

#### Arguments

| Argument | Required | Description |
|----------|----------|-------------|
| `command` | Yes | Shell command string to execute |
| `timeout` | No | Max seconds to wait (int). On timeout, returns `status=-1` with partial output |
| `cwd` | No | Working directory for the command |
| `env` | No | Dict of extra environment variables, merged with the current environment |

Commands always run under the system shell (`/bin/sh -c`), so pipes, redirections, and environment variable expansion work as expected.

---

#### Capturing output

The result object provides `.stdout`, `.stderr`, and `.status` — identical to what the `ssh` action returns. Use the `capture` field to store results in variables:

```yaml
steps:
  - name: "Read config file"
    action: local_exec
    arguments:
      command: "cat /etc/os-release | grep VERSION_ID | cut -d= -f2 | tr -d '\"'"
    capture:
      as: os_version
      transform: "{{ step.output.stdout | trim }}"

  - name: "Use the version"
    action: output
    arguments:
      content: "OS version: {{ os_version }}"
      destination: stdout
```

---

#### Working directory and environment

```yaml
steps:
  - name: "Build project"
    action: local_exec
    arguments:
      command: "make test"
      cwd: "/path/to/project"
      env:
        BUILD_ENV: "ci"
        VERBOSE: "1"
      timeout: 300
```

---

#### Error handling and non-zero exits

A non-zero exit code does NOT cause the scenario to fail automatically — the exit code is available in `result.status`. Use `assert` or `on_error` to handle failures explicitly:

```yaml
steps:
  - name: "Run optional cleanup"
    action: local_exec
    arguments:
      command: "rm -f /tmp/test_artifacts/*"
    exit_on_error: false       # Scenario continues even if this fails

  - name: "Run required check"
    action: local_exec
    arguments:
      command: "./preflight_check.sh"
    capture:
      as: preflight
    on_error: continue         # Capture the error instead of stopping

  - name: "Assert preflight passed"
    action: assert
    arguments:
      that: "{{ preflight.status == 0 }}"
      fail_msg: "Preflight check failed: {{ preflight.stderr }}"
```

---

#### Using with `retry`

```yaml
steps:
  - name: "Wait for local service"
    action: local_exec
    arguments:
      command: "curl -sf http://localhost:8080/health"
    retry:
      count: 10
      delay: "5s"
```

---

#### Using with `loop`

```yaml
variables:
  PACKAGES: ["git", "curl", "jq"]

steps:
  - name: "Check packages installed"
    action: local_exec
    arguments:
      command: "rpm -q {{ pkg }}"
    loop:
      iterable: PACKAGES
      iter_var: pkg
      on_error: continue
    capture:
      as: package_check_results
      key: pkg
```

---

#### Using with `when`

```yaml
steps:
  - name: "Check if tool exists"
    action: local_exec
    arguments:
      command: "which ansible"
    capture:
      as: ansible_check
    exit_on_error: false

  - name: "Run Ansible playbook"
    action: local_exec
    arguments:
      command: "ansible-playbook site.yml"
    when: "{{ ansible_check.status == 0 }}"
```

---

#### Timeout behavior

On timeout, `local_exec` returns a `Result` with `status=-1` and any partial output captured so far — it does **not** raise an exception. This lets you handle timeouts the same way you handle non-zero exit codes:

```yaml
steps:
  - name: "Run build (5 min limit)"
    action: local_exec
    arguments:
      command: "./build.sh"
      timeout: 300
    capture:
      as: build_result

  - name: "Check build result"
    action: assert
    arguments:
      that: "{{ build_result.status == 0 }}"
      fail_msg: "Build failed or timed out (status={{ build_result.status }}): {{ build_result.stderr }}"
```

---

### 🔒 Security Note

`local_exec` executes arbitrary shell commands on the machine running Broker with the same privileges as the Broker process itself. Be aware:

- Only run scenarios from trusted sources.
- Template variables interpolated into `command` strings are interpreted by the shell — avoid passing untrusted external data directly into command arguments.
- The `env` argument merges with the current environment; it cannot hide existing variables from the child process.

---

## 📝 Complete Example

Here's a complete scenario that provisions a remote host, generates a config locally, and applies it:

```yaml
_spec_ver: 3
description: "Provision a VM, generate config locally, and validate it"
author: "Platform Team"
tags: ["provisioning", "config"]

variables:
  TARGET_ENV: "staging"

steps:
  - name: "Provision VM"
    action: checkout
    arguments:
      workflow: "deploy-rhel9"
    timeout: "5m"
    retry:
      count: 3
      delay: "30s"

  - name: "Get local git revision"
    action: local_exec
    arguments:
      command: "git rev-parse --short HEAD"
    capture:
      as: git_rev
      transform: "{{ step.output.stdout | trim }}"

  - name: "Generate config file"
    action: local_exec
    arguments:
      command: "./scripts/generate_config.sh --env {{ TARGET_ENV }} --rev {{ git_rev }}"
      cwd: "/path/to/project"
    capture:
      as: config_gen
    on_error: continue

  - name: "Assert config generated successfully"
    action: assert
    arguments:
      that: "{{ config_gen.status == 0 }}"
      fail_msg: "Config generation failed: {{ config_gen.stderr }}"

  - name: "Verify SSH is ready on VM"
    action: ssh
    arguments:
      command: "echo ready"
    with:
      hosts: scenario_inventory
    retry:
      count: 10
      delay: "10s"

  - name: "Check disk space before deploying"
    action: local_exec
    arguments:
      command: "df -h /tmp | tail -1 | awk '{print $5}' | tr -d '%'"
    capture:
      as: disk_pct
      transform: "{{ step.output.stdout | trim | int }}"

  - name: "Assert enough local disk"
    action: assert
    arguments:
      that: "{{ disk_pct < 90 }}"
      fail_msg: "Insufficient local disk space: {{ disk_pct }}% used"

  - name: "Cleanup"
    action: checkin
    with:
      hosts: scenario_inventory
```

---

## 🔄 Backward Compatibility

**All new features are optional.** Existing scenarios work without modification:

- No `_spec_ver` field? Defaults to version 1.
- The `local_exec` action is simply unavailable in v1/v2 scenarios (but won't break them).
- No breaking changes to any existing action.

---

## 🚀 Getting Started

### Migrate an existing scenario to v3

```bash
# Preview what would change
broker scenarios migrate my_scenario --dry-run

# Migrate to v3 (auto-backup created at my_scenario.yaml.bak)
broker scenarios migrate my_scenario
```

### Write a new v3 scenario

Add `_spec_ver: 3` to your scenario file and start using `local_exec`:

```yaml
_spec_ver: 3

steps:
  - name: "Local check"
    action: local_exec
    arguments:
      command: "uname -a"
    capture:
      as: uname_result
```

---

## 📚 Resources

- **Migration Guide**: Run `broker scenarios migrate --help`
- **Full Documentation**: [Scenarios Tutorial](https://github.com/SatelliteQE/broker/wiki/Scenarios-Tutorial)
- **Reporting Issues**: https://github.com/SatelliteQE/broker/issues