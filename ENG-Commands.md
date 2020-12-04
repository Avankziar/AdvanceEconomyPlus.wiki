# English
To talk about commands, you first have to know that this plugin uses a so-called CommandTree. This CommandTree is there to split all commands like a tree, from bottom to top. The trunk forms the actual command, for example /money.

After that follows the first argument, which can contain further arguments, which again contains further/other arguments etc.
Because the structure is the same, I used a yaml file, the "commandy.yml", which contains all commands, permissions, ingame suggestions and explanations. **All variables are completely changeable, meaning you can rename the commands, permissions etc. to change them to your liking.

What follows now is the "commands.yml" in its basic state with the extended explanations.

***
# Economy "econ" (The General Commands)
This command is an information command. In the in-game chat, it specifies all commands that can be used by the player, with explanations from the respective "language" file. The output in the chat is clickable, and then displays in the chat line what is in the "commands.yml" under "Suggestion".
## deletelog
This command is used to delete a specific ActionLogger. More explanation what an ActionLogger is [here](https://github.com/Avankziar/AdvanceEconomyPlus/wiki/Logger-Action-&-Trend).
This command is meant to be an admin/moderator command, since it is usually rather meaningless to delete an ActionLogger, except maybe for testing purposes.
## player
Admin command to reveal all information the plugin has about this player.
## recomment
This command lets you change the note/attachment of an ActionLogger. Color code (&2 ect.) is usable.

# Money "money" (Everything that has to do with the player and his own money)
The command shows the own player account and how much is on it.
## Basic commands
Basic commands are commands that are the reason for every economy plugin and cannot be placed anywhere else.
### freeze
Freezes the account of a player. Nothing can be transferred or received from this account.
### give
Spends the specified amount to the player's account, from the Void(Nothing). Means money is generated. Optionally you can attach a note, with color code support.
//TODO
### pay
Transfers the specified amount to the specified player from your own account. Optionally you can attach a note, with color code support.
### set
Sets the specified player's account balance to the specified amount. Optionally you can attach a note, with color code support.
### take
Takes the specified amount from the player's account, into the Void(Nothing). Means money is taken out of the system. Optionally you can attach a note, with color code support.
### toggle
Sets whether you want to get a message about money specific things.
### top
Shows all account balances in descending order of amount. Page based with "Next and Next page" clickable chat line.
## Action Log
This is all about the [ActionLogger](https://github.com/Avankziar/AdvanceEconomyPlus/wiki/Logger-Action-&-Trend). This means the action based action with money. For example you transfer something, get something transferred etc.
### action
Intermediate command for the purpose of branching.
#### log
Shows all action based log entries chronologically descending. So the newest ones are listed.
### filteractionlog
An intermediate command to enable a further branching. Has no other purpose.
All further arguments in this category refer to it.
#### between
Shows all log entries that are between the two amounts. Newest first.
#### comment
Shows all log entries which contain the specific search word in the note. Newest first.
#### commentasc
Shows all log entries which contain the specific search word in the note. Amounts ascend.
#### commentdesc
Shows all log entries which contain the specific search word in the note. Amounts descend.
#### from
Shows all log entries, which contain the special search word as referrer. Newest First.
#### greaterthan
Shows all log entries where the amount is greater than the specified amount. Newest First.
#### readsthan
Shows all log entries where the amount is less than the specified amount. Newest First.
#### orderer
Shows all log entries which contain the specific search word as orderer. Newest First.
#### sortasc
Basically the same as the actionlog command, only here amount ascend.
#### sortdesc
In principle exactly like the actionlog command, only here amount descend.
#### to
Shows all log entries containing the specific keyword who received the money. Latest First.
## Trend
#### trend
Intermediate instruction, is only there to allow a further branching. Diagram, Graph and log belong to this branching.
#### diagram
An in-game chat block diagram that works with relative numbers and uses ChatHover for the exact numbers. Only registered days can display the chart and up to 10 days.
#### graphic
An in-game chat point graphic that works with absolute numbers. Only registered days can display the graphic and up to 25.
#### log
The equivalent of the action log, only this one adds up all values per day. It lists the start and end value of the day.
## Standing orders
Is still in development^^
## Loans
Is still in development^^
***

# Deutsch
Um über Befehle zu reden, so muss man erstmal wissen, dass dieses Plugin einen sogenannten CommandTree, Befehlsbaum, nutzt. Dieser CommandTree ist dafür da, dass alle Befehle wie ein Baum, von unten nach oben sich aufspaltet. Dabei bildet der Stamm den eigentlichen Befehl, bspw. /money.

Danach folgt das erste Argument, welches weitere Argumente beinhalten kann, welche wiedermal weiter/andere Argumente beinhaltet etc.
Dadurch dass genauso aufgebaut ist, nutzte ich eine Yaml-Datei, die "commandy.yml", welche sämtliche Befehle, zugehörige Permissions, Ingame-Vorschläge und Erklärungen (Auf Englisch) beinhaltet. **Alle Variabeln sind vollständig abänderbar!** Bedeutet im Klartext, ihr könnt die Befehle, Permission etc. alle umbenennen, um sie nach euren Vorstellungen zu ändern.

Was nun folgt ist die "commands.yml" im Grundzustand mit den erweiterten Erklärungen.


***

# Economy "econ" (Die Allgemeinen Befehle)
Dieser Befehl ist ein Informationsbefehl. Er gibt im Ingame-Chat alle für den Spieler nutzbaren Befehle an, mit den Erklärungen aus der jeweiligen "Sprach"-Datei. Die Ausgabe im Chat ist anklickbar, und gibt dann in die Chat-Zeile das wieder, was in der "commands.yml" unter "Suggestion" steht.
## deletelog
Dieser Befehl ist zum Löschen einen bestimmten ActionLoggers da. Mehr Erklärung was ein ActionLogger ist [hier](https://github.com/Avankziar/AdvanceEconomyPlus/wiki/Logger-Action-&-Trend).
Diese Befehl ist als Admin/Moderator Befehl gedacht, da es meistens eher sinnbefreit ist, einen ActionLogger zu löschen, außer eventuell zu Testzwecken.
## player
Adminbefehl um alle Informationen, welche das Plugin über diesen Spieler hat, offenzulegen.
## recomment
Dieser Befehl lässt ein die Notiz/Anhang eines ActionLogger ändern. Farbcode (&2 ect.) ist nutzbar.

# Money "money" (Alles was mit dem Spieler und seinen eigenen Geld zu tun hat)
Der Befehl zeigt das eigene Spielerkonto und wieviel sich darauf befindent.
## Grundbefehle
Grundbefehle sind Befehle, die den Grund jedes Economyplugin sind, sowie auch nicht irgendwo anderes unterzubringen sind.
### freeze
Friert das Konto einens Spielers ein. Nichts kann dann von diesem Konto überwiesen sowie erhalten werden.
### give
Gibt dem Spieler den angegebenen Betrag auf sein Konto, von der Void(Nichts) aus. Heißt Geld wird generiert. Optional kann man eine Notiz anhängen, mit Farbcode Unterstützung.
//TODO
### pay
Überweist dem angegebenen Spieler den angegebenen Betrag von dein eigenem Konto. Optional kann man eine Notiz anhängen, mit Farbcode Unterstützung.
### set
Setzt dem angegebenen Spieler seinen Kontostand auf den angegeben Betrag. Optional kann man eine Notiz anhängen, mit Farbcode Unterstützung.
### take
Nimmt dem Spieler den angegebenen Betrag von seinem Konto ab, in die Void(Nichts) hinein. Heißt Geld wird aus dem System genommt. Optional kann man eine Notiz anhängen, mit Farbcode Unterstützung.
### toggle
Stellt ein, ob man über Geldspezifischen Dinge eine Nachricht bekommen möchte.
### top
Zeigt Betragsabsteigend alle Kontostände an. Seitenbasiert mit "Vor und Nächste Seite" klickbare Chatzeile.
## Action Log
Hier dreht sich alles um den [ActionLogger](https://github.com/Avankziar/AdvanceEconomyPlus/wiki/Logger-Action-&-Trend). Damit ist die Aktionbasierte Handlung mit Geld gemeint. Bspw. man überweist etwas, bekommt was überwiesen etc.
### action
Zwischenbefehl zum Zweck der Verzeigung.
#### log
Zeigt vom Spieler alle Aktionbasierenden Logeinträge Chronologisch absteigend. Also Neueste zuerest.
### filteractionlog
Ein Zwischenbefehl um eine weitere Verzweigung zu ermöglichen. Hat keinen sonstigen Zweck.
Alle weiteren Argument in dieser Kategorie beziehen sich darauf.
#### between
Zeigt alle Logeinträge an, welche sich zwischen den beiden Beträgen bewegen. Neueste zuerst.
#### comment
Zeigt alle Logeinträge an, welche das Spezifische Suchwort in der Notiz enthalten. Neueste zuerst.
#### commentasc
Zeigt alle Logeinträge an, welche das Spezifische Suchwort in der Notiz enthalten. Beträge aufsteigen.
#### commentdesc
Zeigt alle Logeinträge an, welche das Spezifische Suchwort in der Notiz enthalten. Beträge absteigen.
#### from
Zeigt alle Logeinträge an, welche das Spezisische Suchwort als Überweiser enthält. Neueste Zuerst.
#### greaterthan
Zeigt alle Logeinträge an, wo der Betrag größer als der angegebene Betrag ist. Neueste Zuerst.
#### lessthan
Zeigt alle Logeinträge an, wo der Betrag kleiner als der angegebene Betrag ist. Neueste Zuerst.
#### orderer
Zeigt alle Logeinträge an, welche das Spezisische Suchwort als Orderer(Auftraggeber) enthält. Neueste Zuerst.
#### sortasc
Im Prinzip genau wie der actionlog befehl, nur hier Betrag aufsteigen.
#### sortdesc
Im Prinzip genau wie der actionlog befehl, nur hier Betrag absteigen.
#### to
Zeigt alle Logeinträge an, welche das Spezisische Suchwort enthält, wer das Geld erhalten hat. Neueste Zuerst.
## Trend
#### trend
Zwischenbefehl, ist nur dafür da um eine weitere Verzweigung zu ermöglichen. Diagram, Grafic und log gehören zu dieser Verzweigung.
#### diagram
Ein Ingame-Chat Block-Diagramm, welches mit relativen Zahlen arbeitet sowie ChatHover für die genauen Zahlen verwendet. Nur registrierte Tage kann das Diagramm anzeigen und bis zu 10 Tage.
#### grafic
Ein Ingame-Chat Punkt-Grafik, welches mit absoluten Zahlen arbeitet. Nur registrierte Tage kann die Grafic anzeigen und bis zu 25.
#### log
Das Equivalent zum Action log, nur dieser summiert alle Werte pro Tag zusammen. Dabei listet es den Anfangs- und den Endwert des Tages auf.
## Daueraufträge
Ist noch in der Entwicklung^^
## Kredite
Ist noch in der Entwicklung^^