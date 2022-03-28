All currency files are located in the *Curencies* folder. An infinite number of currencies can be created. However, they all follow the same structure. In order to activate this currency, the file name of the currency must be listed in the config path **Load.Currencies** without its *.yml* ending.<br>
This means that if you have created 3 currencies called `dollar.yml`, `token.yml` and `vippoint.yml`, the following must be in the path of `config.yml`.<br>
```
Loading:
  Currencies:
  - dollars
  - tokens
  - vippoint
```
Only then will these currencies have been loaded at the next server start.

# General
In the *General* section, basic things are defined.
```
# Is the internal name of the currency, which is used for the mysql and the commands, among other things.
UniqueName: secretcraftdollar

# Defines if this currency is the server's main currency. This is especially important for older systems and plugins that work with Vault.
DefaultCurrency: true

# This value the exchange value to another currency
# Ex.: This currency has a value of 1.0, another of 5.0. The other one is worth 5 times more than this one, so you have to take advantage of this one
# Raise currency five times as much money. That means: If you exchange 100 of this one, you get 20 of the other one.
Default UnitWorth: 1.0

Currency:
  # Defines whether you want to make the currency exchangeable.
  Exchangeable: false
  # Defines whether applicable exchange taxes apply to this currency. If you want to exchange from this currency to another.
  TaxationBeforeExchange: true
```

