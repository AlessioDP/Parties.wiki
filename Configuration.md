Parties configuration is based on 3 files, they are created at the start:
* config.yml - Configuration file with every Parties option
* messages.yml - Configuration file for every message that Parties sends
* data.yml - If the database is set on `FILE`, this will be the data file

**Parties support SQL database too!**

<br>

## Configuration file
`config.yml` is the file that you need to edit to disable/enable Parties features.

There are a lot of comments to help you to make a good configuration. You can find a list of available tags and the relative explanation of every option.

You can find the [latest configuration file here](../blob/master/src/main/resources/config.yml).

<br>

## Messages file
`messages.yml` is the file that you need to edit Parties messages, every message is configurable!

Messages are grouped for each commands, or feature.

You can find the [latest messages file here](../blob/master/src/main/resources/messages.yml).

<br>

## Data file
`data.yml` is the YAML database of Parties, if you are using the database based on file, it will be created. You will be able to edit every value of this database, just be careful to do not break it!

This database is divided into 3 categories: `spies`, `players`, `parties`.

<br>
<br>

## SQL database
This database is used if you enable the database based on `SQL`.

The database is based on 3 tables with the [relative structure](SQL-Structures): `spies`, `players`, `parties`.
