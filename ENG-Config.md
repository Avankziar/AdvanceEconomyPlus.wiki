# General
The [[language|ENG-Yamls#language]] and the mysql data are set here.
```
Language: GER
MySQL:
  State: true
  Host: 127.0.0.1
  Port: 3306
  DatabaseName: mydatabase
  SSLEnabled: false
  AutoReconnect: true
  VerifyServerCertificate: false
  User: admin
  Password: not_0123456789
# Internal variables. Best not to touch.
identifiers:
  Click: click
  hover: hover
separator:
  BetweenFunction: '~'
  WhithinFunction: '@'
  Space: +
  HoverNewLine: ~!~
```

# commands
With the commands you can switch on or off all additional mechanics if they are not required or needed.<br>
Only standing orders and loans can be toggled here.
```
EnableCommands:
  StandingOrder: true
  Loans: true
```

# activation section
Certain additional flows are declared in this section.
```
Enable:
  # Transfer money from old AEP player accounts to the new accounts.
  ConvertFromBuildThree: true
  # If new predefined accounts need to be created in the future, this value must be true. On false, accounts will only be available for new players
  # Are defined.
  CreateAccountsDespiteTheFactThatThePlayerIsRegistered: true
  # DebugMode. To view specific things, see below.
  DebugMode: false
  # All currencies that standing orders are allowed to use.
  CurrencyMayUseStandingOrder:
  - dollars
  # All currencies that loans are allowed to use.
  CurrencyMayUseLoanRepayment:
  - dollars
  # Toggles per currency whether normal players are allowed to delete predefined accounts. If false, only players with one can do this
  # additional permission.
  PlayerCanDeletePredefineAccount:
  - dollar;false
```

# Currency, NPC and server accounts
The currency to be loaded is defined here. As well as what NPC and server exist.
```
Loading:
  Currencies:
  - dollars
# Defines special entities, which then also get accounts created.
CreateEconomyEntityIfNotExist:
  # Here it is the server. The boolean behind it specifies the default server or NPC. Especially important for external things.
  Server:
  - Dollarus;true
  # Here it is NPCs.
  entity:
  - Mike; true
  - King_Cobra;false
```

# Settings for AEP to do
[AccountCategory](https://github.com/Avankziar/InterfaceHub/blob/main/src/main/java/me/avankziar/ifh/general/economy/account/AccountCategory.java)
```
Do:
  Default:
    # When new players join, should they receive transaction notifications by default, or should it be disabled by default.
    # This state can be changed by command.
    WalletMoneyFlowNotification: true
    BankMoneyFlowNotification: true
  # Here are all areas where you get output in the console in debug mode. Debug mode = true must be set for this.
  DebugMode:
  - loan
  # Displays a message when joining if players have not been online for a certain period of time.
  ShowOverdueAccounts: true
  # Defines the absence status.
  OverdueTimeInDays: 180
  # Defines the deletion period. This means that if a player has been absent for a long time (here 180 days), then he and all his
  # Accounts deleted after 30 days (like here) with all the money inside.
  DeleteAccountsDaysAfterOverdue: 30
  # Defines when an action and trend log is deleted.
  DeleteLogsAfterDays: 365
  # Defines for each currency, when the player dies, how much money he loses from his accounts (only of the WALLET type) in percent.
  OnDeath:
    MoneyInWalletLostInPercent:
    - dollars;500.0
    - dollars;100.0
  bank account:
    # Defines when account maintenance fees are deducted. (Once a week)
    TimeToWithdrawAccountManagementFees: SUNDAY-11:00
    # Defines the account management fees as a lump sum for each currency. The last value defines the AccountCategory.
    AccountManagementFeesAsLumpSum:
    - dollar;500.0;MAIN
    - dollars;100.0;MAIN
    # Defines the account management fees as a percentage for each currency. The last value defines the AccountCategory.
    # If the lump sum and percentage remain with numbers greater than 0, BOTH will be deducted!
    AccountManagementFeesAsPercent:
    - dollar;1.0;MAIN
    - dollars;1.0;MAIN
    Defines when interest is paid for accounts with the type BANK. Once a week
    TimeToDepositInterest: SUNDAY-11:00
    # Defines per currency what percentage of interest you get. The last value is the AccountCategory.
    InterestAsPercent:
    - secretcraftdollar;0.1;SAVING
    - dollars;0.12;SAVING
  # Defines how the permission is structured, how and whether you can open accounts independently as a player.
  # The <number> defines the number of extra accounts you can open, BESIDE predefined accounts.
  # If both are Boolean false, DefaultPermission is: aep.countaccount.<Number> - This permission is therefore to be considered globally.
  # AT: true, AC: false - aep.countaccount.<AccountType>.<Number> - Distinguishes only in AccountType, AKA WALLET and BANK
  # AT: false, AC: true- aep.countaccount.<AccountCategory>.<Number> - Differs only in AccountCategory.
  # AT: true, AC: true - aep.countaccount.<AccountType>.<AccountCategory>.<Number> - Distinguish between AccountType and AccountCategory.
  # The permission only counts if you open an account for yourself. Should you for another player or for a server or NPC
  # Accounts opened, one must have a bypass permission.
  OpenAccount:
    CountWithAccountType: false
    CountWithAccountCategory: false
```

# Cost to create an account
Defines the cost of opening an account per currency. Further arguments are the account type, the account category, the creation costs, all other arguments are the rights of the player who opens the account.
```
Cost:
  OpenAccount:
  - dollar;BANK;SAVING;1000.0;CAN_WITHDRAW;CAN_ADMINISTRATE_ACCOUNT;CAN_RECEIVES_NOTIFICATIONS;CAN_SEE_BALANCE;CAN_SEE_LOG;CAN_SET_OWNERSHIP
  - taler;BANK;SAVING;5000.0;CAN_WITHDRAW;CAN_ADMINISTRATE_ACCOUNT;CAN_RECEIVES_NOTIFICATIONS;CAN_SEE_BALANCE;CAN_SEE_LOG;CAN_SET_OWNERSHIP
```

# Trend log settings
Everything for the trend log is defined here.
```
Trend Logger:
  ValueIsStable: 1000.0
GraphicSpaceIcon: ˉ
GraphicPointIcon: x
```

# Standing orders
```
standing order:
  # Defines per currency how much time the standing order cycle must have at least. Here it is 15 minutes.
  TimeSpamProtection:
  - dollar;00-00:15
  - dollars;00-00:15
  # Defines for each currency the minimum value that must be transferred per standing order.
  ValueSpamProtection:
  - dollars;500.0
  - dollars;500.0
  # Defines whether the transfer task of standing orders is running.
  DoPaymentTask: true
  # Defines in which cycle the transfer task runs. In seconds.
  RepeatTime: 180
  # Defines when canceled or paused standing orders will be deleted. In days.
  DeleteAfterIsCancelledOrPausedInDays: 180
```

# Loans
```
loan:
  # Defines, in seconds, how the credit task runs.
  Repayment Repeat Time: 180
  # Defines whether a lender and originator must be the owner of the account where the money to be borrowed comes from.
  ToLendingALoanPlayerMustBeTheOwnerOfTheAccount: true
```

# External plugin hooks
Here all external hooks are handled, which are enabled and which are not.<br>
Of course, as long as the specified plugin is not loaded on the server, the hook will NOT be initialized automatically.
```
Chest Shop:
  EnableHook: true
HeadDatabase:
  EnableHook: true
JobsReborn:
  EnableHook: true
  # Specifies the time one hour when the action and trend log for the jobs should be created.
  # E.g.: Every full hour, always at a quarter past, at half of every hour and always at a quarter to.
  HookTaskTimer:
  - '0'
  - '15'
  - '30'
  - '45'
Quick Shop:
  EnableHook: true
```