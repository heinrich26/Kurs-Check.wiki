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


<iframe src="https://json-schema.app/view/%23?url=https%3A%2F%2Fraw.githubusercontent.com%2Fheinrich26%2FKurs-Check%2Fmaster%2Fres%2Fschema.json" title="abc"></iframe>


# Tipps und Tricks

## Eine Wahlzeile weiter spezifizieren/einschränken



# Behind the Scenes

Kurs-Check lädt beim Start die [Liste der Schulen](https://github.com/heinrich26/Kurs-Check/blob/data/per-school-settings.json) aus diesem Repository. Daraus werden die verfügbaren Schulen abgeleitet, welche dann aus dem `schools`-Directory des selben _Branch's_ geladen werden können.
Damit das Programm ohne Internet nicht komplett nutzlos ist, werden alle Konfigurationen bei der Installation mitgeliefert.