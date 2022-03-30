AdvancedEconomyPlus, or AEP, is an economy plugin. It simulates a currency for players in Minecraft. Of course, you can determine the currency name and the starting money yourself.<br>
**Caution. The plugin requires Mysql and the plugin Vault!**

# Spigot & Bungee
Earlier, Bungeecord server system also need to install AEP on bungee and spigot. Now you don't have to, except for one thing. If you want to have an Economy connection on the Bungeecord server in the future, then AEP must also be on the Bungeecord. Because yes, AEP supports a bungee cord economy connection through IFH.<br>
The messages for the transaction traffic are now handled by a plugin offered by IFH MessageToBungee. (SimpleChatChannels can do that ;) )

# Features
* Alsolute basic commands, such as pay, take, etc.
* All basic mechanics, except for action & trend logger can be disabled.
* Plugin internally supports ChestShop, JobsReborn, Headdatabase and QuickShop(Build 3).
* The many statistical and analytic chat outputs, bspw charts or graphs.
* Action and trend log can be exported to Excel via 2 steps.
* Each command and permission is variable adjustable.
* An API for the action- & trendlogger system. Simply call the respective event via Bukkit.
* Up to 500 languages are supported (ISO 639-2B). By default, German and English are always included.
* You can freeze the account of a player as a penalty.

# Future Feature
* Bank account system (Build 4)
* Vault system

# Mechanics
## CommandTree
The CommandTree is there for all commands like a tree, from bottom to top splits. Thereby the trunk forms the actual command, e.g. /money.<br>
After that follows the first argument, which can contain further arguments, which again contains further/other arguments etc.. Because of the fact that is built the same way, I used a Yaml file, the "commands.yml", which contains all commands, associated permissions, ingame suggestions and explanations (In English).<br>
All variables are completely changeable!

## YamlManager & language support
The YamlManager makes sure that at the beginning everything is written correctly into the Yaml files. (As it was before). But now this will also try to add missing yaml paths. Means with updates must be regenerated almost no more the Yamls.<br>.
In addition, the plugin now supports up to 450 languages according to the ISO 639-2B form. See [here](https://en.wikipedia.org/wiki/List_of_ISO_639-2_codes). Make sure that, if a '*' is specified, this is to take.

Here are all supported languages on one picture => https://www.spigotmc.org/attachments/iso639-2b-jpg.574602/

## Player accounts
Player accounts are the money "what the player carries on his body". The basic command is in /money (default). Players can transfer money to each other, also over this mechanics largely all internal money-technical processes are processed. So if money comes in through jobs or votes, it will be handled internally.

## Bank account
Is planned in Built 4.

## ActionLogger
The action logger is a transaction history. It registers all transactions. That is, if something is transferred, deducted ect. internally in the plugin, this is logged. External plugins, which are at the other end of the internal processes, must either be implemented by AEP itself or they do it themselves. For this there is an internal AEP interface, which is traded with CustomEvents. More [here](https://github.com/Avankziar/AdvanceEconomyPlus/wiki/ENG-Actionlog).
But the Actionlogger offers even more. By the so-called LoggerSettings-Gui one can scan the log quite specifically.

## TrendLogger
The per day acting logger, is likewise a transaction history. This logger sums up all transactions that have been set up. Processes apply as with the ActionLogger. Means that it must be implemented either internally or externally.<br>
The Trendlogger also offers more. The Trendlog allows a visual view of all trend progressions, by chart (relative numbers) and by graph (absolute numbers). See [here](https://github.com/Avankziar/AdvanceEconomyPlus/wiki/ENG-Trendlog) for more.

## LoggerSettings-Gui
Whether Action- or Trendlog, both can be set in the LoggerSettings-Gui to filter for specific settings.<br>
Read more [here](https://github.com/Avankziar/AdvanceEconomyPlus/wiki/ENG-Loggersettings)<br>

## Standing orders
Standing orders are exactly what it sounds like. You create a standing order, set a sender by recipient, the amount, in what time frame the transfer should repeat and the start date. Once the start date is set, the standing order is saved.

## Loans 
(with build 3+)
Players can forgive loans to other players through the plugin. In the loans the actual amount of the loan, the installment payment, the percentage interest rate, sender and recipient, installment repetition times and start and end dates.<br>
To accept a loan, the loan creator must send this to the prospective borrower. This must confirm then actively this. However, he can also reject. If approved, the actual loan amount is transferred directly.
The plugin will then try to transfer the installments after the installment repetition time. If the end date is exceeded, the plugin will try to transfer the remaining amount in one go. Should this not succeed, now from now on, any account receipt from the borrower will be immediately forwarded to the loan owner. In addition to this security function, the admins still have the function to transfer borrower status to other players (eg 2nd accounts), so that players can not escape the debt.<br>.
If all else fails, admins can repay the loan owner the remaining amount through the server.<br>
Of course, as a borrower, you can repay your debt beforehand, but this does not change the interest. Also one can pause and release loans. However, by forgiving, the loan owner forfeits the ability to reactivate the loan.<br>
And finally, a loan owner can pass on the ownership status so that another player takes the future debt.