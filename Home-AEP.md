# English
AdvancedEconomyPlus, or AEP, is an economy plugin. It simulates a currency for players in Minecraft. Of course you can choose the currency name and the starting money yourself.

**Attention! The plugin requires Mysql and the plugin Vault!**

## Basic mechanics
### Player accounts
Player accounts are understood to be the money "that the player carries on his body". The basic command is in /money (default). Players can transfer money to each other, and this mechanism is also used to process most of the internal monetary procedures. So if money comes in via jobs or by voting, it is handled internally.
### Bank accounts
Coming soon.
### ActionLogger
The logger acting by action, is a transaction history. It registers all transactions that have been set up. That means, if something is transferred internally in the plugin, deducted, etc., this is logged. External plugins, which are at the other end of the internal processes, must either be implemented by AEP itself or they do it themselves. For this there is an internal AEP interface, which is traded with CustomEvents. More [here](https://github.com/Avankziar/AdvanceEconomyPlus/wiki/Logger-Action-&-Trend).
But the Actionlogger offers even more. With the so-called filter actionlog commands you can search the log very specific.
### TrendLogger
The logger, which operates daily, is also a transaction history. This logger sums up all transactions that have been set up. Procedures are the same as for the ActionLogger. Means that it must be implemented either internally or externally.
The Trendlogger also offers more. The Trendlog allows a visual view of all trend processes, by diagram (relative numbers) and by graph (absolute numbers).

## Features
* Alsolute basic commands, like pay, take etc.
* All basic mechanics, except action & trend logger can be disabled.
* Plugin supports internally ChestShop, JobsReborn and Headdatabase.
* The many statistical and analytical commands.
* Each command and permission is variable adjustable.
* An API for the Action- & Trendloggersystem. Simply call the respective event via buckkit.
* Up to 11 languages are supported. German and English are always included by default.
* One can freeze the account of a player as a penalty.

## Future Feature
* Bank account system
* Credits
* standing orders
* Vault/Vault System
* ActionLogger graphic and diagram
* TrendLogger filter logs.

***

# Deutsch
AdvancedEconomyPlus, oder AEP, genannt, ist ein Economy Plugin. Es simuliert eine Währung für Spieler in Minecraft. Dabei kann man den Währungsnamen sowie das Startgeld natürlich selbst bestimmen.

**Achtung! Das Plugin benötigt Mysql und das Plugin Vault!**

## Grundmechaniken
### Spielerkonten
Unter Spielerkonten versteht man das Geld, "was der Spieler am Körper trägt". Der Grundbefehl ist im /money (Default). Spieler können einandere Geld überweisen, auch wird über diese Mechanik größtenteils alle Interne geldtechnische Abläufe bearbeitet. Also wenn etwa über Jobs oder durch Vote Geld herein kommt, so wird das intern geregelt.
### Bankkonto
Kommt bald.
### ActionLogger
Der per Aktion agierende Logger, ist eine Transaktionshistorie. Er registriert alle eingerichteten Transaktionen. Das heißt, wenn etwas intern im Plugin überwiesen, abgezogen ect. wird, wird dies protokolliert. Externe Plugins, welche am anderen Ende der internen Abläufe sind, müssen entweder von AEP selbst implementiert sein oder diese machen es selbst. Dafür gibt es eine interne AEP Schnittstelle, welche mit CustomEvents gehandelt wird. Mehr [hier](https://github.com/Avankziar/AdvanceEconomyPlus/wiki/Logger-Action-&-Trend).
Der Actionlogger bietet aber noch mehr. Durch die sogenannten Filteractionlog-Befehle kann man den Log ganz spezifisch absuchen.
### TrendLogger
Der pro Tag agierende Logger, ist ebenso eine Transaktionshistorie. Dieser Logger summiert alle eingerichteten Transaktionen. Abläufe gelten wie beim ActionLogger. Bedeutet, dass es entweder intern oder extern implementiert sein muss.
Der Trendlogger bietet auch noch mehr. Der Trendlog ermöglicht eine Visuelle Ansicht aller Trendverläufe, per Diagramm (Relative Zahlen) und per Grafik (absolute Zahlen).

## Features
* Alsolute Grundbefehle, wie pay, take etc.
* Alle Grundmechaniken, bis auf Action- & Trendlogger sind abschaltbar.
* Plugin untersützt intern ChestShop, JobsReborn und Headdatabase.
* Die vielen statistischen und analytischen Befehle.
* Jeder Befehl und Permission ist variabel einstellbar.
* Eine API für das Action- & Trendloggersystem. Einfach per Bukkit das jeweilige Event rufen.
* Insgesamt bis zu 11 Sprachen werden unterstützt. Von Haus aus sind immer Deutsch und Englisch mit dabei.
* Man kann als Strafe das Konto eines Spielers einfrieren.

## Future Feature
* Bankkontosystem
* Kredite
* Daueraufträge
* Vault/Tresorsystem
* ActionLogger Grafik und Diagramm
* TrendLogger Filterlogs.