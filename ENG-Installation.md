Installing AEP takes some time because it's a plugin with **a lot** of settings. Please take the time to read this through.

### Step 0 Only if AEP is already installed
If you already have AEP Build 3 installed, you need to take a few precautions.<br>
First you should backup. From the AEP folder via the Mysql tables.<br>
If you have renamed the mysql tables in the config, I ask you to rename the table `TableNameI` back to the original name `economyPlayerData`. This is important so that the new AEP Build 4 version can "take over" all accounts, or their money. All other tables are not taken over, not even ActionLog and Trendlog because too much has changed. I apologize for that.<br>
Once you have done this, you can rename the old AEP folder so that a new one can be created by the plugin.

### Step 1
You downloaded the plugin and dragged it to your server. Now you restart the server.<br>
A folder is now created on each server. **If you just want to do a simple configuration, I recommend that you only edit one server first and then simply copy it over.**<br>
The self-created folder `AdvancedEconomyPlus` contains the files `config.yml`, `commands.yml` and the subfolders `Currencies`, `Languages` and `LoggerSettings`.<br>
Remember, the plugin has NOT activated because the specific significant setting has not yet been made. As long as this has not happened, the plugin will not activate itself. **Therefore carry out the second restart when all settings have been made**.<br>
I would like to point out that AEP is no longer necessarily needed on bungee cord. It just has to be on bungeecord if you plan to interact with the economy system at the bungeecord level through IFH.

### Step 2 config.yml
The `config.yml` contains 2 significant settings. Both are at the very beginning. The language `Language:` and everything that has to do with Mysql.<br>
The languages ​​use the [ISO-639-2 code](https://en.wikipedia.org/wiki/List_of_ISO_639-2_codes). Means a code of 3 letters to identify the language. The plugin comes with English and German by default, all others can either be translated by you or, if you like, you can give me the translation and I'll insert it. Of course without a grammatical guarantee ;)<br>
Now the mysql settings. There you put your known data. So we're done with the `config.yml`.<br>
If you want to edit the other settings, [dies](https://github.com/Avankziar/AdvanceEconomyPlus/wiki/ENG-Config) will help you.

### Step 3 Subfolder Currencies
Now only the currency file remains for the significant settings. AEP Build 4 allows you to support multiple currencies. Each currency is represented by a file in the `Currencies` folder. If you add a currency to the `config.yml` in de, path `Load.Currencies:` that does not exist as a file, it will be created as a file on the next restart.<br>
We take the file `dollar.yml` as an example. Everything about the currency is set in this file, which is explained further [here](https://github.com/Avankziar/AdvanceEconomyPlus/wiki/ENG-Currencyfile).<br>
If you've set all of this and only use **one** currency, you've done the most necessary part. If you don't want to set any further details, you can now restart the server.<br>
If the server throws an error in the loading sequence of AEP, read it. If you don't find the error, I'll be happy to help you in my [Discord](https://discord.gg/JkWGRxw). In the Discord there is an extra area for AEP, just scroll down a bit.^^

***

### Step 4 Subtle Commands
Want to fine-tune the commands? Then the correct address for this is the file `commands.yml`. There **all** commands, their permissions, the command suggestions and the help information can be edited. In addition, the bypass or counter permission can be changed.<br>
You can also set at the top how a few basic commands should be used. An example is either the action log (a transaction history) would be accessible with the command `/aep actionlog` or via `/actionlog`. The first can be found under the term `NESTED` and the latter under `SINGLE`. You simply delete what you don't like. You can also just leave it as it is. You can find more information [here](https://github.com/Avankziar/AdvanceEconomyPlus/wiki/ENG-Commands).

### Step 5 Subtleties Language
If you want to change the language output ingame, you can do that in the subfolder `Languages` in the file `<ISO-639-2 Code>.yml`. (The ISO-639-2 is that of your language. For example, German is GER and English is ENG.)

### Step 6 Subtleties logger settings
AEP uses a GUI called logger settings for a better display of transaction histories. This is except their position in the GUI, change everythingare You will find the respective file in the subfolder `LoggerSettings`. Note the files here are also named after the language code.

### Step 7 Wiki
You can read all further information in this wiki. If you have any unanswered questions, feel free to ask me on my Discord.

**Thanks for your attention and have fun with AEP**