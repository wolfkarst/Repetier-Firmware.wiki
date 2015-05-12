# Zweck:
Wenn bei sich der Extruder bei Pause vom Objekt entfernt, oder nach dem Continue wieder zurückkehrt, dann ist die Z-Achse noch in Bewegung oder hat die Bewegung abgeschlossen, bevor die XY-Achsen soweit sind. In der Folge gibt es hässliche Streifen auf dem Objekt. Mit dieser Änderung wird erst das Heatbed nach unten gefahren( Auch bei einfacher Pause), dann erst XY-Bewegung gemacht... Nach Continue in umgekehrter Reihenfolge.

# Betreffende Commits im Branch WKD:
- [Änderung Reihenfolge bei Pause](https://github.com/wolfkarst/Repetier-Firmware/commit/99f8cd8a9d57442600fbe6c728592b5f8332d157)