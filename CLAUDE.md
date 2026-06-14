# Flij – Das Fliegenklatschen-Duell

## Übersicht
Multiplayer-Spiel (1–4 Spieler) für iPhone/iPad. Canvas-basiertes Spiel, reine HTML/CSS/JS-Datei.

## URLs
- **Live:** https://seppofaz.github.io/flij/
- **GitHub:** https://github.com/sEppofaz/flij

## Lokaler Pfad
`~/Dropbox/Apps/Claude/flij/`

## Deployment
```bash
cd ~/Dropbox/Apps/Claude/flij
git add -A && git commit -m "..." && git push
```
GitHub Pages deployed automatisch. Cache-Invalidierung über SW (flij-v1).

## Dateistruktur
- `index.html` – Spiel (auch `flij.html` als Arbeitskopie)
- `manifest.json` – PWA-Metadaten
- `sw.js` – Service Worker (Cache: `flij-v1`)
- `icon.svg` / `icon-192.png` / `icon-512.png` / `apple-touch-icon.png` – Icons

## PWA-Hinweise
- `purpose: "any"` im manifest (nicht maskable → kein Abschneiden auf iOS)
- SW-Cache-Name hochzählen (`flij-v2`) bei Icon/Manifest-Änderungen
- Pull-to-Refresh nicht möglich: `touchmove.preventDefault()` global gesetzt → stattdessen „Aktualisieren" im Info-Sheet

## Spiel-Physik (Tuning-Parameter)
- `springK = 0.004` – Federkonstante (kleiner = weicher/weiter)
- `damping = 0.975` – Dämpfung (größer = mehr Ausschwingungen)
- Reichweite-Faktor in `fireHand()`: aktuell `1.8` (volle Spannung = 80% über Mitte hinaus)

## Pitfalls
- Touch-Events müssen `{ passive: false }` haben, sonst ignoriert iOS `preventDefault()` → Wackeln bei Multitouch
- `initPlayers()` darf NICHT im game-loop laufen → nur bei resize + resetRound
- SW registriert sich unter `/flij/sw.js` – Pfad muss zum GitHub-Pages-Pfad passen
