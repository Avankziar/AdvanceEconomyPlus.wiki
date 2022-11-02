AdvancedEconomyPlus, oder AEP, genannt, ist ein Economy Plugin. Es simuliert eine Währung für Spieler in Minecraft. Of course, you can choose the currency name and the starting money yourself. <br>
**Attention. The plugin requires Mysql and the plugin InterfaceHub! Vault is still supported!**

# Spigot & Bungee
Earlier, Bungeecord server system also need to install AEP on bungee and spigot. Now you don't have to, except for one thing. If you want to have an Economy connection on the Bungeecord server in the future, then AEP must also be on the Bungeecord. Because yes, AEP supports a bungee cord economy connection through IFH.<br>
The messages for the transaction traffic are now handled by a plugin offered by IFH MessageToBungee. (SimpleChatChannels can do that ;) )

# Features
* A new *Vault* plugin written just for AEP and others who want^^, called InterfaceHub
* Alsolute basic commands, like pay, take etc.
* Multi currency support
* Bank support
* Plugin internally supports ChestShop, JobsReborn, Headdatabase and QuickShop(Build 3).
* The many statistical and analytical chat outputs, e.g. diagrams or graphics.
* Each command and permission can be set variably.
* A total of up to approx. 500 languages ​​are supported (ISO 639-2B). By default, German and English are always included.

# Future feature
* Currently nothing

# Mechanics
## CommandTree
The CommandTree is there for all commands to be split up like a tree, from bottom to top. The root forms the actual command, e.g. /money.<br>
This is followed by the first argument, which can contain further arguments, which again contains further/other arguments, etc. Because it is structured in the same way, I used a Yaml file, the "commands.yml", which contains all commands, associated permissions, in-game Suggestions and explanations included.<br>
All variables are fully editable!

## YamlManager & language support
The YamlManager ensures that everything is written correctly into the Yaml files at the beginning. (As it was before). But now it will also try to add missing Yaml paths. This means that the Yamls almost no longer have to be regenerated for updates.<br>
In addition, the plugin now supports up to 450 languages ​​according to the ISO 639-2B form. See [here](https://en.wikipedia.org/wiki/List_of_ISO_639-2_codes). Make sure that if a '*' is specified, this is to be used.

Here are all supported languages ​​on one image => https://www.spigotmc.org/attachments/iso639-2b-jpg.574602/

## InterfaceHub
The new currency system (build 4-0-0 or higher) was written specifically with the new InterfaceHub economy system in mind, which in turn was written directly with AEP in mind. This system has some advantages over Vault and other systems. Everything else is described [here](https://github.com/Avankziar/InterfaceHub/wiki). Roughly speaking, IFH naturally still allows withdrawal and deposit of money with its economy system, but it also allows multiple currencies in parallel, a direct transaction between two accounts, the indication for action and trend log directly at the deposit, withdrawal and transaction method , as well as the calculation of taxes there, with the specification of a tax account.

## accounts
Since build 4-0-0 there are only so-called accounts. These have different names, types, categories, owners, as well as the account balance as a number and the currency for which the account is intended.

## ActionLogger
The logger, acting per action, is a transaction history. He registers all transactions. That means if something internally in the plugin is transferred, deducted ect. will be logged. External plugins, which are at the other end of the internal processes, can now specify them directly via InterfaceHub.
But the Actionlogger offers even more. With the so-called LoggerSettings-Gui you can search the log very specifically.

## TrendLogger
The logger acting per day is also a transaction history. This logger sums up all transactions set up. Procedures apply as with the ActionLogger. Means that it can be addressed directly via IFH.<br>
The trend logger offers even more. The trend log enables a visual view of all trends, by diagram (relative numbers) and by graphics (absolute numbers). See [here](https://github.com/Avankziar/AdvanceEconomyPlus/wiki/GER-Trendlog) for more.

## LoggerSettings gui
Whether action or trend log, both can be set in the LoggerSettings GUI so that it filters according to specific settings.<br>
More on that [here](https://github.com/Avankziar/AdvanceEconomyPlus/wiki/GER-Loggersettings)<br>

## Standing orders
Standing orders are exactly what it sounds like. You create a standing order, use a sender for the recipient, the amount, the time frame in which the transfer should be repeated and the start date. As soon as the start date is set, the standing order is saved.

## Loans
Players can give credits to other players through the plugin. The actual amount of the loan, the installment payment, the percentage interest rate, Sender and receiver, rate repetition times, and start and end dates.<br>
In order to accept a loan, the loan originator must send it to the prospective borrower. The latter must then actively confirm this. But he can also refuse. If approved, the actual loan amount will be transferred directly.
The plugin will then try to transfer the installments after the installment repetition time. If the end date is exceeded, the plugin will try to transfer the remaining amount in one go. If this does not succeed, from now on every incoming account of the borrower will be immediately forwarded to the loan owner. In addition to this security function, the admins also have the function of transferring borrower status to other players (e.g. 2nd accounts), so that players cannot escape the debt.<br>
If all else fails, admins can return the balance to the loan owner through the server.<br>
Of course, as a borrower, you can repay your debts beforehand, but this does not change the interest rates. You can also pause and waive loans. However, by waiving it, the loan owner forfeits the ability to reactivate the loan.<br>
Finally, a credit owner can pass on ownership status so that another player takes on the future debt.