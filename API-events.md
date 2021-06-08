# Developer API
## API Events

The plugin has various events you can use in your plugin.



These are the events:
| Method | Called when | Methods
| ------------- | ------------------------------ | ------------------------------
| `AmbulanceCallEvent`      | Event called when the player calls an ambulance using the ambulance feature |`getPlayer()`|
| `PoliceCallEvent`      | Event called when the player calls the police using the police feature | `getPlayer()` |
| `ReceiptGivenEvent`      | Event called when the player makes a receipt to someone | `getFromPlayer()` `getToPlayer()` `getMoney()` `getItems()` |
| `InvseeOpenEvent`      | Event called when the player opens the inventory of another player | `getPlayerViewer()` `getPlayerViewed()` `getInventory()` |
| `GenderSetEvent`      | Event called when a player sets his gender | `getPlayer()` `getGender()`|
| `AgeSetEvent`      | Event called when a player sets his age | `getPlayer()` `getAge()`|


### Usage

The usage is simple, it's just like any other bukkit listener.

Let's take `PoliceCallEvent` for example

First of all implement Listener in your class:
```java
import org.bukkit.event.Listener;

public class MyEvent implements Listener {
}
```

Now we import the AmbulanceCallEvent class and create the event void:

```java
import org.bukkit.event.Listener;
import ml.zdoctor.API.AmbulanceCallEvent;

public class MyEvent implements Listener {

    @EventHandler
    public void NameOfYourEvent(AmbulanceCallEvent event) {
        //event.getPlayer().doYourThings...
    }
}
```

Finally we need to register events in the main class:
```java
import org.bukkit.event.Listener;
import ml.zdoctor.API.AmbulanceCallEvent;

public final class MainClass extends JavaPlugin {

    @Override
    public void onEnable() {
        getServer().getPluginManager().registerEvents(new MyEvent(), this);
    }
}
```