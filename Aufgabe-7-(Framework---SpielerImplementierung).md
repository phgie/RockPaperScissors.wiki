Schau dir die Klasse SteinScherePapierSpieler an. Die Klasse beinhaltet mehrere Methoden. Einige tun bereits etwas, andere nicht. Wir bauen nun einen Spieler, der diese fehlenden Methoden mit Inhalt füllt.

Schaue dir nun die Klasse Spieler an. `public class Spieler extends SteinScherePapierSpieler`. Die Klasse Spieler erweitert (extends) die Klasse SteinScherePapierSpieler, man sagt "sie erbt von SteinScherePapierSpieler". Ein Spieler ist also ein besonderer "SteinScherePapierSpieler" (so wie ein Auto ein besonderes "Fahrzeug" ist oder ein Weihnachtsbaum ein besonderer "Baum").

IntelliJ wird dich auffordern, bestimmte Methoden in deiner Spieler-Klasse zu schreiben. Welche Methode fehlt? Tipp: Bewege den Mauszeiger auf die den Klassennamen. Hast du die Methode, die fehlt, herausgefunden? Tipp: Du kannst IntelliJ diese auch automatisch erstellen lassen. Markiere den Klassennamen und drücke ALT + ENTER und klicke auf "Implement methods".

Gib nun in der Methode gibSymbol() ein Symbol zurück. Nutze dafür die Klasse Symbol und entscheide dich für Stein, Schere oder Papier (z.B. "**Symbol.STEIN**"). 

Starte nun die Main-Methode. Was siehst du?

Erstelle nun einen zweiten Spieler derselben Klasse und speichere ihn in einer Variablen. Tipp: Nimm eine andere Spielernummer! Lasse auch den zweiten Spieler ein Symbol zurückgeben und gib dieses auf der Kommandozeile aus.