# wahl-merger

Mit dem `wahl-merger` können die Kurswahlen zusammengefügt werden. Der Wahl-Merger ist eine Konsolenanwendung und **nur** Teil der `full`-Version von Kurs-Check.

Nach der Installation sollte das Skript im Terminal als `wahl-merger` verfügbar sein (manchmal ist ein Neustart erforderlich).

## Verwendung

Am einfachsten ist die Verwendung mit der *Graphischen Oberfläche*. Dazu führt man in einem Terminal aka. Befehlszeile aka. Eingabeaufforderung (cmd/bash/...)
```cmd
wahl-merger <schulId.json> --gui
```
aus. Für `<schulId.json>` kann in Kombination mit `--gui` eine beliebige Zeichenkette angegeben werden. Das Argument wird nicht verwendet.
Es öffnet sich ein Fenster in dem zunächst die Schule ausgewählt wird. Danach wird man durch die Auswahl der Ordner und Kurswahldateien geführt.
Auf macOS sollte sich im Startmenü eine 2. Verknüpfung – `wahl-merger` – finden. Dies öffnet die gleiche Oberfläche.

## Verwendung mit der Befehlszeile

`wahl-merger` ist ursprünglich als CLI (Command-Line-Interface) konzipiert worden und kann entsprechend als solches genutzt werden. Die Verwendung (Hilfe) kann über 
```cmd
wahl-merger --help
```
ausgegeben werden.

## Windows Paket GUID
Kurs-Check benutzt die GUID: `928348ff-a1f1-4e0d-881c-11256e369b08`