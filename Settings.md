# Configuration
## Settings Section

The `settings` section of the config.yml file allows you to edit settings of every feature.

All features have at least the command, like the receipt:
```LookML
settings:
  receipt:
    command: 'receipt'
```

The `command:` allows you to change the command.

There are also custom sections for some features.

For example the invsee feature has a `max-distance:` section, that allows you to change the maximum distance that a player can be from the other to execute the command.

Other examples are the police and ambulance commands, that have a `receive-permission:` section that allows to change the permission that players need to receive the message.