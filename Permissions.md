# Getting started - Permissions

## Default
All commands are by default for ops.<br>
You can give specific permissions to certain groups/players.<br>
<br>
Removing a permissions will remove the command, so you can easily remove useless commands!<br>
<br>

## Grouped Permissions
You can use a simple permission for the users:<br>
`parties.user.*`

For admins you can give all permissions with:<br>
`parties.admin.*`
<br>

## Full Permissions
This is the full list of available permissions:

| User Permission | Description |
| --- | --- |
|parties.sendmessage|Can send messages in party|
|parties.help|Command /party or /party help|
|parties.create|Command /party create|
|parties.accept|Command /party accept|
|parties.deny|Command /party deny|
|parties.ignore|Command /party ignore|
|parties.leave|Command /party leave|
|parties.join|Command /party join|
|parties.joindefault|Join into default party|
|parties.password|Command /party password|
|parties.info|Command /party info|
|parties.info.others|Command /party info on other parties|
|parties.members|Command /party members|
|parties.members.others|Command /party members on other parties|
|parties.home|Command /party home|
|parties.home.%TIME%|Command /party home with custom cooldown|
|parties.sethome|Command /party sethome|
|parties.desc|Command /party desc|
|parties.motd|Command /party motd|
|parties.chat|	Command /party chat|
|parties.list|Command /party list|
|parties.invite|Command /party invite|
|parties.prefix|Command /party prefix|
|parties.suffix|Command /party suffix|
|parties.kick|Command /party kick|
|parties.rank|Command /party rank|
|parties.claim|Command /party claim with GriefPrevention|

| Admin Permission | Description |
| --- | --- |
|parties.home.others|Command /party home on other homes|
|parties.join.others|Command /party join in other parties|
|parties.rank.others|Command /party rank on other players|
|parties.kick.others|Command /party kick on other players|
|parties.admin.vaultbypass|Bypass vault party commands|
|parties.admin.fixed|Command /party create <party> fixed|
|parties.admin.delete|Command /party delete|
|parties.admin.delete.silent|Command /party delete silently|
|parties.admin.rename|Command /party rename|
|parties.admin.joindefault.bypass|Bypass default join|
|parties.admin.spy|Command /party spy|
|parties.admin.reload|Command /party reload|
|parties.admin.updates|Send message if available new version|
|parties.admin.migrate|Command /party migrate|