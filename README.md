# Wiki Eden à Eden — application hors ligne (démo)

Application Android qui permet de lire hors ligne les transcriptions, classées comme demandé :

1. **Par année** (2020, 2021, 2022)
2. **Par camp meeting** (ex. `06. Mar - Reunion CM`)
3. **Par orateur**
4. **Par présentation**, dans le dossier de l'orateur → on ouvre la transcription

Style fidèle au wiki : vert #008800, mot « Piste », sobre. Recherche par mot ou phrase (entre guillemets), filtres par année, camp meeting et orateur, mode clair / sombre, taille du texte, visite guidée au premier lancement, bouton de mise à jour.

> **Démo** : seuls les noms de camp meetings viennent de ta capture (placés sous 2022). Les orateurs, titres et textes sont des exemples. Les années 2020 et 2021 sont vides.

## Construire l'APK (3 étapes, tout se fait sur GitHub)

1. **Dépôt** : crée un dépôt GitHub nommé `eden-a-eden`. Dépose-y tout le contenu du zip (glisser-déposer les dossiers `www` et `resources` et les fichiers `package.json`, `capacitor.config.json`, `.gitignore`, `README.md`).
   Crée aussi le fichier du workflow : *Add file > Create new file*, nom `.github/workflows/build.yml`, puis colle le contenu du fichier `build.yml` fourni à part.
2. **Clé de signature** : dans *Settings > Secrets and variables > Actions*, crée les 3 secrets `KEY_ALIAS`, `KEYSTORE_PASSWORD`, `KEYSTORE_BASE64` avec les valeurs du fichier `CLE-A-GARDER-PRIVEE.txt` (à ne jamais mettre dans le dépôt).
3. **Construire** : onglet *Actions > Construire l'APK > Run workflow*, version `0.1.0`. Au bout de quelques minutes, télécharge l'APK dans « Artifacts ».
   Pour que le bouton de mise à jour fonctionne : *Releases > Draft a new release*, tag `v0.1.0`, publie. L'APK est joint automatiquement.

## Mises à jour

- **Application** : Réglages > « Vérifier la mise à jour de l'application ». L'app lit la dernière *Release* du dépôt (`REPO` en haut du script de `www/index.html`) et propose de télécharger l'APK. Pour une nouvelle version : publie une Release avec le tag `v0.2.0`, etc. La clé de signature doit rester la même.
- **Contenu** : Réglages > « Mettre à jour le contenu ». Renseigne `CONTENT_URL` (adresse d'un `content.json` sur GitHub Pages). Format : voir `www/data/content.js` (année > camps > orateurs > présentations).

## Remplir avec les vraies transcriptions

Le fichier `www/data/content.js` suit la nomenclature :

```
annees[] → camps[] (nom du dossier, ex. "06. Mar - Reunion CM") → orateurs[] → pres[] → paras[]
```

L'identifiant d'un camp meeting est `AAAA-NN` (ex. `2022-06`), celui d'une présentation `AAAA-NN-orateur-N`.

## Vérifié dans cette démo

Parcours année → camp meeting → orateur → présentation, recherche (mots, phrase exacte, sans accents), filtres, favoris, reprise de lecture, copier avec la source (§), clair/sombre, 3 tailles de texte, tutoriel, animation d'ouverture, aucune ressource chargée depuis internet.
