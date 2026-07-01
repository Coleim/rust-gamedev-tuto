# Créer un jeu en Rust avec Macroquad, étape par étape

*De l'intro à la distribution avec ONE LIFE: CHEST QUEST*

Construisez un jeu 2D complet en Rust, du premier écran jusqu'à une version distribuable.

![Chest Quest Banner](images/placeholder-image.png)

Bienvenue dans ce tutoriel de développement de jeu en **Rust** avec la bibliothèque
**Macroquad**. Nous allons construire ensemble **ONE LIFE: CHEST QUEST**, un jeu 2D original,
chapitre par chapitre, chaque étape ajoutant une nouvelle brique à l'édifice.

---

## Pour qui est ce tutoriel ?

- Développeurs débutants en jeu vidéo ayant déjà pratiqué la programmation
- Profils reconversion, étudiants, autodidactes, développeurs web/logiciel
- Public francophone souhaitant un parcours concret, sans jargon inutile

### Ce tutoriel n'est pas

- Une formation "zéro code" pour débuter la programmation
- Un cours avancé sur l'optimisation moteur/ECS/rendu 3D
- Une promesse de résultat professionnel immédiat

### Résultat en 10 à 14 heures

À la fin du parcours principal `01 → 02 → 03 → 04 → 05 → 06 → 07 → 09`,
vous saurez produire un jeu 2D jouable, packagé, prêt à être distribué
en version desktop et web.

### Ce que vous saurez faire

- Structurer un petit jeu avec une machine à états claire
- Implémenter UI, scoring, persistance et écran de fin permanent
- Préparer une release reproductible (desktop + WASM)
- Préparer une version publiable pour la partager avec d'autres joueurs

### Ce que vous obtenez dans ce livre

- Un tutoriel complet, chapitre par chapitre, orienté résultat
- Le code final du projet fil rouge
- Des quiz et challenges de consolidation à chaque étape
- Une méthode de distribution desktop et web reproductible

### Ce que vous pouvez montrer après le parcours

- Un projet Rust/Macroquad jouable avec une architecture lisible
- Une build desktop et une build web reproductibles
- Une base de portfolio crédible pour un premier projet game dev
- Une compréhension concrète du cycle "coder -> tester -> packager -> publier"

---

## Ce que nous allons construire

**ONE LIFE: CHEST QUEST** est un jeu d'exploration à suspense :

1. **Scène d'intro** - Deux yeux numériques animés vous accueillent et vous parlent.
2. **Plateau de jeu** - Un fond immersif avec une grille de 9 coffres mystérieux.
3. **Sélection** - Le joueur choisit 3 coffres parmi les 9. Chaque coffre cache un
   nombre de points différent.
4. **Objectif** - Atteindre le score cible pour gagner. Sinon, c'est le **Game Over**.
5. **Mécanique unique** - Une fois en Game Over, le joueur ne peut **plus jamais jouer**
   sur ce PC… à moins de découvrir comment réinitialiser la sauvegarde.
6. **Modifieurs** *(extension future)* - Des bonus déblocables qui changent les règles.

---

## Approche de ce tutoriel

Nous construisons le jeu étape par étape, en ajoutant uniquement ce qui est
nécessaire pour cette partie. L'architecture reste facile à comprendre et à modifier.

### Parcours recommandé pour débuter

Si vous découvrez Rust ou le dev jeu vidéo, suivez d'abord ce chemin :

`01 → 02 → 03 → 04 → 05 → 06 → 07 → 09`

Les chapitres optionnels portent sur l'animation de l'intro,
les animations de coffres et les modifieurs.

---

## Structure finale du code

À la fin du tutoriel, le projet aura cette organisation :

```
chest-quest/
├── Cargo.toml
└── src/
    ├── main.rs          ← boucle principale + état global
    ├── intro.rs         ← scène d'intro (yeux, dialogue)
    ├── game.rs          ← logique de jeu (coffres, score)
    ├── persistence.rs   ← sauvegarde, les deux drapeaux
    ├── ui.rs            ← fonctions de dessin réutilisables
    └── modifiers.rs     ← (chapitre 8) système de modifieurs
```

---

## Prérequis

Avant de commencer, assurez-vous d'avoir :

- **Rust stable** installé - [rustup.rs](https://rustup.rs)
- Un éditeur de code (VS Code + extension `rust-analyzer` recommandé)
- Des notions de base en Rust (variables, fonctions, enums, structs)

Niveau conseillé : vous êtes capable de lire et modifier un petit programme Rust,
mais vous n'avez pas encore livré de jeu complet.

> **Pas de panique** si vous n'êtes pas expert Rust. Le code de ce tutoriel
> utilise uniquement des concepts fondamentaux. Pour aller plus loin, consultez
> [Le Livre Rust](https://doc.rust-lang.org/book/) (gratuit en ligne).

---

## La bibliothèque Macroquad

[Macroquad](https://macroquad.rs) est une bibliothèque de jeu 2D pour Rust.
Ses atouts principaux :

- **Simple d'utilisation** - API immédiate, pas de boilerplate
- **Multi-plateformes** - Windows, macOS, Linux, Web (WASM), iOS, Android
- **Compilation rapide** - très peu de dépendances
- **Idéale pour apprendre** - pas besoin de comprendre ECS ou de gérer un moteur complet

Ce tutoriel cible Macroquad **version 0.4**.

---

## Comment suivre ce tutoriel

Chaque chapitre :

1. **Présente l'objectif** - ce que nous allons ajouter
2. **Montre le code complet** - vous pouvez copier-coller et faire tourner
3. **Explique les choix** - pourquoi ce code, pas un autre
4. **Propose un quiz** - pour ancrer les concepts
5. **Offre un challenge** - pour aller plus loin (optionnel)

Chaque chapitre contient un code **complet pour son objectif**.
Le parcours recommandé reste progressif : chaque étape s'appuie sur la précédente.

> Le code source complet du jeu final est disponible à la fin du tutoriel.


Bonne lecture et bon développement.
