# Architecture et machine à états

![Diagramme d'états](images/placeholder-image.png)

Avant d'ajouter la moindre fonctionnalité, nous allons poser l'**architecture du jeu**.
Un jeu est naturellement découpé en **états** (intro, jeu en cours, victoire…).
Modéliser ces états explicitement avec une `enum` Rust est la façon la plus simple
et la plus robuste de gérer la complexité.

## Objectifs du chapitre

- Durée estimée : 1 h à 1 h 30
- Livrable : une machine à états claire et extensible
- Compétence validée : concevoir une architecture compréhensible et évolutive

---

## La machine à états

Notre jeu possède cinq états distincts :

```
       ┌─────────┐
 start │         │
  ───► │  Intro  │
       │         │
       └────┬────┘
            │ clic / touche
            ▼
       ┌─────────┐      score >= cible      ┌─────┐
       │ Playing │ ─────────────────────── ► │ Win │
       │         │                           └─────┘
       └────┬────┘
            │ score < cible
            ▼
       ┌──────────┐   premier game over    ┌──────────────────────┐
       │ GameOver │ ──────────────────────► │ PermanentGameOver    │
       └──────────┘  (drapeau écrit)        │ (drapeau lu au boot) │
                                            └──────────────────────┘
```

```admonish note title="Note débutant"
L'état `PermanentGameOver` est un aperçu de la version finale.
Dans ce chapitre, concentrez-vous surtout sur `Intro`, `Playing`, `Win` et `GameOver`.
Le comportement permanent est implémenté en détail au chapitre 7.
```

---

## Implémentation

Voici le `src/main.rs` complet de ce chapitre. Nous remplaçons la boucle
vide du chapitre 1 par une machine à états fonctionnelle.

```rust
// src/main.rs
use macroquad::prelude::*;

// ── Modules (vides pour l'instant, remplis dans les chapitres suivants) ──
mod intro;
mod game;
mod persistence;
mod ui;

// ── État global du jeu ────────────────────────────────────────────────────

/// Tous les états possibles du jeu.
/// Chaque variante peut embarquer les données propres à cet état.
#[derive(Debug, Clone, PartialEq)]
pub enum GameState {
    /// Scène d'intro avec les yeux numériques.
    Intro,
    /// Partie en cours.
    Playing,
    /// Le joueur a atteint le score cible.
    Win { final_score: i32 },
    /// Le joueur a raté cette fois-ci.
    GameOver,
    /// Bloqué définitivement (drapeau persistant trouvé au démarrage).
    PermanentGameOver,
}

// ── Configuration de la fenêtre ───────────────────────────────────────────

fn window_conf() -> Conf {
    Conf {
        window_title: "Chest Quest".to_string(),
        window_width: 800,
        window_height: 600,
        window_resizable: false,
        ..Default::default()
    }
}

// ── Point d'entrée ────────────────────────────────────────────────────────

#[macroquad::main(window_conf)]
async fn main() {
    // Au démarrage, on vérifie les drapeaux de sauvegarde (chapitre 7).
    // Pour l'instant on commence toujours par l'intro.
    let mut state = GameState::Intro;

    loop {
        clear_background(Color::from_hex(0x1a1a2e));

        // Déléguer le rendu et la logique à l'état courant.
        state = match state {
            GameState::Intro            => draw_intro().await,
            GameState::Playing          => draw_playing().await,
            GameState::Win { .. }       => draw_win(&state).await,
            GameState::GameOver         => draw_game_over().await,
            GameState::PermanentGameOver => draw_permanent_game_over().await,
        };

        next_frame().await;
    }
}

// ── Stubs des écrans (remplis dans les chapitres suivants) ────────────────

async fn draw_intro() -> GameState {
    draw_text("INTRO, appuyez sur [Entrée]", 200.0, 300.0, 30.0, WHITE);
    if is_key_pressed(KeyCode::Enter) {
        return GameState::Playing;
    }
    GameState::Intro
}

async fn draw_playing() -> GameState {
    draw_text("JEU EN COURS, [G] game over  [W] victoire", 100.0, 300.0, 24.0, WHITE);
    if is_key_pressed(KeyCode::G) { return GameState::GameOver; }
    if is_key_pressed(KeyCode::W) { return GameState::Win { final_score: 95 }; }
    GameState::Playing
}

async fn draw_win(state: &GameState) -> GameState {
    if let GameState::Win { final_score } = state {
        let msg = format!("VICTOIRE ! Score : {}, [R] rejouer", final_score);
        draw_text(&msg, 150.0, 300.0, 28.0, GOLD);
    }
    if is_key_pressed(KeyCode::R) { return GameState::Intro; }
    state.clone()
}

async fn draw_game_over() -> GameState {
    draw_text("GAME OVER, [R] réessayer", 200.0, 300.0, 28.0, RED);
    if is_key_pressed(KeyCode::R) { return GameState::Intro; }
    GameState::GameOver
}

async fn draw_permanent_game_over() -> GameState {
    draw_text("Vous ne pouvez plus jouer.", 200.0, 280.0, 28.0, RED);
    draw_text("Peut-être qu'une réinitialisation s'impose…", 100.0, 320.0, 22.0, GRAY);
    GameState::PermanentGameOver
}
```

Créez également les fichiers modules vides pour que le compilateur soit content :

```bash
touch src/intro.rs src/game.rs src/persistence.rs src/ui.rs
```

Si vous êtes sous PowerShell (Windows), utilisez :

```powershell
New-Item src/intro.rs -ItemType File
New-Item src/game.rs -ItemType File
New-Item src/persistence.rs -ItemType File
New-Item src/ui.rs -ItemType File
```

Lancez avec `cargo run`, vous pouvez naviguer entre les états avec les touches.

---

## Explication du code

### `pub enum GameState`

Une `enum` Rust est l'outil idéal pour une machine à états :

- **Exhaustive**, le compilateur vous force à traiter tous les cas
- **Expressive**, chaque variante peut porter ses propres données
  (`Win { final_score: i32 }` transporte le score directement)
- **Zéro overhead**, pas d'allocation dynamique

### `match state { ... }`

Le `match` est le cœur de la machine à états. Chaque bras renvoie le
*prochain* état. Si rien ne change, la fonction retourne l'état courant.

```rust
state = match state {
    GameState::Intro   => draw_intro().await,
    GameState::Playing => draw_playing().await,
    // ...
};
```

### Modules vides

Déclarer `mod intro;` force Rust à chercher `src/intro.rs`. Les modules
sont vides pour l'instant : nous les remplirons chapitre par chapitre.

---

## Structure finale de ce chapitre

```
chest-quest/
├── Cargo.toml
└── src/
    ├── main.rs         ← machine à états + squelettes
    ├── intro.rs        ← (vide)
    ├── game.rs         ← (vide)
    ├── persistence.rs  ← (vide)
    └── ui.rs           ← (vide)
```

---

## Défis

```admonish note title="Défi 1"
Expliquez ce que garantit un `match` exhaustif dans une machine à états Rust.
```

```admonish note title="Défi 2"
Justifiez le choix de `Win { final_score: i32 }` plutôt qu'un score global partagé.
```

```admonish note title="Défi 3"
Expliquez pourquoi il est utile de conserver `PermanentGameOver` dans l'architecture,
même avant l'implémentation complète de la persistance.
```

## Corrections

```admonish example title="Correction 1"
Si une nouvelle variante est ajoutée à `GameState` sans être traitée dans le `match`,
le compilateur refuse de compiler. Vous ne pouvez pas oublier un état par accident.
```

```admonish example title="Correction 2"
`final_score` n'a de sens que dans l'état `Win`. Le mettre dans la variante évite
des données globales inutiles ou invalides dans les autres états.
```

```admonish example title="Correction 3"
Garder `PermanentGameOver` dès maintenant évite des refactors lourds plus tard.
Vous posez d'abord la structure, puis vous branchez la logique au chapitre 7.
```

---

## Challenge avancé

Ajoutez un état `Paused` qui suspend le jeu quand le joueur appuie sur `Échap`,
et le reprend quand il rappuie. L'état `Paused` doit se souvenir de l'état
précédent pour y retourner.

```admonish tip title="Indice"
`Paused { previous: Box<GameState> }`, pourquoi `Box` ?
```
