Parties use own and PlaceholderAPI placeholders. These are divided into 2 categories: inside and outside Parties.

<br>

## Inside Parties
Inside Parties configurations, placeholders are called 'tags'. They are explained at the start of the `config.yml` and `messages.yml`.

Every time there is a special tag, there is an explanation too, just scroll your configuration file to catch up every tag 😉. 

<br>

:warning: **Important:** You can use PlaceholderAPI placeholders inside Parties! Just remember that Parties tags are considered first. 

<br>

## Outside Parties
Outside Parties you can use PlaceholderAPI to use them wherever you want! Parties supports EssentialsChat too.

**You can configure every placeholder from the `config.yml`.**

|PlaceholderAPI|EssentialsChat|Description|
|---|---|---|
|%parties_party%|{PARTIES_PARTY}|Party name|
|%parties_desc%|{PARTIES_DESC}|Party description|
|%parties_motd%|{PARTIES_MOTD}|Party MOTD|
|%parties_color_name%|{PARTIES_COLOR_NAME}|Party color name|
|%parties_color_command%|{PARTIES_COLOR_COMMAND}|Party color command|
|%parties_color_code%|{PARTIES_COLOR_CODE}|Party color code|
|%parties_prefix%|{PARTIES_PREFIX}|Party prefix|
|%parties_suffix%|{PARTIES_SUFFIX}|Party suffix|
|%parties_kills%|{PARTIES_KILLS}|Party kills counter|
|%parties_rank_name%|{PARTIES_RANK_NAME}|Rank name of the player|
|%parties_rank_chat%|{PARTIES_RANK_CHAT}|Rank name of the player, formatted|

:warning: If you are using **MvdW PlaceholderAPI**, you need to use `{placeholderapi_parties_TAG}`.