Alle Währungsdateien sind in dem Ordner *Curencies* untergebracht. Es können unendliche viele Währungen erstellt werden. Jedoch folgen alle der selben Struktur. Um diese Währung zu aktivieren, muss der Dateiname der Währung ohne dessen *.yml* Endung in dem Configpfad **Load.Currencies** aufgeführt sein.<br>
Das heißt, wenn man 3 Währungen erstellt hat namens `dollar.yml`, `token.yml` und `vippoint.yml`, so muss in der `config.yml` in dem Pfad folgendes stehen.<br>
```
Load:
  Currencies:
  - dollar
  - token
  - vippoint
```
Erst dann nur dann sind diese Währungen bei dem nächsten Serverstart geladen worden.

# Allgemeines
In der Sektion des *Allgemeinem* wird grundsätzliche Dinge festgelegt.
```
# Ist der interne Name der Währung, der unteranderem für die Mysql und die Befehle genommen wird.
UniqueName: secretcraftdollar

# Definiert ob diese Währung die Hauptwährung des Servers ist. Das ist vorallem für ältere System und Plugins wichtig, die mit Vault arbeiten.
DefaultCurrency: true

# Dieser Wert den Umtauschwert zu einer anderen Währung
# Bsp.: Diese Währung hat einen von 1.0, eine Andere von 5.0. Die Andere ist somit 5 mal mehr Wert als diese hier somit muss man von dieser
# Währung fünf Mal so viel an Geld aufbringen. Heißt: Wenn man 100 von dieser umtauscht, kommen 20 von der anderen heraus.
StandartUnitWorth: 1.0

Currency:
  # Definiert, ob man die Währung Umtauschbar machen möchte.
  Exchangable: false
  # Definiert, ob bei dieser Währung anfallende Umtauschsteueren anfallen. Wenn man von dieser Währung in eine andere tauschen möchte.
  TaxationBeforeExchange: true
```

