# Hinzufügen einer neuen Schule

1. Damit Kurs-Check eine Konfiguration laden kann, muss sie in der [Liste der Schulen](https://github.com/heinrich26/Kurs-Check/blob/data/per-school-settings.json) definiert werden. Dazu fügt man einen neuen Eintrag mit dem Namen der später zu verwendenden Konfigurationsdatei hinzu:
```json
{
	"name": "<Schulname>",
	"adresse": "<Adresse>",
	"x": 52.43468,
	"y": 13.32097,
	"config": "<name>.json",
	"version": "1.0"
}
```
2. Danach erstellst du eine neue Konfiguration im `schools`-Directory dieses [Repositories](https://github.com/heinrich26/Kurs-Check/tree/data/schools). Du kannst die Konfiguration einer anderen Schule kopieren und erstmal mit dem oben gewählten Namen hochladen, um zu sehen ob es funktioniert hat. Später kann die Konfiguration einfach nach Bedarf weiter angepasst werden.

# Anpassen der Konfiguration

## Versionierung

Wie bereits in der Schulliste aufgetaucht, besitzt jede _Config_ eine `"jsonVersion": <major.minor>`. Diese dient dazu, Kompatibilität zwischen Wahldaten und Konfigurationsdaten zu gewährleisten. **Kurs-Check** wird sich weigern, Dateien zu laden, welche eine andere `major`-Version als die Konfiguration haben und den Nutzer warnen, sollte sich die `minor`-Version geändert haben. Die Version muss sowohl in der **Schulliste** als auch der **schuleigenen Konfiguration** angepasst werden.

Mache ich eine gravierende Änderung, beispielsweise eine Entfernung von Kursen oder füge neue Regeln hinzu, ist es Ratsam die `major`-Zahl zu erhöhen. 

Bei kleineren und/oder rückwärtskompatiblen Änderungen kann die `minor`-Zahl inkrementiert werden.

## Die Config

Die Konfiguration besteht grundsätzlich aus 3-4 großen Teilen:
1. Fächer
2. Regeln
3. Wahlzeilen
4. Weitere Werte zum Anpassen des Verhaltens

Eine schöne Übersicht des Formats kann [hier](https://json-schema.app/view/%23?url=https%3A%2F%2Fraw.githubusercontent.com%2Fheinrich26%2FKurs-Check%2Fmaster%2Fres%2Fschema.json) angesehen werden. Manche Properties werden auf der Seite nicht ganz vollständig dargestellt, in diesem Falle ist es Ratsam das [Schema](https://github.com/heinrich26/Kurs-Check/blob/master/res/schema.json) selbst, oder die Beispiele/[Configs anderer Schulen](https://github.com/heinrich26/Kurs-Check/tree/data/schools) zu betrachten.


# Tipps und Tricks

## Eine Wahlzeile weiter spezifizieren/einschränken

> Vielleicht hast du überlegt neue Wahlzeilen hinzuzufügen, um ein von den Zeilen aus den AV-Prüfungen abweichendes Verhalten zu erzielen. Doch in der Config muss einer Wahlzeile eine Eindeutige Nummer haben - das würde bedeuten man müsse von der ursprünglichen Nummer abweichen, was man (vielleicht) nicht möchte.

Dafür gibt es eine Lösung: Die Nummer der Zeilen wird beim Export **als der Rest einer Division durch 512** ausgegeben. Das bedeutet, man kann Zeile 4 auch durch Zeile 516, 1028, ... beschreiben.

## Einen Kurs nicht als Prüfungsfach 1-4 wählbar machen

`brauchtWPF: true` setzen, auch wenn es kein WPF ist. Der Trick funktioniert offensichtlich nicht für Fächer die als WPF angeboten werden, dann muss Aufgabenfeld -1 oder eine Anpassung der Wahlzeilen vorgenommen werden.

## Automatisches Ausblenden von Kursen mit `KonfliktRegel` verhindern

Wird ein Kurs, welcher Teil einer (Toplevel-)`KonfliktRegel` ist als Prüfungsfach gewählt, werden alle weiteren Kurse aus der Regel ausgeblendet (weil Sie nicht mehr wählbar sind).
Ist dieses Verhalten nicht gewünscht, kann die `KonfliktRegel` 2-fach in `NotRegel` ge-wrappt werden. Das System "findet" die Regel dann beim Ausblenden nicht mehr, das restliche Verhalten bleibt erhalten.

# Behind the Scenes

Kurs-Check lädt beim Start die [Liste der Schulen](https://github.com/heinrich26/Kurs-Check/blob/data/per-school-settings.json) aus diesem Repository. Daraus werden die verfügbaren Schulen abgeleitet, welche dann aus dem `schools`-Directory des selben _Branch's_ geladen werden können.
Damit das Programm ohne Internet nicht komplett nutzlos ist, werden alle Konfigurationen bei der Installation mitgeliefert.