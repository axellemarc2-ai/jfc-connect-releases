# JFC Connect — Binaires de release

Ce repo public contient uniquement les binaires distribuables de **JFC Connect**, le client léger Cashdro multi-plateforme.

Le code source est privé : [axellemarc2-ai/jfc-connect](https://github.com/axellemarc2-ai/jfc-connect).

## Téléchargement

Voir la page [Releases](https://github.com/axellemarc2-ai/jfc-connect-releases/releases). Chaque release contient :

- **Windows** : `JFC Connect_X.Y.Z_x64-setup.exe` (installeur NSIS, ~10 MB)
- **Linux** : `JFC Connect_X.Y.Z_amd64.AppImage` (portable)
- **Android** : `jfc-connect-X.Y.Z.apk` (sideload)
- **`latest.json`** : manifest lu par l'auto-updater intégré à l'app
- **`*.sig`** : signatures ed25519 (vérifiées par l'updater au téléchargement)

## Mise à jour automatique

Depuis la v0.1.1, l'app vérifie au démarrage si une nouvelle version est disponible. Si oui : popup native « Installer maintenant », 1 clic, l'app redémarre sur la nouvelle version. Aucune intervention manuelle requise sur Windows et Linux.

Sur Android, l'app détecte la nouvelle version et propose d'ouvrir cette page pour télécharger l'APK manuellement.
