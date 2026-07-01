# Distribuer le jeu

![Distribution](images/placeholder-image.png)

Le jeu est prêt. Dans ce chapitre, nous passons en mode publication technique :
- build reproductible
- artefacts desktop + web
- présentation du projet
- checklist finale de diffusion

## Objectifs du chapitre

- Durée estimée : 2 h à 3 h
- Livrable : une chaîne de release claire et réutilisable
- Compétence validée : publier un projet de jeu de façon propre et fiable

---

## Sprint 2 - Robustesse distribution

### Objectif

Éliminer les dépendances web externes non maîtrisées et fiabiliser une release
identique d'une machine à l'autre.

### 1) Verrouiller les versions de build

Ajoutez un fichier `rust-toolchain.toml` à la racine du jeu :

```toml
[toolchain]
channel = "1.78.0"
components = ["rustfmt", "clippy"]
targets = ["wasm32-unknown-unknown"]
profile = "minimal"
```

Bonnes pratiques :
- Conserver `Cargo.lock` versionné dans Git.
- Compiler avec la même version Rust en local et en CI.
- Taguer chaque release (`v1.0.0`, `v1.1.0`, etc.).

### 2) Supprimer les scripts web distants

Ne chargez plus `mq_js_bundle.js` depuis une URL publique non maîtrisée.
Versionnez une copie locale.

Structure recommandée :

```text
web/
  index.html
  vendor/
    mq_js_bundle.js
```

`web/index.html` :

```html
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Chest Quest</title>
  <style>
    html, body, canvas {
      margin: 0;
      padding: 0;
      width: 100%;
      height: 100%;
      overflow: hidden;
      position: absolute;
      background: #1a1a2e;
    }
  </style>
</head>
<body>
  <canvas id="glcanvas" tabindex="1"></canvas>
  <script src="vendor/mq_js_bundle.js"></script>
  <script>load("chest-quest.wasm");</script>
</body>
</html>
```

```admonish tip title="Conseil"
Conservez aussi la somme SHA-256 du fichier `mq_js_bundle.js`
dans votre dépôt (`web/vendor/SHA256SUMS.txt`) pour tracer son intégrité.
```

### 3) Pipeline reproductible local (desktop + web)

Créez `scripts/release.sh` :

```bash
#!/usr/bin/env bash
set -euo pipefail

APP_NAME="chest-quest"
VERSION="${1:-$(date +%Y.%m.%d)}"
DIST_DIR="dist/${VERSION}"

echo "==> Clean"
rm -rf dist
mkdir -p "${DIST_DIR}"/web
mkdir -p "${DIST_DIR}"/desktop

echo "==> Build desktop"
cargo build --release
cp "target/release/${APP_NAME}" "${DIST_DIR}/desktop/${APP_NAME}"

echo "==> Build web"
cargo build --release --target wasm32-unknown-unknown
cp "target/wasm32-unknown-unknown/release/${APP_NAME}.wasm" "${DIST_DIR}/web/${APP_NAME}.wasm"
cp web/index.html "${DIST_DIR}/web/index.html"
mkdir -p "${DIST_DIR}/web/vendor"
cp web/vendor/mq_js_bundle.js "${DIST_DIR}/web/vendor/mq_js_bundle.js"

echo "==> Archives"
(
  cd "${DIST_DIR}"/desktop
  zip -r "../${APP_NAME}-desktop-${VERSION}.zip" .
)
(
  cd "${DIST_DIR}"/web
  zip -r "../${APP_NAME}-web-${VERSION}.zip" .
)

echo "==> Done"
ls -lh "${DIST_DIR}"
```

Exécution :

```bash
chmod +x scripts/release.sh
./scripts/release.sh 1.0.0
```

### 4) Pipeline CI/CD (artefacts vérifiables)

Exemple GitHub Actions :

```yaml
name: Release

on:
  push:
    tags:
      - "v*"

jobs:
  build:
    strategy:
      matrix:
        os: [ubuntu-latest, macos-latest, windows-latest]
    runs-on: ${{ matrix.os }}

    steps:
      - uses: actions/checkout@v4

      - name: Install Rust toolchain
        uses: dtolnay/rust-toolchain@stable
        with:
          toolchain: 1.78.0
          targets: wasm32-unknown-unknown

      - name: Build desktop
        run: cargo build --release

      - name: Build web
        run: cargo build --release --target wasm32-unknown-unknown

      - name: Package web assets
        shell: bash
        run: |
          mkdir -p deploy
          mkdir -p deploy/vendor
          cp target/wasm32-unknown-unknown/release/chest-quest.wasm deploy/
          cp web/index.html deploy/
          cp web/vendor/mq_js_bundle.js deploy/vendor/

      - name: Upload artifacts
        uses: actions/upload-artifact@v4
        with:
          name: chest-quest-${{ matrix.os }}
          path: |
            target/release/
            deploy/
```

