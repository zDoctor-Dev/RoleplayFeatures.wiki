# Configuration
## Items Section

The `items` section of the config.yml file is the place where you can edit items like the receipt, or the mask.

There are 3 items right now: receipt, mask and handcuffs.

Let's take the receipt for example:
```LookML
items:
  receipt:
    display-name: '&e&lReceipt of {company}'
    id: PAPER
    lore:
      - '&7To: &a{to_player}'
      - '&7By: &a{by_player}'
      - '&7Money: &a{money}'
      - '&7Items: &a{items}'
```

Items can have special placeholders for it, in this case they are: `{company}, {to_player}, {by_player}, {money} and {items}`.

The `display-name:` is the name of the item. You can use '&' color codes and placeholderAPI placeholders.

The `id:` is the minecrat ID of the item you want to use. You can see a list of IDs [here](https://minecraft-ids.grahamedgecombe.com/).

The `lore:` is the lore of the item. You can use '&' color codes, but ***NOT*** placeholderAPI placeholders(maybe in the future).