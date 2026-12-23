# Persönliche Website

Gebaut mit Jekyll, gehostet auf GitHub Pages.

## Veröffentlichen
1. Auf GitHub ein öffentliches Repository `BENUTZERNAME.github.io` anlegen.
2. Alle Dateien samt Ordnern `_layouts`, `_includes` und `assets` hochladen.
3. Unter **Settings → Pages** wählen: *Deploy from a branch*, `main`, `/ (root)`.
4. Nach wenigen Minuten ist die Seite unter `https://BENUTZERNAME.github.io` erreichbar.

## Anpassen
- Name und Menü: `_config.yml`
- Inhalte: die `.md`-Dateien
- Bilder: in `assets/img/<seite>/` ablegen, sie erscheinen automatisch
- Farben: oben in `assets/style.css`

## Neue Unterseite
Eine `.md`-Datei mit `title` und `permalink` anlegen und in `_config.yml` unter `navigation` eintragen.
