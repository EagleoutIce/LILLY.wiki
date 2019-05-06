# Mögliche Einstellungen für `.conf`-Dateien

### Allgemein

```
operation               Beschreibt was getan werden soll
    *default: "help"
    help                Zeigt diese Hilfe an
    dump                Zeigt alle settings und ihre Werte an
    file_compile        Erstellt ein makefile für settings["file"]
    install             Versucht LILLY zu installieren
    tokentest           Testet den Tokenizer auf seine Funktionalität
    config              Lädt die Einstellungen aus der Datei 'file'
    get                 Sucht nach Pattern in settings["what"]
    update              Versucht Lilly & Jake zu aktualisieren
  
file                    Beschreibt die *.tex-Datei die bearbeitet werden soll
    *default: "none.tex"

debug                   Zusätzliche Debuginformationen ausgeben
    *default: "false"
    true/false          Debugmodus

path                    Zum Beispiel: Pfad zu LILLY
    *default: "./"

what                    Spezifikator, um was gehts?
    *default: "(\\LILLYcommand)"

```

### Installation

```
install-path            Installationsverzeichnis von LILLY
    *default: "${HOME}/texmf"

lilly-path              Pfad zur Lilly.cls
```

### Makefile (erstellen)

```
mk-name                 Name des Makefiles
    *default: "Makefile"

mk-path                 Pfad zur Erstellung des Makefiles
    *default: "./"
```

### Makefile Regeln

```
jobcount                Anzahl an Jobs für multithreaded-Kompilieren
    *default: "2"
```

### Gepard

```
gepardrule-path         Konfigurationsdatei für Gepad
    *default: ""
```

### Lilly Konfiguration

```
lilly-out               Ausgabeordner der *.pdf-Datei
    *default: "./$(BASENAME)-OUT/"

lilly-in                Eingabeordner der *.tex-Datei
    *default: "./"

lilly-nameprefix        Namenspräfix der *.pdf-Datei

lilly-boxes             Welche Boxmodi sollen unterstützt werden?
    *default: "DEFAULT"

lilly-modes             Welche Kompiliermodi sollen unterstützt werden?
    *default: "default print"

lilly-complete          Sollen vollständige Kompiliermodi angeboten werden
    *default: "false"

lilly-complete-name     Wie sollen die vollständigen Versionen genannt werden?
    *default: "COMPLETE-"

lilly-print-name        Wie soll die Druck Version genannt werden?
    *default: "PRINT-"

lilly-cleans            Welche Dateiendungen liegen auf der Abschuss- (/clean-)liste?
    *default: "log aux out ind bbl blg lof lot toc idx acn acr alg glg glo gls fls fdb_latexmk auxlock SATZE ZSM UB TOP listing upa ilg TOPIC DEFS"

lilly-compiletimes      Wie oft soll kompiliert werden?
    *default: "3"

lilly-autoclean         Soll automatisch aufgeräumt werden?
    *default: "true"

lilly-show-boxname      Sollen Boxnamen hinzugefügt werden?
    *default: "true"
```

### Spezifische Lilly Einstellungen

```
lilly-vorlesung         Um was für eine Vorlesung handelt es sich?
    *default: "LAII"

lilly-n                 Um das wievielte Übungsblatt handelt es sich?
    *default: "42"

lilly-semester          Das wievielte Semester ist es?
    *default: "1"

lilly-external          Soll versucht werden tikzternal auszulagern?
    *default: "false"

lilly-layout-loader     Ladepfad für Layouts (Typ)
    *default: ""

lilly-author            Autor Name
    *default: "Florian Sihler"

lilly-author-mail       Author Email
    *default: "florian.sihler@web.de"

lilly-signatur-farbe    Farbe, die in in Lilly Dokumenten per Hcolor (und HBcolor) als Highlighting-Farbe definiert wird
    *default: "Leaf"
```
