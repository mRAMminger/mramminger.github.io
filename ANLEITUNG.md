# Val Thorens 3D-Pistenplan – Web-App fürs iPhone

Der Ordner ist eine fertige Web-App. Sie muss einmal ins Internet (https). Danach kann man sie auf jedem iPhone oder Android-Handy zum Home-Bildschirm hinzufügen. Sie läuft dann im Vollbild, mit GPS und auch ohne Netz.

## 1. Hochladen auf GitHub Pages (kostenlos, einmalig ca. 10 Minuten)

1. Auf github.com ein kostenloses Konto anlegen (falls noch keins da ist).
2. Oben rechts **+ → New repository**. Als Name z. B. `vt-pistenplan` eintragen, **Public** wählen und auf **Create repository** klicken.
3. Auf der leeren Repo-Seite auf **uploading an existing file** klicken.
4. Den **Inhalt** dieses Ordners hineinziehen, also `index.html`, `sw.js`, `manifest.webmanifest` sowie die Ordner `vendor` und `icons`. Nicht den Ordner selbst hineinziehen. Danach **Commit changes** klicken.
5. **Settings → Pages** öffnen. Bei *Branch* `main` und `/ (root)` wählen und auf **Save** klicken.
6. Nach 1–2 Minuten ist die App erreichbar unter:
   `https://DEIN-GITHUB-NAME.github.io/vt-pistenplan/`

*Alternative:* app.netlify.com/drop. Dort den ganzen Ordner hineinziehen, und man bekommt sofort einen Link. Am besten mit einem kostenlosen Konto anmelden, damit die Seite dauerhaft bleibt.

## 2. Auf dem iPhone installieren

1. Den Link in **Safari** öffnen und warten, bis die 3D-Karte vollständig da ist.
2. Unten auf **Teilen** (Quadrat mit Pfeil) tippen, dann **Zum Home-Bildschirm** und **Hinzufügen**.
3. Die App **einmal über das neue Icon öffnen, solange WLAN da ist**. Erst dann ist sie offline gespeichert, denn die Home-Bildschirm-App hat auf dem iPhone einen eigenen Speicher, getrennt von Safari.
4. Die Standortabfrage mit **Erlauben** bestätigen.
   Falls GPS nicht geht: **Einstellungen → Datenschutz & Sicherheit → Ortungsdienste** öffnen. Ortungsdienste müssen an sein. Dann unter **Safari-Websites** „Beim Verwenden der App“ wählen und **Genauer Standort** einschalten.

## Gut zu wissen

- GPS läuft nur, solange die App offen und der Bildschirm an ist, genau wie bei der Android-App.
- Der Pisten-Fortschritt wird pro Gerät gespeichert. Die Safari-Version und die Home-Bildschirm-Version zählen getrennt.
- **Neue Version veröffentlichen:** Im Repo nur `index.html` durch die neue Datei ersetzen. Wichtig ist, dass die neue Datei dieselben `<head>`-Zeilen hat wie diese hier (lokale `vendor`-Dateien statt CDN). Beim nächsten Öffnen mit Netz holt sich die App die neue Version automatisch.
- Die Datei direkt aus WhatsApp oder der Dateien-App zu öffnen funktioniert auf dem iPhone nicht. Es geht nur über den Link.
