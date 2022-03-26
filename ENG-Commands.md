To talk about commands, you first have to know that this plugin uses a so-called CommandTree. This CommandTree is there to ensure that all commands are split up like a tree from bottom to top. The root forms the actual command, e.g. /aep or /money.

This is followed by the first argument, which can contain further arguments, which again contain further/other arguments, etc.
Because it is structured the same way, I used a yaml file, the "commands.yml", which contains all commands, associated permissions, in-game suggestions and explanations (in English). <br>**All variables are fully editable!** <br>Meaning in plain language, you can rename the commands, permissions etc. all to change them to your liking.

Since the new currency system allows changing the commands from `SINGLE` and `NESTED`, aka `/pay` or `/money pay`, it is important for multiple currencies to take this into account. More information [[here|ENG-Currencyfile#commands]].

What now follows is the "commands.yml" in its basic state with the extended explanations.


***

All commands are marked with an **X** at the end **IF** the commands are modifiable by the currency files. More information [[here|GER-Currencyfile#commands]]. This means that **/aep actionlog** can become **/actionlog**.

# Economy
(The General Commands)<br>
This command is an information command. In the in-game chat, he gives all the commands that the player can use, with the explanations from the respective "language" file. The output in the chat can be clicked, and then shows what is in the "commands.yml" under "Suggestion" in the chat line.

|Command|Description|Changeable|
|-------------|-------------|-------------|
|/aep actionlog [player name] [account name] [page number] [search category]|Outputs the action log directly as a text log. Optionally adjustable by player, account and search category|X|
|/aep banknotification|Toggles whether to receive transaction notifications for bank accounts. (Requires permission to do so)|X|
|/aep deleteallplayeraccounts &lt;player&gt;|Deletes the player and all accounts he owns.||
|/aep deletelog &lt;id&gt;|This command is for deleting a specific ActionLogger. More explanation of what an ActionLogger is [here](https://github.com/Avankziar/AdvanceEconomyPlus/wiki/ENG-Aktionlog). This command is intended as an admin/moderator command, as most of the time it makes little sense to delete an ActionLogger, except possibly for testing purposes or because of rule violations.||
|/aep gettotal|Shows the total money in the system for all loaded currencies.|X|
|/aep loggersettings|Opens the gui and with specified arguments it outputs the data in the form of a log, diagram etc.||
|/aep loggersettings gui [player name] [page number] [method]|Opens the gui and with specified arguments it outputs the data in the form of log, diagram etc. This command is more interesting for admin and internally for the plugin itself.||
|/aep loggersettings other [playername]|Opens another player's gui. Only works if the player has a gui actively open.||
|/aep loggersettings text <Text...>|Text editor for certain parameters of the Gui. Can only be used if the GUI prompts you to.||
|/aep player <player>| Admin command to show all information about the player and his accounts.||
|/aep recommendation &lt;id&gt; &lt;category&gt; <Note>| This command lets you change the category and note/attachment of an ActionLogger. Color code (&2 ect.) is usable.||
|/aep toplist &lt;currency names&gt; <Page number>|Displays the top list for this currency. Page number starts at 0.|X|
|/aep trendlog [player name] [account name] [page number]|Outputs the trend log directly as a text log. Optionally adjustable by player and account|X|
|/aep walletnotification|Toggles whether to receive transaction notifications for wallet accounts. (Requires permission to do so)|X|

# accounts
All commands to change properties or rights for accounts follow here. Note that some account properties cannot be changed, such as the currency.
|Command|Description|Changeable|
|-------------|-------------|-------------|
|/aep account|Shows all accounts, as well as what rights you have with them via hover.||
|/aep account close <account owner name> [account name] [confirm]|Close the account. Any remaining money will disappear. Predefined accounts per currency file can only be deleted with a boolean in the config.yml (Not recommended!)||
|/aep account manage <player name> <account name> <player name that gets the right> <management type>|Gives another player a specific right on the account. (Requires that you have the administration right for the account. The right to change the owner and the default account right must then exist separately!)||
|/aep account open<currency name> <player name/NPC/server> <account name> <account category> [account type] [economy entity type]|Opens a new account for the player/NPC/server for the specified parameters. (NPC and server account require an additional perm). The permission is defined by metering permission. More [here](https://github.com/Avankziar/AdvanceEconomyPlus/wiki/ENG-Permission#countperm)||
|/aep account overdue|Lists all players, all accounts of players can be viewed in the hover, which have not been online for a long time. With an automatic deletion task that can be switched off via config.yml, players who are there will be deleted with all their accounts within *standard* 30 additional days. Everything can be set or disabled in the config.yml. This command can be used for account inheritance order. (For cities, guilds etc.)||
|/aep account setdefault <player name> <account name>|Sets the specified account as the default account. This is very important for the external plugin connection. For example, it is defined in this way whether an existing shop account is available for a possible shop plugin. (Instead of pushing everything to the MAIN account)||
|/aep account setname <player name> <account name> <new name>|Resets the account name. Must be owner for this.||
|/aep account setowner <playername> <accountname> <new owner>|Sets a new owner. Must have a bypass perm or have the appropriate account permission.||
|/aep account setquickpay <account name>|Sets the specified account as Quickpay. See /aep pay for the short version.||

#Money
(Everything related to the player and his own money, as well as the transactions)<br>
Remember the **/money** command is for **ONE** currency only. If several currencies are used, the following commands must be added for a new main command, e.g. /token or /taler etc.
The command shows your player account and how much is on it.

|Command|Description|Changeable|
|-------------|-------------|-------------|
|/money [page number]|Displays all currency accounts associated with the command.||
|/money give &lt;player&gt; &lt;Account Name&gt; &lt;amount&gt; [Category] [Note...]|Transfers the amount to the account. Enter the category as a search category for the later action log (preferably without color code). Note also supports ColorCode (&c etc.)|X|
|/money giveconsole &lt;player&gt; &lt;Account Name&gt; &lt;amount&gt; [Category] [Note...]|Transfers the amount to the account. Enter the category as a search category for the later action log (preferably without color code). Note also supports ColorCode (&c etc.)|X|
|/money pay &lt;Sender&gt; &lt;SenderAccountname&gt; &lt;amount&gt; &lt;Receiver&gt; &lt;Recipient Account Name&gt; [Category] [Note...]|[Long variant] Pays the amount to the player's account. Enter the category as a search category for the later action log (preferably without color code). Note also supports ColorCode (&c etc.)|X|
|/money pay &lt;SenderAccountname(Own)&gt; &lt;amount&gt; &lt;RecipientAccountName(Own)&gt; [Category] [Note...]|[Middle Variant] Pays the account from oneself. Enter the category as a search category for the later action log (preferably without color code). Note also supports ColorCode (&c etc.)|X|
|/money pay &lt;amount&gt; &lt;Receiver&gt; &lt;Recipient Account Name&gt; [Category] [Note...] |[Short Variant] Deposits from the QuickPayAccount to the recipient's account. Enter the category as a search category for the later action log (preferably without color code). Note also supports ColorCode (&c etc.)|X|
|/money paythroughgui &lt;receiver&gt; &lt;amount&gt; [Category] [Note...]|Opens a gui that selects the sender account. When selected, a second GUI opens which lets you select the recipient account. This is followed by the normal transaction.|X|
|money set &lt;player&gt; &lt;Account Name&gt; &lt;amount&gt; [Category] [Note...]|Sets the player's balance to the desired amount.|X|
|money setconsole &lt;player&gt; &lt;Account Name&gt; &lt;amount&gt; [Category] [Note...]|Sets the player's balance to the desired amount. Only for the Console|X|
|/money take &lt;player&gt; &lt;Account Name&gt; &lt;amount&gt; [Category] [Note...]|Deducts the amount from the player's account.|X|
|/money takeconsole &lt;player&gt; &lt;Account Name&gt; &lt;amount&gt; [Category] [Note...]|Deducts the amount from the player's account. Only for Console|X|

# Standing orders
(Repeating transfers with same amount and same recipient)<br>
(Currently only for player to player transfers)
|Command|Description|Changeable|
|-------------|-------------|-------------|
|/standingorder|Displays your own standing orders||
|/standingorder [page number] [player name]|Displays your standing orders or those of the specified player.||
|/standingorder amount &lt;amount&gt; [ID]|Sets the amount for a pendingStanding Order. Optional for an existing standing order.||
|/standingorder cancel|Cancels the standing order that is still waiting.||
|/standingorder create &lt;standing order name&gt; &lt;SenderAccountID&gt; &lt;BeneficiaryAccountID&gt;|Creates a pending standing order. Further adjustments will finalize it.||
|/standingorder delete &lt;id&gt;|Deletes the existing standing order.||
|/standingorder info [id]|Displays all information about a standing order. If not specified, it shows the pending standing order.||
|/standingorder list [page number]|Lists all standing orders from all players.||
|/standingorder pause &lt;id&gt;|Pauses the standing order. If canceled before then, reset the status.||
|/standingorder repeatingtime &lt;dd-HH:mm value&gt;|Sets a repeating variable, which must be written in dd-HH:mm format.||
|/standingorder starttime &lt;dd.MM.yyyy-HH:mm value&gt;|Sets the start date. All other properties must be set beforehand, because this command also starts the standing order at the same time!||

# Loans
(borrowing money from one player to another)
**Still in the test phase!**
|Command|Description|Changeable|
|-------------|-------------|-------------|
|/loan [page number] [player name]|Displays your own loans. Optionally with additional permission also the credits of others.||
|/loan accept [confirm]|Accepts the loan proposal. The noted loan amount will be transferred immediately afterwards.||
|/loan amount &lt;total amount&gt; &lt;Instalment Amount&gt; &lt;Interest in %&gt;|Sets for the total amount, installment amount and interest for a loan that is still in process.||
|/loan cancel|Cancels the loan creation.||
|/loan create &lt;loanname&gt; &lt;SenderAccountID&gt; &lt;RecipientAccountID&gt; &lt;Borrower Name&gt;|Creates a loan proposal.||
|/loan forgive &lt;id&gt;|The balance of the loan is forgiven.||
|/loan info [id]|Displays all information about all loans. Without Id, the credit proposal is displayed.||
|/loan inherit &lt;id&gt; &lt;player name&gt; &lt;AccountID&gt;|Let the player inherit the credit. So now he has to pay. Admin command to charge a second account in case of fraud or other.||
|/loan list [page number]|Shows all loans as a page-based list.||
|/loan pause &lt;id&gt;|Pauses or resumes loan payments. Only possible for the credit owner!||
|/loan payback &lt;id&gt;|Repays the rest of the loan to the player as admin.||
|/loan reject|Rejects a loan proposal.||
|/loan repay &lt;id&gt; &lt;Amount&gt;|Pay off an amount from the loan.||
|/loan send <playername>|Sends a loan proposal to a player.||
|/loan time &lt;start date dd.MM.yyyy-HH:mm&gt; &lt;end date dd.MM.yyyy-HH:mm&gt; &lt;rate cycle dd-HH:mm&gt;|Sets the times for the credit proposal.||
|/loan transfer &lt;id&gt; &lt;Playername&gt;|Transfers ownership status and right of refund to the player.||