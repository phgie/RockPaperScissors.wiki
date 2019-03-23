Bisher hat der Spieler immer dasselbe Symbol zurückgegeben, wenn wir ihn mit `gibSymbol()` gefragt haben. Das ist natürlich nicht sehr klug, weil der Gegner recht schnell durchschaut, dass ihr immer Stein (oder Papier oder Schere) spielt. 

Wir wollen den Spieler also nun so verändern, dass er immer ein anderen Symbol zurückgibt, wenn er gefragt wird.

**Es gibt viele Möglichkeiten, das zu tun. Was tut ihr, wenn ihr ohne Computer Stein, Schere, Papier spielt?**

Erstellt eine Klassenvariable `private int zahl = 1;` In der Methode gibSymbol() könnt nun auf diese Klassenvariable zugreifen und sie verändern. Wenn sie 1 ist, könnt ihr z.B. Stein ausgeben, bei 2 Schere, usw.. Wichtig ist dann nur, dass ihr sie bei jedem Aufruf von gibSymbol() verändert und je nachdem welchen Wert sie hat, ein anderes Symbol ausgebt.

Also:
* Wert der Klassenvariable `zahl` abfragen.
* Je nach Wert ein anderes Symbol in einer anderen Variable (z.B. `ergebnis`) speichern (mit if)
* Den Wert der Klassenvariablen `zahl` verändern. 
* Die Variable `ergebnis` zurückgeben.