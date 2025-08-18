# Using Localized Configurations

While Broker relies on a global settings object for most operations, there are scenarios where you might need to use a different, isolated configuration. For instance, you may want to interact with a provider using a separate set of credentials or test a specific configuration without modifying the global `broker_settings.yaml` file.

This is possible by creating a local settings object and passing it to the `Broker`, `Provider`, or `Host` classes upon instantiation.

## Creating a Local Settings Object

The `broker.settings.create_settings` function provides a flexible way to create isolated settings objects. This is the preferred method when you are not relying on the global `broker_settings.yaml` file, as it allows you to build a configuration from scratch.

### From a Dictionary

You can create a settings object directly from a Python dictionary. This is useful for programmatic configuration.

```python
from broker.settings import create_settings

# Define configuration in a dictionary
my_config = {
    "ANSIBLETOWER": {
        "BASE_URL": "https://tower.example.org",
        "TOKEN": "my_secret_token"
    },
    "thread_limit": 5
}

# Create a settings object from the dictionary
local_settings = create_settings(config_dict=my_config)

# This settings object is completely independent of the global settings.
```

### From a YAML file

Alternatively, you can load settings from a YAML file. This is ideal if you want to manage separate configuration files.

```python
from broker.settings import create_settings

# Assume you have a 'special_config.yaml' file
# with content like:
# CONTAINER:
#   RUNTIME: "podman"
#   HOST: "unix:///run/user/1000/podman/podman.sock"

# Create a settings object from the YAML file
file_settings = create_settings(config_file="/path/to/special_config.yaml")
```

### Cloning Global Settings

If you only need to modify a few values from your existing global configuration, you can clone the global settings object. The `broker.helpers.clone_global_settings` function provides an easy way to do this.

```python
from broker.helpers import clone_global_settings

# Create a deep copy of the global settings
local_settings = clone_global_settings()

# Now you can modify the local_settings object without affecting the global one.
local_settings.ANSIBLETOWER.BASE_URL = "https://tower.example.org"
```

## Disabling the Global Configuration

If you want to prevent Broker from loading any global configuration file (`~/.broker/broker_settings.yaml`), you can do so by setting a class variable on the `ConfigManager` before any Broker components are used. This is useful if you are embedding Broker in an application and want to ensure that it only uses the configuration you provide programmatically.

You can also achieve this by setting the `BROKER_NO_GLOBAL_CONFIG` environment variable.

Here is how you can disable it using Python:

```python
from broker.config_manager import ConfigManager

# Disable loading of the global configuration file
ConfigManager.no_global_config = True

# Now, any subsequent calls to create_settings() or instantiations of Broker
# will not attempt to load the global settings file if it's not found,
# and will start with a clean slate of default values.
from broker.settings import create_settings

# This will not load any global settings file.
# It will only use default values and environment variables.
settings = create_settings()
```

## Usage with Broker Components

You can pass your customized settings object directly to the `Broker`, `Provider`, or `Host` constructors. The instance will then use these settings for all its operations.

### Usage with the `Broker` Class

```python
from broker.broker import Broker
from broker.settings import create_settings

# Create a settings object from a dictionary
broker_config = {
    "ANSIBLETOWER": {
        "BASE_URL": "https://special-tower.example.com",
        "TOKEN": "a_different_token"
    }
}
local_settings = create_settings(config_dict=broker_config)


# Instantiate Broker with the local settings
broker = Broker(
    workflow="my-workflow",
    broker_settings=local_settings
)

# This checkout will use the URL and token from 'local_settings'
hosts = broker.checkout()
```

### Usage with Provider Classes

If you are using a `Provider` class directly, you can pass the `broker_settings` object to its constructor. The provider will then operate using that specific configuration.

```python
from broker.providers.container import Container
from broker.settings import create_settings

# Create local settings for a specific container runtime
podman_config = {
    "CONTAINER": {
        "RUNTIME": "podman",
        "HOST": "unix:///run/user/1000/podman/podman.sock"
    }
}
podman_settings = create_settings(config_dict=podman_config)

# Instantiate the provider with the custom settings
container_provider = Container(broker_settings=podman_settings)

# This action will be performed using the Podman runtime specified above
apps = container_provider.provider_help(container_apps=True)
```

### Usage with Host Classes

Similarly, a `Host` object can be initialized with a local settings object. This is particularly useful for defining custom SSH connection parameters (like usernames, ports, or timeouts) for a specific host without altering the global SSH configuration.

```python
from broker.hosts import Host
from broker.settings import create_settings

# Define a special SSH configuration
special_ssh_config = {
    "SSH": {
        "HOST_USERNAME": "testuser",
        "HOST_CONNECTION_TIMEOUT": 10
    }
}
special_ssh_settings = create_settings(config_dict=special_ssh_config)

# Create a Host instance with the special settings
my_host = Host(
    hostname="server.special.net",
    broker_settings=special_ssh_settings
)

# The connection will use 'testuser' and a 10-second timeout
my_host.connect()
result = my_host.session.run("whoami")
print(result.stdout) # ==> "testuser"
```