AEP erlaubt PlacerHolder durch die PlacerHolderApi. Anmerkung: AEP nutzt die PAPI intern NICHT. Sie ist einzig für den externen Gebrauch zu nutzen.<br>
Dazu verbindet sich AEP mit PAPI direkt ohne mit der Cloud etc. zu interagieren. Bedeutet, wenn PAPI und AEP bei Euch auf dem Server sind, registriert es AEP selbst.

# PlaceHolder
Wegen der MultiWährungsfunktion sowie den unterschiedlichen Accounts ist für AEP es etwas schwieriger das Guthaben eines Spieler anzuzeigen. Daher ist etwas mehr Variabeldefinierung nötig.

Im folgenden ist `<format>` eine Definierung ob man die Ausgabe als einfache Zahl(`withoutformat`), oder formatiert wie AEP es macht haben möchte(`withformat`).<br>
Wenn von `<currencyuniquename>` die Rede ist, wird immer von der Währung gesprochen, wie sie IN der Währungsdatei definiert ist. Wichtig! NICHT wie die Datei heißt, sondern der Uniquename ist gemeint.<br>
`<accountcategory>` definiert die [AccountCategory](https://github.com/Avankziar/InterfaceHub/blob/main/src/main/java/me/avankziar/ifh/general/economy/account/AccountCategory.java). Genau so wie es dort angegeben ist, in Großbuchstaben.
`[var]` sind optionale Variablen. Diese geben andere Ausgaben an. Darunter ist der Kontostand(`balance`, ist immer ausgewählt, wenn nicht weiter spezifiziert wurde), die Accountid(`accountid`), der Accountname(`accountname`), die AccountCategory(`accountcategory`) und der AccountType(`accounttype`).

<br><br>

`%aep_playerbalance_<format>,<currencyuniquename>%`<br>
Gibt das gesamte Guthaben des Spielers pro Währung an. Jedoch werden Accounts mit der Kategorie TAX und VOID herrausgerechnet.<br>
Bsp.: `%aep_playerbalance_withformat,dollar%`, gesamtes Guthaben des Spieler als Formatausgabe der Währung `dollar`.

`%aep_playerbalancecategory_<format>,<accountcategory>,<currencyuniquename>%`<br>
Gibt das Guthaben aller Accounts des Spielers mit der angegeben AccountCategory pro Währung wieder.<br>
Bsp.: `%aep_playerbalancecategory_withoutformat,MAIN,dollar%`, Guthaben aller Account der Kategorie MAIN, der Währung `dollar` ohne Formatierung.

`%aep_playerbalancewithtaxvoid_<format>,<currencyuniquename>%`<br>
Gibt das gesamte Guthaben des Spielers pro Währung an. Mit TAX und VOID Accounts. Somit das Gesamte Geld im System für diesen Spieler.<br>
Bsp.: `%aep_playerbalancewithtaxvoid_withformat,dollar%`, gesamtes Guthaben mit Formatausgabe der Währung `Dollar`. Mit TAX und VOID gerechnet.

`%aep_defaultaccount_<format>,<accountcategory>,<currencyuniquename>,[var]%`<br>
Gibt das Guthaben des Spielers an, jedoch nur des Defaultaccounts der angegeben AccountCategory. Optional sind andere Wert möglich.<br>
Bsp.: `%aep_defaultaccount_withformat,SAVING,dollar,accounttype%`, Ausgabe des AccounTypen, des Defaultaccount der Kategorie SAVING, der Währung `dollar`.

`%aep_quickpayaccount_<format>,<currencyuniquename>,[var]%`<br>
Guthaben des QuickpayAccounts. Mit der Währung. Optional andere Variabeln erhältlich<br>
Bsp.: `%aep_quickpayaccount_withformat,dollar,accountname%`, Ausgabe des Accountnamen, des Quickpayaccounts der Währung `dollar`.

`%aep_totalbalance_<format>,<currencyuniquename>%`<br>
Gesamtes Guthaben im System per Währung<br>
Bsp.: `%aep_totalbalance_withformat,dollar%`, formatierte Ausgabe des gesamten Guthaben im System.

`%aep_totalbalance_<format>,<accountcategory>,<currencyuniquename>%`<br>
Gesamtes Guthaben im System, per Accountcategoriy und Währung.<br>
Bsp.: `%aep_totalbalance_withformat,SAVING,dollar%`, formatierte Ausgabe des gesamten Guthaben der Accounte mit der Kategorie SAVING im System.

`%aep_top_<1 bis 10>_<format>%`
Top 10 Spielerguthaben ohne TAX und VOID für die default Digitale Währung. Mit und ohne Format.
Beispiel: `%aep_top_1_withformat%`, formatierte Ausgabe des Top 1 Spielers aller seiner Accounts jedoch ohne AccountCategory TAX oder VOID.