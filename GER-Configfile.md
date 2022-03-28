# Allgemeines
```
Language: GER
Mysql:
  Status: true
  Host: 116.202.51.56
  Port: 3306
  DatabaseName: mcp201
  SSLEnabled: false
  AutoReconnect: true
  VerifyServerCertificate: false
  User: mcp201
  Password: baJBcPhXXSu6OUpimEDi
Identifier:
  Click: click
  Hover: hover
Seperator:
  BetweenFunction: '~'
  WhithinFuction: '@'
  Space: +
  HoverNewLine: ~!~
```

# Commands
```
EnableCommands:
  StandingOrder: true
  Loan: true
```

# Aktivierungsabschnitt
```
Enable:
  ConvertFromBuildThree: true
  CreateAccountsDespiteTheFactThatThePlayerIsRegistered: true
  DebugMode: true
  CurrencyMayUseStandingOrder:
  - secretcraftdollar
  CurrencyMayUseLoanRepayment:
  - secretcraftdollar
  PlayerCanDeletePredefineAccount:
  - secretcraftdollar;false
```

# Währung, NPC- und Serveraccounts
```
Load:
  Currencies:
  - secretcraftdollar
CreateEconomyEntityIfNotExist:
  Server:
  - Dollarus;true
  Entity:
  - Mike;true
  - King_Cobra;false
```

# Einstellungen die AEP tun soll
```
Do:
  Default:
    WalletMoneyFlowNotification: true
    BankMoneyFlowNotification: true
  DebugMode:
  - loan
  ShowOverdueAccounts: true
  OverdueTimeInDays: 180
  DeleteAccountsDaysAfterOverdue: -1
  DeleteLogsAfterDays: 365
  OnDeath:
    MoneyInWalletLostInPercent:
    - secretcraftdollar;500.0
    - taler;100.0
  Bankaccount:
    TimeToWithdrawAccountManagementFees: SUNDAY-11:00
    AccountManagementFeesAsLumpSum:
    - secretcraftdollar;500.0;MAIN
    - taler;100.0;MAIN
    AccountManagementFeesAsPercent:
    - secretcraftdollar;1.0;MAIN
    - taler;1.0;MAIN
    TimeToDepositInterest: SUNDAY-11:00
    InterestAsPercent:
    - secretcraftdollar;0.1;SAVING
    - taler;0.12;SAVING
  OpenAccount:
    CountWithAccountType: false
    CountWithAccountCategory: false
```

# Kosten zur Erstellung eines Accounts
```
Cost:
  OpenAccount:
  - dollar;BANK;SAVING;1000.0;CAN_WITHDRAW;CAN_ADMINISTRATE_ACCOUNT;CAN_RECEIVES_NOTIFICATIONS;CAN_SEE_BALANCE;CAN_SEE_LOG;CAN_SET_OWNERSHIP
  - taler;BANK;SAVING;5000.0;CAN_WITHDRAW;CAN_ADMINISTRATE_ACCOUNT;CAN_RECEIVES_NOTIFICATIONS;CAN_SEE_BALANCE;CAN_SEE_LOG;CAN_SET_OWNERSHIP
```

# Trendlogeinstellungen
```
TrendLogger:
  ValueIsStabil: 1000.0
GraficSpaceSymbol: ˉ
GraficPointSymbol: x
```

# Daueraufträge
```
StandingOrder:
  TimeSpamProtection:
  - secretcraftdollar;00-00:15
  - taler;00-00:15
  ValueSpamProtection:
  - secretcraftdollar;500.
  - taler;500.0
  DoPaymentTask: true
  RepeatTime: 180
  DeleteAfterIsCancelledOrPausedInDays: 180
```

# Kredite
```
Loan:
  RepaymentRepeatTime: 180
  ToLendingALoanPlayerMustBeTheOwnerOfTheAccount: true
  RetakePayment: true
```

# Externe Plugin Hooks
```
ChestShop:
  EnableHook: true
HeadDatabase:
  EnableHook: true
JobsReborn:
  EnableHook: true
  HookTaskTimer:
  - '0'
  - '15'
  - '30'
  - '45'
QuickShop:
  EnableHook: true
```