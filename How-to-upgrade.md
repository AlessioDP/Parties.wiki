This page is dedicated for users that needs to update Parties from an old version to a new one without **lose their data**.

## Premises
Since old versions of Parties there is a problem with upgrade an old database YAML into a new one without lose data. That's why I highly recommend to convert into a MySQL database to upgrade Parties.

:warning: **Make a backup before upgrade!** :warning:

<br>

## Upgrade rules
:warning: Follow this order to upgrade your Parties version! :warning:
* 1.4 >>> 1.5 (Only MySQL*)
* 1.5 >>> 1.6/1.7 (Only MySQL*)
* 1.7 >>> 2.0/Currently (YAML and MySQL)

You need to follow this order by choosing your database type.

_* Why? Because with Parties 1.6 the database structure is changed and it's not safe convert it from an old parties data_

<br>

## How upgrade works?
Basically, you just need to start the server with the new version and wait for players login, every time a player/party is loaded, it will be automatically updated to the new version. Due to the fact that you need to wait every player to join you can perform a complete upgrade, described below.

If you are using a SQL database, it will be converted at the start of the plugin, so you don't need to follow a _force upgrade procedure_.
<br>

### Force an upgrade (Using both YAML and SQL databases)
You can force an upgrade by using this technique:
1. Insert old version of Parties
1. Set up your MySQL database
1. Migrate your YAML database into the SQL one (with `/party migrate sql`)
1. Stop the server and change Parties with the newest one
1. Remove old `data.yml` (This because migrate command need to create a new one data file)
1. Start the server and Parties will convert the old SQL database into the new one
1. Now you can convert from SQL to FILE with `/party migrate file`
1. You have done :)