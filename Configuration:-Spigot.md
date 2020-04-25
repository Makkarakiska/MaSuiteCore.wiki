**Configuration files on Spigot side**

These files are used to configure MaSuiteCore.

| File contents  | Location |
| ------------- | ------------- |
| Messages | [`plugins/MaSuite/messages.yml`](https://github.com/masagameplay/MaSuiteCore/blob/master/src/main/resources/bukkit/messages.yml) |

# Index
### `messages.yml`
* [`no-permission`](https://github.com/masagameplay/MaSuiteCore/wiki/Configuration:-Spigot#no-permission)
* [`in-cooldown`](https://github.com/masagameplay/MaSuiteCore/wiki/Configuration:-Spigot#in-cooldown)
* [`teleportation-cancelled`](https://github.com/masagameplay/MaSuiteCore/wiki/Configuration:-Spigot#teleportation-cancelled)
* [`teleportation-started`](https://github.com/masagameplay/MaSuiteCore/wiki/Configuration:-Spigot#teleportation-started)
***

### `no-permission`
This message is used to inform when player is lacking permissions.

###### Example
```YAML
no-permission: "&cNo permission"
```

***

### `in-cooldown`
This message is used to inform when player is cooldown. For example after using teleportation command.

###### Example
```YAML
in-cooldown: "&cYou can use that command after %time% seconds"
```

***

### `teleportation-cancelled`
This message is used to inform when player has cancelled warmup by moving.

###### Example
```YAML
teleportation-cancelled: "&cTeleportation cancelled!"
```

***

### `teleportation-started`
This message is used to inform when player has started executing command that has warmups enabled.

###### Example
```YAML
teleportation-started: "&7You will be teleported in &a%time%&7 seconds! &cDont move!"
```