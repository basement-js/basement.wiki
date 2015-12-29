Below is a list of all hooks usable:

**Hook name** is the string identifier for the hook, **Arguments** is a list of arguments that the callback function receives and **Example** is example data, to make things a bit easier for you.

| Hook name | Arguments | Example | Notes |
|-----------|-----------|---------|-------|
| `Log` | `logData` | `{ level: "info", data: { message: "This is an example log message" } }` | `level` can be of any value defined by the person calling `log._(/* logData object */)` |
| `LogDebug`<br>`LogInfo`<br>`LogNotice`<br>`LogWarning`<br>`LogError` | `data` | `{ message: "This is an example log message" }` | `level` is already known by the hook identifier |
| `PluginLoaded` | `type`, `pluginRef` | `type = "log"`, `pluginRef = [Object]` | `pluginRef` contains a reference to the plugin that was just loaded. To access a plugin's info, use `pluginRef.info` |