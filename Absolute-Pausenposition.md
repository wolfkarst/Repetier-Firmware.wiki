# Zweck:
Die Standard-Firmware fährt beim 2. Pausedruck auf eine Position 5cm rechts und hinter der aktuellen Düsenposition. Dieses kann zwei Probleme bringen: 
- Wenn sich dort bereits Teile des Objektes befinden,werden diese durch die Düse angeschmolzen bzw. dem was aus der Düse tropft tropft auf das Objekt.
- Wenn man z.B. die Düse reinigen/spülen will, ist diese nur schlecht zugänglich.

Aus diesem Grund kann mit der absoluten Position ein Fester Punkt angegeben werden, an dem die Düse während der Pause fahren soll. (Eingestellt: x=50,y=5,z=200) Neben Wartung kann man durch das runterfahren der Z-Achse auch Teile einlegen.

# Einstellungen:
In der Configuration.h lässt sich die Variable DEFAULT_PAUSE_ABSOLUT wie folgt ändern:
- Wert = 0 : Altes Relatives Verhalten für alle Achsen
- Wert = 1 : Absolutes Verhalten für die X- und Y-Achse, die Z-Achse bleibt relativ
- Wert = 2 : Absolutes Verhalten für die X- , Y- und Z-Achse

# Betreffende Commits im Branch WKD:
- [Absolute statt relative Pausenposition in Configuration.h einstellbar](https://github.com/wolfkarst/Repetier-Firmware/commit/fcf3bacecfe4a0a0928ed0611f6c0b8b6ddc8c65)