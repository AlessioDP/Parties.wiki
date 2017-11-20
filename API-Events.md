This page is dedicated to explain how Parties events works.

You can handle an event like for Bukkit ones:
```java
@EventHandler
public void onPlayerChat(PartiesChatEvent event) {
    if (event.getMessage().equals("nope!"))
        event.setCancelled(true);
}
```

Some events are **cancellable** or **editable** (editable means that you can edit the values of the event).

Below a list of the supported events:

|Event|Cancellable|Editable|
|---|---|---|
|PartiesChatEvent|✔ Yes|✔ Yes|
|PartiesCombustFriendlyFireBlockedEvent|✔ Yes|✖ No|
|PartiesFriendlyFireEvent|✔ Yes|✖ No|
|PartiesPotionsFriendlyFireEvent|✔ Yes|✖ No|
|PartiesPlayerJoinEvent|✔ Yes|✖ No|
|PartiesPlayerLeaveEvent|✔ Yes|✖ No|
|PartiesPartyPreCreateEvent|✔ Yes|✔ Yes|
|PartiesPartyPostCreateEvent|✖ No|✖ No|
|PartiesPartyPreDeleteEvent|✔ Yes|✖ No|
|PartiesPartyPostDeleteEvent|✖ No|✖ No|
|PartiesPartyRenameEvent|✔ Yes|✔ Yes|