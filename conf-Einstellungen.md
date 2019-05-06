# Mögliche Einstellungen für Konfigurations (`.conf`)-Dateien

---
1. [Schnellstarter](#Schnellstarter)
2. [Die Optionen im Detail](#options)
    -  [Operation](#operations)
    -  [Wichtige Einstellungen](#impset)
---

## Allgemeines

Die mit Abstand wichtigste Einstellung trägt den schmucken Namen `operation` und gibt an, was genau Jake nun eigentlich mit den Daten die man im Entgegenwirft anstellen soll. Im Gegensatz zur Interpretation durch die Kommandozeile setzt Jake bei der Angabe einer Datei die auf `.tex` endet die Operation nicht automatisch auf `file_compile`! Es ist generell eine gute Praxis alle gewünschten Eigenschaften in einer Konfigurationsdatei anzugeben und nicht einfach nur auf Default-Werte zu vertrauen.

### Schnellstarter

Bevor dich die lange und ausführliche Erklärung erschlägt, hier eine einfache, praktische Konfigurationsdatei die bereits einige wichtige Funktionen einführt:
```INI
! Ich bin ein Kommentar !

operation = file_compile    ! Operation: Kompiliere Datei in file            !
file      = Dokument.tex    ! Die Datei die es zu kompilieren gilt           !

lilly-show-boxmode = false  ! Der Name der Boxen soll nicht angezeigt werden !
lilly-nameprefix = WAFFEL-  ! Namensbezeichner vor der PDF                   !

lilly-vorlesung = ANA1      ! Es handelt sich um ein Dokument für Analysis 1 !
lilly-semester  = 2         ! ANA1 wird von Lilly im 2. Semester gehandelt   !
```

Gespeichert im aktuellen Verzeichnis als zum Beispiel `waffel.conf` kann durch den Befehl: `lilly_jake waffel.conf` die Datei geladen und Jake dementsprechend dazu veranlasst werden ein Makefile für `Dokument.tex` zu erstellen.

#### Mimimi es geht nichts!

<details>
  <summary>Du hast das Limit an Konfigurationsaufrufen erreicht! Mehr erscheint wirklich nicht sinnvoll!</summary>
  <p> A:&emsp; Dieser Fehler besagt, dass du vermutlich die Option "operation" nicht angibst (was Jake dazu verleitet endlos in der config-Hölle zu schmoren), oder dass du durch ein rekursives aufrufen von Konfigurationsaufrufen die maximale Tiefe erreicht hast. Aus Das-Macht-Sinn-Gründen wurde die maximale Tiefe an auf derart ausgeführten Aufrufen auf 5 beschränkt.</p>
</details>

<a name="options"></a>

## Die Optionen im Detail

<a name="operations"></a>

### Der Kern: Operation

Alle gültigen Operationen sind im folgenden aufgelistet. Sie werden zudem durch den Befehl `lilly_jake help` ausgegeben und kurz erklärt. Der aktuelle Standartwert (`help`) ist Kursiv vermerkt. 

| Bezeichner | Erklärung |
| --- | --- |
| *`help`*       | Zeigt die entsprechende Hilfe für Jake an.           |
| `dump`         | Zeigt alle settings und ihre Werte an                |
| `file_compile` | Erstellt ein makefile für [settings["file"]](#file)  |
| `install`      | Versucht LILLY zu installieren                       |
| `tokentest`    | Testet den Tokenizer auf seine Funktionalität        |
| `config`       | Lädt die Einstellungen aus der Datei 'file'          |
| `get`          | Sucht nach Pattern in [settings["what"]](#what)      |
| `update`       | Versucht Lilly & Jake zu aktualisieren               |

<a name="impset"></a>

### Wichtige Einstellungen

| Bezeichner | Standart | Typ     | Erklärung |
| --- | --- | --- | --- |
| <a name="file"></a>`file`     | none.tex | Text    | Beschreibt die Datei die bearbeitet werden soll  |
| `debug`    | false    | Boolean | Zusätzliche Debuginformationen ausgeben          |
| `path`     | ./       | Pfad    | Zum Beispiel: Pfad zu LILLY                      |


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

### Spezifische

<a name="what"></a>

| Bezeichner | Standart | Typ     | Erklärung |
| --- | --- | --- | --- |
| `what`     | \\\\LILLYcommand | Text | Spezifikator, um was gehts?
