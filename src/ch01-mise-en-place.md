# Mise en place du projet

![Premier lancement](images/placeholder-image.png)

Dans ce premier chapitre, nous créons le projet Rust, ajoutons Macroquad comme
dépendance, et lançons une première fenêtre. Simple, mais c'est le fondement
sur lequel tout le reste s'appuiera.

## Valeur pro de ce chapitre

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

> **Pourquoi ces dépendances ?**
>
> | Crate | Rôle |
> |-------|------|
> | `macroquad` | Rendu 2D, fenêtre, input, son |
> | `serde` + `serde_json` | Sérialisation des sauvegardes (JSON) |
> | `dirs` | Chemins système multiplateformes (`~/Library/…`, `~/.config/…`) |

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

## Quiz

**1.** À quoi sert `next_frame().await` dans la boucle de jeu ?

<details>
<summary>Réponse</summary>

Elle attend que Macroquad ait rendu l'image courante et soit prêt pour la suivante.
Sans elle, la boucle tournerait en permanence sans rien afficher.

</details>

**2.** Pourquoi utilise-t-il `..Default::default()` dans `Conf` ?

<details>
<summary>Réponse</summary>

Pour ne spécifier que les champs qui nous intéressent et laisser tous les autres
à leur valeur par défaut.

</details>

**3.** Quelle crate nous permettra de trouver le bon dossier de sauvegarde
selon que le joueur est sur macOS, Windows ou Linux ?

<details>
<summary>Réponse</summary>

La crate `dirs`, qui expose `dirs::config_dir()`, `dirs::data_dir()`, etc.

</details>

---

## Challenge avancé

Modifiez la configuration pour que la fenêtre s'ouvre en mode plein écran
(`fullscreen: true`) et utilisez la couleur `Color::from_hex(0x0d0d1a)`.

> **Indice :** Consultez la documentation de
> [`Conf`](https://docs.rs/macroquad/latest/macroquad/window/struct.Conf.html).
