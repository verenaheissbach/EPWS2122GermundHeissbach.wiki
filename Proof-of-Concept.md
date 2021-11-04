
# PoC #2: Erste Implementierungen und Installationen am Raspberry Pi

### Beschreibung 
Um den Raspberry Pi für das Projekt nutzen zu können muss dieser in mehreren Schritten für die Arbeit vorbereitet werden (Die Schritte orientieren sich nach folgendem Tutorial: https://tutorials-raspberrypi.de/automatisches-raspberry-pi-gewaechshaus-selber-bauen/).

### Schritte 
* Betriebssystem installieren
* Terminal öffnen
* Packages installieren und alles updaten
* benötigte Bibliotheken installieren (SpiDev, Adafruits)
* Raspberry Pi mit Strom versorgen (per GPIO oder USB Kabel)
* Spannung mittels Multimeter nachmessen
* Belegung der GPIOs, Programmierung der gewünschten Funktionen (Code ->Tutorials, Github)

### Exit Kriterien
Die beschrieben Schritte funktionieren und der Raspberry Pi ist für den weiteren Projekt Verlauf vorbereitet. Die Tests mit dem Multimeter und Jumper Kabel waren erfolgreich.

### Fail Kriterien
* Installationen nicht erfolgreich
* Spannungen nicht messbar
* Probleme bei der Stromversorgung (Im Worst Case kann eine zu hohe Spannung den Raspberry Pi beschädigen)
* Code funktioniert nicht

### Fallbacks
Zurücksetzen des Raspberry Pi‘s, dann eine erneute Durchführung der Schritte, ggf. andere Tutorials, Betriebssysteme und Bibliotheken nutzen und den Code anpassen. Genaue Fehleranalyse.
