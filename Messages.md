# Configuration
## Messages Section

The `messages` section of the config.yml file is just the place where you can edit messages for every feature.

For example:
```LookML
messages:
  receipt:
    usage: '&cUsage: /receipt <player> <money> <company> <items>'
    receipt-given: '&aYou gave a receipt to {player}'
    not-employee: '&cYou are not an employee of this company!'
```

There is also a general section created for messages that are used in more features:
```LookML
messages:
  general:
    player-not-online: '&cThe player is not online!'
    only-players: '&cOnly players can do this!'
```


This allows to edit messages for the receipt feature.

***You can use '&' color codes and placeholderAPI placeholders.***

Note: PlaceholderAPI placeholders may not work in some cases