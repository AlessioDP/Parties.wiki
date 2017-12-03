### Quick navigation
* <a href="#default">Default</a>
* <a href="#general">General</a>
* <a href="#full-permissions">Full permissions</a>
* <a href="#rank-based-permissions">Rank based permissions</a>

<br>

## Default
Every permission are for **operators by default**. If a player doesn't have the permission for that command, he cannot use it (help page doesn't show commands that the player doesn't have the permission to use).

**So, removing a permission will remove that command/feature, this is a way to remove/disable Parties features.**

<br>

## General
Permissions are grouped by default into 2 groups:
* User commands are granted with the permission `parties.user.*`
* Admin commands are granted with the permission `parties.admin.*`

<br>

## Full Permissions
Every permission is listed below:

| User permission | Description |
| --- | --- |
|parties.sendmessage|Send party messages|
|parties.help|Use the command /party or /party help|
|parties.create|Use the command /party create|
|parties.accept|Use the command /party accept|
|parties.deny|Use the command /party deny|
|parties.ignore|Use the command /party ignore|
|parties.leave|Use the command /party leave|
|parties.join|Use the command /party join|
|parties.joindefault|Join into the default party|
|parties.password|Use the command /party password|
|parties.info|Use the command /party info|
|parties.info.others|Use the command /party info on other parties|
|parties.members|Use the command /party members|
|parties.members.others|Use the command /party members on other parties|
|parties.invite|Use the command /party invite|
|parties.chat|Use the command /party chat|
|parties.list|Use the command /party list|
|parties.home|Use the command /party home|
|parties.home.%TIME%|Use the command /party home with a custom cooldown|
|parties.sethome|Use the command /party sethome|
|parties.teleport|Use the command /party teleport|
|parties.desc|Use the command /party desc|
|parties.motd|Use the command /party motd|
|parties.color|Use the command /party color|
|parties.prefix|Use the command /party prefix|
|parties.suffix|Use the command /party suffix|
|parties.rename|Use the command /party rename|
|parties.kick|Use the command /party kick|
|parties.rank|Use the command /party rank|
|parties.claim|Use the command /party claim with GriefPrevention|

| Admin permission | Description |
| --- | --- |
|parties.rename.others|Use the command /party home on other homes|
|parties.rank.others|Use the command /party rank on other players|
|parties.home.others|Use the command /party home on other homes|
|parties.join.others|Use the command /party join in other parties|
|parties.kick.others|Use the command /party kick on other players|
|parties.admin.vaultbypass|Bypass vault party commands|
|parties.admin.rankbypass|Bypass rank restrictions|
|parties.admin.fixed|Use the command /party create <party> fixed|
|parties.admin.delete|Use the command /party delete|
|parties.admin.delete.silent|Use the command /party delete silently|
|parties.admin.joindefault.bypass|Bypass the default join|
|parties.admin.spy|Use the command /party spy|
|parties.admin.reload|Use the command /party reload|
|parties.admin.updates|Send message if a new version is available|
|parties.admin.migrate|Use the command /party migrate|

<br>

## Rank based Permissions
These permissions are used with the party ranks (see config.yml, ranks section). With these permissions, for example, you can let invite players by moderators, just give them the right permission.

You can **negate** these permissions by inserting `-` before.

| Party basic permission | Description |
| --- | --- |
|party.sendmessage|Able to send messages|
|party.home|Able to do /party home|
|party.desc|Able to do /party desc|
|party.motd|Able to do /party motd|
|party.invite|Able to do /party invite|
|party.kick|Able to do /party kick|
|party.claim|Able to do /party claim|

| Party edit permission | Description |
| --- | --- |
|party.edit.home|Able to edit the party home|
|party.edit.desc|Able to edit the party description|
|party.edit.motd|Able to edit the party motd|
|party.edit.color|Able to edit the party color|
|party.edit.prefix|Able to edit the party prefix|
|party.edit.suffix|Able to edit the party suffix|
|party.edit.password|Able to edit the party password|

| Party admin permission | Description |
| --- | --- |
|party.admin.rename|Able to do /party rename|
|party.admin.rank|Able to do /party rank|
|party.admin.teleport|Able to do /party teleport|


| Party not-commands permission | Description |
| --- | --- |
|party.warnondamage|Receive a message when there are a friendly fire attack|
|party.autocommand|Enable autocommand feature|
|party.bypasscooldown|Bypass chat and teleport cooldowns|