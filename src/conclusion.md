# Conclusion

Félicitations - vous avez construit **Chest Quest** de zéro à un jeu distribuable,
chapitre par chapitre.

Vous avez maintenant une base solide pour continuer à pratiquer le développement
jeu en Rust avec une méthode claire : construire, tester, itérer, publier.

---

## Ce que vous avez appris

### Macroquad

| Concept | Chapitre |
|---------|----------|
| Fenêtre, boucle de jeu, `next_frame` | 1 |
| Dessin de primitives (cercles, rectangles, texte) | 3, 4 |
| Détection de clics souris et touches clavier | 3, 4 |
| Delta-time et animations indépendantes du framerate | 3, 5 |
| Centrage de texte avec `measure_text` | 3, 5 |
| Build desktop et WASM | 9 |

### Architecture Rust

| Concept | Chapitre |
|---------|----------|
| Machine à états avec `enum` | 2 |
| Modules (`mod`) et responsabilités séparées | 2 |
| Structs avec méthodes `update` / `draw` | 3, 4 |
| `Option::get_or_insert_with` | 5 |
| Sérialisation avec `serde` + `serde_json` | 6 |
| Chemins système multiplateforme (`dirs`) | 6 |
| Obfuscation XOR + Base64 | 7 |
| Permissions Unix (`chmod 444`) | 7 |
| Design d'extension avec `enum` et `Option` | 8 |

---

## La mécanique des deux drapeaux - rétrospective

Ce système illustre un concept important en conception de jeu : **les contraintes
créent l'engagement**. Le Game Over permanent force le joueur à prendre
chaque partie au sérieux. Le puzzle de réinitialisation récompense la curiosité.

Du point de vue technique, il montre aussi les limites de la sécurité côté client :
rien ne peut être rendu totalement impossible à contourner si le joueur contrôle sa machine.
Le but n'était pas la sécurité absolue, c'était l'expérience de jeu.

---

## Extensions possibles

Maintenant que les bases sont là, voici des idées d'extensions :

### Gameplay
- [ ] Son et musique avec `macroquad::audio`
- [ ] Animations de coffre qui s'ouvre (frame par frame)
- [ ] Effets de particules sur la victoire
- [ ] Mode "difficulté croissante" (score cible augmente à chaque victoire)
- [ ] Classement en ligne (serveur REST simple)

### Technique
- [ ] Écran de chargement avec barre de progression
- [ ] Système d'options (volume, plein écran)
- [ ] Sauvegarde chiffrée avec `chacha20poly1305`
- [ ] Support gamepad avec `macroquad::input`

### Modifieurs (chapitre 8)
- [ ] UI d'inventaire complète
- [ ] Système de récompenses basé sur les streaks
- [ ] Modifieurs négatifs (malédictions)

---

## Et ensuite ?

Pour continuer à progresser, appliquez la même méthode sur un mini-projet personnel :

- Choisir une mécanique simple
- Prototyper rapidement
- Structurer la logique avec des états
- Ajouter une persistance minimale
- Préparer une build partageable

Référez-vous au chapitre 9 et à l'annexe pour la checklist de diffusion.

---

## Ressources pour aller plus loin

| Ressource | Description |
|-----------|-------------|
| [macroquad.rs](https://macroquad.rs) | Documentation officielle + exemples |
| [docs.rs/macroquad](https://docs.rs/macroquad/latest/macroquad/) | API complète |
| [Le Livre Rust](https://doc.rust-lang.org/book/) | Référence du langage |
| [Rust by Example](https://doc.rust-lang.org/rust-by-example/) | Exemples courts |
| [mq.agical.se](https://mq.agical.se) | Tutoriel Macroquad en anglais (inspiration de ce livre) |
| [r/rust_gamedev](https://reddit.com/r/rust_gamedev) | Communauté |

---

## Code source complet

Le code source intégral du jeu - tel qu'il est à la fin du chapitre 7 -
est reproduit ci-dessous pour référence.

```admonish note title="Note de cohérence"
La version ci-dessous inclut aussi `mod modifiers;` (chapitre 8).
Si vous suivez uniquement le parcours de base
`01 → 02 → 03 → 04 → 05 → 06 → 07 → 09`, retirez cette ligne.
```

<details>
<summary>src/main.rs - version finale</summary>

```rust
use macroquad::prelude::*;

mod intro;
mod game;
mod persistence;
mod ui;
mod modifiers;

use intro::IntroScene;
use game::{GameBoard, GameResult};
use ui::{WinScreen, GameOverScreen};

#[derive(Debug, Clone, PartialEq)]
pub enum GameState {
    Intro,
    Playing,
    Win { final_score: i32 },
    GameOver,
    PermanentGameOver,
}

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
    let startup = persistence::check_startup();
    let mut save = startup.save;

    save.total_runs += 1;
    let _ = persistence::write_save(&save);

    let mut state = if startup.permanent {
        GameState::PermanentGameOver
    } else {
        GameState::Intro
    };

    let eye_texture = load_texture("assets/eye.png").await.unwrap();
    let background_texture = load_texture("assets/background.png").await.unwrap();

    let mut intro_scene  = IntroScene::new(eye_texture, background_texture);
    let mut board        = GameBoard::new();
    let mut win_screen:  Option<WinScreen>      = None;
    let mut go_screen:   Option<GameOverScreen>  = None;

    loop {
        clear_background(Color::from_hex(0x1a1a2e));
        let dt = get_frame_time();

        state = match state {
            GameState::Intro => {
                if intro_scene.update(dt) {
                    intro_scene = IntroScene::new(eye_texture, background_texture);
                    board = GameBoard::new();
                    GameState::Playing
                } else {
                    intro_scene.draw();
                    GameState::Intro
                }
            }

            GameState::Playing => {
                board.update();
                board.draw();
                match board.result {
                    GameResult::Win => {
                        let s = board.total_score;
                        save.record_score(s);
                        let _ = persistence::write_save(&save);
                        GameState::Win { final_score: s }
                    }
                    GameResult::Lose   => GameState::GameOver,
                    GameResult::InProgress => GameState::Playing,
                }
            }

            GameState::Win { final_score } => {
                let screen = win_screen
                    .get_or_insert_with(|| WinScreen::new(final_score));
                board.draw();
                if screen.update(dt) {
                    win_screen = None;
                    intro_scene = IntroScene::new(eye_texture, background_texture);
                    GameState::Intro
                } else {
                    screen.draw();
                    GameState::Win { final_score }
                }
            }

            GameState::GameOver => {
                persistence::seal_game_over(&mut save);
                let total = board.total_score;
                let screen = go_screen
                    .get_or_insert_with(|| GameOverScreen::new(total, true));
                board.draw();
                if screen.update(dt) {
                    go_screen = None;
                    GameState::PermanentGameOver
                } else {
                    screen.draw();
                    GameState::GameOver
                }
            }

            GameState::PermanentGameOver => {
                let screen = go_screen
                    .get_or_insert_with(|| GameOverScreen::new(0, true));
                screen.draw();
                GameState::PermanentGameOver
            }
        };

        next_frame().await;
    }
}
```

</details>

---

Bonne continuation dans votre pratique du développement de jeux en Rust.
