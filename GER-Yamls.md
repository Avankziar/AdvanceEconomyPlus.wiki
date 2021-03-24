# Plugin
```
Stand 24.03.2021
name: MyHomeRules
main: main.java.me.avankziar.myhomerules.spigot.MyHomeRules
version: 4
author: Avankziar
api-version: 1.16
description: A Rules accepting Plugin
website: https://www.spigotmc.org/resources/my-home-rules.79165/
```

# Config
```
Language: GER
Mysql:
  Status: false
  Host: 127.0.0.1
  Port: 3306
  DatabaseName: mydatabase
  SSLEnabled: false
  AutoReconnect: true
  VerifyServerCertificate: false
  User: admin
  Password: not_0123456789
  TableNameI: MyHomeRulesPlayerData
# RunTaskTimer ist in Minuten, wann die Benachrichtung (Das man die Regeln akzeptieren muss) wiederholt werden soll.
RunTaskTimer: 1
# KickEndTimer bezieht sich in Minuten darauf, wie lange der Spieler noch Zeit hat, nach der letzten Benachrichtigung, die Regeln zu akzeptieren.
KickEndTimer: 1
# Wie oft die Benachrichtigung kommen soll.
HowOftenSendMessageBeforeKick: 4
# Der spezielle Befehl um die Regeln auch zu akzeptieren. (Dieser wird dann intern in den default Befehl umgeleitet.
CustomCommand: /dsgvo
# Die Boolean um einzustellen, wann und ob die Liste an Befehlen beim akzeptieren und widerrufen ausgeführt werden.
Use:
  CommandByAccept: true
  CommandByRevoke: false
# Die eigentlichen Befehlslisten
# Wenn am Anfang player steht, wird das für den Spieler, aber ALS dieser Spieler ausgeführt.
# Wenn am Anfang console steht, wird das in der Konsole ausgeführt.
# %player% ist ein Replacer für den Spielernamen.
CommandsBy:
  Accept:
  - player<->default test %player%
  - console<->default test %player%
  Revoke:
  - player<->default test %player%
  - console<->default test %player%
# Do not touchy
Identifier:
  Click: click
  Hover: hover
Seperator:
  BetweenFunction: '~'
  WhithinFuction: '@'
  Space: +
  HoverNewLine: ~!~
```

# Sprachen
Die Sprachdateien werde ich im Wiki nicht erklären, da es eigentlich da nix zu erklären gibt.<br>
Außer das etwa 450 Sprachen unterstützt werden aber nur Deutsch und Englisch sind von Haus aus dabei. Wenn Ihr andere Sprachen nutzt, so könnt ihr mir gerne eure Übersetztung zukommen lassen, dann pflege ich sie ein.
Hier eine bildliche Angabe, welche Sprachen unterstützt werden:
![ISO639-2B](https://user-images.githubusercontent.com/48923414/103370012-fab64d80-4acb-11eb-9b3f-3e7a133d0e4c.JPG)