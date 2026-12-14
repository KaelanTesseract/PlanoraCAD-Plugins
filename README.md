# PlanoraCAD-Plugins

Der Plug-in-Katalog für [PlanoraCAD](https://github.com/KaelanTesseract/PlanoraCAD).

PlanoraCAD liest die Datei `katalog.json` aus dem **neuesten Release** dieses Repos und zeigt die Plug-ins darin zum Installieren an. Jedes Plug-in liegt in einem eigenen Repo und bringt dort seine Releases mit.

## Neue Katalog-Version veröffentlichen

1. `katalog.json` ändern und committen.
2. Ein neues Release anlegen (kein Entwurf, keine Vorabversion) und `katalog.json` sowie die Symbole als Dateien anhängen.

Regeln:

- `katalog.json` höchstens 1 MiB.
- Symbole nur als PNG, höchstens 256×256 Pixel und 256 KiB, empfohlen 64×64 oder 128×128, höchstens 100 Symbole.
- Kategorien: `elektronik`, `import-export`, `werkzeuge`, `beispiele`. Andere landen unter „Sonstiges“.
- Die `id` muss mit der `id` in der `plugin.toml` des Plug-ins übereinstimmen und darf sich nie ändern.
- Hier stehen nur Plug-ins von Dennis Guse.

## Plug-ins

| Plug-in | Repo |
|---|---|
| Beispiel-Hallo | [PlanoraCAD-Plugin-Hallo](https://github.com/KaelanTesseract/PlanoraCAD-Plugin-Hallo) |
| Gridfinity | [PlanoraCAD-Plugin-Gridfinity](https://github.com/KaelanTesseract/PlanoraCAD-Plugin-Gridfinity) |
