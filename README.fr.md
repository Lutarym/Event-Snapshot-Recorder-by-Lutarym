# Event Snapshot Recorder by Lutarym

[English](README.md) · [Deutsch](README.de.md) · **Français** · [日本語](README.ja.md)

Une intégration Home Assistant qui consigne chaque coup de sonnette, prend à chaque fois une image de la caméra et supprime les images après un nombre de jours réglable.

C’est le backend de la [Doorbell Camera Card by Lutarym](https://github.com/Lutarym/Doorbell-Camera-by-Lutarym).

## Fonctions

- Consigne chaque coup de sonnette (l’appui uniquement, le relâchement est ignoré)
- Prend une image de la caméra à chaque appui
- Les images sont supprimées automatiquement après le nombre de jours réglé
- Le journal des appuis est conservé un an, indépendamment des réglages du recorder
- Les images sont stockées hors du dossier `www` et accessibles uniquement aux utilisateurs connectés
- Configuration et options entièrement dans l’interface, en allemand, anglais, français et japonais

## Installation

### HACS (dépôt personnalisé)

1. Ouvrir HACS dans Home Assistant.
2. Ouvrir le menu (trois points en haut à droite) et choisir **Dépôts personnalisés**.
3. Ajouter l’URL de ce dépôt et sélectionner le type **Intégration**.
4. Rechercher **Event Snapshot Recorder by Lutarym** et le télécharger.
5. Redémarrer Home Assistant.

### Manuelle

1. Copier `custom_components/lutarym_event_snapshot_recorder` dans `/config/custom_components/`.
2. Redémarrer Home Assistant.

## Configuration

1. Ouvrir **Paramètres > Appareils et services > Ajouter une intégration**.
2. Rechercher **Event Snapshot Recorder by Lutarym**.
3. Choisir l’entité de la sonnette, l’entité de la caméra et la durée de conservation des images en jours.

La caméra et la durée de conservation peuvent être modifiées plus tard avec **Configurer** sur l’intégration.

## Stockage

- Images : `/config/lutarym_event_snapshot_recorder/<entry_id>/`
- Journal des appuis : `/config/.storage/lutarym_event_snapshot_recorder.<entry_id>`

La suppression de l’intégration efface toutes les images et le journal des appuis.

## Remarques

- Pour `binary_sensor` et les entités similaires, seul le passage à `on` compte comme un appui.
- Pour les entités `event`, chaque nouvel événement compte comme un appui.
- Les images expirées sont supprimées toutes les heures et juste après une modification de la durée de conservation.

## Licence

GNU General Public License v3.0 (GPL-3.0), voir [LICENSE](LICENSE).
