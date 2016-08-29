# Parties API - API

## Implement API
Firstly, you need to **insert latest Parties** into your **Build Path**.<br>
Open _plugin.yml_ and insert my plugin as **depend** or **soft-depend**:<br>
`depend: [Parties]` or `soft-depend: [Parties]`

Check if plugin is loaded:<br>
````java
import com.alessiodp.parties.utils.api.PartiesAPI;
// etc..
public void onEnable() {
    if(getServer().getPluginManager().getPlugin("Parties") != null){
        if(getServer().getPluginManager().getPlugin("Parties").isEnabled()){
            PartiesAPI api = new PartiesAPI();
            // Successfully hooked
        }
    }
}
````

<br>
<br>
## Parties API class
PartiesAPI contains some methods who can helps you to interact with Parties.<br>
**Full list in [this abstract class](https://github.com/AlessioDP/Parties/blob/master/src/main/java/com/alessiodp/parties/utils/api/Api.java)**.<br>
Code example above.<br>
<br>
<br>
## Without API class
You can have a completely access to my plugin with `Parties.getInstance()`.<br>
````java
public void yourMethod() {
    Parties parties = Parties.getIntance();
    parties.log("I am inside Parties!");
}
````
Thanks to this you have unlimited access to my plugin, be sure you are following the right source!
<br>
<br>
## [Some example here!](https://github.com/AlessioDP/Parties/wiki/API-Examples)