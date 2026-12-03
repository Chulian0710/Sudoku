# Sudoku als App für deine Freunde

Dieser Ordner ist eine fertige Web-App (PWA). Einmal online gestellt, öffnen deine Freunde einen Link und legen Sudoku auf den Home-Bildschirm. Danach startet es wie eine normale App: mit eigenem Icon, ohne Browserleiste, auch offline. Ein Claude-Konto brauchen sie dafür nicht.

## 1. Kostenlos online stellen (GitHub Pages, ca. 5 Minuten)

1. Auf github.com ein kostenloses Konto anlegen (falls noch keins da ist).
2. Oben rechts auf **+ → New repository**. Name z. B. `sudoku`, Sichtbarkeit **Public**, dann **Create repository**.
3. Auf **uploading an existing file** (bzw. **Add file → Upload files**) klicken und **alle Dateien aus diesem Ordner** hineinziehen: `index.html`, `puzzles.json`, `manifest.webmanifest`, `sw.js` und die drei `.png`-Icons. Dann **Commit changes**.
4. Im Repository auf **Settings → Pages**. Unter „Build and deployment“: Source **Deploy from a branch**, Branch **main**, Ordner **/ (root)**, dann **Save**.
5. Nach ein bis zwei Minuten läuft die App unter
   `https://DEIN-GITHUB-NAME.github.io/sudoku/`
   Diesen Link schickst du deinen Freunden.

Andere kostenlose Hoster für statische Seiten (z. B. Netlify oder Cloudflare Pages) funktionieren genauso – wichtig ist nur, dass alle Dateien zusammen im selben Ordner liegen und die Seite über https erreichbar ist.

## 2. Auf dem Handy installieren

**iPhone:** Link in **Safari** öffnen → unten auf **Teilen** → **Zum Home-Bildschirm**.

**Android:** Link in **Chrome** öffnen → oben rechts **⋮** → **App installieren** (oder „Zum Startbildschirm hinzufügen“).

In der App steht die Anleitung auch noch einmal unter **Menü (⋯) → Als App installieren**.

## Gut zu wissen

- Fortschritt, Statistik und Einstellungen speichert jedes Handy für sich. Wer die App löscht, verliert seinen Fortschritt.
- Alle bekommen dieselben 5 × 1000 Rätsel mit denselben Nummern. Ihr könnt also z. B. „Experte Nr. 42“ gegeneinander auf Zeit spielen.
- **Update verteilen:** Neue Dateien hochladen und in `sw.js` die Zeile `VERSION = 'sudoku-v1'` hochzählen (z. B. `sudoku-v2`). Die Handys holen sich die neue Version beim nächsten Start mit Internet.
