# Using Localized Configurations

While Broker relies on a global settings object for most operations, there are scenarios where you might need to use a different, isolated configuration. For instance, you may want to interact with a provider using a separate set of credentials or test a specific configuration without modifying the global `broker_settings.yaml` file.

This is possible by creating a local settings object and passing it to the `Broker`, `Provider`, or `Host` classes upon instantiation.

## Creating a Local Settings Object

You can create a clean, independent copy of the global settings by cloning it. This allows you to make modifications that will only apply to the objects that you explicitly pass the new settings object to.

First, import the global `settings` object and then use its `dynaconf_clone()` method:

```python
from broker.settings import settings

# Create a deep copy of the global settings
local_settings = settings.dynaconf_clone()

# Now you can modify the local_settings object without affecting the global one.
# For example, let's change the Ansible Tower URL and the thread limit.
local_settings.ANSIBLETOWER.BASE_URL = "https://tower.example.org"
local_settings.thread_limit = 5
```

## Usage with the `Broker` Class

You can pass your customized settings object directly to the `Broker` constructor. The `Broker` instance will then use these settings for all its operations, including the initialization of any providers it manages.

```python
from broker.broker import Broker
from broker.settings import settings

# Create a local settings object
local_settings = settings.dynaconf_clone()
local_settings.ANSIBLETOWER.BASE_URL = "https://special-tower.example.com"
local_settings.ANSIBLETOWER.TOKEN = "a_different_token"


# Instantiate Broker with the local settings
broker = Broker(
    workflow="my-workflow",
    broker_settings=local_settings
)

# This checkout will use the URL and token from 'local_settings'
hosts = broker.checkout()
```

## Usage with Provider Classes

If you are using a `Provider` class directly, you can pass the `broker_settings` object to its constructor. The provider will then operate using that specific configuration.

```python
from broker.providers.container import Container
from broker.settings import settings

# Create local settings for a specific container runtime
podman_settings = settings.dynaconf_clone()
podman_settings.CONTAINER.RUNTIME = "podman"
podman_settings.CONTAINER.HOST = "unix:///run/user/1000/podman/podman.sock"

# Instantiate the provider with the custom settings
container_provider = Container(broker_settings=podman_settings)

# This action will be performed using the Podman runtime specified above
apps = container_provider.provider_help(container_apps=True)
```

## Usage with Host Classes

Similarly, a `Host` object can be initialized with a local settings object. This is particularly useful for defining custom SSH connection parameters (like usernames, ports, or timeouts) for a specific host without altering the global SSH configuration.

```python
from broker.hosts import Host
from broker.settings import settings

# Define a special SSH configuration
special_ssh_settings = settings.dynaconf_clone()
special_ssh_settings.SSH.HOST_USERNAME = "testuser"
special_ssh_settings.SSH.HOST_CONNECTION_TIMEOUT = 10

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