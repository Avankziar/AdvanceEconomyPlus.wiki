# English
To talk about commands, you first have to know that this plugin uses a so-called CommandTree. This CommandTree is there to split all commands like a tree, from bottom to top. The trunk forms the actual command, for example /money.

After that follows the first argument, which can contain further arguments, which again contains further/other arguments etc.
Because the structure is the same, I used a yaml file, the "commandy.yml", which contains all commands, permissions, ingame suggestions and explanations. **All variables are completely changeable, meaning you can rename the commands, permissions etc. to change them to your liking.

What follows now is the "commands.yml" in its basic state with the extended explanations.

## Commands (In basic state)


***

# Deutsch
Um über Befehle zu reden, so muss man erstmal wissen, dass dieses Plugin einen sogenannten CommandTree, Befehlsbaum, nutzt. Dieser CommandTree ist dafür da, dass alle Befehle wie ein Baum, von unten nach oben sich aufspaltet. Dabei bildet der Stamm den eigentlichen Befehl, bspw. /money.

Danach folgt das erste Argument, welches weitere Argumente beinhalten kann, welche wiedermal weiter/andere Argumente beinhaltet etc.
Dadurch dass genauso aufgebaut ist, nutzte ich eine Yaml-Datei, die "commandy.yml", welche sämtliche Befehle, zugehörige Permissions, Ingame-Vorschläge und Erklärungen (Auf Englisch) beinhaltet. **Alle Variabeln sind vollständig abänderbar!** Bedeutet im Klartext, ihr könnt die Befehle, Permission etc. alle umbenennen, um sie nach euren Vorstellungen zu ändern.

Was nun folgt ist die "commands.yml" im Grundzustand mit den erweiterten Erklärungen.

## Befehle (Im Grundzustand)
Überall wo (Befehl) hintersteht, ist der eigentliche Befehl, bspw. /money, alle anderen sind Argument des vorangegangen Befehls oder eines vorangegeben Arguments.
Überall wo (Zwischenbefehl) hintersteht, ist dieses Argument nur ein Lückenfüller um eine größere Verästelung zuzulassen.

### Economy (Die Allgemeinen Befehle)
#### econ (Befehl)
Dieser Befehl ist ein Informationsbefehl. Er gibt im Ingame-Chat alle für den Spieler nutzbaren Befehle an, mit den Erklärungen aus der jeweiligen "Sprach"-Datei. Die Ausgabe im Chat ist anklickbar, und gibt dann in die Chat-Zeile das wieder, was in der "commands.yml" unter "Suggestion" steht.
##### deletelog
Dieser Befehl ist zum Löschen einen bestimmten ActionLoggers da. Mehr Erklärung was ein ActionLogger ist [hier](https://github.com/Avankziar/AdvanceEconomyPlus/wiki/Logger-Action-&-Trend).
Diese Befehl ist als Admin/Moderator Befehl gedacht, da es meistens eher sinnbefreit ist, einen ActionLogger zu löschen, außer eventuell zu Testzwecken.
##### player
Adminbefehl um alle Informationen, welche das Plugin über diesen Spieler hat, offenzulegen.
##### recomment
