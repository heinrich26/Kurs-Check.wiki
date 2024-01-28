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
2. 

# Anpassen der Konfiguration

## Versionierung

Wie bereits in der Schulliste aufgetaucht, besitzt jede _Config_ eine `"jsonVersion": <major.minor>`. Diese dient dazu, Kompatibilität zwischen Wahldaten und Konfigurationsdaten zu gewährleisten. **Kurs-Check** wird sich weigern, Dateien zu laden, welche eine andere `major`-Version als die Konfiguration haben und den Nutzer warnen, sollte sich die `minor`-Version geändert haben.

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



# Behind the Scenes

Kurs-Check lädt beim Start die [Liste der Schulen](https://github.com/heinrich26/Kurs-Check/blob/data/per-school-settings.json) aus diesem Repository. Daraus werden die verfügbaren Schulen abgeleitet, welche dann aus dem `schools`-Directory des selben _Branch's_ geladen werden können.
Damit das Programm ohne Internet nicht komplett nutzlos ist, werden alle Konfigurationen bei der Installation mitgeliefert.