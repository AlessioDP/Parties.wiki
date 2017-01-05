# Tips & Tricks

<br>
## Report a bug
1\. Open configuration and enable log system.<br>
2\. Set mode to 3 and add %position% into the prefix:<br>
```
log:
    enable: true
    prefix: "%date% [%time%] [%position%] "
    chat: true
    mode: 3
```
3\. Contact me via spigot/bukkit/etc.. and attach log file<br>
<b>If you can attach entire server log, screens and how re-create the problem.</b><br>

<br>
## Colored parties
You can allow colors into parties name by editing regex.<br>
```
party:
    allowed-chars: '[a-zA-Z0-9&]+'
```