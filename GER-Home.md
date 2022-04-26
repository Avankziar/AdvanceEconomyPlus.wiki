AdvancedEconomyPlus, oder AEP, genannt, ist ein Economy Plugin. Es simuliert eine Währung für Spieler in Minecraft. Dabei kann man den Währungsnamen sowie das Startgeld natürlich selbst bestimmen.<br>
**Achtung! Das Plugin benötigt Mysql und das Plugin InterfaceHub! Vault wird aber weiterhin untersützt!**

# Spigot & Bungee
Früher musst in Bungeecord Serversystem auch AEP auf Bungee und Spigot installiert werden. Nun muss man dies nicht mehr, außer in einer Sache. Sollte man in Zukunft auf dem Bungeecord server eine Economyanbindung haben wollen, so muss dann AEP auch auf den Bungeecord. Denn ja, AEP unterstützt durch IFH eine Bungeecord Economyanbindung.<br>
Die Nachrichten für den Transaktionsverkehr übernimmt nun ein Plugin, welches IFH MessageToBungee anbieten. (SimpleChatChannels kann das ;) )

# Features
* Ein einzig für AEP, sowie andere die wollen^^, geschriebens neues *Vault* Plugin names InterfaceHub
* Alsolute Grundbefehle, wie pay, take etc.
* Multi Currencie Support
* Bank Support
* Plugin untersützt intern ChestShop, JobsReborn, Headdatabase und QuickShop(Build 3).
* Die vielen statistischen und analytischen Chatausgaben, bspw Diagramme oder Grafiken.
* Jeder Befehl und Permission ist variabel einstellbar.
* Insgesamt bis zu ca. 500 Sprachen werden unterstützt (ISO 639-2B). Von Haus aus sind immer Deutsch und Englisch mit dabei.

# Future Feature
* Zur Zeit nichts

# Mechaniken
## CommandTree
Der CommandTree ist dafür da, dass alle Befehle wie ein Baum, von unten nach oben sich aufspaltet. Dabei bildet der Stamm den eigentlichen Befehl, bspw. /money.<br>
Danach folgt das erste Argument, welches weitere Argumente beinhalten kann, welche wiedermal weiter/andere Argumente beinhaltet etc. Dadurch dass genauso aufgebaut ist, nutzte ich eine Yaml-Datei, die "commands.yml", welche sämtliche Befehle, zugehörige Permissions, Ingame-Vorschläge und Erklärungen (Auf Englisch) beinhaltet.<br>
Alle Variabeln sind vollständig abänderbar!

