## From File and Environment Variables:

```csharp
ConfigStore store = ConfigStore.CreateFromFile("config.ini");
```
> Config file can be overridden if an environment variable called `CONFIG_FILE` is found and is not empty

## From File and Environment Variables with prefix:

```csharp
ConfigStore store = ConfigStore.CreateFromFile("config.ini", "MY_APP");
```
> Config file can be overridden if an environment variable called `MY_APP_CONFIG_FILE` is found and is not empty

## From Environment Variables with prefix:

```csharp
ConfigStore store = ConfigStore.CreateFromEnvVar("MY_APP");
```
> Config file may be used if an environment variable called `MY_APP_CONFIG_FILE` is found and is not empty

## From Environment Variables:

```csharp
ConfigStore store = ConfigStore.CreateFromEnvVar();
```
> Config file may be used if an environment variable called `CONFIG_FILE` is found and is not empty
