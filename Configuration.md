# Configuration

The configuration file in `/plugins/JNoDrops/config.yaml` contains some settings for plugin configuration. Below are descriptions of the available settings:

```yaml
version: 1
```
Configuration version number, do not edit this.

```yaml
checkForUpdates: true
```
Sets whether you want to check for plugin updates on start up (true/false).

```yaml
dropDenyMessage: "&c[JNoDrops] &7You aren't allowed to drop items."
```
Message to send to message to player when they are denied from dropping an item. Supports all `&a` style color codes. To disable sending a message completely, set to `""`.

```yaml
potionDenyMessage: "&c[JNoDrops] &7You aren't allowed to use potions."
```
Message to send to message to player when they are denied from using (drinking/splashing) a potion. Supports all `&a` style color codes. To disable sending a message completely, set to `""`.
