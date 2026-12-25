# Meine Medikamente

Testversion einer App, die die eigenen Medikamente übersichtlich an einer geschlechtsneutralen Körpergrafik ordnet, Angaben aus Packungsbeilagen mit ihrer Herkunft zeigt und Ablaufdaten verwaltet.

**Kein Medizinprodukt.** Die App gibt keine medizinischen Empfehlungen, keine Warnhinweise und prüft keine Wechselwirkungen.

## Testen

Auf dem iPhone oder am Computer: https://paci1-fun.github.io/meine-medikamente/ in Safari öffnen. Tipp: Über «Teilen» → «Zum Home-Bildschirm» lässt sie sich wie eine App starten.

Oder das Repository als ZIP herunterladen und `index.html` im Browser öffnen. Die Datei `zxing-0.21.3.min.js` muss im gleichen Ordner liegen, sie liest die Strichcodes.

Ausserhalb von Claude funktionieren: Strichcode der Packung lesen (Swissmedic-Zulassungsnummer, je nach Code auch Verfalldatum), manuelles Erfassen, Körpergrafik, Rubriken, Profil (freiwilliger Vorname), Ablaufliste, Kalender-Erinnerungen, Archiv. Die Daten bleiben im jeweiligen Browser (localStorage).

Nicht verfügbar ausserhalb von Claude: Fotos von Packung und Beipackzettel automatisch auslesen, Speichern im Konto. Die App sucht keine Beipackzettel online.

## Wichtiger Hinweis

Die App ist kein Medizinprodukt und ersetzt keine Beratung durch Ärztin, Arzt oder Apotheke. Massgebend ist immer der Beipackzettel.

## Rechte

© 2026. Alle Rechte vorbehalten. Keine Open-Source-Lizenz. Siehe `LICENSE`.
