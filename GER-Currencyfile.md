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

```
Taxation:
- TRANSACTION_BETWEEN_PLAYERS;false;0.01
- CURRENCY_EXCHANGE;false;0.05
- LOANLENDING;false;0.01
- LOANREPAYING;false;0.01
- STANDINGORDER;false;0.01
```

# Format Ausgabe
```
Format:
  OutputFormat: '&r%number%%siprefix% '
  GradationQuantity: 1
  UseSIPrefix: true
  DecimalPlaces: 2
  UseSymbol: true
  ThousandSeperator: ','
  DecimalSeperator: .
  SIPrefix:
  - YOTTA;Y
  - ZETTA;Z
  - EXA;E
  - PETA;P
  - TERA;T
  - GIGA;G
  - MEGA;M
  - KILO;k
```