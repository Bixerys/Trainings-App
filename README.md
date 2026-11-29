# Sehnen-Training · Isometrie-Timer (PWA)

Installierbare Web-App für Android (und iOS): Isometrischer Halte-Timer mit
6 Übungen (Wall Hold, Calf Hold, Push, Pull, Towel, Dead Hang), konfigurierbarer
Halte-Dauer (20/30/45 s), Pause (45/60/90 s) und Sätzen pro Übung (2/3/4).

## Dateien

- `index.html` – die komplette App (ein File, kein Build nötig)
- `manifest.webmanifest` – macht die Seite installierbar (App-Icon, Vollbild)
- `sw.js` – Service Worker, cached alles → App funktioniert offline
- `icon.svg`, `icons/*.png` – App-Icons (192/512, maskable, Apple-Touch 180)

## Auf dem Android-Handy installieren

Die App muss über HTTPS ausgeliefert werden (Service Worker + Manifest
funktionieren nicht von `file://`). Einfachster Weg: kostenlos über
**GitHub Pages** hosten.

1. Dieses Verzeichnis in ein GitHub-Repo legen (z. B. `sehnen-timer`).
2. Im Repo: **Settings → Pages → Source: Deploy from a branch → Branch `main`, Ordner `/ (root)`** → Save.
   (Schon geschehen – Pages läuft bereits.)
3. Auf dem Handy Chrome öffnen und die Pages-URL laden, z. B.
   `https://<github-user>.github.io/sehnen-timer/`
4. Menü **⋮ → „App installieren"** (oder „Zum Startbildschirm hinzufügen").
   Danach liegt ein eigenes Icon auf dem Homescreen; die App startet ohne
   Browser-UI im Vollbild und läuft nach dem ersten Laden **offline**.

## Funktionen

- Timer mit Segmenten: „Bereit machen" (15 s) → Halten → Pause, je Satz
- Akustische Signale (Countdown + Segmentwechsel) und Vibration auf dem Handy
- Bildschirm bleibt während des Trainings wach (Wake Lock)
- ⏮/⏭/↺ zum Springen und Neustart, Chips zum direkten Springen zu einer Übung
- „Als Nächstes"-Vorschau und Gesamt-Fortschrittsbalken
- **Übungen bearbeiten:** ✏️ „Übungen bearbeiten" → Icon/Name/Anweisung ändern,
  neue Übung hinzufügen (＋), Übung löschen (🗑), „↺ Standard laden" für die
  mitgelieferten 6 Übungen. Wird in `localStorage` gespeichert und über Neustarts
  hinaus behalten.
- Sicherheitshinweis im Footer (bei Beschwerden stoppen, ärztlich abklären)

## Hinweis zu „Widget"

Ein echtes Homescreen-Widget (Anzeige direkt auf dem Homescreen) ist mit
reiner Web-Technik nicht möglich – dafür braucht es eine native Android-App
(Kotlin + Glance). Die installierte PWA liefert aber ein eigenes App-Icon auf
dem Homescreen mit Vollbild-Start und Offline-Funktion.
