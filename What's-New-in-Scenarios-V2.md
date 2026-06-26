Broker scenarios have been enhanced with powerful new features that make them more robust, testable, and easier to manage. All changes are **100% backward compatible** - existing scenarios continue to work without modification.

## New Features

### 1. Retry Support

Never let transient failures break your workflows. Steps can now automatically retry on failure with configurable delays.

```yaml
steps:
  - name: "Wait for SSH to be ready"
    action: ssh
    arguments:
      command: "echo ready"
    with:
      hosts: scenario_inventory
    retry:
      count: 5        # Try up to 5 times
      delay: "30s"    # Wait 30 seconds between attempts (also accepts: 10, "2m", "1h")
```

**Retry context in templates:**
- Access current attempt: `{{ retry.attempt }}`
- Access max attempts: `{{ retry.max_attempts }}`

---

### 2. Step-Level Timeouts

Prevent steps from hanging indefinitely. Set maximum execution time for any action using flexible time formats.

```yaml
steps:
  - name: "Provision VM (max 5 minutes)"
    action: checkout
    arguments:
      workflow: "deploy-rhel9"
    timeout: "5m"  # Accepts: "5m", "2h", "1d", or integer seconds (300)
```

**Supported time formats:**
- Seconds: `300` or `"300s"`
- Minutes: `"5m"`
- Hours: `"2h"`
- Days: `"1d"`

Works for **all** actions, not just SSH. Clear error messages when timeouts occur.

---

### 3. Assert Action - Test Your Scenarios

Validate assumptions and state at any point in your workflow. Supports both Pythonic syntax and Jinja2 filters.

```yaml
steps:
  - name: "Verify we got enough hosts"
    action: assert
    arguments:
      that: "{{ len(scenario_inventory) >= 2 }}"
      fail_msg: "Expected at least 2 hosts for this test"

  - name: "Verify prerequisites"
    action: assert
    arguments:
      that:
        - "{{ disk_usage < 80 }}"
        - "{{ len(scenario_inventory) > 0 }}"
        - "{{ rhel_version is defined }}"
      fail_msg: "Prerequisites not met"
```

**Syntax flexibility - use whichever feels natural:**
```yaml
# Pythonic style (using Python builtins)
that: "{{ len(my_list) >= 5 }}"
that: "{{ int(my_var) > 100 }}"
that: "{{ any(host.status == 'ready' for host in scenario_inventory) }}"

# Jinja2 filter style (traditional Jinja2)
that: "{{ my_list | length >= 5 }}"
that: "{{ my_var | int > 100 }}"
```

**Available Python builtins:**
`len`, `int`, `str`, `bool`, `float`, `list`, `dict`, `set`, `tuple`, `sum`, `min`, `max`, `abs`, `round`, `sorted`, `any`, `all`, and more

**Features:**
- Use `that` parameter (reads naturally: "assert that X is true")
- Single condition or list of conditions (all must pass)
- Custom failure messages via `fail_msg`
- Access all scenario variables, steps, and inventory
- Clear, numbered error output for multi-condition assertions

---

### 4. Arbitrary Metadata + Powerful Filtering

Add any custom metadata fields to your scenarios and filter them using Broker's powerful filter syntax.

**Add metadata to your scenario:**
```yaml
# Any top-level field (except config, variables, steps) becomes metadata
author: "Jake"
tags: ["provisioning", "ci", "rhel9"]
priority: "high"
team: "QE"
environment: "staging"

steps:
  - name: "Deploy application"
    action: checkout
    # ...
```

**Filter scenarios from the CLI:**
```bash
# Find all scenarios by a specific author
broker scenarios list --filter '"Jake" in @res.author'

# Find high-priority scenarios
broker scenarios list --filter '@res.priority == "high"'

# Combine conditions
broker scenarios list --filter '"ci" in @res.tags and @res.environment == "staging"'

# Convenience shorthand for tags
broker scenarios list --tag provisioning
```

**Step-level descriptions:**
```yaml
steps:
  - name: "Deploy RHEL 9 VM"
    description: "Provisions a fresh RHEL 9.2 VM with 8GB RAM for testing"
    action: checkout
    # ...
```

---

