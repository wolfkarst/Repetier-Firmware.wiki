# Zweck:
Normalerweise gibt es zwei Grundpositionen die der RF1000 per Menüauswahl anfahren kann: Home (X=Y=Z=0) und Output Object (X=Y=0,Z=200). Im Täglichen Betrieb wird jedoch öfters auch noch eine Dritte Position benötigt, an der man Wartungsarbeiten wie Düsenwechsel/Reinigung oder Einstellung des Basis-Abstandes der Düse zum Druckbett vornehmen kann. Aus diesem Grund wird mit diesem Commit das bislang ungenutze Feature Park-Position aktiviert und auf die mitte des Druckbettes eingestellt. (X=125,Y=140,Z=200)

# Betreffende Commits im Branch WKD:
- [Feature Parkposition in Mitte des Heatbeds aktiviert.](https://github.com/wolfkarst/Repetier-Firmware/commit/41d4ac940b85fce69774d408cd6fd01dba8432da)
- [Changelogtext aktualisiert](https://github.com/wolfkarst/Repetier-Firmware/commit/86bda25a9599b895a8c740de18db936ea967e9d4)