# Currency building
The currency structure defines how the currency ultimately looks like. Unlike other economy systems, more than just a major and minor can be defined, as in this example.
```
Gradation:
  CurrencyType: DIGITAL
  DIGITAL:
    Base:
      Plural: copper
      singular: copper
      Symbol: Cu
      # The base ALWAYS has a 1 here
      ValueToBaseGradation: 1
    '1':
      Plural: silver
      Singular: silver
      Symbol: Ag
      # Means 1 silver is 100 copper
      ValueToBaseGradation: 100
    '2':
      Plural: gold
      Singular: gold
      Icon: Ouch
      # Means, 1 gold is 10000 copper and thus 1 gold is 100 silver
      ValueToBaseGradation: 10000
```
The rest like plural, singular and symbol are self-explanatory. You can also equip them with ColorCodes (&c or &#FF0000 for bright red).
In terms of programming, up to 50 levels are possible, AEP does not count further than 50^^.

# Account creation on player join
Since all accounts are predefined at the beginning, this is defined in this part. <br>
[AccountCategory](https://github.com/Avankziar/InterfaceHub/blob/main/src/main/java/me/avankziar/ifh/general/economy/account/AccountCategory.java) [AccountManagementType](https:// github.com/Avankziar/InterfaceHub/blob/main/src/main/java/me/avankziar/ifh/general/economy/account/AccountManagementType.java)
```
WhenPlayerFirstJoin:
  # Defines whether to create wallet-like accounts, which are defined below.
  CreateWallets: true
  # The following terms are defined as follows:
  # AccountCategory, entry fee, ALL account management types that the owner (player) should have are listed below.
  WalletsToCreate:
  - MAIN;true;1000;CAN_ADMINISTRATE_ACCOUNT;CAN_RECEIVES_NOTIFICATIONS;CAN_SEE_BALANCE;CAN_SEE_LOG;CAN_SET_AS_DEFAULT_ACCOUNT;CAN_WITHDRAW
  - SAVING;true;1000;CAN_ADMINISTRATE_ACCOUNT;CAN_SEE_BALANCE;CAN_RECEIVES_NOTIFICATIONS;CAN_SEE_LOG;CAN_SET_AS_DEFAULT_ACCOUNT;CAN_WITHDRAW
  # Defines whether bank-like accounts should be created, which are defined below.
  CreateBanks: true
  BanksToCreate:
  - TAX;true;0;CAN_SEE_BALANCE;CAN_SEE_LOG
  - VOID;true;0;CAN_SEE_BALANCE;CAN_SEE_LOG
```

# commands
The Commands section is part of the definable command structure. The other part is contained in the `commands.yml`, but built with the same logic.
```
commands:
  # Defines which list can now be taken.
  # SINGLE are just commands like /pay or /money
  # NESTED means that there is a main command like /money (always of CommandType BALANCE) and then the others are subordinate
  # as in /moneypay
  StructureType: NESTED
  SINGLE:
  # The first part that BALANCE defines what kind of command it is. In this case it is the command and all accounts of this currency
  # to display. The second part defines the commands.yml path. This becomes important when you need different commands for different currencies.
  # Tip: Simply copy and duplicate all of the following commands in SINGLE or NESTED in the commands.yml, then change them to e.g. /token or /vippoint.
  # The NESTED variant is always recommended, since all subordinate commands are immediately tabable. And only this one. With SINGLE, they can also be tabbed,
  # but all others are also displayed.
  - BALANCE;balance
  - PAY;pay
  - PAY_THROUGH_GUI;paythroughgui
  - GIVE; give
  - GIVE_CONSOLE;giveconsole
  - TAKE;take
  - TAKE_CONSOLE;takeconsole
  - SET;set
  - SET_CONSOLE;setconsole
  NESTED:
  - BALANCE;money
  - PAY;money_pay
  - PAY_THROUGH_GUI;money_paythroughgui
  - GIVE;money_give
  - GIVE_CONSOLE;money_giveconsole
  - TAKE;money_take
  - TAKE_CONSOLE;money_takeconsole
  - SET;money_set
  - SET_CONSOLE;money_setconsole
```

## SINGLE and NESTED in the commands.yml
An excerpt from the `commands.yml` file. It's simple here, just delete the ones you **NOT** want. If the default remains, all commands remain accessible.
```
commands:
  SINGLE:
  - ACTIONLOG;actionlog
  - TRENDLOG;trendlog
  - WALLETNOTIFICATION;walletnotification
  - BANKNOTIFICATION; banknotification
  - GETTOTAL;gettotal
  - TOPLIST;toplist
  NESTED:
  - ACTIONLOG;aep_actionlog
  - TRENDLOG;aep_trendlog
  - WALLETNOTIFICATION;aep_walletnotification
  - BANKNOTIFICATION;aep_banknotification
  - GETTOTAL;aep_gettotal
  - TOPLIST;aep_toplist
```

# Taxes
AEP allows taxes to be incorporated into its internal processes. There are currently 5 taxes. Remember, external plugins can add their own controls to their internal processes, which cannot be found here.<br>
The available taxes are: transaction between players (/pay etc.), currency exchange, loan lending, loan repayment, standing order.<br>
The boolean after the name defines whether the tax is exclusive (true) or inclusive (false). Means exclusive, with a /pay xy 500 the amount to be withdrawn would be the 500 + 500*tax in percent.<br>
The number after the boolean defines the tax as a percentage. Means 1.0 is 1%. 1.5 is 1.5%.
```
appraisal:
- TRANSACTION_BETWEEN_PLAYERS;false;0.01
- CURRENCY_EXCHANGE;false;0.05
- LOANLENDING;false;0.01
- LOANREPAYING;false;0.01
- STANDINGORDER;false;0.01
```

# format output
The format output is the final chat output, or that for the PlaceHolderApi etc.<br>
For external applications see [here](https://github.com/Avankziar/InterfaceHub/wiki/ENG-Explanation-for-Economy#formatoutput).
```
Format:
  # The format of the format defines how it should be laid out in text.
  # %number% is the actual number, %siprefix% is the SiPrefix more on that below, and %gradation% is the final gradation
  # If several gradations are to be displayed, the OutputFormat is repeated for each gradation.
  OutputFormat: '&r%number%%siprefix% %gradation% '
  # Defines which gradations should be displayed. Here the gradations are gold, silver and copper.
  #-2 would show copper only. -1 would indicate silver and copper. 0 would show only gold. 1 would indicate gold and silver.
  #2 would show gold, silver and copper. Less than -2 and greater than 2 would not indicate otherwise in THIS example.
  # However, with more gradations, the numbers would continue to behave accordingly.
  Gradation Quantity: 2
  # Toggles whether SIPrefixes should be used.
  UseSIPrefix: true
  # Defines how many decimals should be displayed.
  Decimal Places: 2
  Toggles whether the icon or the normal names should be displayed.
  UseIcon: true
  # Defines the thousands separator
  ThousandSeperator: ','
  # Defines the decimal separator
  DecimalSeparator: .
  # Defines the SIP refixes. The first term defines the power of 10. 10^3, 10^6 etc. The second term is what is displayed in the chat.
  # If SIPrefixes are not desired, simply remove them.
  SIPrefix:
  - 'YOTTA; &4quadrill'
  - 'ZETTA; &cTrd.'
  - 'EXA; &6trill.'
  - 'PETA; &eBrd.'
  - 'TERA; &9bill.'
  - 'GIGA; &dbillion.'
  - 'MEGA; &7million'
  - 'KILO;&fk'
```