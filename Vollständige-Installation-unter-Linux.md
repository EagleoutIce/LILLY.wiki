### Voraussetzungen
Notwendige Pakete: `make, texlive-full`. Letzeres erfragt Jake bei der Installation!

### Repository klonen
`git clone git@github.com:EagleoutIce/LILLY.git && cd LILLY`

### Jake kompilieren
`cd Jake/source/ && make`

### Lilly installieren
`lilly_jake -lilly-path: /absoluter/pfad/LILLY/Lilly install -debug`

### Lilly aktualisieren
Das Repository aktualisieren, Jake kompilieren und Lilly installieren mit: `lilly_jake update`

### User-spezifische `conf`-Datei laden
`lilly_jake update -path: ~/.lilly/user.conf`