# Währungsaufbau
Der Währungsaufbau definiert, wie letzten Endes die Währung aussieht. Anderes als andere Economysysteme lässt sich mehr als nur ein Major und Minor definieren, wie an diesem Beispiel.
```
Gradation:
  CurrencyType: DIGITAL
  DIGITAL:
    Base:
      Plural: Kupfer
      Singular: Kupfer
      Symbol: Cu
      # Die Base hat IMMER hier eine 1
      ValueToBaseGradation: 1
    '1':
      Plural: Silber
      Singular: Silber
      Symbol: Ag
      # Bedeutet, 1 Silber sind 100 Kupfer
      ValueToBaseGradation: 100
    '2':
      Plural: Gold
      Singular: Gold
      Symbol: Au
      # Bedeutet, 1 Gold sind 10000 Kupfer und somit 1 Gold sind 100 Silber
      ValueToBaseGradation: 10000
```
Der Rest wie Plural, Singular und Symbol sind selbsterklärend. Man kann diese auch mit ColorCodes (&c oder &#FF0000 für Hellrot) ausstatten.
Programmiertechnisch sind bis zu 50 Abstufungen möglich, weiter als 50 zählt AEP nicht weiter^^.

# Accounterstellung beim Spielerjoin
Da am Anfang alle Accounts vordefiniert sind, wird das in diesem Part definiert. <br>
[AccountCategory](https://github.com/Avankziar/InterfaceHub/blob/main/src/main/java/me/avankziar/ifh/general/economy/account/AccountCategory.java) [AccountManagementType](https://github.com/Avankziar/InterfaceHub/blob/main/src/main/java/me/avankziar/ifh/general/economy/account/AccountManagementType.java)
```
WhenPlayerFirstJoin:
  # Definiert ob Brieftaschenähnliche Accounts erstellt werden sollen, welche darunter definiert werden.
  CreateWallets: true
  # Folgende Terms werden wie folge definiert:
  # AccountCategory, Startgeld, Nachfolgend werden ALLE AccountManagementTypen aufgeschrieben, welche der Eigentümer(Spieler) haben soll.
  WalletsToCreate:
  - MAIN;true;1000;CAN_ADMINISTRATE_ACCOUNT;CAN_RECEIVES_NOTIFICATIONS;CAN_SEE_BALANCE;CAN_SEE_LOG;CAN_SET_AS_DEFAULT_ACCOUNT;CAN_WITHDRAW
  - SAVING;true;1000;CAN_ADMINISTRATE_ACCOUNT;CAN_SEE_BALANCE;CAN_RECEIVES_NOTIFICATIONS;CAN_SEE_LOG;CAN_SET_AS_DEFAULT_ACCOUNT;CAN_WITHDRAW
  # Definiert ob Bankähnliche Accounts erstellt werden sollen, welche darunter definiert werden.
  CreateBanks: true
  BanksToCreate:
  - TAX;true;0;CAN_SEE_BALANCE;CAN_SEE_LOG
  - VOID;true;0;CAN_SEE_BALANCE;CAN_SEE_LOG
```

# Commands
Der Abschnitt der Commands ist ein Teil der definierbaren Befehlsstruktur. Der Andere Teil ist in der `commands.yml` enthalten, aber mit der gleichen Logik aufgebaut.
```
Commands:
  # Definiert, welche Liste nun genommen werden kann.
  # SINGLE sind einfach Befehle, sowas wie /pay oder /money
  # NESTED bedeutet, dass es einen Hauptbefehl wie /money gibt (Immer der CommandType BALANCE) und dann die anderen sich unterordnen
  # wie in /money pay
  StructurType: NESTED
  SINGLE:
  # Der erste Teil, das BALANCE definiert, um welche Art Befehl es sich geht. In diesem Fall ist es der Befehl und alle Konten dieser Währung 
  # anzuzeigen. Der zweite Teil definiert den commands.yml Pfad. Dies wird wichtig, wenn man für mehrere Währungen unterschiedliche Befehle braucht.
  # Tipp: Einfach alle folgenden Befehle in SINGLE oder NESTED in der commands.yml kopiern und duplizieren, dann ändern bspw. in /token oder /vippoint.
  # Die NESTED Variante ist immer zu empfehlen, da alle untergeordneten Befehle sofort tabbar sind. Und nur diesen. Bei SINGLE sind die auch tabbar, 
  # aber alle anderen werden auch angezeigt.
  - BALANCE;balance
  - PAY;pay
  - PAY_THROUGH_GUI;paythroughgui
  - GIVE;give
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

## SINGLE und NESTED in der commands.yml
Ein Auszug aus der `commands.yml` Datei. Hier ist es simple, einfach die herauslöschen, die man **NICHT** haben möchtet. Wenn der Standart bleibt, bleiben alle Befehle erreichbar.
```
Commands:
  SINGLE:
  - ACTIONLOG;actionlog
  - TRENDLOG;trendlog
  - WALLETNOTIFICATION;walletnotification
  - BANKNOTIFICATION;banknotification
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

# Steuern
AEP erlaubt bei seinen interen Abläufen Steuerabgaben einzubauen. Momentan sind 5 Steuer vorhanden. Bedenkt, externe Plugins, können auf deren interne Abläufe eigene Steuern einbauen, die jedoch hier nicht zu finden sind.<br>
Die vorhandenen Steuer sind: Transaktion zwischen Spieler (/pay etc.), Währungsumtausch, Kreditleihen, Kreditrückzahlung, Dauerauftrag.<br>
Der Boolean hinter dem Namen, definiert, ob die Steuer exklusiv(true) oder inklusiv(false) ist. Heißt bei exklusiv, wäre bei einen /pay xy 500 der Abzuhebende Betrag die 500 + 500*Steuer in Prozent.<br>
Die Zahl hinter dem Boolean definiert die Steuer in Prozent. Bedeutet 1.0 sind 1 %. 1.5 sind 1,5 %.
```
Taxation:
- TRANSACTION_BETWEEN_PLAYERS;false;0.01 
- CURRENCY_EXCHANGE;false;0.05
- LOANLENDING;false;0.01
- LOANREPAYING;false;0.01
- STANDINGORDER;false;0.01
```

# Format Ausgabe
Die Format Ausgabe ist die letztendliche Chatausgabe, bzw. das für den PlaceHolderApi etc.<br>
Für externe Anwendungen [hier](https://github.com/Avankziar/InterfaceHub/wiki/GER-Explanation-for-Economy#formatoutput) nachschauen.
```
Format:
  # Das Format des Format definiert, wie es in Text angeordnet werden soll.
  # %number% ist die eigentliche Zahl, %siprefix% ist das SiPrefix mehr dazu weiter unten und %gradation% ist die letztliche Abstufung
  # Sollten mehrere Abstufungen dargestellt werden, so wird der OutputFormat für jede Abstufung wiederholt.
  OutputFormat: '&r%number%%siprefix%  %gradation% '
  # Definiert welche Abstufungen angezeigt werden soll. Hier sind die Abstufungen Gold, Silber und Kupfer.
  # -2 würde nur Kupfer anzeigen. -1 würde Silber und Kupfer anzeigen. 0 würde nur Gold anzeigen. 1 würde Gold und Silber anzeigen.
  # 2 würde Gold, Silber und Kupfer anzeigen. Kleiner als -2 und größer als 2 würde in DIESEM Beispiel nicht anderes anzeigen.
  # Jedoch mit mehr Abstufungen, würden die Zahlen sind entsprechend weiter verhalten.
  GradationQuantity: 2
  # Toggelt ob SIPrefixe benutzt werden sollten.
  UseSIPrefix: true
  # Definiert wieviele Dezimalzahlen angezeigt werden sollen.
  DecimalPlaces: 2
  Toggelt ob das Symbol oder die normalen Namen angezeigt werden sollen.
  UseSymbol: true
  # Definiert das Tausendertrennzeichen
  ThousandSeperator: ','
  # Definiert das Dezimaltrennzeichen
  DecimalSeperator: .
  # Definiert die SIPrefixe. Der erste Term definiert die 10er Potenz. 10^3, 10^6 etc. Der zweite Term ist das, was im Chat angezeigt wird.
  # Sollten SIPrefixe nicht gewünscht sein, so einfach entfernen.
  SIPrefix:
  - 'YOTTA; &4Quadrill'
  - 'ZETTA; &cTrd.'
  - 'EXA; &6Trill.'
  - 'PETA; &eBrd.'
  - 'TERA; &9Bill.'
  - 'GIGA; &dMrd.'
  - 'MEGA; &7Mio.'
  - 'KILO;&fk'
```