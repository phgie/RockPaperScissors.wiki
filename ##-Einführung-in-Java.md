* Klassen
    * Eine Klasse ist quasi eine Vorlage. Eine Klasse Auto z.B. kann Eigenschaften eines Autos beschreiben (4 Räder, Motor, ...). Es können dann mehrere "Autos" erstellt werden (auto1, auto2, ...) und jedes dieser Autos ist ein Objekt der Klasse "Auto". Die Autos können sich z.B. in der Farbe unterscheiden.
* Methoden
* Objekte, Instanzen, Konstrukturen, statische Klassen und Methoden
* Klassenvariablen und lokale Variablen
* Kommentare
    * // Ich bin ein Kommentar in einer Zeile
    * /* Ich bin ein Kommentar über mehrere Zeilen */
* Nützliche Standard-Befehle
    * System.out.println("Ich bin Text");
    * System.out.println(5);
* Operationen:
    * Zuweisung mit einfachem `=`: `int i = 0;`
    * Addieren mit `+`:
        * `int i = 1 + 2` => i wird zu 3
        * `String text = "hallo" + "welt"` => text wird zu "hallowelt"
        * `String text = "hallo" + 1` => text wird zu "hallo1"
    * Subtrahieren mit `-`; `int i = 2 - 1` => i wird zu 1
    * Addieren und zuweisen mit `+=`: `int i = 0; i += 1` => i wird zu 1
    * Subtrahieren und zuweisen mit `-=`: `int i = 1; i -= 1` => i wird zu 0
    * Vergleichen auf Gleichheit mit `==`: `0 == 1` ist nicht wahr (`false`), `0 == 0` ist wahr (`true`)
    * Vergleich mit kleiner-als `<`: `0 < 1` ist wahr (`true`)
    * Vergleich mit größer-als `>`: `0 > 1` ist nicht wahr (`false`)

* if, else if und else
    * if ... else:
    ```java
    if (0 < 1) {
        System.out.println("foo"); // <-- Null ist wirklich kleiner als eins, "0 < 1", deswegen ist die if-Bedingung *wahr*!
    } else {
        System.out.println("bar");
    }


    if (0 > 1) {
        System.out.println("foo");
    } else {
        System.out.println("bar"); // <-- Null ist nicht kleiner als eins, "0 > 1", deswegen ist die if-Bedingung *falsch*!
    }
    ```

    * if ... else if ... else:
    ```java
    int zahl = 1;
    if (zahl == 0) {
        System.out.println("foo");
    } else if (zahl == 1) {
        System.out.println("bar"); // <-- zahl ist tatsächlich 1
    } else {
        System.out.println("baz");
    }

    int zahl = 420;
    if (zahl == 0) {
        System.out.println("foo");
    } else if (zahl == 1) {
        System.out.println("bar");
    } else {
        System.out.println("baz"); // <-- zahl ist weder 0 noch 1
    }
    ```

* Schleifen
    * while-Schleifen:
    ```java
    int i = 0;
    while (i < 10) {
        System.out.print(i);
        System.out.print(", ");
        i = i + 1;
    }

    // Kommandozeile gibt aus: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9,
    ```

    * for-Schleifen:
    ```java
    for (int i = 0; i < 10; i = i + 1) {
        System.out.print(i);
        System.out.print(", ");
    }

    // Kommandozeile gibt aus: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9,
    ```
* (switch)