AEP allows PlacerHolder through the PlacerHolderApi. Note: AEP does NOT use the PAPI internally. It is for external use only.<br>
To do this, AEP connects directly to PAPI without interacting with the cloud etc. Means, if PAPI and AEP are on your server, AEP registers it itself.

# PlaceHolder
Due to the multi-currency function and the different accounts, it is somewhat more difficult for AEP to display a player's balance. Therefore, a little more variable definition is needed.

In the following, `<format>` is a definition of whether you want the output to be a simple number (`withoutformat`), or formatted like AEP does (`withformat`).<br>
Whenever `<currencyuniquename>` is mentioned, the currency as defined IN the currency file is always used. Important! NOT what the file is called, but the unique name is meant.<br>
`<accountcategory>` defines the [AccountCategory](https://github.com/Avankziar/InterfaceHub/blob/main/src/main/java/me/avankziar/ifh/general/economy/account/AccountCategory.java). Exactly as stated there, in capital letters.
`[var]` are optional variables. These indicate other expenses. Below that is the account balance(`balance`, is always selected unless otherwise specified), the accountid(`accountid`), the account name(`accountname`), the account category(`accountcategory`) and the account type(`accounttype` ).

<br><br>

`%aep_playerbalance_<format>,<currencyuniquename>%`<br>
Indicates the player's total balance per currency. However, accounts with the category TAX and VOID are calculated.<br>
Ex: `%aep_playerbalance_withformat,dollar%`, total player balance as format output of currency `dollar`.

`%aep_playerbalancecategory_<format>,<accountcategory>,<currencyuniquename>%`<br>
Returns the balance of all accounts of the player with the specified AccountCategory per currency.<br>
E.g.: `%aep_playerbalancecategory_withoutformat,MAIN,dollar%`, balance of all accounts of category MAIN, currency `dollar` without formatting.

`%aep_playerbalancewithtaxvoid_<format>,<currencyuniquename>%`<br>
Indicates the player's total balance per currency. With TAX and VOID accounts. Thus the total money in the system for this player.<br>
Ex: `%aep_playerbalancewithtaxvoid_withformat,dollar%`, total balance with format output of currency `dollar`. Calculated with TAX and VOID.

`%aep_defaultaccount_<format>,<accountcategory>,<currencyuniquename>,[var]%`<br>
Indicates the balance of the player, but only of the default account of the specified AccountCategory. Other values ​​are optional.<br>
Example: `%aep_defaultaccount_withformat,SAVING,dollar,accounttype%`, output of the account type, the default account of the SAVING category, the currency `dollar`.

`%aep_quickpayaccount_<format>,<currencyuniquename>,[var]%`<br>
Credit of the Quickpay account. With the currency. Optionally other variables available<br>
Example: `%aep_quickpayaccount_withformat,dollar,accountname%`, output of the account name, the Quickpayaccount currency `dollar`.

`%aep_totalbalance_<format>,<currencyuniquename>%`<br>
Total balance in the system by currency<br>
Example: `%aep_totalbalance_withformat,dollar%`, formatted output of the total balance in the system.

`%aep_totalbalance_<format>,<accountcategory>,<currencyuniquename>%`<br>
Total balance in the system, by account category and currency.<br>
E.g.: `%aep_totalbalance_withformat,SAVING,dollar%`, formatted output of the total balance of accounts with the SAVING category in the system.

`%aep_top_<1 to 10>_<format>%`
Top 10 player balance without TAX and VOID for the default digital currency. With and without format.
Example: `%aep_top_1_withformat%`, formatted output of the top 1 player of all his accounts but without AccountCategory TAX or VOID.