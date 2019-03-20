* Klassen und Methoden
* Objekte, Instanzen, Konstrukturen, statische Klassen und Methoden
* Klassenvariablen und lokale Variablen
* if, else if und else
    * if ... else:
    ```java
    if (0 < 1) {
        System.out.println("foo") // <-- Null ist wirklich kleiner als eins, "0 < 1", deswegen ist die if-Bedingung *wahr*!
    } else {
        System.out.println("bar")
    }


    if (0 > 1) {
        System.out.println("foo")
    } else {
        System.out.println("bar") // <-- Null ist nicht kleiner als eins, "0 > 1", deswegen ist die if-Bedingung *falsch*!
    }
    ```

    * if ... else if ... else:
    ```java
    int zahl = 1
    if (zahl == 0) {
        System.out.println("foo")
    } else if (zahl == 1) {
        System.out.println("bar") // <-- zahl ist tatsächlich 1
    } else {
        System.out.println("baz")
    }

    int zahl = 0
    if (zahl == 0) {
        System.out.println("foo")
    } else if (zahl == 1) {
        System.out.println("bar")
    } else {
        System.out.println("baz") // <-- zahl ist weder 0 noch 1
    }
    ```

* Schleifen
* (switch)