Das Loggersetting ist die Möglichkeit, Aktionslog und Trendlog nach bestimmten Einstellungen zu filtern.<br>
Standartmäßig ruft man den Loggersetting per **/money loggersetting** auf.<br>
Falls nur der normale Aktionlog oder Trendlog aufgerufen werden soll, gibt es die Shortcuts **/money actionlog** und **/money trendlog**.

# Das Menu
Das Menu des Loggersettings sieht so aus.<br>
![LS-Gesamt](https://user-images.githubusercontent.com/48923414/103367191-c25f4100-4ac4-11eb-8022-d1a9e1669502.JPG)<br>
In den folgenden Erklärungen, werden die Standart-Icons genommen. Es kann deswegen von Ihrem Menu abweichen.

## Standarttasten
Um pro Icon (Item in dem Menu) mehrere Aktionen zuzulassen wurden Standarttasten eingeführt.<br>
Dabei gibt es:
* Linke Maustaste sowie Rechte Maustaste
* Shift + Linke oder Rechte Maustaste
* Q
* Strg + Q
<br>Dabei sind die Maustasten (meist) immer gegenseitig. Bedeutet Links und Shift + Links sind immer Gegenteilig.
Q (Und dabei ist die Standdartauswahl für das Droppen von Items in Minecraft gemeint) bedeutet, dass man den Parameter, auf welchen man klickt zurücksetzten will.
Strg + Q (Standdartauswahl für das Droppen eines vollen Stacks Items in MC) bedeutet, man setzt **ALLE** Parameter auf ihren Standartwert zurück.

# Auf- oder Absteigend sowie ID oder Betrags-Parameter
![LS-Abfolge](https://user-images.githubusercontent.com/48923414/103367214-d5721100-4ac4-11eb-99a6-73afc8332191.JPG)<br>
Die Redstonefakeln triggern jeweils zwei Zustände.<br>
Die Rechte setzte, wie die Daten sortiert sind. Einmal kann man sie nach der ID (chronologisch) und einmal nach dem Betrag sortierten lassen.<br>
Die Linke bezieht sich dabei dann auf die Rechte, denn sie legt fest ob die Einstellung der Rechten Fakel ab- oder aufsteigend sein soll.

# Text Parameter
![LS-Text](https://user-images.githubusercontent.com/48923414/103367232-df940f80-4ac4-11eb-8912-2a0d06557135.JPG)<br>
Die vier Text Parameter stehen für Account, Auftraggeber, Kategorie und Kommentar.<br>
Dabei verweisen diese beim Klick auf die Icons auf einen Chattext, welcher ein Befehl vorschlägt. Intern setzt das Plugin es so, dass es genau weiß, welchen Text Parameter nun geändert wird.<br>
Alle Text Parameter folgen der Groß- und Kleinschreibung.<br>
Beim Account gibt es 2 Möglichkeiten den zu suchenden Account zu finden. Entweder gibt man deren ID ein als Zahl, oder man gibt den Account Eigentümer gefolgt vom Accountnamen ein. Beim Auftraggeber wird der Name eines Spielers Intern in deren UUID umgewandelt.<br>
Bei der Kategorie und dem Kommentar Parameter, kann man sich das zu Suchende Wort einfach reinschreiben. Beim Kommentar es macht keinen Unterschied ob das gesuchte Wort am Anfang, am Ende oder in der Mitte des Satzes ist. Beim Kommentar ist auch der Farbcode (&...) zu beachten. Sowie kann man beim Kommentar auch ganze Sätze angeben.<br>
Hierbei gilt natürlich, umso präziser umso besser.

# Minimum Parameter
![LS-Min](https://user-images.githubusercontent.com/48923414/103367247-eae73b00-4ac4-11eb-87ad-698862d1a241.JPG)<br>
Der Minimum Parameter gibt eine Zahl an, welche als Minimum für die Sortierung "Kleiner als", "Zwischen" und "Kleiner als relativer Betrag" genommen wird.<br>
Die **"Kleiner Als"**-Sortierung ist für den Aktionslog. Hierbei gibt es keinen Maximum Parameter Angabe. Der Sortierung schaut also nach allen Einträgen, welche kleiner als den angegebenen Betrag sind.
Die **"Zwischen"**-Sortierung ist für den Aktions- und Trendlog. Hierbei gibt es einen Maximum Parameter somit sucht es nach allen Einträgen, die zwischen Min und Max liegen.
Die **"Kleiner als relativer Betrag"** ist für den Trendlog. Der relative Betrag ist die Betragsänderung (Ohne negativ Zeichen) vom Tag selbst. Somit sucht es alle Beträge raus, welche am Tag weniger als den angegebenen Betrag sich geändert hat.

# Maximum Parameter
![LS-Max](https://user-images.githubusercontent.com/48923414/103367256-f0448580-4ac4-11eb-8c19-97fd66a98cf5.JPG)<br>
Der Maximum Parameter gibt eine Zahl an, welche als Maximum für die Sortierung "Größer als", "Zwischen" und "Größer als relativer Betrag" genommen wird.<br>
Die **"Größer als"**-Sortierung ist für den Aktionslog. Hierbei gibt es keinen Minimum Parameter Angabe. Der Sortierung schaut also nach allen Einträgen, welche größer als den angegebenen Betrag sind.
Die **"Zwischen"**-Sortierung ist für den Aktions- und Trendlog. Hierbei gibt es einen Minimum Parameter somit sucht es nach allen Einträgen, die zwischen Min und Max liegen.
Die **"Größer als relativer Betrag"** ist für den Trendlog. Der relative Betrag ist die Betragsänderung (Ohne negativ Zeichen) vom Tag selbst. Somit sucht es alle Beträge raus, welche am Tag mehr als den angegebenen Betrag sich geändert hat.

# Anfangsstand Parameter
![LS-Erststand](https://user-images.githubusercontent.com/48923414/103367298-018d9200-4ac5-11eb-8bea-26478aa1dd7c.JPG)<br>
Dieser Parameter sortiert nach dem Anfangsstand, welcher größer ist als der angegebene Betrag.<br>
Kann mit dem Letztenstand Parameter zusammen genutzt werden.

# Letzterstand Parameter
![LS-Endstand](https://user-images.githubusercontent.com/48923414/103367308-094d3680-4ac5-11eb-93d8-1124619e3235.JPG)<br>
Dieser Parameter sortiert nach dem Letztenstand, welcher kleiner ist als der angegebene Betrag.<br>
Kann mit dem Anfangsstand Parameter zusammen genutzt werden.

# Ausgabe
![LS-Ausgabe](https://user-images.githubusercontent.com/48923414/103367331-15d18f00-4ac5-11eb-86bf-bcf05c12149c.JPG)<br>
Für die Ausgabe der nun sortierten Werte, gibt es vier Möglichkeiten.<br>
Für Aktion- und Trendlog stehen Diagramm, Grafik und der normale Log zu Verfügung.<br>
Der **normale Log** gibt in Zeichen einfach alle Werte wieder.<br>
![LS-Aktionlog](https://user-images.githubusercontent.com/48923414/103369567-c2fad600-4aca-11eb-9db6-a81f5f1d8ec4.JPG)<br>
Oben Aktionslog, unten Trendlog<br>
![LS-Trendlog](https://user-images.githubusercontent.com/48923414/103369605-e291fe80-4aca-11eb-9949-c8be9a44b603.JPG)

Das **Diagramm** setzt alle Werte in ein Balkendiagramm ein, welches mit relativen (Prozenten) arbeitet und bis zu 10 Tage/Transaktionen anzeigt.<br>
![LS-Diagram](https://user-images.githubusercontent.com/48923414/103369624-ec1b6680-4aca-11eb-9227-e81ce9a4e8b4.JPG)

Die **Grafik** setzt alle Wert in ein Punktdiagramm ein, welches mit absoluten Werten arbeitet und bis zu 25 Tage/Transaktionen anzeigt.<br>
![LS-Grafic](https://user-images.githubusercontent.com/48923414/103369639-f6d5fb80-4aca-11eb-9e8d-b04aeb86f9e0.JPG)

Das **Barchart** ist nur für den Aktionslog vorhanden. Es rechnet alle Transaktionen der letzten 13 Monate auf (Der aktuelle Monat sowie das letzte Jahr) und zeigt pro Monat die Einnahmen sowie die Ausgaben sowie nochmal im Gesamten.<br>
Die Prozente sind in Negativ und Positiv getrennt und haben nicht miteinander gemein. Sie zeigen nur auf, wieviel Einnahme oder Ausgaben prozentual auf das Jahr gerechnet in diesem Monat war.
![LS-Barchart](https://user-images.githubusercontent.com/48923414/103369659-ff2e3680-4aca-11eb-954a-40fef4761fbe.JPG)

# Voreinstellungen
![LS-Voreinstellungen#](https://user-images.githubusercontent.com/48923414/103367341-1d913380-4ac5-11eb-84ac-5fce0c79d65d.JPG)<br>
Die Voreinstellungen, als Bücher dargestellt, sind quasi Speicherplätze umd Bestimmte Sortierungen abzuspeichern und später zu laden.
Die dabei Abgespeicherte Sortierung wird unter dem Buch angezeigt und weicht somit von der Aktuellen Sortierung ab (Welche sonst unter allen anderen Items angezeigt werden.)<br>
Um eine Voreinstellung zu überschreiben, muss diese erst gelöscht werden.