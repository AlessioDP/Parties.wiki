You have found some errors that you want report to me?<br>
_Perfect_, you need to know that I need to be able to replicate that bug, for that I invite you to follow some steps before send the report 😉

1. [Enable the debug log](#enable-the-debug-log) _(really important)_
1. [Replicate the bug](#replicate-the-bug)
1. [Group up the files](#group-up-the-files)
1. [Send the report!](#send-the-report)

<br>

## Enable the debug log
Nothing hard, you just need to replace these options inside your configuration file!<br>
Go into your `config.yml` at the line `60`, where log options starts, and edit these like that:
```yaml
log-storage-type: yaml
...
log-settings:
    format: "%date% [%time%] (%level%) {%position%} %message%"
    chat: true
    print-console: true
    log-level: 3
```

After doing that, be sure you are collecting the log output (Default output: log.txt).

<br>

## Replicate the bug
Now, take a note about what are you doing so you can write the procedure into the report.

If the bug has been occured, we should have caught that. 

<br>

## Group up the files
Now prepare your things, these should be:
* The file `log.txt`
* The procedure to perform the bug
* Your `config.yml`
* It depends on the bug but sometimes I need to re-create exactly your Parties configuration, so if needed, group up the `database` and the `messages.yml` too

<br>

## Send the report!
You have everything that I need, just send me these things.<br>
You can send a report via my contacts, they are listed below.

GitHub issues are preferred over an email/discord report!