### 5. Scenario Migration System

Upgrade scenarios to new formats safely with built-in migration tools.

```bash
# See what would change (dry run)
broker scenarios migrate my_scenario --dry-run

# Migrate to the latest version
broker scenarios migrate my_scenario

# Automatic backup created at my_scenario.yaml.bak
```

**Features:**
- Automatic backups before migration
- Validation after migration
- Clear error messages
- Rollback support (restore from .bak file)

The migration system ensures scenarios can evolve over time while maintaining compatibility.

---

## Complete Example

Here's a scenario showcasing the new features:

```yaml
# Metadata for filtering and organization
author: "Platform Team"
tags: ["provisioning", "smoke-test"]
priority: "high"
environment: "ci"

variables:
  IMAGE: "rhel-9.2"
  MIN_HOSTS: 2

steps:
  - name: "Provision test VMs"
    description: "Deploy RHEL VMs with retry for flaky infrastructure"
    action: checkout
    arguments:
      container_host: "{{ IMAGE }}"
      count: "{{ MIN_HOSTS }}"
    timeout: "5m"
    retry:
      count: 3
      delay: "30s"

  - name: "Verify provisioning succeeded"
    description: "Ensure we got the requested number of hosts"
    action: assert
    arguments:
      that: "{{ len(scenario_inventory) >= MIN_HOSTS }}"
      fail_msg: "Failed to provision minimum required hosts"

  - name: "Wait for SSH on all hosts"
    description: "Retry SSH connection until services are ready"
    action: ssh
    arguments:
      command: "systemctl is-system-running --wait"
    with:
      hosts: scenario_inventory
    timeout: "2m"
    retry:
      count: 10
      delay: "5s"

  - name: "Verify SSH is working"
    action: assert
    arguments:
      that: "{{ previous_step.status == 'completed' }}"
      fail_msg: "SSH connectivity check failed"

  - name: "Run smoke tests"
    action: ssh
    arguments:
      command: "/opt/tests/smoke_test.sh"
    with:
      hosts: scenario_inventory
    timeout: "10m"

  - name: "Cleanup"
    action: checkin
    with:
      hosts: scenario_inventory
```

---

## Backward Compatibility

**All new features are optional.** Existing scenarios work without modification:

- No `_spec_ver` field? Defaults to version 1 (current format)
- All new fields (`retry`, `timeout`, `assert`, metadata) are optional
- Existing behavior is unchanged
- No breaking changes

---

## Getting Started

### Using New Features

Simply add the new fields to your scenarios - no migration needed for new scenarios:

```yaml
steps:
  - name: "My step"
    action: ssh
    timeout: "1m"      # NEW: Add timeout (accepts "1m", "60s", or 60)
    retry:             # NEW: Add retry
      count: 3
      delay: "5s"      # NEW: Flexible time format
```

### Filtering Scenarios

Add metadata to make scenarios discoverable:

```yaml
author: "Your Name"
tags: ["your-team", "your-use-case"]

steps:
  # ...
```

Then filter from the command line:
```bash
broker scenarios list --tag your-team
broker scenarios list --filter '"your-team" in @res.tags'
```

### Adding Assertions

Validate your workflow at any point:

```yaml
steps:
  - name: "Ensure prerequisites"
    action: assert
    arguments:
      that:
        - "{{ len(scenario_inventory) > 0 }}"
        - "{{ my_var is defined }}"
      fail_msg: "Prerequisites check failed"
```

---

## Resources

- **Migration Guide**: Run `broker scenarios migrate --help`
- **Filter Syntax**: See [Broker Filters Wiki](https://github.com/SatelliteQE/broker/wiki/Filters)
- **Full Documentation**: [Scenarios Tutorial](https://github.com/SatelliteQE/broker/wiki/Scenarios-Tutorial)

---

## Best Practices

1. **Use retry for flaky infrastructure operations** - checkouts, SSH during boot, external API calls
2. **Add timeouts to prevent infinite hangs** - especially for provision operations
3. **Use assertions to fail fast** - validate prerequisites before expensive operations
4. **Add meaningful metadata** - makes scenarios discoverable by your team
5. **Add step descriptions** - document complex or non-obvious steps