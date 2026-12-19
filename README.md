# KURO — téléchargements

Installeurs Windows de **KURO — Ultimate Gaming Hub**. Ce dépôt ne contient pas de code : il sert uniquement à publier les versions et le fichier de mise à jour automatique (`latest.json`) que KURO consulte.

## Installer

Ouvrez la [dernière version](https://github.com/tokytpgtahc/KURO-releases/releases/latest) et téléchargez :

- `KURO_<version>_x64-setup.exe` : recommandé. Installation pour votre compte Windows, sans droits administrateur.
- `KURO_<version>_x64_fr-FR.msi` ou `_en-US.msi` : installeur MSI, si vous préférez ce format.

Les installeurs ne sont pas signés par un certificat de code : Windows SmartScreen peut afficher « Windows a protégé votre ordinateur ». Cliquez sur **Informations complémentaires** puis **Exécuter quand même**.

À la fin de l'installation, si FFmpeg n'est pas trouvé sur le PC, l'installeur demande si KURO peut le télécharger au premier lancement (environ 90 Mo). FFmpeg sert à l'Instant Replay natif, aux captures d'écran, à l'éditeur et aux miniatures.

## Mises à jour

À partir de la 1.5.0, KURO vérifie les nouvelles versions publiées ici (Paramètres > À propos) et les installe quand vous cliquez sur **Installer et redémarrer**. Chaque mise à jour est signée, et KURO vérifie la signature avant de l'installer.

Les versions 1.4.x cherchaient leurs mises à jour ailleurs : installez la 1.5.0 une fois à la main, les suivantes arriveront toutes seules.

## Fichiers d'une version

| Fichier | Rôle |
|---|---|
| `KURO_<version>_x64-setup.exe` | Installeur |
| `KURO_<version>_x64-setup.exe.sig` | Signature de l'installeur, vérifiée par la mise à jour automatique |
| `KURO_<version>_x64_*.msi` | Installeurs MSI |
| `latest.json` | Version, date et lien de l'installeur, lus par KURO pour savoir s'il existe une mise à jour |

Les versions sont publiées automatiquement par la compilation du dépôt de KURO ; ne modifiez pas les fichiers à la main, sinon la vérification de signature échouera.
