# Quizmaster

Ein kleines Quiz für die Konsole: Das Programm stellt Fragen mit mehreren Antwortmöglichkeiten und zählt die richtigen Antworten.

Dieses Repository ist das Semesterprojekt in Konfigurationsmanagement. Es dient dazu, den Umgang mit Git und GitHub zu üben: Fork, Clone, Branches, Commits, Issues und Pull Requests.

## Aufbau

| Datei | Inhalt |
| --- | --- |
| `src/main/java/Main.java` | Startpunkt: erstellt das Quiz, stellt die Fragen, zählt die Punkte |
| `src/main/java/Quiz.java` | Ein Quiz mit Titel und einer Liste von Fragen |
| `src/main/java/Question.java` | Eine Frage mit Antwortmöglichkeiten und der richtigen Antwort |
| `ISSUES.md` | Aufgaben für die Weiterentwicklung |
| `build.gradle` | Build-Konfiguration für Gradle |

## Weiterentwickeln

Die offenen Aufgaben stehen in [ISSUES.md](ISSUES.md).


## Starten in IntelliJ

1. IntelliJ IDEA öffnen und *File → Open* wählen.
2. Den Ordner `quizmaster` auswählen und *Select Folder* klicken.
3. Bei der Frage "Trust Project?" auf *Trust Project* klicken.
4. Warten, bis Gradle fertig synchronisiert hat (Fortschrittsbalken unten rechts).
5. `src/main/java/Main.java` öffnen.
6. Auf den grünen Play-Pfeil neben `main` klicken und *Run 'Main'* wählen.
7. Das Quiz läuft unten im Run-Fenster. Antworten werden als Zahl eingegeben.