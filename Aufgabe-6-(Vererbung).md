Erstelle eine Klasse Auto, die von Fahrzeug erbt.
Erstelle eine Klasse Fahrrad, die von Fahrzeug erbt.

Ein Auto hat immer 4 Räder, ein Fahrrad immer 2. Beiden Objekten soll nur noch eine Farbe mitgegeben werden können. Beide Klassen sollen trotzdem wie bisher die Anzahl Räder zurückgeben können.

Auto auto = new Auto("Gelb");
auto.gibAnzahlRaeder() // soll 4 zurückgeben

Es gibt verschiedene Möglichkeiten, das zu erreichen. Fallen dir alle ein?

Tipp: Mit super(..) kann man den Konstruktor der übergeordneten Klasse aufrufen.