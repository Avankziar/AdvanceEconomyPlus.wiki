# Allgemeines
Hier wird die [[Sprache|GER-Yamls#sprache]] und die Mysqldaten eingestellt.
```
Language: GER
Mysql:
  Status: true
  Host: 127.0.0.1
  Port: 3306
  DatabaseName: mydatabase
  SSLEnabled: false
  AutoReconnect: true
  VerifyServerCertificate: false
  User: admin
  Password: not_0123456789
# Intener Variabeln. Am besten nicht anfassen.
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
Bei den Commands kann man alle zusatzliche Mechaniken hinzuschalten oder abschalten, wenn diese nicht benötigt oder gebraucht werden.<br>
Hier lassen sich nur Daueraufträge und Kredite toggeln.
```
EnableCommands:
  StandingOrder: true
  Loan: true
```

# Aktivierungsabschnitt
In diesem Abschnitt werden bestimmte zusätzliche Abläufe deklariert.
```
Enable:
  # Überträgt das Geld von alten AEP Spielerkonten auf die neuen Accounts.
  ConvertFromBuildThree: true
  # Falls in der Zukunft neue vordefinierte Accounts erstellt werden müssen, muss dieser Wert true sein. Auf false, werden Accounts nur für neue Spieler
  # definiert.
  CreateAccountsDespiteTheFactThatThePlayerIsRegistered: true
  # DebugMode. Um bestimmte Dinge anzuzeigen, siehe weiter unten.
  DebugMode: false
  # Alle Währungen, die Daueraufträge nutzen dürfen.
  CurrencyMayUseStandingOrder:
  - dollar
  # Alle Währungen die Kredite nutzen dürfen.
  CurrencyMayUseLoanRepayment:
  - dollar
  # Toggelt pro Währung, ob normale Spieler vordefinierte Accounts löschen dürfen. Falls false, dann können das nur Spieler mit einer
  # zusätzlichen Permission.
  PlayerCanDeletePredefineAccount:
  - dollar;false
```

# Währung, NPC- und Serveraccounts
Hier werden die Währung definiert, welche geladen werden. Sowie welche NPC und Server existieren.
```
Load:
  Currencies:
  - dollar
# Definiert spezielle Entitys, welche dann auch Accounts angelegt bekommen.
CreateEconomyEntityIfNotExist:
  # Hier ist es der Server. Der Boolean dahinter legt den Standart Server oder NPC fest. Vorallem für externe Dinge wichtig.
  Server:
  - Dollarus;true
  # Hier sind es NPCs.
  Entity:
  - Mike;true
  - King_Cobra;false
```

# Einstellungen die AEP tun soll
[AccountCategory](https://github.com/Avankziar/InterfaceHub/blob/main/src/main/java/me/avankziar/ifh/general/economy/account/AccountCategory.java) 
```
Do:
  Default:
    # Wenn Spieler neu joinen, sollen sie als Standart Transaktionsbenachrichtigungen erhalten, oder soll das Standartmäßig deaktiviert sein.
    # Dieser Zustand ist per Befehl änderbar.
    WalletMoneyFlowNotification: true
    BankMoneyFlowNotification: true
  # Hier stehen alle Bereiche drin, wo man im DebugModus Ausgaben in der Konsole bekommt. Dazu muss der DebugModus = true sein.
  DebugMode:
  - loan
  # Zeigt beim Join eine Nachricht an, ob Spieler eine gewisse Zeit nicht online waren.
  ShowOverdueAccounts: true
  # Definiert den Abwesendheitsstatus.
  OverdueTimeInDays: 180
  # Definiert den Löschungszeitraum. Heißt, wenn ein Spieler schon als länger abwesend gilt (hier 180 Tage), dann wird er und alle seine
  # Konten nach 30 Tagen (Wie hier) gelöscht, mit all dem enthaltenden Geld.
  DeleteAccountsDaysAfterOverdue: 30
  # Definiert, ab wann ein Action- und Trendlog gelöscht wird.
  DeleteLogsAfterDays: 365
  # Definiert für jede Währung, beim Tod des Spielers, wieviel Geld er von seinen Accounts (nur vom Type WALLET) in Prozent verliert.
  OnDeath:
    MoneyInWalletLostInPercent:
    - dollar;500.0
    - taler;100.0
  Bankaccount:
    # Definiert, wann Kontoführungsgebüren abgezogen wird. (Einmal in der Woche)
    TimeToWithdrawAccountManagementFees: SUNDAY-11:00
    # Definiert pro Währungen die Kontoführungsgebühren als Pauschalbetrag. Der letzte Wert definiert die AccountCategory.
    AccountManagementFeesAsLumpSum:
    - dollar;500.0;MAIN
    - taler;100.0;MAIN
    # Definiert pro Währungen die Kontoführungsgebühren als Prozentbetrag. Der letzte Wert definiert die AccountCategory.
    # Sollten Pauschalbetrag und Prozentbetrag mit Zahlen größer 0 stehen bleiben, wird BEIDES abgezogen!
    AccountManagementFeesAsPercent:
    - dollar;1.0;MAIN
    - taler;1.0;MAIN
    Definiert für Account mit dem Typ BANK wann Zinsen ausgezahlt werden. Ein mal pro Woche
    TimeToDepositInterest: SUNDAY-11:00
    # Definiert pro Währung wieviel Prozent Zinsen man bekommt. Letzter Wert ist die AccountCategory.
    InterestAsPercent:
    - secretcraftdollar;0.1;SAVING
    - taler;0.12;SAVING
  # Definiert, wie die Permission aufgebaut ist, wie und ob man Accounts selbstständig als Spieler eröffnen kann.
  # Die <Zahl> definiert die Anzahl, wieviel Accounte man extra eröffnen kann, NEBEN vordefinierten Accounts.
  # Sind beide Boolean false, DefaultPermission ist: aep.countaccount.<Zahl> - Somit ist diese Permission global zu betrachen.
  # AT: true, AC: false - aep.countaccount.<AccountType>.<Zahl> - Unterscheidet nur in AccountType, AKA WALLET und BANK
  # AT: false, AC: true - aep.countaccount.<AccountCategory>.<Zahl> - Unterscheidet nur in AccountCategory.
  # AT: true, AC: true - aep.countaccount.<AccountType>.<AccountCategory>.<Zahl> - Unterscheiden in AccountType und AccountCategory.
  # Die Permission zählt nur, wenn man für sich selbst eine Account eröffnet. Sollte man für einen Anderen Spieler oder für einen Server oder NPC
  # Accounts eröffnet, muss man eine Bypass Permission besitzten.
  OpenAccount:
    CountWithAccountType: false
    CountWithAccountCategory: false
```

# Kosten zur Erstellung eines Accounts
Definiert die Kosten für die Eröffnung eines Accounts pro Währung. Weiter Argument sind der AccounType, die AccountCategory, die Erstellungskosten, alle weiteren Argumente sind die Rechte des Spielers, welcher den Account eröffnet.
```
Cost:
  OpenAccount:
  - dollar;BANK;SAVING;1000.0;CAN_WITHDRAW;CAN_ADMINISTRATE_ACCOUNT;CAN_RECEIVES_NOTIFICATIONS;CAN_SEE_BALANCE;CAN_SEE_LOG;CAN_SET_OWNERSHIP
  - taler;BANK;SAVING;5000.0;CAN_WITHDRAW;CAN_ADMINISTRATE_ACCOUNT;CAN_RECEIVES_NOTIFICATIONS;CAN_SEE_BALANCE;CAN_SEE_LOG;CAN_SET_OWNERSHIP
```

# Trendlogeinstellungen
Hier wird alles für den Trendlog definiert.
```
TrendLogger:
  ValueIsStabil: 1000.0
GraficSpaceSymbol: ˉ
GraficPointSymbol: x
```

# Daueraufträge
```
StandingOrder:
  # Definiert pro Währung, wie viel Zeit mindestens der Dauerauftragzyklus haben muss. Hier sind es 15 min.
  TimeSpamProtection:
  - dollar;00-00:15
  - taler;00-00:15
  # Definiert pro Währung, wieviel mindestens an Wert pro Dauerauftrag überwiesen werden muss.
  ValueSpamProtection:
  - dollar;500.0
  - taler;500.0
  # Definiert, ob der Überweisungstask der Daueraufträge läuft.
  DoPaymentTask: true
  # Definiert, in welchem Zyklus der Überweisungstask läuft. In Sekunden.
  RepeatTime: 180
  # Definiert, ab wann abgebrochene oder Pausierte Daueraufträge gelöscht werden. In Tagen.
  DeleteAfterIsCancelledOrPausedInDays: 180
```

# Kredite
```
Loan:
  # Definiert, in Sekunden, wie ob der Kredittask läuft.
  RepaymentRepeatTime: 180
  # Definiert, ob ein Kreditgeber und Ersteller der Eigentümer des Accountes sein muss, woher das zu leihende Geld kommt.
  ToLendingALoanPlayerMustBeTheOwnerOfTheAccount: true
```

# Externe Plugin Hooks
Hier werden alle externe Hooks behandelt, welche eingeschaltet sind, und welche nicht.<br>
Natürlich, solange das angegebene Plugin nicht auf dem Server geladen ist, wird automatisch der Hook NICHT initialisiert.
```
ChestShop:
  EnableHook: true
HeadDatabase:
  EnableHook: true
JobsReborn:
  EnableHook: true
  # Gibt die Uhrzeit eine Stunde an, wann der Action und Trendlog für die Jobs erstellt werden soll.
  # Bspw.: Zu jeder vollen Stunde, immer um Viertelnach, um Halb jeder Stunde und immer um viertel vor.
  HookTaskTimer:
  - '0'
  - '15'
  - '30'
  - '45'
QuickShop:
  EnableHook: true
```