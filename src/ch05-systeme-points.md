# Le système de points

![Écrans win et game over](images/placeholder-image.png)

La mécanique de jeu est posée. Nous allons maintenant peaufiner
le **système de scoring**, afficher les écrans de résultat, et préparer
le terrain pour la sauvegarde.

## Objectifs du chapitre

- Durée estimée : 1 h 30
- Livrable : des écrans de résultat propres et une boucle de rejouabilité
- Compétence validée : produire du feedback joueur utile et motivant

Ce chapitre couvre :
- L'écran de **victoire** avec le score détaillé
- L'écran de **Game Over** avec le score obtenu vs le score cible
- Un **écran de transition** avant d'afficher le résultat (suspense)
- La logique de **rejeu** (nouvelle partie depuis l'intro)

---

## Écrans de résultat dans `src/ui.rs`

Nous allons centraliser les fonctions de dessin des écrans de résultat
dans le module `ui`, pour ne pas alourdir `main.rs`.

```rust
// src/ui.rs
use macroquad::prelude::*;
use crate::game::TARGET_SCORE;

// ── Écran Victoire ────────────────────────────────────────────────────────

pub struct WinScreen {
    final_score: i32,
    /// Animation d'apparition (0.0 → 1.0).
    alpha:       f32,
}

impl WinScreen {
    pub fn new(final_score: i32) -> Self {
        Self { final_score, alpha: 0.0 }
    }

    /// Met à jour l'animation. Retourne `true` quand le joueur veut rejouer.
    pub fn update(&mut self, dt: f32) -> bool {
        self.alpha = (self.alpha + dt * 2.0).min(1.0);
        self.alpha >= 1.0
            && (is_mouse_button_pressed(MouseButton::Left)
                || is_key_pressed(KeyCode::Enter)
                || is_key_pressed(KeyCode::Space))
    }

    pub fn draw(&self) {
        let sw = screen_width();
        let sh = screen_height();
        let a  = (self.alpha * 255.0) as u8;

        // Voile sombre.
        draw_rectangle(0.0, 0.0, sw, sh, Color::from_rgba(0, 0, 0, a / 2));

        let cy = sh * 0.4;

        // Titre.
        let title = "VICTOIRE !";
        let tw    = measure_text(title, None, 64, 1.0).width;
        draw_text_with_alpha(title, (sw - tw) * 0.5, cy, 64.0,
                             Color::from_hex(0xffd700), a);

        // Score.
        let score_txt = format!("Score : {} / {} requis", self.final_score, TARGET_SCORE);
        let sw2 = measure_text(&score_txt, None, 30, 1.0).width;
        draw_text_with_alpha(&score_txt, (sw - sw2) * 0.5, cy + 60.0, 30.0, WHITE, a);

        // Note sur la performance.
        let margin = self.final_score - TARGET_SCORE;
        let note = if margin >= 40 {
            "Excellent ! Vous avez de la chance… ou du talent."
        } else if margin >= 15 {
            "Bien joué ! Un peu de chance n'a pas nui."
        } else {
            "De justesse ! Chaque point comptait."
        };
        let nw = measure_text(note, None, 22, 1.0).width;
        draw_text_with_alpha(note, (sw - nw) * 0.5, cy + 100.0, 22.0,
                             Color::from_hex(0xaaffaa), a);

        // Invite.
        let hint = "[ clic / Entrée ] rejouer";
        let hw   = measure_text(hint, None, 20, 1.0).width;
        draw_text_with_alpha(hint, (sw - hw) * 0.5, sh * 0.78, 20.0,
                             Color::from_rgba(200, 200, 200, 200), a);
    }
}

// ── Écran Game Over ───────────────────────────────────────────────────────

pub struct GameOverScreen {
    final_score: i32,
    alpha:       f32,
    /// `true` = game over permanent (ne peut plus rejouer).
    permanent:   bool,
}

impl GameOverScreen {
    pub fn new(final_score: i32, permanent: bool) -> Self {
        Self { final_score, alpha: 0.0, permanent }
    }

    /// Retourne `true` quand le joueur appuie pour continuer.
    /// Toujours `false` si `permanent == true`.
    pub fn update(&mut self, dt: f32) -> bool {
        self.alpha = (self.alpha + dt * 1.5).min(1.0);
        if self.permanent {
            return false;
        }
        self.alpha >= 1.0
            && (is_mouse_button_pressed(MouseButton::Left)
                || is_key_pressed(KeyCode::Enter))
    }

    pub fn draw(&self) {
        let sw = screen_width();
        let sh = screen_height();
        let a  = (self.alpha * 255.0) as u8;

        draw_rectangle(0.0, 0.0, sw, sh, Color::from_rgba(0, 0, 0, a * 2 / 3));

        let cy = sh * 0.38;

        // Titre.
        let title = if self.permanent { "C'EST FINI." } else { "GAME OVER" };
        let tw    = measure_text(title, None, 64, 1.0).width;
        draw_text_with_alpha(title, (sw - tw) * 0.5, cy, 64.0,
                             Color::from_rgba(220, 30, 30, a), a);

        // Score.
        let score_txt = format!(
            "Score : {},  Objectif : {},  Manque : {}",
            self.final_score,
            TARGET_SCORE,
            TARGET_SCORE - self.final_score
        );
        let stw = measure_text(&score_txt, None, 24, 1.0).width;
        draw_text_with_alpha(&score_txt, (sw - stw) * 0.5, cy + 55.0, 24.0,
                             Color::from_hex(0xdddddd), a);

        if self.permanent {
            // Message mystérieux pour le game over permanent.
            let lines = &[
                "Cette partie est terminée. Pour toujours.",
                "",
                "Peut-être qu'une certaine… réinitialisation s'impose.",
                "Cherchez bien.",
            ];
            for (i, &line) in lines.iter().enumerate() {
                let lw = measure_text(line, None, 20, 1.0).width;
                draw_text_with_alpha(
                    line,
                    (sw - lw) * 0.5,
                    cy + 110.0 + i as f32 * 30.0,
                    20.0,
                    Color::from_rgba(160, 160, 160, a),
                    a,
                );
            }
        } else {
            let hint = "[ clic / Entrée ] retour à l'intro";
            let hw   = measure_text(hint, None, 20, 1.0).width;
            draw_text_with_alpha(hint, (sw - hw) * 0.5, sh * 0.75, 20.0,
                                 Color::from_rgba(180, 180, 180, a), a);
        }
    }
}

// ── Utilitaire ────────────────────────────────────────────────────────────

/// Dessine du texte avec un canal alpha supplémentaire
/// (pour les animations de fondu).
pub fn draw_text_with_alpha(text: &str, x: f32, y: f32, size: f32, color: Color, alpha: u8) {
    let c = Color::from_rgba(
        (color.r * 255.0) as u8,
        (color.g * 255.0) as u8,
        (color.b * 255.0) as u8,
        ((color.a * 255.0) as u8).min(alpha),
    );
    draw_text(text, x, y, size, c);
}
```

---

## Mise à jour de `src/main.rs`

```rust
// Ajouts en haut de main.rs :
use ui::{WinScreen, GameOverScreen};

// Dans main(), avant la loop :
let mut win_screen: Option<WinScreen>      = None;
let mut go_screen:  Option<GameOverScreen> = None;

// Bras Win dans le match :
GameState::Win { final_score } => {
    let screen = win_screen.get_or_insert_with(|| WinScreen::new(final_score));
    board.draw(); // fond visible en dessous
    if screen.update(get_frame_time()) {
        win_screen = None;
        intro_scene = IntroScene::new();
        GameState::Intro
    } else {
        screen.draw();
        GameState::Win { final_score }
    }
}

// Bras GameOver :
GameState::GameOver => {
    let permanent = false; // sera vrai au chapitre 7
    let screen = go_screen.get_or_insert_with(|| {
        GameOverScreen::new(board.total_score, permanent)
    });
    board.draw();
    if screen.update(get_frame_time()) {
        go_screen = None;
        board = GameBoard::new();
        intro_scene = IntroScene::new();
        GameState::Intro
    } else {
        screen.draw();
        GameState::GameOver
    }
}
```

```admonish tip title="Astuce"
`Option::get_or_insert_with` crée l'écran la première fois
et le réutilise ensuite, pas de re-création à chaque frame.
```

---

## Explication du code

### Animation de fondu avec `alpha`

```rust
self.alpha = (self.alpha + dt * 2.0).min(1.0);
```

À chaque frame, `alpha` augmente en fonction du temps écoulé (`dt`).
`min(1.0)` empêche de dépasser 1. Le résultat : un fondu qui dure
environ 0.5 s indépendamment du framerate.

### `get_or_insert_with`

```rust
let screen = win_screen.get_or_insert_with(|| WinScreen::new(final_score));
```

Pattern idiomatique Rust pour initialiser lazily un `Option<T>` :
- Si `win_screen` est `None` → appelle la closure et stocke le résultat
- Si déjà `Some(screen)` → retourne la référence existante

Cela évite de créer un nouvel écran à chaque frame.

---

## Récapitulatif du flux de jeu complet

```
Intro
  │ dialogue terminé
  ▼
Playing  ──── 3 coffres ouverts, score >= 80 ──►  Win ──► Intro (rejouer)
  │
  └──── 3 coffres ouverts, score < 80 ──►  GameOver ──► Intro (rejouer)
                                                │
                                                └── (ch.7) permanent → bloqué
```

---

## Défis

```admonish note title="Défi 1"
Expliquez le choix de `permanent: bool` dans `GameOverScreen` plutôt que
de créer deux structs différentes.
```

```admonish note title="Défi 2"
`draw_text_with_alpha` est-elle indispensable ? Décrivez son intérêt réel.
```

```admonish note title="Défi 3"
Déduisez la valeur de `board.total_score` si aucun coffre n'a été ouvert.
```

## Corrections

```admonish example title="Correction 1"
Les deux écrans partagent presque tout. Un booléen garde l'implémentation simple
tant que seules quelques variations (texte/comportement) changent.
```

```admonish example title="Correction 2"
Elle n'est pas strictement indispensable, mais sert de wrapper DRY pour éviter
de répéter la conversion alpha en `u8` à chaque appel de dessin.
```

```admonish example title="Correction 3"
`board.total_score` vaut `0` tant qu'aucun coffre n'a été ouvert.
```

---

## Challenge avancé

Ajoutez un **classement des 3 meilleurs scores** affiché sur l'écran de victoire.
Pour l'instant, stockez la liste dans une `Vec<i32>` en mémoire (la persistance
arrive au chapitre suivant).

```admonish tip title="Indice"
Passez la liste à `WinScreen::new(final_score, &high_scores)`.
```
