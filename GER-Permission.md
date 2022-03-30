Permissions sind in diesem Plugin alle variabel. Alle Befehlsbasierten Permission können ebenfalls geändert werden, werden desshalb hier NICHT behandelt.

**Tipp: Wenn man für eine Permissionsgruppe mehrere Befehle oder Bypass-Permission nutzen will, kann man in der "commands.yml" einfach die Permissions zusammenfassen um somit im Permissionplugin nur eine Permission vergeben zu müssen.**

```
Bypass:
  # Definiert die Perm für die Eröffnung weitere Account. 
  # Siehe in der Config https://github.com/Avankziar/AdvanceEconomyPlus/wiki/GER-Config#einstellungen-die-aep-tun-soll
  COUNTACCOUNT: aep.countaccount.
  # Gibt das Recht, beim Join, die länger Abwesenden Spieler und deren Accounts zu sehen.
  BYPASSJOINLISTENER: aep.bypassjoinlistener
  # Gibt das Recht, für andere Spieler, NPC oder den Server Accounts zu erstellen.
  BYPASSACCOUNTOPEN: aep.bypassaccountopen
  # Permission für alle Bypasse im Accountmanagement.
  BYPASSACCOUNTMANAGEMENT: aep.bypassaccountmanagement
  # Lässt den Actionlog andere Spieler sehen.
  BYPASSACTIONLOGOTHER: aep.bypassactionlogother
  # Lässt den Trendlog anderer Spieler sehen.
  BYPASSTRENDLOGOTHER: aep.bypasstrendlogother
  # Lässt die Loggersettings andere Spieler einsehen.
  BYPASSLOGGERSETTINGSOTHER: aep.bypassloggersettingsother
  # Ermöglich Actionlog Notizen zu ändern, wenn man nicht der Ersteller ist.
  BYPASSRECOMMENT: aep.bypassrecomment
  # Ermöglich Logs zu löschen.
  BYPASSDELETELOG: aep.bypassdeletelog
  # Bypass für alle Dauerauftrag relevanten Dingen.
  BYPASSSTANDINGORDER: aep.bypassstandingorder
  # Bypass für alle Kredit relevanten Dingen.
  BYPASSLOAN: aep.bypassloan
```