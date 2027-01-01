# Event Snapshot Recorder by Lutarym

[English](README.md) · **Deutsch** · [Français](README.fr.md) · [日本語](README.ja.md)

Eine Home-Assistant-Integration, die jedes Klingeln protokolliert, dabei ein Kamerabild aufnimmt und die Bilder nach einer einstellbaren Zahl von Tagen löscht.

Sie ist das Backend für die [Doorbell Camera Card by Lutarym](https://github.com/Lutarym/Doorbell-Camera-by-Lutarym).

## Funktionen

- Protokolliert jedes Klingeln (nur das Drücken, das Loslassen zählt nicht)
- Nimmt bei jedem Klingeln ein Kamerabild auf
- Bilder werden nach der eingestellten Zahl von Tagen automatisch gelöscht
- Das Klingelprotokoll bleibt ein Jahr erhalten, unabhängig von den Recorder-Einstellungen
- Die Bilder liegen außerhalb des Ordners `www` und sind nur für angemeldete Benutzer abrufbar
- Einrichtung und Optionen vollständig in der Oberfläche, auf Deutsch, Englisch, Französisch und Japanisch

## Installation

### HACS (benutzerdefiniertes Repository)

1. HACS in Home Assistant öffnen.
2. Das Menü öffnen (drei Punkte oben rechts) und **Benutzerdefinierte Repositories** wählen.
3. Die Adresse dieses Repositorys eintragen und als Typ **Integration** wählen.
4. Nach **Event Snapshot Recorder by Lutarym** suchen und herunterladen.
5. Home Assistant neu starten.

### Manuell

1. `custom_components/lutarym_event_snapshot_recorder` nach `/config/custom_components/` kopieren.
2. Home Assistant neu starten.

## Einrichtung

1. **Einstellungen > Geräte & Dienste > Integration hinzufügen** öffnen.
2. Nach **Event Snapshot Recorder by Lutarym** suchen.
3. Die Klingel-Entität, die Kamera-Entität und die Aufbewahrungsdauer der Bilder in Tagen wählen.

Kamera und Aufbewahrungsdauer lassen sich später über **Konfigurieren** an der Integration ändern.

## Speicherort

- Bilder: `/config/lutarym_event_snapshot_recorder/<entry_id>/`
- Klingelprotokoll: `/config/.storage/lutarym_event_snapshot_recorder.<entry_id>`

Beim Entfernen der Integration werden alle Bilder und das Klingelprotokoll gelöscht.

## Hinweise

- Bei `binary_sensor` und ähnlichen Entitäten zählt nur der Wechsel auf `on` als Klingeln.
- Bei `event`-Entitäten zählt jedes neue Ereignis als Klingeln.
- Abgelaufene Bilder werden stündlich gelöscht und sofort nach einer Änderung der Aufbewahrungsdauer.

## Lizenz

GNU General Public License v3.0 (GPL-3.0), siehe [LICENSE](LICENSE).
