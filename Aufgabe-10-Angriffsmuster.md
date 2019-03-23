Benutze die Klasse Angriffsmuster um dein eigenes Angriffsmuster zu schreiben. Füge dazu eine Klassenvariable Angriffsmuster hinzu und definiere dein Muster in der Methode `starteNeuesSpiel(int runden)`.

Ein einfaches Angriffsmuster kann z.B. wie folgend definiert werden:

`muster = Angriffsmuster.zuErst(Symbol.STEIN).dann(Symbol.SCHERE).undWiederVonVorne();`

Gib immer das nächste Symbol deines Musters in der Methode `gibSymbol()` zurück indem du folgenden Aufruf hinzufügst:
`return muster.gibNaechstesSymbol(runde);`