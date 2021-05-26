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
| Method | Returns                    | Note                    |
| ------------- | ------------------------------ | ------------------------------ |
| `Color(String string)`      | The string with '&' color codes      |      |
| `PlaceHolders(Player p, String string)`   | The string with placeholders     | Only works if PAPI is enabled     |
| `getConfigMessage(String path)`      | The string from messages config section with color codes| |   
| `getDisplayNameOfItem(String item)`| The string display-name from items config section with color codes|     |
| `getIDOfItem(String item)`| The id of the item from config |     |
| `getLoreOfItem(String item`| The lore of the item from config with color codes |     |
| `getPermission(String string)`| Something from the permission section of the config |     |
| `getConfiguration()`| RoleplayFeatures config |     |
| `getSettingString(String path)`| A string from the settings config section |     |
| `getSettingInt(String path)`| A string from the settings config section |     |
| `getSettingBoolean(String path)`| A string from the settings config section |     |

To see available events, go to the [events page](https://github.com/zDoctor-Dev/RoleplayFeatures/wiki/API-events).