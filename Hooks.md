API
-

#### HookCollection

This is a simple way to keep track of and create new instances of [Hook](#hook).

#### HookCollection.get(name)
> **Arguments**

> `name` - This can be any valid object key.

Returns a new or existing [Hook](#hook) by `name`.

#### Hook

This is an extension of the Node.js [EventEmitter](https://nodejs.org/api/events.html#events_class_events_eventemitter) class, and as such it inherts all the prototype functions from it.

##### Inherited functions
- [Hook.addListener(event, listener)](https://nodejs.org/api/events.html#events_emitter_addlistener_event_listener)
- [Hook.getMaxListeners()](https://nodejs.org/api/events.html#events_emitter_getmaxlisteners)
- [Hook.listenerCount(type)](https://nodejs.org/api/events.html#events_emitter_listenercount_type)
- [Hook.listeners(event)](https://nodejs.org/api/events.html#events_emitter_listeners_event)
- [Hook.on(event, listener)](https://nodejs.org/api/events.html#events_emitter_on_event_listener)
- [Hook.once(event, listener)](https://nodejs.org/api/events.html#events_emitter_once_event_listener)
- [Hook.removeAllListeners([event])](https://nodejs.org/api/events.html#events_emitter_removealllisteners_event)
- [Hook.removeListener(event, listener)](https://nodejs.org/api/events.html#events_emitter_removelistener_event_listener)
- [Hook.setMaxListeners(n)](https://nodejs.org/api/events.html#events_emitter_setmaxlisteners_n)

#### Hook.delete()

This function only exists if the instance of [Hook](#hook) was created by [HookCollection](#hookcollection).

It deletes the hook from the [HookCollection](#hookcollection).

#### Hook.call(thisArg[, arg1[, arg2[, ...]]])

This function has the same arguments as the JavaScript core `<function>.call()` prototype function, but instead of calling a single function, it calls all the listeners attached to a [Hook](#hook), and fires the following events doing so:
- `error` - Fired if we catch any error running a listener
   > **Arguments**

   > `error` - The error thrown by the listener

   > `listener` - The listener function itself

- `progress` - Fired after running a listener
   > **Arguments**

   > `error` - The error thrown by the listener (if any, otherwise `null`)

   > `result` - The result returned by the listener (if any, otherwise `null`)

   > `progress` - An object matching the following structure: `{count: 2, finished: 1, remaining: 1, percentage: 50}`

- `finished` - Fired after running all listeners
   > **Arguments**

   > `errors` - An array containing the *errors* of all the listeners ran

   > `results` - An array containing the *results* of all the listeners ran


Core hooks
-
- **Hook name** is the string identifier for the hook
- **Arguments** is a list of arguments that the callback function receives
- **Example** is example data, to make things a bit easier for you.

| Hook name | Arguments | Notes |
|-----------|-----------|-------|
| `Log` | `logData` | `logData.level` can be of any value defined by the person calling `log._(/* logData object */)` |
| `LogDebug`<br>`LogInfo`<br>`LogNotice`<br>`LogWarning`<br>`LogError` | `logData` | `logData.level` is already known by the hook identifier |
| `PluginLoaded` | `type`, `pluginRef` | `pluginRef` contains a reference to the plugin that was just loaded. To access a plugin's info, use `pluginRef.info` |
| `DatabaseSaving` | `model`, `attrs`, `options` | `model` is a direct reference to the model at the time of saving.<br>`attrs` is an object containing event attributes (such as key-value pairs when saving a model).<br>`options` is an object containing event options. |