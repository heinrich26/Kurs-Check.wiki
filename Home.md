## Willkommen im **Kurs-Check** Wiki!

[![Gradle Package](https://github.com/heinrich26/Kurs-Check/actions/workflows/gradle-build.yml/badge.svg)](https://github.com/heinrich26/Kurs-Check/actions/workflows/gradle-build.yml)

**Kurs-Check** ist eine App, um die Kurswahl an Berliner Schulen zu erleichtern, ohne auf proprietäre Infrastruktur oder Enterprise Software zu setzen, ganz nach dem Motto:

> Von Schülern für Schüler

Sie ist das Ergebnis des Softwareprojekts im Informatik LK 21-23 am Willi-Graf-Gymnasium.


## Über **Kurs-Check**

Folgende Aspekte waren uns besonders wichtig:
- Konfigurabilität der Wahlmöglichkeiten ohne Code-Änderung/Programmaktualisierung
- ein anpassbares System vom Regeln, dass den Vorgaben der _VO-GO_ gerecht wird
- *idiotensichere* Eingabe – ungültige Eingaben sollten unmöglich sein
- Umwandlung in ein für PäKos nützliches Format: `csv` & `LUSD-PDF`
- Nutzerfreundlichkeit und Übersichtlichkeit – Nutzer soll sich nicht mit Vorschriften beschäftigen müssen
- Cross-Compilation für Windows, MacOS und Linux


## Installation

### Windows

1. `Kurs-Check-SuS-*.msi` herunterladen.
2. Installer ausführen
    - Eine Warnung mit "Der Computer wurde durch Windows geschützt" sollte sich öffnen.
    - Klicke auf **<u>Weitere Informationen</u>**.
    - Klicke **<u>Trotzdem ausführen</u>**.
    - Fahre mit der Installation durch den Installer fort...
3. _**Kurs-Check**_ sollte jetzt im Startmenü zu finden sein!


### MacOS

1. `Kurs-Check-SuS-*.pkg` herunterladen.
2. In `Finder > Downloads` den Installer [rechtsklicken / `Cmd` halten und anklicken] und auf `Öffnen` drücken!<br>Ein Dialog sollte erscheinen, dass die Anwendung nicht sicher bzw. verifiziert ist.
3. Folge den weiteren Anweisungen um die App zu öffnen und zu installieren.
4. _**Kurs-Check**_ sollte jetzt im Menü zu finden sein!


### Linus

- cringe, wer nicht selbst kompiliert (`./gradlew :app:run`, oder für einen Installer: `./gradlew :app:jpackage` [outputs in `out/executable/basic`])