## YamlManager & Sprachunterstützung
Der YamlManager sorgt dafür, dass am Anfang erstmal alles richtig in die Yaml Dateien reingeschrieben wird. (Wie es vorher auch war). Nun aber wird dieser auch versuchen, fehlende Yamlpfade zu ergänzen. Bedeutet bei Updates muss fast gar nicht mehr die Yamls neugeneriert werden.<br>
Dazu unterstützt das Plugin nun bis zu 450 Sprachen nach der ISO 639-2B Form. Siehe [hier](https://en.wikipedia.org/wiki/List_of_ISO_639-2_codes). Dabei darauf achten das, falls ein '*' angegeben ist, dies zu nehmen ist.

Hier sind alle unterstützte Sprachen auf einem Bild => https://www.spigotmc.org/attachments/iso639-2b-jpg.574602/

## InterfaceHub
Das neue Währungssystem (Build 4-0-0 oder höher) wurde spezifisch mit dem neuen InterfaceHub-Economysystem geschrieben, welches wiederum direkt in mit AEP im Sinne geschrieben wurde. Dieses System hat einige Vorteile gegenüber Vault und andere Systeme. Dies wird alles weitere [hier](https://github.com/Avankziar/InterfaceHub/wiki) geschildert. Grob gesagt, ermöglicht IFH mit seinem Economysystem natürlicher weise weiterhin das Abziehen und Einzahlen von Geld, jedoch ermöglicht es auch mehrere Währungen parallel, eine direkte Transaktion zwischen zwei Konten, die Angabe für Action- und Trendlog direkt bei der Einzahl-, Abhebung- und Transaktionsmethode, sowie die dort auch die Berechnung von Steuern, mit Angabe eines Steueraccount.

## Accounts
Seit dem Build 4-0-0 gibt es nur noch sogenannte Accounts. Diese haben verschiedene Namen, Typen, Kategorien, Eigentümer, sowie die Kontostand als Zahl und die Währung, für der Account gedacht ist.

## ActionLogger
Der per Aktion agierende Logger, ist eine Transaktionshistorie. Er registriert alle Transaktionen. Das heißt, wenn etwas intern im Plugin überwiesen, abgezogen ect. wird, wird dies protokolliert. Externe Plugins, welche am anderen Ende der internen Abläufe sind, können nun über InterfaceHub nun diese direkt mit angeben.
Der Actionlogger bietet aber noch mehr. Durch die sogenannten LoggerSettings-Gui kann man den Log ganz spezifisch absuchen.

## TrendLogger
Der pro Tag agierende Logger, ist ebenso eine Transaktionshistorie. Dieser Logger summiert alle eingerichteten Transaktionen. Abläufe gelten wie beim ActionLogger. Bedeutet, dass es über IFH direkt angesprochen werden kann.<br>
Der Trendlogger bietet auch noch mehr. Der Trendlog ermöglicht eine Visuelle Ansicht aller Trendverläufe, per Diagramm (Relative Zahlen) und per Grafik (absolute Zahlen). Siehe [hier](https://github.com/Avankziar/AdvanceEconomyPlus/wiki/GER-Trendlog) für mehr.

## LoggerSettings-Gui
Ob Action- oder Trendlog, beide kann man in der LoggerSettings-Gui so einstellen, dass es nach spezifischen Einstellungen filtert.<br>
Mehr dazu [hier](https://github.com/Avankziar/AdvanceEconomyPlus/wiki/GER-Loggersettings)<br>

## Daueraufträge
Daueraufträge sind genau das, wo nach es sich anhört. Man erstellt einen Dauerauftrag, setzt einen Sender um Empfänger ein, den Betrag, in welchem Zeitrahmen sich die Überweisung wiederholen soll und das Startdatum. Sobald das Startdatum gesetzt ist, wird der Dauerauftrag gespeichert.

## Kredite 
Spieler können durch das Plugin anderen Spieler Kredite vergeben. Dabei wird in den Krediten der eigentliche Betrag des Kredits, die Ratenzahlung, den prozentualen Zinssatz, Sender und Empfänger, Ratenwiederholungszeiten sowie Start- und Enddatum.<br>
Um einen Kredit anzunehmen, muss der Kreditersteller dem zukünftigen Kreditnehmer dieses senden. Dieser muss dann aktiv diesen bestätigen. Er kann aber auch ablehnen. Bei Zustimmung, wird der eigentliche Kreditbetrag direkt überwiesen.
Das Plugin wird dann nach der Ratenwiederholungszeit versuchen die Raten zu überweisen. Sollte das Enddatum überschritten werden, wird das Plugin versuchen, den Restbetrag auf einen Schlag zu überweisen. Sollte dies nicht gelingen, so wird nun ab jetzt, jeder Kontoeingang des Kreditnehmers sofort zu dem Krediteigentümer weitergeleitet. Neben dieser Sicherheitsfunktion haben die Admins noch die Funktion, Kreditenehmerstatus auf andere Spieler (bspw. 2. Accounts) zu übertragen, sodass sich Spieler den Schulden nicht entziehen können.<br>
Wenn alle Stricke reißen, können Admins dem Krediteigentümer den Restbetrag durch den Server zurückzahlen.<br>
Natürlich kann man als Kreditnehmer seine Schulden vorher Zurückzahlen, jedoch ändern sich die Zinsen dadurch nicht. Auch kann man Kredite pausieren und erlassen. Durch das Erlassen verwirkt sich der Krediteigentümer jedoch die Möglichkeit, den Kredit zu reaktivieren.<br>
Und letztlich kann ein Krediteigentümer, den Besitzstatus weiter geben sodass ein anderer Spieler die zukünftigen Schulden einnimmt.