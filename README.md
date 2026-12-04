# psiio2mqtt – Firmware-Updates

Dieses Repository enthält nur die Firmware-Releases für das Gateway **psiio2mqtt**
(psiioNET-CAN ↔ MQTT / Home Assistant). Der Quelltext liegt nicht hier.

## Update am Gerät

- **Online:** Weboberfläche des Geräts → „Update“ → „Nach Update suchen“ → „Installieren“.
  Optional „Automatisch aktualisieren“ (einmal am Tag, nur neuere Versionen).
- **Aus Datei:** Die Datei `psiio2mqtt-<version>.bin` aus einem Release herunterladen und auf der
  Seite „Update“ unter „Aus Datei“ hochladen.

Nach jedem Update prüft das Gerät die neue Version etwa eine Minute lang. Läuft sie nicht stabil,
startet es automatisch wieder mit der vorigen Version.

## Für Releases

- Tag `v<X.Y.Z>`, genau eine Datei `psiio2mqtt-<X.Y.Z>.bin` (Build mit Kennung `psiio2mqtt` und
  Version `X.Y.Z` im Image).
- Der Release-Text erscheint auf der Update-Seite des Geräts (die ersten 500 Zeichen).
