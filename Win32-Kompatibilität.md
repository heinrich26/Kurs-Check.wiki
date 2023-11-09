Um für 32bit zu bauen, muss eine 32bit-JDK verwendet werden und in `merger/res/main.wxs` der Wert von `<Package Platform="x64" />` auf `"x86"` geändert werden. Das beeinflusst nur die `full`-Version.

## TODO

- Automatisieren und in den Workflow einbinden
- Auch für die normale Version umsetzen