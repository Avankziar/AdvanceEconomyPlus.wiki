AdvancedEconomyPlus, oder AEP, genannt, ist ein Economy Plugin. Es simuliert eine Währung für Spieler in Minecraft. Dabei kann man den Währungsnamen sowie das Startgeld natürlich selbst bestimmen.<br>
**Achtung! Das Plugin benötigt Mysql und das Plugin Vault!**

# Features
* Alsolute Grundbefehle, wie pay, take etc.
* Alle Grundmechaniken, bis auf Action- & Trendlogger sind abschaltbar.
* Plugin untersützt intern ChestShop, JobsReborn, Headdatabase und QuickShop(Build 3).
* Die vielen statistischen und analytischen Chatausgaben, bspw Diagramme oder Grafiken.
* Jeder Befehl und Permission ist variabel einstellbar.
* Eine API für das Action- & Trendloggersystem. Einfach per Bukkit das jeweilige Event rufen.
* Insgesamt bis zu ca. 500 Sprachen werden unterstützt (ISO 639-2B). Von Haus aus sind immer Deutsch und Englisch mit dabei.
* Man kann als Strafe das Konto eines Spielers einfrieren.

# Future Feature
* Bankkontosystem (Build 4)
* Vault/Tresorsystem

# Grundmechaniken
## Spielerkonten
Unter Spielerkonten versteht man das Geld, "was der Spieler am Körper trägt". Der Grundbefehl ist im /money (Default). Spieler können einandere Geld überweisen, auch wird über diese Mechanik größtenteils alle Interne geldtechnische Abläufe bearbeitet. Also wenn etwa über Jobs oder durch Vote Geld herein kommt, so wird das intern geregelt.

## Bankkonto
Ist Geplant in Built 4.

## ActionLogger
Der per Aktion agierende Logger, ist eine Transaktionshistorie. Er registriert alle Transaktionen. Das heißt, wenn etwas intern im Plugin überwiesen, abgezogen ect. wird, wird dies protokolliert. Externe Plugins, welche am anderen Ende der internen Abläufe sind, müssen entweder von AEP selbst implementiert sein oder diese machen es selbst. Dafür gibt es eine interne AEP Schnittstelle, welche mit CustomEvents gehandelt wird. Mehr [hier](https://github.com/Avankziar/AdvanceEconomyPlus/wiki/Deutsch-Logger-Action-&-Trend).
Der Actionlogger bietet aber noch mehr. Durch die sogenannten LoggerSettings-Gui kann man den Log ganz spezifisch absuchen.

## TrendLogger
Der pro Tag agierende Logger, ist ebenso eine Transaktionshistorie. Dieser Logger summiert alle eingerichteten Transaktionen. Abläufe gelten wie beim ActionLogger. Bedeutet, dass es entweder intern oder extern implementiert sein muss.<br>
Der Trendlogger bietet auch noch mehr. Der Trendlog ermöglicht eine Visuelle Ansicht aller Trendverläufe, per Diagramm (Relative Zahlen) und per Grafik (absolute Zahlen).

## LoggerSettings-Gui (mit Build 3)
Ob Action- oder Trendlog, beide kann man in der LoggerSettings-Gui so einstellen, dass es nach spezifischen Einstellungen filtert.<br><br>
![Das Gui ansich](https://www.spigotmc.org/attachments/loggersettings-jpg.573784/?temp_hash=e9b251080ea0b75bc116644d369c3f97)<br><br>

Das Gui ist unterteilt in verschiedene Parameter.<br>
Oben Links, Cyan-Wolleblöcke : Minimum-Parameter<br>
Oben Rechts, Blaue-Wolleblöcke : Maximum-Parameter<br>
Links, Redstonefackel : Auf- & Absteigend-Parameter<br>
Rechts, Redstonefackel : Id oder Betrag.Parameter<br>
Oben, Targetblöcke : Absender(oben links), Auftraggeber (Oben mitte), Empfänger (Oben rechts), Kommentar (2. Reihe)<br>
Links, Violettewolleblöcke : Anfangsstand<br>
Rechts, Magentawolleblöcke : Letzterstand<br>
Rechts und Links, Bücher : Speicherslots für vordefinierte LoggerSettings<br>
Birkentüre : Chatausgabe BarChart<br>
Eichentüre : Chatausgabe Diagramm<br>
Fichtentüre : Chatausgabe Log<br>
Schwarzeichentüre : Chatausgabe Grafik<br><br>

![Die Beschreibung von Minimum-Parameter als Beispiel](https://www.spigotmc.org/attachments/loggersettings-min-jpg.573783/?temp_hash=e9b251080ea0b75bc116644d369c3f97)<br>

## Daueraufträge (mit Build 3)
Daueraufträge sind genau das, wo nach es sich anhört. Man erstellt einen Dauerauftrag, setzt einen Sender um Empfänger ein, den Betrag, in welchem Zeitrahmen sich die Überweisung wiederholen soll und das Startdatum. Sobald das Startdatum gesetzt ist, wird der Dauerauftrag gespeichert.

## Kredite (mit Build 3)
Spieler können durch das Plugin anderen Spieler Kredite vergeben. Dabei wird in den Krediten der eigentliche Betrag des Kredits, die Ratenzahlung, den prozentualen Zinssatz, Sender und Empfänger, Ratenwiederholungszeiten sowie Start- und Enddatum.<br>
Um einen Kredit anzunehmen, muss der Kreditersteller dem zukünftigen Kreditnehmer dieses senden. Dieser muss dann aktiv diesen bestätigen. Er kann aber auch ablehnen. Bei Zustimmung, wird der eigentliche Kreditbetrag direkt überwiesen.
Das Plugin wird dann nach der Ratenwiederholungszeit versuchen die Raten zu überweisen. Sollte das Enddatum überschritten werden, wird das Plugin versuchen, den Restbetrag auf einen Schlag zu überweisen. Sollte dies nicht gelingen, so wird nun ab jetzt, jeder Kontoeingang des Kreditnehmers sofort zu dem Krediteigentümer weitergeleitet. Neben dieser Sicherheitsfunktion haben die Admins noch die Funktion, Kreditenehmerstatus auf andere Spieler (bspw. 2. Accounts) zu übertragen, sodass sich Spieler den Schulden nicht entziehen können.<br>
Wenn alle Stricke reißen, können Admins dem Krediteigentümer den Restbetrag durch den Server zurückzahlen.<br>
Natürlich kann man als Kreditnehmer seine Schulden vorher Zurückzahlen, jedoch ändern sich die Zinsen dadurch nicht. Auch kann man Kredite pausieren und erlassen. Durch das Erlassen verwirkt sich der Krediteigentümer jedoch die Möglichkeit, den Kredit zu reaktivieren.<br>
Und letztlich kann ein Krediteigentümer, den Besitzstatus weiter geben sodass ein anderer Spieler die zukünftigen Schulden einnimmt.