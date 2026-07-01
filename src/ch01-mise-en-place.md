# Mise en place du projet

![Premier lancement](images/placeholder-image.png)

Dans ce premier chapitre, nous créons le projet Rust, ajoutons Macroquad comme
dépendance, et lançons une première fenêtre. Simple, mais c'est le fondement
sur lequel tout le reste s'appuiera.

## Objectifs du chapitre

- Durée estimée : 45 à 60 minutes
- Livrable : un projet Rust/Macroquad compilable sur votre machine
- Compétence validée : initialiser une base de jeu propre et maintenable

---

## Création du projet

Ouvrez un terminal et créez un nouveau projet Rust binaire :

```bash
cargo new chest-quest
cd chest-quest
```

Ajoutez les dépendances dont nous aurons besoin tout au long du tutoriel :

```bash
cargo add macroquad@0.4
cargo add serde --features derive
cargo add serde_json
cargo add dirs
```

Votre `Cargo.toml` doit ressembler à ceci :

```toml
[package]
name = "chest-quest"
version = "0.1.0"
edition = "2021"

[dependencies]
macroquad  = "0.4"
serde      = { version = "1", features = ["derive"] }
serde_json = "1"
dirs       = "5"
```

```admonish info title="Pourquoi ces dépendances ?"
| Crate | Rôle |
|-------|------|
| `macroquad` | Rendu 2D, fenêtre, input, son |
| `serde` + `serde_json` | Sérialisation des sauvegardes (JSON) |
| `dirs` | Chemins système multiplateformes (`~/Library/…`, `~/.config/…`) |
```

---

## Première fenêtre

Remplacez le contenu de `src/main.rs` par le code suivant :

```rust
use macroquad::prelude::*;

/// Configuration de la fenêtre au démarrage.
fn window_conf() -> Conf {
    Conf {
        window_title: "Chest Quest".to_string(),
        window_width: 800,
        window_height: 600,
        window_resizable: false,
        ..Default::default()
    }
}

#[macroquad::main(window_conf)]
async fn main() {
    loop {
        clear_background(Color::from_hex(0x1a1a2e)); // bleu nuit profond
        next_frame().await;
    }
}
```

Lancez le jeu :

```bash
cargo run
```

Une fenêtre **800 × 600** au fond bleu nuit s'ouvre. Pas très excitant pour l'instant,
mais c'est votre boucle de jeu qui tourne !

---

## Explication du code

### `window_conf()`

Macroquad permet de configurer la fenêtre via une fonction qui retourne un `Conf`.
Le champ `..Default::default()` remplit tous les autres champs avec leurs valeurs par défaut.

### `#[macroquad::main(window_conf)]`

Cet attribut désigne la fonction asynchrone `main` comme point d'entrée de Macroquad.
Il prend en charge la création de la fenêtre, le contexte OpenGL et la boucle d'événements.

### La boucle `loop`

```rust
loop {
    // 1. Mettre à jour la logique du jeu
    // 2. Dessiner
    clear_background(...);
    // 3. Passer à la prochaine image
    next_frame().await;
}
```

C'est la **game loop** : elle tourne à chaque frame (généralement 60 fps).
`next_frame().await` suspend l'exécution jusqu'au prochain rendu, c'est
pour ça que `main` est `async`.

### `Color::from_hex`

Macroquad expose des couleurs nommées (`BLACK`, `DARKBLUE`…) mais aussi
`Color::from_hex(0xRRGGBB)` pour spécifier n'importe quelle couleur.

---

## Structure finale de ce chapitre

```
chest-quest/
├── Cargo.toml
└── src/
    └── main.rs   ← notre boucle de jeu
```

---

## Défis

```admonish note title="Défi 1"
Expliquez avec vos mots à quoi sert `next_frame().await` dans la boucle de jeu,
et ce qui se passerait si on le retirait.
```

```admonish note title="Défi 2"
Dans la fonction `window_conf()`, remplacez `..Default::default()` par une écriture
où vous renseignez explicitement tous les champs nécessaires à votre configuration.
Puis comparez la lisibilité des deux versions.
```

```admonish note title="Défi 3"
Identifiez la crate qui permet de cibler les bons dossiers système
(macOS, Linux, Windows) pour les sauvegardes.
```

## Corrections

```admonish example title="Correction 1"
`next_frame().await` attend le rendu de la frame courante et synchronise la boucle.
Sans cet appel, la boucle tourne sans pause et le rendu devient incorrect ou inutilisable.
```

```admonish example title="Correction 2"
`..Default::default()` est généralement plus lisible ici : vous définissez les champs
importants et laissez le reste aux valeurs par défaut. Une version explicite complète
est possible, mais souvent plus verbeuse pour peu de gain.
```

```admonish example title="Correction 3"
La crate à utiliser est `dirs` (`dirs::config_dir()`, `dirs::data_dir()`, etc.).
```

---

## Challenge avancé

Modifiez la configuration pour que la fenêtre s'ouvre en mode plein écran
(`fullscreen: true`) et utilisez la couleur `Color::from_hex(0x0d0d1a)`.

```admonish tip title="Indice"
Consultez la documentation de
[`Conf`](https://docs.rs/macroquad/latest/macroquad/window/struct.Conf.html).
```
