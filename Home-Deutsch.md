AdvancedEconomyPlus, oder AEP, genannt, ist ein Economy Plugin. Es simuliert eine Währung für Spieler in Minecraft. Dabei kann man den Währungsnamen sowie das Startgeld natürlich selbst bestimmen.<br>
**Achtung! Das Plugin benötigt Mysql und das Plugin Vault!**

# Grundmechaniken
## Spielerkonten
Unter Spielerkonten versteht man das Geld, "was der Spieler am Körper trägt". Der Grundbefehl ist im /money (Default). Spieler können einandere Geld überweisen, auch wird über diese Mechanik größtenteils alle Interne geldtechnische Abläufe bearbeitet. Also wenn etwa über Jobs oder durch Vote Geld herein kommt, so wird das intern geregelt.

## Bankkonto
Ist Geplant in Built 4.

## ActionLogger
Der per Aktion agierende Logger, ist eine Transaktionshistorie. Er registriert alle Transaktionen. Das heißt, wenn etwas intern im Plugin überwiesen, abgezogen ect. wird, wird dies protokolliert. Externe Plugins, welche am anderen Ende der internen Abläufe sind, müssen entweder von AEP selbst implementiert sein oder diese machen es selbst. Dafür gibt es eine interne AEP Schnittstelle, welche mit CustomEvents gehandelt wird. Mehr [hier](https://github.com/Avankziar/AdvanceEconomyPlus/wiki/Logger-Action-&-Trend-Deutsch).
Der Actionlogger bietet aber noch mehr. Durch die sogenannten LoggerSettings-Gui kann man den Log ganz spezifisch absuchen.

## TrendLogger
Der pro Tag agierende Logger, ist ebenso eine Transaktionshistorie. Dieser Logger summiert alle eingerichteten Transaktionen. Abläufe gelten wie beim ActionLogger. Bedeutet, dass es entweder intern oder extern implementiert sein muss.<br>
Der Trendlogger bietet auch noch mehr. Der Trendlog ermöglicht eine Visuelle Ansicht aller Trendverläufe, per Diagramm (Relative Zahlen) und per Grafik (absolute Zahlen).

## LoggerSettings-Gui (mit Build 4)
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

# Features
* Alsolute Grundbefehle, wie pay, take etc.
* Alle Grundmechaniken, bis auf Action- & Trendlogger sind abschaltbar.
* Plugin untersützt intern ChestShop, JobsReborn und Headdatabase.
* Die vielen statistischen und analytischen Befehle.
* Jeder Befehl und Permission ist variabel einstellbar.
* Eine API für das Action- & Trendloggersystem. Einfach per Bukkit das jeweilige Event rufen.
* Insgesamt bis zu 11 Sprachen werden unterstützt. Von Haus aus sind immer Deutsch und Englisch mit dabei.
* Man kann als Strafe das Konto eines Spielers einfrieren.

# Future Feature
* Bankkontosystem
* Kredite
* Daueraufträge
* Vault/Tresorsystem