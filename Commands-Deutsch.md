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