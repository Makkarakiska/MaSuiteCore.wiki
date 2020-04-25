**Configuration files on BungeeCord side**

These files are used to configure MaSuiteCore.

| File contents  | Location |
| ------------- | ------------- |
| General settings | [`plugins/MaSuite/config.yml`](https://github.com/masagameplay/MaSuiteCore/blob/master/src/main/resources/bungee/config.yml) |
| Messages | [`plugins/MaSuite/messages.yml`](https://github.com/masagameplay/MaSuiteCore/blob/master/src/main/resources/bungee/messages.yml) |

# Index
### `config.yml`
* [`database`](https://github.com/masagameplay/MaSuiteCore/wiki/Configuration#database)
* [`teleportation-delay`](https://github.com/masagameplay/MaSuiteCore/wiki/Configuration#teleportation-delay)
### `messages.yml`
* [`player-not-online`](https://github.com/masagameplay/MaSuiteCore/wiki/Configuration#player-not-online)

***

# Descriptions


## config.yml
### `database`
This section is used to specifying database credentials
* **`name`** - the name of the database
* **`address`** - the address of the database, eg. 127.0.0.1 or localhost
* **`port`** - the port of the database, eg. 3306
* **`username`** - the username to be used
* **`password`** - the password to be used

###### Example
```YAML
database:
  name: minecraft
  address: localhost
  port: 3306
  username: minecraft
  password: minecraft
```

***

### `teleportation-delay`
This value (in milliseconds) is used while executing player teleportation after they have joined to the target server.

###### Example
```YAML
teleportation-delay: 750
```

***

## messages.yml
### `player-not-found`
This messages is used to inform when player is not online. Eg. trying to teleport them.

###### Example
```YAML
player-not-online: "&cPlayer is not online."
```

***



