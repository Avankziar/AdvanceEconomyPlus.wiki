Die Installation von AEP nimmt etwas Zeit in Anspruch, da es sich um ein Plugin mit **sehr** vielen Einstellungen handelt. Bitte nehmt euch die Zeit, dies durchzulesen.

### Schritt 0 Nur wenn AEP ist schon installiert war
Solltet Ihr AEP Build 3 schon installiert haben, so sind ein paar Vorkehrungen zu treffen.<br>
Zuerst solltet ih Backup machen. Von dem AEP Ordner über die MysqlTabellen.<br>
Falls ihr die Mysqltabellen in der Config umbenannt habt, bitte ich euch, die Tabelle `TableNameI` in den Originalnamen `economyPlayerData` zurück umzubenennen. Das ist wichtig, damit die neue AEP Build 4 Version alle Konten "übernehmen" kann, bzw. dessen Geld. Alle anderen Tabellen werden nicht übernommen, auch nicht ActionLog und Trendlog da sich zu viel geändert hat. Ich entschuldige mich dafür.<br>
Hab ihr dies getan, so könnt ihr den Alten AEP Ordner so umbenennen, dass sich ein neuer erstellen kann durch das Plugin.

### Schritt 1
Ihr habt das Plugin heruntergeladen und auf euren Server gezogen. Nun startet ihr den Server neu.<br>
Es erstellt sich nun auf jedem Server ein Ordner. **Solltet ihr nur eine einfach Konfiguration vornehmen wollen, so empfehle ich euch, erstmal nur einen Server zu bearbeiten und dies dann einfach herüber zu kopieren.**<br>
Der sich selbst erstellte Ordner `AdvancedEconomyPlus` beinhaltet die Datein `config.yml`, `commands.yml` und die Subordner `Currencies`, `Languages` und `LoggerSettings`.<br>
Bedenkt, das Plugin hat sich NICHT aktiviert, denn die bestimmte signifikate Einstellung wurden noch nicht getätigt. Solange dies nicht erfolgte, wird das Plugin sich auch nicht aktivieren. **Daher den zweiten Restart vollziehen, wenn alle Einstellungen gemacht worden sind**.<br>
Ich weise darauf hin AEP wird nicht mehr unbedingt auf Bungeecord gebraucht. Es muss nur noch auf Bungeecord sein, solltet ihr vorhaben durch IFH auf der Bungeecordebene mit dem Economysytem zu interagieren.

### Schritt 2 config.yml
Die `config.yml` enthält 2 signifikate Einstellungen. Beide befinden sich ganz zu Anfang. Die Sprache `Language:` und alles was mit Mysql zu tun hat.<br>
Die Sprachen nutzen den [ISO-639-2 Code](https://en.wikipedia.org/wiki/List_of_ISO_639-2_codes). Heißt, ein Code aus 3 Buchstaben um die Sprache zu identifizieren. Das Plugin liefert Englisch und Deutsch von Haus aus mit, alle anderen können entweder von euch übersetzten werden oder man gibt mir, wenn man mag, die Übersetzung und ich füge sie ein. Natürlich ohne Grammatikale Garantie ;)<br>
Nun noch die Mysql Einstellungen. Dort setzt ihr eure bekannten Daten ein. Somit wären wir mit der `config.yml` fertig.<br>
Solltet ihr die weiteren Einstellung noch bearbeiten wollen, hilft euch [dies](https://github.com/Avankziar/AdvanceEconomyPlus/wiki/GER-Config) weiter.

### Schritt 3 SubOrdner Currencies
Nun bleibt nur noch für die signifikanten Einstellung die Währungsdatei. AEP Build 4 ermöglicht euch mehrere Währungen zu unterstützen. Jede Währung wird durch ein Datei in dem Ordner `Currencies` dargestellt. Solltet ihr durch die `config.yml` in de, Pfad `Load.Currencies:` eine Währung hinzufügen, welche als Datei nicht existiert, wird bei dem nächsten Restart, diese als Datei erstellt.<br>
Wir nehmen als Beispiel die Datei `dollar.yml`. In dieser Datei wird alles zur Währung eingestellt, was [hier](https://github.com/Avankziar/AdvanceEconomyPlus/wiki/GER-Currencyfile) weiter ausgeführt ist.<br>
Habt ihr all dies eingestellt und nutzt nur **eine** Währung, so hab ihr den notwendigsten Teil geschafft. Sollt ihr keine weiteren Feinheiten Einstellen wollen, so könnt ihr den Server nun nochmals restarten.<br>
Falls der Server einen Fehler in der Ladesequenz von AEP werfen, so lest euch diesen durch. Findet ihr den Fehler nicht, helfe ich euch gerne in meinem [Discord](https://discord.gg/JkWGRxw) weiter. Im Discord gibt es für AEP ein extra Bereich, einfach etwas runterscrollen.^^

***

### Schritt 4 Feinheiten Befehle
Ihr möchtet die Befehle feintunen? Dann ist die richtige Adresse hierfür die Datei `commands.yml`. Dort können **alle** Befehle, dessen Permission, der Vorschläge der Befehle und die Hilfinformation bearbeitet werden. Zusätzlich können noch die Bypass- bzw. Zählpermission geändert werden.<br>
Auch kann ganz oben eingestellt werden, wie ein paar Grundbefehle genutzt werden sollen. Ein Beispiel ist entweder wäre der Actionlog (Eine Transaktionhistorie) mit dem Befehl `/aep actionlog` oder per `/actionlog` erreichbar. Dabei ist das erste unter dem Term `NESTED` und das letztere unter `SINGLE` zu finden. Was euch nicht gefällt löscht ihr einfach herraus. Ihr könnt auch es auch einfach stehen lassen. Weitere Informationen findet ihr [hier](https://github.com/Avankziar/AdvanceEconomyPlus/wiki/GER-Commands).

### Schritt 5 Feinheiten Sprache
Solltet ihr die Sprachausgabe Ingame verändern wollen, so könnt ihr dass in dem Subordner `Languages` in der Datei `<ISO-639-2 Code>.yml` tun. (Der ISO-639-2 ist der eurer Sprache. Bspw. Deutsch ist GER und Englisch ENG.)

### Schritt 6 Feinheiten Loggersettings
AEP nutzt für eine besser Darstellung von Transaktionhistorien ein GUI welches Loggersettings heißt. Dies ist außer deren Position im GUI, alles änderbar. Ihr findet die jeweilige Datei im Subordner `LoggerSettings`. Bedenkt die Dateien hier sind auch nach dem Sprachcode benannt.

### Schritt 7 Wiki
Alle weitern Information könnt ihr in diesem Wiki nachlesen. Sollten Fragen unbeantwortet sein, so fühlt euch frei mich in meinem Discord danach zu fragen.

**Danke für die Aufmerksamkeit und viel Spaß mit AEP**