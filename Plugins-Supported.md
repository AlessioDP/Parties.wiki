# Plugins Supported

## List
<b>PEX & GroupManager</b> - For group name placeholders<br>
<b>DeluxeChat, EssentialsChat & PlaceholderAPI</b> - Chat placeholders<br>
<b>ProtocolLib</b> - Tablist support<br>
<b>GriefPrevention</b> - Adds claim command<br>
<b>Vault</b> - Command price, prefix and suffix<br>
<b>BanManager</b> - Ban handler<br>
<b>Dynmap</b> - Party home markers<br>
<b>SkillAPI</b> - Share party exp<br>
<br>

## ProtocolLib
Parties hook into ProtocolLib to edit tablist packets.<br>
You can edit header & footer with some cool placeholder, 4 different configuration (header/footer, in-party/out-party).

If enabled you can edit teammates (or not) names in tablist.

Supported version <b>4.0 or +</b>.<br>
<br>

## GriefPrevention
You can grant some permission to your partymates with the command `/party claim`.<br>
There are 3 different sub-commands: **build**/**container**/**access**.<br>
You can remove a permission with `/party claim remove`.<br>

You can use this command **inside a claim** only if you are the owner/manager.<br>
<br>

## DeluxeChat & PlaceholderAPI
Parties have 7 tags:

|Tag|Description|
|---|---|
|%parties_rank%|Party rank name|
|%parties_rank_formatted%|Party rank name for chat|
|%parties_party%|Party name|
|%parties_desc%|Party description|
|%parties_motd%|Party motd|
|%parties_prefix%|Party prefix|
|%parties_suffix%|Party suffix|
|%parties_kills%|Party kills|
<b>If you use MvdW plugins you can use {placeholderapi_parties_TAG}</b><br>
<b>You can use PlaceholderAPI tags inside the Parties plugin!</b><br>
<br>

## EssentialsChat
Parties have 7 tags:

|Tag|Description|
|---|---|
|{PARTIES_PARTY}|Party rank name|
|{PARTIES_RANK}|Party rank name for chat|
|{PARTIES_RANK_FORMATTED}|Party name|
|{PARTIES_DESC}|Party description|
|{PARTIES_MOTD}|Party motd|
|{PARTIES_PREFIX}|Party prefix|
|{PARTIES_SUFFIX}|Party suffix|
|{PARTIES_KILLS}|Party kills|
<br>

## Dynmap
Setup dynmap settings via config.yml file.<br>
You can choose which icon use to markup party homes, html of the marker, layer and default visibility.<br>
<br>

## SkillAPI
You can edit ExpSource via [config.yml](https://github.com/AlessioDP/Parties/blob/master/src/main/resources/config.yml#L302).

