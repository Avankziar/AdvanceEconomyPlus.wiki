Um über Befehle zu reden, so muss man erstmal wissen, dass dieses Plugin einen sogenannten CommandTree, Befehlsbaum, nutzt. Dieser CommandTree ist dafür da, dass alle Befehle wie ein Baum, von unten nach oben sich aufspaltet. Dabei bildet der Stamm den eigentlichen Befehl, bspw. /aep oder /money.

Danach folgt das erste Argument, welches weitere Argumente beinhalten kann, welche wiedermal weiter/andere Argumente beinhaltet etc.
Dadurch dass genauso aufgebaut ist, nutzte ich eine Yaml-Datei, die "commands.yml", welche sämtliche Befehle, zugehörige Permissions, Ingame-Vorschläge und Erklärungen (Auf Englisch) beinhaltet. <br>**Alle Variabeln sind vollständig abänderbar!** <br>Bedeutet im Klartext, ihr könnt die Befehle, Permission etc. alle umbenennen, um sie nach euren Vorstellungen zu ändern.

Da das neue Währungssystem eine Änderung der Befehle von `SINGLE` und `NESTED`, aka `/pay` oder `/money pay` erlaubt, ist es für mehrere Währungen wichtig dies zu berücksichtigen. Mehr Infos dazu [[hier|GER-Currencyfile#commands]].

Was nun folgt ist die "commands.yml" im Grundzustand mit den erweiterten Erklärungen.


***

Alle Befehle werden am Ende mit einem **X** markiert, **WENN** die Befehle durch die Währungsdateien änderbar sind. Mehr Infos dazu [[hier|GER-Currencyfile#commands]]. Damit ist gemeint, dass aus einem **/aep actionlog** ein **/actionlog** werden kann.

# Economy
(Die Allgemeinen Befehle)<br>
Dieser Befehl ist ein Informationsbefehl. Er gibt im Ingame-Chat alle für den Spieler nutzbaren Befehle an, mit den Erklärungen aus der jeweiligen "Sprach"-Datei. Die Ausgabe im Chat ist anklickbar, und gibt dann in die Chat-Zeile das wieder, was in der "commands.yml" unter "Suggestion" steht.

|Befehl|Beschreibung|Änderbar|
|-------------|-------------|-------------|
|/aep actionlog [Spielername] [Accountname] [Seitenzahl] [Suchkategorie]|Gibt direkt den Actionlog als Textlog aus. Optional nach Spieler, Account und Suchkategorie einstellbar|X|
|/aep banknotification|Toggelt ob man Transaktionsbenachrichtungen für Bankkonten bekommen möchte. (Setzt das Recht dafür vorraus)|X|
|/aep deleteallplayeraccounts &lt;player&gt;|Löscht den Spieler sowie alle Accounts die er besitzt.||
|/aep deletelog &lt;id&gt;|Dieser Befehl ist zum Löschen einen bestimmten ActionLoggers da. Mehr Erklärung was ein ActionLogger ist [hier](https://github.com/Avankziar/AdvanceEconomyPlus/wiki/GER-Aktionlog). Diese Befehl ist als Admin/Moderator Befehl gedacht, da es meistens eher sinnbefreit ist, einen ActionLogger zu löschen, außer eventuell zu Testzwecken oder wegen Regelverstöße.||
|/aep gettotal|Zeigt für alle geladenen Währungen das gesamte Geld im System an.|X|
|/aep loggersettings|Öffnet die Gui und mit angegebenen Argumenten gibt es die Daten in Form von Log, Diagram etc. aus.||
|/aep loggersettings gui [Spielername] [Seitenzahl] [Methode]|Öffnet die Gui und mit angegebenen Argumenten gibt es die Daten in Form von Log, Diagram etc. aus. Dieser Befehl ist eher für Admin und intern für das Plugin selbst interessant.||
|/aep loggersettings other [Spielername]|Öffnet die Gui eines anderen Spielers. Funktioniert nur, wenn der Spieler aktiv ein Gui geöffnet hat.||
|/aep loggersettings text <Text...>|Texteditor für bestimmte Parameter der Gui. Nur benutzbar, wenn die GUI einen dazu auffordert.||
|/aep player &lt;player&gt;| Adminbefehl um alle Informationen vom Spieler und seiner Konten aufzuzeigen.||
|/aep recomment &lt;id&gt; &lt;Kategorie&gt; &lt;Notiz&gt;| Dieser Befehl lässt die Kategorie und den Notiz/Anhang eines ActionLogger ändern. Farbcode (&2 ect.) ist nutzbar.||
|/aep toplist &lt;Währungsnamen&gt; &lt;Seitenzahl&gt;|Zeigt die Topliste dieser Währung an. Seitenzahl beginnt bei 0.|X|
|/aep trendlog [Spielername] [Accountname] [Seitenzahl]|Gibt direkt den Trendlog als Textlog aus. Optional nach Spieler und Account einstellbar|X|
|/aep walletnotification|Toggelt ob man Transaktionsbenachrichtungen für Brieftaschenkonten bekommen möchte. (Setzt das Recht dafür vorraus)|X|

# Account
Hier folgen alle Befehle um Eigenschaften oder Rechte für Accounts zu verändern. Bedenke, dass einige Eigenschaften von Accounts nicht veränderbar sind, wie bspw. die Währung.
|Befehl|Beschreibung|Änderbar|
|-------------|-------------|-------------|
|/aep account |||

# Money
(Alles was mit dem Spieler und seinen eigenen Geld zu tun hat, sowie die Transaktionen)<br>
Bedenkt der **/money** Befehl ist nur für **EINE** Währung. Sollten mehrere Währungen benutzt werden müssen folgende Befehle für einen neuen Hauptbefehl hinzufügen bspw. /token oder /taler etc.
Der Befehl zeigt das eigene Spielerkonto und wieviel sich darauf befindent.

|Befehl|Beschreibung|Änderbar|
|-------------|-------------|-------------|
|/money give &lt;Spieler&gt; &lt;Accountname&gt; &lt;Betrag&gt; [Kategorie] [Notiz...]|Überweist den Betrag auf den Account. Die Kategorie gibt für den späteren Actionlog als Suchkategorie ein(Am besten ohne Colorcode). Notiz ünterstützt auch ColorCode (&c etc.)|X|
|/money giveconsole &lt;Spieler&gt; &lt;Accountname&gt; &lt;Betrag&gt; [Kategorie] [Notiz...]|Überweist den Betrag auf den Account. Die Kategorie gibt für den späteren Actionlog als Suchkategorie ein(Am besten ohne Colorcode). Notiz ünterstützt auch ColorCode (&c etc.)|X|
|/money pay &lt;Sender&gt; &lt;SenderAccountname&gt; &lt;Betrag&gt; &lt;Empfänger&gt; &lt;EmpfängerAccountname&gt; [Kategorie] [Notiz...]|[Lange Variante] Zahlt dem Account des Spielers den Betrag. Die Kategorie gibt für den späteren Actionlog als Suchkategorie ein(Am besten ohne Colorcode). Notiz ünterstützt auch ColorCode (&c etc.)|X|
|/money pay &lt;SenderAccountname(Eigener)&gt; &lt;Betrag&gt; &lt;EmpfängerAccountname(Eigener)&gt; [Kategorie] [Notiz...]|[Mittler Variante] Zahlt dem Account von einem selbst den Betrag. Die Kategorie gibt für den späteren Actionlog als Suchkategorie ein(Am besten ohne Colorcode). Notiz ünterstützt auch ColorCode (&c etc.)|X|
|/money pay &lt;Betrag&gt; &lt;Empfänger&gt; &lt;EmpfängerAccountname&gt; [Kategorie] [Notiz...] |[Kurze Variante] Zahlt von dem QuickPayAccount auf dem Empfänger Account ein. Die Kategorie gibt für den späteren Actionlog als Suchkategorie ein(Am besten ohne Colorcode). Notiz ünterstützt auch ColorCode (&c etc.)|X|
|/money paythroughgui &lt;Empfänger&gt; &lt;Betrag&gt; [Kategorie] [Notiz...]|Öffnet ein Gui, was den Senderaccount auswählt. Bei Auswahl öffnet sich zweites Gui welches den EmpfängerAccount aussuchen lässt. Danach folgt die normale Transaktion.|X|
|money set &lt;Spieler&gt; &lt;Accountname&gt; &lt;Betrag&gt; [Kategorie] [Notiz...]|Setzt das Guthaben des Spielers auf den gewünschten Betrag.|X|
|money setconsole &lt;Spieler&gt; &lt;Accountname&gt; &lt;Betrag&gt; [Kategorie] [Notiz...]|Setzt das Guthaben des Spielers auf den gewünschten Betrag. Nur für die Console|X|
|/money take &lt;Spieler&gt; &lt;Accountname&gt; &lt;Betrag&gt; [Kategorie] [Notiz...]|Zieht den Betrag vom Spielerkonto ab.|X|
|/money takeconsole &lt;Spieler&gt; &lt;Accountname&gt; &lt;Betrag&gt; [Kategorie] [Notiz...]|Zieht den Betrag vom Spielerkonto ab. Nur für Console|X|

# Daueraufträge
(Sich wiederholende Überweisungen mit gleichem Betrag und gleichem Empfänger)<br>
(Zurzeit nur für Spieler zu Spieler Überweisungen)
| Befehl  | Beschreibung |
| ------------- | ------------- |
|**/standingorder [Seitenzahl] [Spielername]**|Zeigt die eigenen Daueraufträge an oder die des angegebenen Spielers.|
|**/standingorder amount <Betrag>**|Setzt den Betrag für ein noch wartenden Dauerauftrag.|
|**/standingorder cancel**|Bricht den noch wartenden Dauerauftrag ab.|
|**/standingorder create <name> <Sender> <Empfänger>**|Erstellt einen wartenden Dauerauftrag. Durch weitere Einstellung wird dieser finalisiert.|
|**/standingorder delete <id>**|Löscht den schon existierenden Dauerauftrag.|
|**/standingorder info [id]**|Zeigt alle Info zu einem Dauerauftrag an. Bei keiner Angabe, zeigt es den noch wartenden Dauerauftrag.|
|**/standingorder list [Seitenzahl]**|Listet alle Daueraufträge von allen Spielern auf.|
|**/standingorder pause <id>**|Pausiert den Dauerauftrag. Falls er vorher abgebrochen wurde, setzte er den Status zurück.|
|**/standingorder repeatingtime <dd-HH:mm Wert>**|Setzt eine Wiederholungsvariable, welche im dd-HH:mm Format geschrieben werden muss.|
|**/standingorder starttime <dd.MM.yyyy-HH:mm Wert>**|Setzt das Startdatum. Es müssen vorher alle anderen Eigenschaften gesetzt sein, denn dieser Befehl startet auch gleichzeitig den Dauerauftrag!|

# Kredite 
(Leihen von Geld von einem Spieler zum Anderen)
**Noch in der Testphase!**
## Grundbefehl
/loan [Seitenzahl] [Spielername] | Zeigt deine Kredite an.
## Accept
/loan accept [bestätigen] | Akzeptiert einen Kreditvorschlag. Achtung! Der Term [bestätigen] kann in der Sprachdatei geändert werden!
## Amount
/loan amount <gesamtbetrag> <ratenbetrag> <zinzen in %> | Setzt für den Gesamtbetrag, Ratenbetrag und die Zinsen für einen Kredit, welcher sich noch in Bearbeitung befindet.
## Cancel
/loan cancel | Bricht die Krediterstellung ab.
## Create
/loan create <Name> <Sender> <Empfänger> | Erstellt einen Kreditvorschlag.
## Info
/loan info [id] | Zeigt alle Infos zu allen Krediten an. Ohne Id, wird der Kreditvorschlag angezeigt.
## Inherit
/loan inherit <id> <Spielername> | Lässt den Spieler den Kredit erben. Somit muss er nun zahlen. Adminbefehl um bei Betrugsfall mit einem 2. Account, diesen dann zu belasten.
## List
/loan list [Seitenzahl] | Zeigt seitenbasiert alle Kredite als Liste.
## Pause
/loan pause <id> | Pausiert oder nimmt die Zahlungen des Kredits wieder auf. Nur für den Krediteigentümer möglich!
## Payback
/loan payback <id> | Zahlt dem Spieler den Rest des Kredites zurück als Admin.
## Reject
/loan reject | Lehnt einen Kreditvorschlag ab.
## Remit
/loan remit <id> &f| Der Restbetrag des Kredits wird erlassen. Erlassene Kredite können nicht mehr wieder aufgenommen werden.
## Repay
/loan repay <id> <Betrag> | Zahlt einen Betrag vom Kredit ab.
## Send
/loan send <spielername> | Sendet einen Kreditvorschlag einem Spieler.
## Time
/loan time <startdatum|dd.MM.yyyy-HH:mm> <entdatum|dd.MM.yyyy-HH:mm> <ratenzyklus|dd-HH:mm> | Setzt die Zeiten für den Kreditvorschlag.
## Transfer
/loan transfer <id> <Spielername> | Überträgt den Eigentümerstatus und Rückzahlrecht an den Spieler.