Parties offers a rich API for every kind of operation.

**You can find some API access examples [here](API-Examples)!**

<br>

## Implements Parties
If you are using Maven, just put this into your `pom.xml`:
```xml
<repositories>
  <repository>
    <id>alessiodp-repo</id>
    <url>http://repo.alessiodp.com/</url>
  </repository>
</repositories>

<dependencies>
  <dependency>
    <groupId>com.alessiodp.partiesapi</groupId>
    <artifactId>parties-api</artifactId>
    <version>2.0.0</version>
  </dependency>
</dependencies>
```

Otherwise, you need to insert latest Parties into your `Build Path`.

<br>

Open `plugin.yml` and insert `Parties` as **depend** (or soft-depend):<br>
`depend: [Parties]` or `soft-depend: [Parties]`

Before hook into it, be sure Parties is enabled!
````java
if (getServer().getPluginManager().getPlugin("Parties") != null) {
    if (getServer().getPluginManager().getPlugin("Parties").isEnabled()) {
        // Parties is enabled
    }
}
````

<br>

## API methods
Parties offers a class called `PartiesAPI`, you can initialize it to call API methods. This is how you can use it:
```java
PartiesAPI api = Parties.getApi();
String partyName = api.getPartyName(simplePlayer.getUniqueId()); // Get the party name of a player
String partyDescription = "";
if (!partyName.isEmpty()) // Check if the player have a party
    partyDescription = api.getPartyDescription(partyName); // Get the party description
```
Every method is documented, you can read about methods **[here](API-Methods)**.

<br>

## Event handlers
Parties offers some events open to handle, you can hook into them like every Bukkit listener.
```java
@EventHandler
public void onPlayerChat(PartiesChatEvent event) {
    if (event.getMessage().equals("nope!"))
        event.setCancelled(true);
}
```
You can read about events **[here](API-Events)**.