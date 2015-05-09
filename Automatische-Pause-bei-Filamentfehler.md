# Zweck:
Wenn während des Druckes das Filament bricht oder die Düse verstopft, ist meistens der gesamte Druck nicht mehr verwendbar. Insbesondere bei größeren Objekten ist dieses sehr ärgerlich, wenn es kurz vor Ende passiert.
Mit der Aktivierung der Drucküberwachung in der Firmware werden diese Fälle erkannt und die Pause aktiviert, wodurch der Bediener sich um das Problem kümmern kann, ohne den Druck abbrechen zu müssen. Des weiteren wurde ein Dauerpiepsen und eine entsprechende Fehlermeldung ins Display integriert um den Benutzer zu alarmieren.

# Einstellungen:
Für eine 0,5mm-Düse mit 3mm-Filament hat sich folgende Einstellung bei mir bewährt: Minimaler Druck: 200 (Unterschreitung bedeutet meistens ein Filamentbruch, etc.) Maximaler Druck: 6000 (Bei Überschreitung ist die Düse bereits teilverstopft, Temperatur stimmt nicht, etc.)
Für eine 0,3mm-Düse mit 1,75mm-Filament hat sich folgende Einstellung bei mir bewährt: Minimaler Druck: 100 Maximaler Druck: 3000
Die Persönliche Einstellung kann in Configuration.h mit den Parametern EMERGENCY_PAUSE_DIGITS_MIN und EMERGENCY_PAUSE_DIGITS_MAX gemacht werden.

# Betreffende Commits im Branch WKD:
- [Feature Autopause bei Druck < 200 (Filamentbruch) oder > 5000 (Duese verstopft) aktiviert.](https://github.com/wolfkarst/Repetier-Firmware/commit/edbbe1eb40f7861f14defad7be3e8500a7193465)
- [Parameteranpassung auf Druck 6000 für Düse verstopft.](https://github.com/wolfkarst/Repetier-Firmware/commit/543207966e2d8d690b220f2f247d718f1841da62)
- [Wenn Sich der Drucker in der Notfall-Pause befindet, dann wiederholtes Piepsen](https://github.com/wolfkarst/Repetier-Firmware/commit/eeae211b2c0aa7396f82eb3bd94906f1578a3701)
- [Verbesserung Pause-Beep nun nur noch bei Notpause](https://github.com/wolfkarst/Repetier-Firmware/commit/60807f578c9f6ecb8456c16360cce1b57af70fa4)
- [Parameter zurückgesetzt, da nicht mehr so nötig](https://github.com/wolfkarst/Repetier-Firmware/commit/c0d78f7c51a61cd2b83c2afc792a18b529e9f461)
- [Bei Autopause: Anzeige Meldung im Display "Check Filament/Nozzle" statt dem üblichen "Paused"](https://github.com/wolfkarst/Repetier-Firmware/commit/001cf994126231df48b8bb3463222f4d1085a816)
- [Dauer-Beep bei Auto-Pause wird nach der Betätigung von den Extrudertasten am Display abgeschaltet.](https://github.com/wolfkarst/Repetier-Firmware/commit/d09410e1779f35659c7ecb19145bf7e23e27193b)