---

## Sprint 3 - Présenter le projet clairement

Quand vous partagez le projet (portfolio, demo, itch.io, GitHub Release),
la clarté de la présentation compte autant que la build.

### Ce que le lecteur saura faire à la fin

- Construire un jeu 2D complet en Rust
- Structurer une petite architecture de jeu lisible
- Sauvegarder l'état d'une partie localement
- Produire une release desktop et web

### Kit visuel minimum

Préparez au minimum :
- `marketing/capsule-main.png`
- `marketing/screenshot-01.png`
- `marketing/screenshot-02.png`
- `marketing/screenshot-03.png`
- `marketing/cover-wide.png`
- `marketing/logo.png`

### Texte de présentation recommandé

```markdown
## À propos du tutoriel
Apprenez à créer puis distribuer un jeu 2D en Rust avec Macroquad, étape par étape.
Ce parcours s'adresse aux développeurs qui savent déjà programmer mais découvrent le game dev.

## Ce que vous allez obtenir
- Un parcours guidé de 10 à 14 heures
- Le code final complet du projet fil rouge
- Des quiz et des challenges à la fin de chaque chapitre
- Une méthode de release desktop + web prête à réutiliser

## Niveau requis
- Bases de programmation (variables, fonctions, structures de données)
- Débutant en développement de jeu vidéo

## À propos du jeu
ONE LIFE: CHEST QUEST est un jeu de prise de risque en Rust.
Vous ouvrez 3 coffres sur 9, cumulez des points, et tentez d'atteindre l'objectif.
Une défaite peut déclencher un game over permanent.

## Contrôles
- Souris : survol, clic, sélection
- Clavier : validation et navigation des écrans
```

---

## Sprint 4 - Qualité éditoriale

Checklist de relecture avant publication :

- Orthographe et accents FR corrigés partout
- Terminologie homogène : `build`, `release`, `desktop`, `web`
- Mise en forme cohérente : mêmes niveaux de titres et même ton
- Exemples de commandes testés et ordonnés
- Aucune dépendance critique à un service externe non contrôlé

### Procédure screenshots (à exécuter avant publication)

Objectif : produire des captures homogènes qui servent l'apprentissage.

1. Préparez la grille de captures (4 types par chapitre clé) :
   - Intro du chapitre (contexte)
   - Extrait de code clé (preuve technique)
   - Résultat visuel (preuve de progression)
   - Checkpoint final (compétence validée)
2. Gardez un format constant :
   - Ratio : 16:9
   - Largeur cible : 1600 px (minimum)
   - Même thème éditeur / même zoom pour toutes les captures
3. Capturez depuis le rendu mdBook pour conserver la cohérence de lecture.
4. Nommez les fichiers avec une convention stable :
   - `inside-01-ch01-setup.png`
   - `inside-02-ch04-board.png`
   - `inside-03-ch09-release.png`
   - `inside-04-roadmap.png`
5. Ajoutez une légende orientée apprentissage sous chaque image :
   - "Objectif du chapitre"
   - "Avant / Après"
   - "Compétence validée"

Checklist rapide :
- [ ] Images nettes sur écran laptop (pas uniquement sur grand écran)
- [ ] Même ratio sur toute la série
- [ ] Aucun placeholder restant en version publiée
- [ ] Chaque capture prouve une progression concrète

---

## Sprint 5 - Checklist finale de diffusion

- [ ] Build local reproductible validé
- [ ] Pipeline CI validé
- [ ] Aucun script externe non maîtrisé en production
- [ ] Fichiers visuels finalisés
- [ ] Captures pédagogiques ajoutées (avant/après, code/résultat)
- [ ] Page de présentation relue et testée
- [ ] Changelog initial créé (`v1.0.0`)

---

## Défis

```admonish note title="Défi 1"
Expliquez pourquoi `mq_js_bundle.js` doit être versionné localement.
```

```admonish note title="Défi 2"
Pourquoi verrouiller la version de Rust dans le projet ?
```

```admonish note title="Défi 3"
Pourquoi formaliser une checklist de diffusion, même pour un petit projet ?
```

## Corrections

```admonish example title="Correction 1"
Pour éviter une dépendance critique à un service tiers qui peut changer,
disparaître ou casser la compatibilité sans prévenir.
```

```admonish example title="Correction 2"
Pour garantir des builds reproductibles entre local et CI,
et réduire les écarts liés aux versions de toolchain.
```

```admonish example title="Correction 3"
Une checklist réduit les oublis et rend la publication répétable,
même après une longue pause.
```

---

## Challenge avancé

Ajoutez une commande `./scripts/release.sh --verify` qui :
- recalcule les SHA-256 des artefacts
- vérifie leur présence
- produit un fichier `dist/<version>/manifest.txt`
signé avec votre clé GPG.
