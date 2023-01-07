> 🛈 This is a new feature in the unreleased version 1.9.0.
> This is also work-in-progress and subject to change.

# Server API

Sol Client currently uses the plugin message channel sol-client:v1. To register it in a Bukkit plugin:

```java
public static final String SOL_CLIENT_API = "sol-client:v1";

Bukkit.getMessenger().registerOutgoingPluginChannel(plugin, SOL_CLIENT_API);
Bukkit.getMessenger().registerIncomingPluginChannel(plugin, SOL_CLIENT_API, (channel, player, message) -> {}); // CraftBukkit doesn't seem to behave well without this
```

Messages have this layout:
```json
{
    "action": "the_action",
    "inputs": {"the": "arguments"}
}
```


## Mod Blocking
```json
{
    "action": "block_mods",
    "inputs": {
        "mods": {
            "block_me": true,
            "dont_block_me": false
        }
    }
}
```