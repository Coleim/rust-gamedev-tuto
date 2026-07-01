# Annexe - Publier et partager son projet

Cette annexe regroupe des bonnes pratiques pour diffuser votre projet de façon claire,
propre et pédagogique.

```admonish info title="Objectif"
Vous aider à partager votre travail, obtenir des retours, et progresser.
```

---

## 1) Préparer un dépôt propre

- Un `README.md` clair (objectif, stack, instructions de lancement)
- Un `.gitignore` adapté
- Un `LICENSE` cohérent avec votre intention de partage
- Un historique Git lisible (commits compréhensibles)

---

## 2) Documenter l'exécution

Dans le README, indiquez au minimum :

- Prérequis (version Rust, cibles)
- Commande de lancement local
- Commande de build release
- Commande de build web
- Emplacement des artefacts générés

Exemple de bloc :

```text
# Lancer en local
cargo run

# Build desktop
cargo build --release

# Build web
cargo build --release --target wasm32-unknown-unknown
```

---

## 3) Structurer les captures d'écran

Préparez une série cohérente :

- Intro du jeu
- Écran de jeu principal
- Écran de fin (victoire ou game over)
- Capture "technique" (code ou architecture)

Nommage recommandé :

```text
marketing/
  screenshot-01-intro.png
  screenshot-02-gameplay.png
  screenshot-03-end-screen.png
  screenshot-04-architecture.png
```

---

## 4) Rédiger une présentation courte

Format simple recommandé :

- Ce que c'est
- Ce que le joueur fait
- Ce que vous avez appris en le développant
- Comment lancer le projet

Exemple :

```text
Chest Quest est un mini-jeu 2D en Rust/Macroquad.
Le joueur ouvre 3 coffres sur 9 pour atteindre un score cible.
Le projet met en pratique une machine à états, la persistance locale,
et une pipeline de distribution desktop + web.
```

---

## 5) Versionner les publications

- Créez des versions (`v0.1.0`, `v1.0.0`, etc.)
- Tenez un `CHANGELOG.md`
- Associez chaque version à ses artefacts (zip desktop, zip web)

Exemple de format :

```text
v1.0.1 - 2026-07-15
- Fix: correction d'une commande WASM
- Docs: clarification du pipeline release
```

---

## 6) Checklist rapide avant diffusion

- [ ] Le projet se lance sur une machine propre
- [ ] Les instructions README sont exactes
- [ ] Les captures sont à jour
- [ ] Les artefacts release sont présents
- [ ] Le changelog est mis à jour
- [ ] Le numéro de version est cohérent

---

## 7) Obtenir des retours utiles

Quand vous partagez le projet, demandez des retours ciblés :

- Lisibilité du code
- Clarté de l'architecture
- Compréhension des règles du jeu
- Qualité des instructions d'installation

Plus la demande est précise, plus les retours seront exploitables.
