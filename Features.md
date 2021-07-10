# Plugin Features

## Content
* [Invsee](https://github.com/zDoctor-Dev/RoleplayFeatures/wiki/Features#invsee)
* [Receipt](https://github.com/zDoctor-Dev/RoleplayFeatures/wiki/Features#receipt)
* [Emergency Calls](https://github.com/zDoctor-Dev/RoleplayFeatures/wiki/Features#police)
  *  [Police](https://github.com/zDoctor-Dev/RoleplayFeatures/wiki/Features#police)
  *  [Ambulance](https://github.com/zDoctor-Dev/RoleplayFeatures/wiki/Features#ambulance)
* [Mask](https://github.com/zDoctor-Dev/RoleplayFeatures/wiki/Features#mask)
* [Handcuffs](https://github.com/zDoctor-Dev/RoleplayFeatures/wiki/Features#handcuffs)
* [Age](https://github.com/zDoctor-Dev/RoleplayFeatures/wiki/Features#age)
* [Gender](https://github.com/zDoctor-Dev/RoleplayFeatures/wiki/Features#gender)

### INVSEE

` Usage: /<command> <player>`

Invsee lets you see a player's inventory, like a chest. It's useful, for example, if the police needs to check if a player has a gun or something illegal.



Default command  | Default Permission
------------- | -------------
`invsee`  | `rf.invsee`

### RECEIPT

` Usage: /<command> <player> <money> <company> <items>`

Receipt lets you make a receipt to a player. It's an item with a lore and a displayname with the following placeholders:
Placeholder  | Description
------------- | -------------
`{company}`  | The third argument, <company>
`{to_player}`  | The player who receives the receipt
`{by_player}`  | The player who does the command
`{money}`  | The second argument, <money>
`{items}`  | The items, from the fourth argument


**The item is editable in the config! If you need help check the wiki part about items.**

{company} is useful if you want like that if the player makes a receipt for the "mcdonald" company, and he has permission rf.receipt.mcdonald, he makes the receipt, but if he hans't it, he can't make it.

Default command  | Default Permission
------------- | -------------
`receipt`  | `rf.receipt.{company}`

### POLICE

` Usage: /<command>`

Police is a simple command that sends a message to players with a permission editable in the settings section of the config.

Default command  | Default Permission | Default Receive Permission
------------- | ------------- | -------------
`police`  | `rf.police` | `rf.police.receive`

### AMBULANCE

` Usage: /<command>`

Ambulance is a simple command that sends a message to players with a permission editable in the settings section of the config, like the police command.

Default command  | Default Permission | Default Receive Permission
------------- | ------------- | -------------
`ambulance`  | `rf.ambulance` | `rf.ambulance.receive`

### MASK

` Usage: /<command>`

Mask is just the command that gives you the mask item.

**The item is editable in the config! If you need help check the wiki part about items.**

***Masks work only if [TAB](https://www.spigotmc.org/resources/tab-1-7-x-1-16-5-free-version.57806/) plugin is enabled on the server.***

Right click with it in hand and it will go on your head. If you open your inventory and click on it, it will go back to your inventory.
Note: Doesn't work with items like helmets and pumpkins

Default command  | Default Permission
------------- | -------------
`mask`  | `rf.mask`

### HANDCUFFS

` Usage: /<command>`

Mask is just the command that gives you the handcuffs item.

**The item is editable in the config! If you need help check the wiki part about items.**

Mask action can be `slowness` or `nothing`. Slowness just gives slowness to the player right clicked, instead nothing does nothing. This can be useful if you want to do a custom action using the [developer API](https://github.com/zDoctor-Dev/RoleplayFeatures/wiki/API-usage).
Default command  | Default Permission
------------- | -------------
`mask`  | `rf.mask`

### AGE

` Usage: /<command>`

Age lets you set an age that can be visible using placeholders

The [developer API](https://github.com/zDoctor-Dev/RoleplayFeatures/wiki/API-usage) has custom methods and events for it.
Default command  | Default Permission
------------- | -------------
`age`  | `rf.age`

### GENDER

` Usage: /<command>`

Gender lets you set a gender that can be visible using placeholders

The [developer API](https://github.com/zDoctor-Dev/RoleplayFeatures/wiki/API-usage) has custom methods and events for it.
Default command  | Default Permission
------------- | -------------
`gender`  | `rf.gender`