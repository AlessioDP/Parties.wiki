Parties is currently supporting these plugins:
* [**BanManager**](#banmanager) - Remove players/parties on ban, block party chat if a player is muted
* [**Dynmap**](#dynmap) - Party home markers
* [**GriefPrevention**](#griefprevention) - Command claim, adds/removes claims to the entire party
* [**PlaceholderAPI & EssentialsChat**](#placeholderapi--essentialschat) - Chat placeholders
* [**ProtocolLib**](#protocollib) - Tablist feature support
* [**SkillAPI**](#skillapi) - Share party exp via SkillAPI
* [**Vault**](#vault) - Command price feature

<br>

## BanManager
If the option is enabled, Parties will hook into BM when there is a ban, so it will delete the player data.
If a player is muted, he can't speak in party chat.

<br>

## Dynmap
You can setup Dynmap settings from the `config.yml`. You can edit the `layer`, `label` and `icon` of the marker, also you can choose if it should shows by default the markers.

<br>

## GriefPrevention
If you are the leader of the party (configurable), you can grant some permission to your partymates with the command `/party claim`.

There are 3 different sub-commands for every access-type (configurable): `build`/`container`/`access`.<br>
You can remove a permission with `/party claim remove`.

You need to use this command **inside a claim** as the owner/manager of that.

<br>

## PlaceholderAPI & EssentialsChat
You can read about placeholders [**here**](Placeholders).

<br>

## ProtocolLib
If the option is enabled, Parties will hook into ProtocolLib to edit tablist packets.<br>
You can edit header & footer with 4 different configuration (classic header/footer, in-party/out-party).<br>
Also, you can edit party members tablist name with a json format (for example you can color their name).

:warning: **Due to tablist packet bug, it can broke player skins. It's supported the version 4.0 or newer.**

<br>

## SkillAPI
If you are using the exp feature, you can give the exp through SkillAPI. You can configure the `ExpSource` from the `config.yml`.

<br>

## Vault
You can give a price to some commands, to do that Parties will hook into Vault. If you are interested about that feature, just take a look to the `config.yml`.

To perform a command that cost you money, you need to confirm that with `/party confirm` (configurable).