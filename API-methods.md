# Developer API
## API Methods

The API contains various methods.

You can import methods from the API class(ml.zdoctor.API.API).

If you don't want to write API.method but just the method, import the class like this:
```java
import static ml.zdoctor.API.API.*;
```

Also, if you want to get the instance of RoleplayFeatures, just get the method #getInstance() from the RoleplayFeatures class(ml.zdoctor.RoleplayFeatures):
```java
RoleplayFeatures.getInstance();
```



These are the methods:
| Method | Does                    | Note                    |
| ------------- | ------------------------------ | ------------------------------ |
| `Color(String string)`      | Returns the string with '&' color codes      |      |
| `PlaceHolders(Player p, String string)`   | Returns the string with placeholders     | Only works if PAPI is enabled     |
| `isFeatureEnabled(Feature feature)`| Returns if a feature is enabled |     |
| `getConfigMessage(String path)`      | Returns the string from messages config section with color codes| |   
| `getDisplayNameOfItem(String item)`| Returns the string display-name from items config section with color codes|     |
| `getIDOfItem(String item)`| Returns the id of the item from config |     |
| `getLoreOfItem(String item`| Returns the lore of the item from config with color codes |     |
| `getPermission(String string)`| Returns something from the permission section of the config |     |
| `getConfiguration()`| Returns RoleplayFeatures config |     |
| `getSettingString(String path)`| Returns a string from the settings config section |     |
| `getSettingInt(String path)`| Returns an int from the settings config section |     |
| `getSettingBoolean(String path)`| Returns a boolean from the settings config section |     |
| `getSettingList(String path)`| Returns a list from the settings config section |     |
| `isAgeSet(String player)`| Returns if the age of a player is set |     |
| `isGenderSet(String player)`| Returns if the gender of a player is set |     |
| `getAge(String player)`| Returns the age of a player |     |
| `getGender(String player)`| Returns the gender of a player |     |
| `setAge(String player, Integer age)`| Sets the age of a player |     |
| `setGender(String player, Integer age)`| Sets the gender of a player |     |
| `hasMask(Player player)`| Returns if the player has the mask |     |

To see available events, go to the [events page](https://github.com/zDoctor-Dev/RoleplayFeatures/wiki/API-events).