Der Trendlog ist eine Log, welcher in einem Zeitrahmen von einem Tag agiert. Dabei werden alle Transaktionen pro Spieler seperat gespeichert sowie zusammengerechnet.
Der Trendlog nutzt dabei zwei Werte sowie den Betrag beider Werte (Ohne Vorzeichen). Einmal den **Anfangsstand**, **Letzterstand** und den **relativen Betrag**. Dazu kommt der eigentliche Spieler, das Datum, sowie eine Einschätzung des Plugins, ob der Tag als solches Stabil, Positiv oder Negativ verläuft.

Der Anfangsstand ist der Kontobetrag vom Spieler/Bankkonto, bevor irgendetwas am Tag hinzuaddiert oder reduziert wurde.
Der Letzterstand ist der Kontobetrag, welches als letztes an diesem Tage eingenommen wurde.
Somit ist der Endstand vom Vortag, der Erststand vom nächsten Tag.
Der relative Betrag ist der Betrag von beiden Werten. Dieser ist vorallem in dem Loggersettings wichtig.