# Parties API - API Examples

## Using PartiesAPI
Create a party:
````java
public void yourMethod() {
    PartiesAPI api = new PartiesAPI();
    Status status = api.createParty(Bukkit.getPlayer("AlessioDP").getUniqueId(), "partyName");
    switch(status){
    case ALREADYINPARTY:
        // Player already in party
    case ALREADYEXISTPARTY:
        // Party name used
    case SUCCESS:
        // Successfully created
    }
}
````

Get online players of a party:
````java
public void yourMethod() {
    PartiesAPI api = new PartiesAPI();
    ArrayList<Player> = api.getPartyOnlinePlayers("partyName");
}
````

<br>
<br>
## Without api, manually
Get a list of the parties online:
````java
public void yourMethod() {
    Parties parties = Parties.getInstance();
    HashMap<String, Party> list = parties.getPartyHandler().listParty;
    for(String key : list.keySet()){
        // keys
    }
}
````