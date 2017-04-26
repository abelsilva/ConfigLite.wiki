## Environment Variables

If an environment variable is found for the configuration, it will take precedence, _e.g._:

> `config.ini`
```ini
HTTP_PORT=8888
```

When trying to get the configuration, the value from the `ini` file will be ignored, _i.e._:

```csharp
// assuming environment variable HTTP_PORT exists with value 80

int httpPort = store.Get("HTTP_PORT", 8080);

// httpPort will have value 80
```

A configuration found in an environment variable will be used even if it is not defined in the `ini` file

## `INI` sections

```ini
[HTTP]
PORT=80
```

ConfigLite supports `INI` sections, to use them, add the `section` parameter to the functions:
* `Get`
* `GetWithDefaultValue`
* `Contains`

```csharp

string val1 = store.Get<string>("SECTION1", "VAL1");
int val2 = store.Get("SECTION2", "VAL2", 10);

bool val3exists = store.Contains("SECTION3", "VAL3");
```

The sections are also supported when overriding using environment variables:

> With environment variable prefix `MY_APP`, the override variable should be `MY_APP_HTTP_PORT`

> Without any environment variable prefix, the override variable should be `HTTP_PORT`

## Default Values

If a value is not found, a default value for the type is returned, _i.e._:
* For `string`, a default value is `null`
* For `int`, a default value is `0`
* For `bool`, a default value is `false`