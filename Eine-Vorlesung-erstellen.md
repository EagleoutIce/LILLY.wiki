# Wie man sein eigenes Vorlesungssüppchen kocht

---
1. [Disclaimer](#disc)
2. [Dateien](#files)
    -  [Vorlesungsconfig](#vlconf)
    -  [Generelle Konfiguration](#genconf)
3. [Ein Titelbild erstellen](#timg)
4. [Weitere Informationen](#finf)
---

## Disclaimer <a name="disc"></a>

Aktuell kann jake Daten noch nicht wirklich dynamisch laden. Es ist zwar möglich Quellpfade zu ändern,
allerdings würde das bedeuten die komplette Ordnerstruktur zu reproduzieren und die notwendingen Standarts selbst zur Verfügung stellen zu müssen. Deswegen wird die Vorlesung direkt in Lilly integriert - Jaiks - 

## Dateien <a name="files"></a>

### Struktur

Die Struktur eines Semesters unter `Lilly/source/Data/Semester` verpflichtet (Beispielsweise für Semester 1):

- 1 [`Semester=1`]
    - Definitions
        - [\<Vorlesungsdefinitionen\>](#vlconf) wie [`Vorlesung=EIDI`]:
            - EIDI.tex [\<-]
            - FG.tex
            - ...
        - [GENERAL.tex](#genconf) [Wird immer geladen]
    - Graphics
        - [\<Titelbildgrafiken\>](#timg) über `Vorlesung`
            - titleimage\<VORLESUNG\>.pdf
            - titleimage\<VORLESUNG\>.tex
            - makefile [für alle Vorlesungen in Semester]
    - [Andere Ordner sind optional, möglich, aber sie werden nicht benutzt.]
    - Readme [Erklärt die Vorlesungen]
          

### Vorlesungsconfig <a name="vlconf"></a>
Jede Vorlesung hat eine Konfigurationsdatei. Die Standart Konfigurationen befinden sich unter: `Lilly/source/Data/Semester`. Das Semester-System ist an sich veraltet und stammt noch aus `eagleStudiPackage` Zeiten (melancholisches Seufzt). 

Alle Definitionen sollten mithilfe von `\providecommand` getätigt werden, außer es wird anderes empfohlen oder es ist unumgänglich. 

| Wichtig |
| --- |
Leider kann eine Vorlesungsdefinition keine weiteren Pakete einbinden (Stand: `Jake 1.0.9-development -- Selbst ist der Selbige`) allerdings ist es durchaus möglich mithilfe von `\input` weitere Datenpakete zu laden (Beispiel: Siehe EIDI-Definition [`\input{\LILLYxPATHxDATA/Semester/1/EIDI/HeapNStack}`])



#### Soll

Die Datei soll folgende Befehle enthalten:

| Befehl | Erklärung | Beispiel | Notiz |
| --- | --- | --- | --: |
| `TITLE` | Name der Vorlesungsreihe | Grundlagen der Schäferzucht |
| `PROFESSOR` | Name des Dozenten |  Dr. Dööst |
| `UEBUNGSLEITER` | Name des Übungsleiters | Max Mustermän | Kein Mimimi |
| `TUTOR` | Name des Tutors | Herr Subertuter | Kein Mimimi |
| `SUBTITLE` | Untertitel | `\PROFESSOR` | Default |
| `FULLTITLE` | Titel für die Titelseite | ` \TITLE \\\fontsize{18pt}{16pt}\selectfont{\SUBTITLE} ` | Default |
| `UEBUNGSHEADER` | Kopfzeile eines Übungsblatts | `\TITLE\\Übungsblatt \LILLY@n ` | Default |
| `VORLESUNG` | Vorlesungs-Schriftzug | `{ \bfseries Roffledoffel }` | Default, `LILLYcommand` |

Mit `Jake 1.0.9-development -- Selbst ist der Selbige` sind diese Befehle nichtmehr alle verpflichtend und die letzten 4 (`SUBTITLE`, `FULLTITLE`, `UEBUNGSHEADER`, `VORLESUNG`) erhalten Standart-Werte (sind angegeben).
Weiter sind `UEBUNGSLEITER` und `TUTOR` erst dann verpflichtend wenn sie gebraucht werden und `LILLY` weint nicht direkt wenn sie nicht da sind.

#### Kann
Grundlegend können alle Befehle definiert werden.  Folgende erhalten allerdings noch eine besondere Bedeutung je nach Nutzung:

| Befehl | Erklärung | Beispiel | Notiz |
| --- | --- | --- | --: |
| `POLITEINTRO` | Einleitung für Zusammenfassungen | Offensichtlich erhebt dieses Dokument keinen Anspruch[...] |
| `LILLYxTITLExOffset` | Setzt das Horizontale Titelbildoffset bei der Zusammenfassung im Falle einer abweichenden Größe | 11.6cm | Sollte TeX-Länge werden |

Im Folgenden einfach noch exemplarisch weitere Befehle mit Erklärung:

```TeX
%% Definitionsnummerierung an Sektionen binden:
\providecommand{\LILLYxBOXxDefinitionxLock}{section}

%% Satznummerierung an Sektionen binden:
\providecommand{\LILLYxBOXxSatzxLock}{section}

%% Bemerkungen sollen keine Box besitzen: 
\providecommand{\LILLYxBOXxBemerkungxBox}{FALSE}
%% Beweise sollen keine Box besitzen:
\providecommand{\LILLYxBOXxBeweisxBox}{FALSE}

%% Auf Übungsblättern soll kein Tutorheader angezeigt werden
%% Dies empfiehlt sich für Übungsblätter mit Onlineabgabe
%% Wenn sie gedruckt werden sollen, dann: TRUE
\providecommand{\LILLYxUBxSHOWTUTOR}{FALSE}
```

#### Philosopher

Um die Titelbild-Signatur anzupassen gibt es zwei weitere Einstellungen die von
Relevanz sind und komplett unabhängig voneinander gesetzt werden können, aber natürlich nicht sollen:

| Befehl | Erklärung | Beispiel | Notiz |
| --- | --- | --- | --: |
| `LILLYxFACULTY` | Fakultäts-Logo | `LILLYxFACULTYxMATHE` | Auch eigene Definition möglich |
| `LILLYxFACULTYxCOLOR` | Fakultäts-Farbe|  `FacultyMathexColor` | Jede Farbe möglich |

Gültige Fakultätsbezeichner sind: 
 
 - Mathematik: `LILLYxFACULTYxMATHE`
 - Praktische Informatik:  `LILLYxFACULTYxPRAKTISCHEINFORMATIK`
 - Theoretische Informatik: `LILLYxFACULTYxTHEORETISCHEINFORMATIK`
 - Technische Informatik: `LILLYxFACULTYxTECHNISCHEINFORMATIK`

Entsprechend gültige Farben sind: 

 - Mathematik: `FacultyMathexColor`
 - Praktische Informatik:  `FacultyPraktischeInformatikxColor`
 - Theoretische Informatik: `FacultyTheoretischeInformatikxColor`
 - Technische Informatik: `FacultyTechnischeInformatikxColor`

 ##### Eine neue Fakultät einführen

 Dies ist ganz einfach. Eine Farbe lässt sich einfach hinzufügen, indem man einfach eine Definiert. Auch `Azure` wäre eine gültige Fakultätsfarbe. So wird zum Beispiel `FacultyMathexColor` so definiert: 
 ```TeX
 \definecolor{FacultyMathexColor}{RGB}{086,170,028}
 ```

Eine neue Fakultät lässt sich mithilfe von `\LILLYxGENxFACULTY{3}[6]` definieren. Es besitzt die Signatur: 
`\LILLYxGENxFACULTY{Upper-Text}{Symbol}{Farbe-Weiß}[Hintergrundfarbe:][Tikz:][Size:][Fontsize:][Ellipse-Offset:0.1][Upper-offset:0.05]`
Da das echt verwirrend ist, hier beispielhaft die Implementation für Mathe:
```Tex
\DeclareDocumentCommand{\LILLYxFACULTYxMATHE}{ O{MudWhite} O{FacultyMathexColor} O{} }{%
    \LILLYxGENxFACULTY{Mathematik}{$\pi$}{#1}[#2][#3][80pt][\smallNumber][0.125]
}
```
Beispielhafte implementation für die Technische Informatik:
```TeX
\DeclareDocumentCommand{\LILLYxFACULTYxTECHNISCHEINFORMATIK}{ O{MudWhite} O{FacultyTechnischeInformatikxColor} O{} }{%
    \LILLYxGENxFACULTY{Technische Informatik}{\hspace*{-0.025em}\begin{tikzpicture}\filldraw[rounded corners=4pt] (0,0) rectangle ++(1,1);%
        \foreach \y in {1.117,-0.317} {%
            \foreach \x in {0,0.18,...,0.9} {%% 
                \filldraw[rounded corners=0.04] (\x,\y) rectangle ++(0.07,0.2); % TOP/BOT
                \filldraw[rounded corners=0.04] (\y,\x) rectangle ++(0.2,0.07); % LEFT/RIGHT
            }%
        }%
    \end{tikzpicture}}{#1}[#2][#3][50pt][\smallNumber][0.125][0.03]
}
```

### Generelle Konfiguration <a name="genconf"></a>

Die Generelle Konfiguration hat folgende verpflichtende Befehle, die für alle Vorlesungen präsentiert werden müssen (in der Vorlesung aber theoretisch überschrieben werden können):

| Befehl | Erklärung | Beispiel | Notiz |
| --- | --- | --- | --: |
| `LILLYxFlavourText` | Semestergedicht. Grundlegend sollte es von Florian Sihler sein - einfach so aus show-off gründen :P | Und da waren sie wieder und tanzten im Mondlicht,[...] | `LILLYcommand` |

Allerdings können noch weitere Befehle definiert werden, die zum Beispiel Schriftzüge für Vorlesungen zur Verfügung stellen und dann über `\VOLRESUNG`geladen werden.
Beispielhaft wird `gdbs` so definiert:
```TeX
\LILLYcommand{\gdbs}[1][~]{{\bfseries\large\usefont{T1}{qzc}{m}{it}\selectfont Grund\-la\-gen der Be\-triebs\-sys\-tem\-e}#1}
```

## Ein Titelbild erstellen <a name="timg"></a>

Es gibt eigentlich nur einige wenige Anforderungen die ein Titelbild erfüllen muss:

- Name: Der Name *muss* `titleimage<Vorlesung>.pdf` entsprechen.
- Standalone: Ein Titelbild muss völlig unabhängig von Lilly erstellt werden.
- LaTex-Only: Das Titelbild muss komplett in LaTeX erstellt werden. Externe Grafiken werden nicht gestattet.
- Open: Die zugehörige `.tex`-Datei *muss* mitgeliefert werden
- Makefile: Es muss ein Makefile existieren welches alle Titelbilder auf einmal neu generiert, sofern diese geändert wurden.
- Verzeichnis: Derartige Titelbilder dürfen nur im `Graphics`-Ordner eines Semesters liegen.

### Information: <a name="finf"></a>
Der TitlepageProvider an sich gilt als veraltet und wurde komplett von `Philosopher` abgelöst.