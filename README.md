# Argus Biometrie

Live-Gesichtsscan für Argus. Läuft komplett im Browser des Handys: Kamera, Gesichtserkennung (face-api.js) und Abgleich passieren auf dem Gerät, kein Bild verlässt es.

- Seite: https://kfr133826-hub.github.io/argus-scan/
- Koppeln: in Argus unter Einstellungen → Live-Scanner koppeln
- Freigabe: nach erfolgreichem Scan sendet die Seite eine signierte Bestätigung (HMAC) an Argus
