These are some examples with the Parties API:

1. [Get player party](#get-player-party)
1. [Get party description](#get-party-description)
1. [Create a party](#create-a-party)
1. [Get party information upon creation](#get-party-information-upon-creation)
1. [Get online parties](#get-online-parties)

<br>

## Get player party
```java
Player somePlayer;
PartiesAPI api = Parties.getApi();
String partyName = api.getPartyName(yourPlayerUUID);
```

<br>

## Get party description
```java
PartiesAPI api = Parties.getApi();
String partyName = api.getPartyDescription("partyName");
```

<br>

## Create a party
```java
PartiesAPI api = Parties.getApi();
Status status = api.createParty(leaderUUID, "partyName");
if (status == Status.SUCCESS) {
	// Party created
} else {
	// Something gone wrong
	switch (status) {
	case ALREADYINPARTY:
		// Player already has a party
	case ALREADYEXISTPARTY:
		// Party already exists
	}
}
```

<br>

## Get party information upon creation
```java
@EventHandler
public void onPartyCreate(PartiesPartyPostCreateEvent event) {
	PartiesAPI api = Parties.getApi();
	String partyName = event.getPartyName();
	String description = api.getPartyDescription(partyName);
	String prefix = api.getPartyPrefix(partyName);
	// etc..
}
```

<br>

## Get online parties
```java
PartiesAPI api = Parties.getApi();
List<String> list = api.getOnlineParties();
```