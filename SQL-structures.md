There are 4 tables for Parties:
* [Database: spies](#database---spies)
* [Database: players](#database---players)
* [Database: parties](#database---parties)
* [Log: log](#log---log)

Legend:
* `%tableName%` - Name of the table, configurable via `config.yml`
* `%tableVersion` - Used to check the table version, **do not edit**!

<br>

## Database - Spies
This table is used to save every player that use the spy feature. This is the structure of the table:
```sql
CREATE TABLE %tableName%
    (uuid VARCHAR(255) NOT NULL, PRIMARY KEY (uuid))
COMMENT='Database version (do not edit):%tableVersion%';
```

<br>

## Database - Players
This table is used to save every player that is in a party. This is the structure of the table:
```sql
CREATE TABLE %tableName%
    (uuid VARCHAR(255) NOT NULL,
    party VARCHAR(255) NOT NULL,
    rank INT DEFAULT 0,
    name VARCHAR(255),
    timestamp INT,
    PRIMARY KEY (uuid))
COMMENT='Database version (do not edit):%tableVersion%';
```

<br>

## Database - Parties
This table is used to save every party. This is the structure of the table:
```sql
CREATE TABLE %tableName%
    (name VARCHAR(255) NOT NULL,
    leader VARCHAR(255) NOT NULL,
    descr VARCHAR(255) DEFAULT '',
    motd VARCHAR(255) DEFAULT '',
    prefix VARCHAR(255) DEFAULT '',
    suffix VARCHAR(255) DEFAULT '',
    color VARCHAR(255) DEFAULT '',
    kills INT DEFAULT 0,
    password VARCHAR(255) DEFAULT '',
    home VARCHAR(255) DEFAULT '',
    PRIMARY KEY (name))
COMMENT='Database version (do not edit):%tableVersion%';
```

<br>

## Log - Log
This table is used to save every log message that Parties prints. This is the structure of the table:
```sql
CREATE TABLE %tableName%
    (id INT NOT NULL AUTO_INCREMENT,
    date DATETIME,
    level TINYINT,
    position VARCHAR(50),
    message VARCHAR(255),
    PRIMARY KEY (id))
COMMENT='Database version (do not edit):%tableVersion%';
```