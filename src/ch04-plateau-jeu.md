# Le plateau de jeu : coffres et background

![Plateau de jeu](images/placeholder-image.png)

L'intro est posée. Il est temps de construire le **cœur du jeu** :
un plateau avec 9 coffres disposés en grille 3 × 3. Le joueur devra en
choisir 3 pour tenter d'atteindre le score cible.

## Objectifs du chapitre

- Durée estimée : 2 h
- Livrable : un gameplay principal fonctionnel et testable
- Compétence validée : implémenter une boucle de jeu claire avec interactions souris

Dans ce chapitre, nous gérons :
- Le **fond** (sprite partagé avec l'intro)
- Les **sprites de coffres** (fermés, hovered, sélectionnés, ouverts)
- Les **contours** de chaque coffre (sprite positions, détection de clic)
- La **grille** avec espacement automatique
- La **détection de survol et de clic** à la souris

---

## Conception de la `Chest`

Chaque coffre a besoin de :

```
Chest
├── rect              : Rect, position et taille dans l'écran
├── points            : i32, valeur cachée (révélée à l'ouverture)
├── state             : ChestState, Closed | Hovered | Selected | Revealed
├── texture_closed    : Texture2D, sprite du coffre fermé
├── texture_open      : Texture2D, sprite du coffre ouvert
├── texture_border    : Texture2D, sprite du contour/sélection
```

Un coffre peut être dans quatre états visuels :

| `ChestState` | Visuel |
|---|---|
| `Closed` | Sprite fermé (le coffre de base) |
| `Hovered` | Sprite + contour lumineux par-dessus (le sprite border) |
| `Selected` | Sprite + contour de sélection (sélectionné en attente) |
| `Revealed` | Sprite ouvert + affichage du score |

```admonish info title="À propos du contour"
Le contour (`texture_border`) est un sprite semi-transparent que vous dessinez
par-dessus le coffre pour indiquer le survol ou la sélection. Alternativement,
les quatre états pourraient avoir chacun leur propre sprite complet.
```

---

## Code, `src/game.rs`

```rust
// src/game.rs
use macroquad::prelude::*;

// ── Constantes de jeu ─────────────────────────────────────────────────────

pub const GRID_COLS:          usize = 3;
pub const GRID_ROWS:          usize = 3;
pub const CHEST_COUNT:        usize = GRID_COLS * GRID_ROWS; // 9
pub const CHESTS_TO_OPEN:     usize = 3;  // le joueur en choisit 3
pub const TARGET_SCORE:       i32   = 80; // score à atteindre pour gagner
pub const MIN_CHEST_POINTS:   i32   = 5;
pub const MAX_CHEST_POINTS:   i32   = 50;

// Dimensions d'un coffre et espacement de la grille.
const CHEST_W:  f32 = 120.0;
const CHEST_H:  f32 = 100.0;
const CHEST_GAP: f32 = 24.0;

// ── État visuel d'un coffre ───────────────────────────────────────────────

#[derive(Debug, Clone, PartialEq)]
pub enum ChestState {
    Closed,
    Hovered,
    Selected,
    Revealed,
}

// ── Struct Chest ──────────────────────────────────────────────────────────

#[derive(Debug, Clone)]
pub struct Chest {
    pub rect:            Rect,
    pub points:          i32,
    pub state:           ChestState,
    /// Sprite du coffre fermé.
    texture_closed:      Texture2D,
    /// Sprite du coffre ouvert.
    texture_open:        Texture2D,
    /// Sprite du contour/border (hovered, selected).
    texture_border:      Texture2D,
}

impl Chest {
    fn new(rect: Rect, points: i32, closed: Texture2D, open: Texture2D, border: Texture2D) -> Self {
        Self {
            rect,
            points,
            state: ChestState::Closed,
            texture_closed: closed,
            texture_open: open,
            texture_border: border,
        }
    }

    pub fn is_selected(&self) -> bool {
        matches!(self.state, ChestState::Selected | ChestState::Revealed)
    }

    /// Dessine le coffre selon son état (sprites + texte).
    pub fn draw(&self) {
        let sprite = if matches!(self.state, ChestState::Revealed) {
            self.texture_open
        } else {
            self.texture_closed
        };

        // Dessine le sprite du coffre.
        draw_texture_ex(
            sprite,
            self.rect.x,
            self.rect.y,
            WHITE,
            DrawTextureParams {
                dest_size: Some(vec2(self.rect.w, self.rect.h)),
                ..Default::default()
            },
        );

        // Dessine le contour si hovered ou selected.
        if matches!(self.state, ChestState::Hovered | ChestState::Selected) {
            let border_tint = match self.state {
                ChestState::Hovered  => Color::from_hex(0xffd700), // or
                ChestState::Selected => Color::from_hex(0x00ff66), // vert
                _                    => WHITE,
            };
            draw_texture_ex(
                self.texture_border,
                self.rect.x,
                self.rect.y,
                border_tint,
                DrawTextureParams {
                    dest_size: Some(vec2(self.rect.w, self.rect.h)),
                    ..Default::default()
                },
            );
        }

        // Affiche le score si révélé.
        if matches!(self.state, ChestState::Revealed) {
            self.draw_score();
        }
    }

    fn draw_score(&self) {
        let cx = self.rect.x + self.rect.w * 0.5;
        let cy = self.rect.y + self.rect.h * 0.5;
        let label = format!("{}", self.points);
        let font_size = 32.0_f32;
        let tw = measure_text(&label, None, font_size as u16, 1.0).width;
        let color = if self.points >= 30 { GOLD } else { Color::from_hex(0xaaaaaa) };
        draw_text(&label, cx - tw * 0.5, cy + font_size * 0.35, font_size, color);
        draw_text("pts", cx - 12.0, cy + font_size * 0.35 + 16.0, 14.0, GRAY);
    }
}

// ── Plateau de jeu ────────────────────────────────────────────────────────

pub struct GameBoard {
    pub chests:         Vec<Chest>,
    pub selected_count: usize,
    pub total_score:    i32,
    pub result:         GameResult,
    background:         Texture2D,
}

#[derive(Debug, Clone, PartialEq)]
pub enum GameResult {
    InProgress,
    Win,
    Lose,
}

impl GameBoard {
    /// Crée un nouveau plateau avec des points aléatoires.
    /// Les textures des coffres et du background doivent être chargées au préalable.
    pub fn new(
        bg: Texture2D,
        chest_closed: Texture2D,
        chest_open: Texture2D,
        chest_border: Texture2D,
    ) -> Self {
        let chests = build_chest_grid(chest_closed, chest_open, chest_border);
        Self {
            chests,
            selected_count: 0,
            total_score:    0,
            result:         GameResult::InProgress,
            background:     bg,
        }
    }

    /// Met à jour les états (survol souris).
    pub fn update(&mut self) {
        if self.result != GameResult::InProgress {
            return;
        }
        let mouse = mouse_position().into(); // Vec2
        let mouse_vec: Vec2 = mouse;

        for chest in &mut self.chests {
            if chest.state == ChestState::Selected || chest.state == ChestState::Revealed {
                continue; // ne pas interagir avec les coffres déjà sélectionnés
            }
            if chest.rect.contains(mouse_vec) {
                chest.state = ChestState::Hovered;
            } else {
                chest.state = ChestState::Closed;
            }
        }

        // Gestion du clic.
        if is_mouse_button_pressed(MouseButton::Left) {
            self.handle_click(mouse_vec);
        }
    }

    fn handle_click(&mut self, pos: Vec2) {
        if self.selected_count >= CHESTS_TO_OPEN {
            return; // déjà 3 sélectionnés
        }

        for chest in &mut self.chests {
            if chest.state == ChestState::Hovered && chest.rect.contains(pos) {
                chest.state = ChestState::Revealed;
                self.total_score += chest.points;
                self.selected_count += 1;
                break;
            }
        }

        // Vérifier si on a fini de sélectionner.
        if self.selected_count >= CHESTS_TO_OPEN {
            self.result = if self.total_score >= TARGET_SCORE {
                GameResult::Win
            } else {
                GameResult::Lose
            };
        }
    }

    pub fn draw(&self) {
        draw_background(self.background);
        draw_hud(self.selected_count, self.total_score);
        for chest in &self.chests {
            chest.draw();
        }
    }
}

// ── Fonctions de construction ─────────────────────────────────────────────

/// Génère les 9 coffres placés en grille centrée dans l'écran.
fn build_chest_grid(
    chest_closed: Texture2D,
    chest_open: Texture2D,
    chest_border: Texture2D,
) -> Vec<Chest> {
    let sw = screen_width();
    let sh = screen_height();

    let total_w = GRID_COLS as f32 * CHEST_W + (GRID_COLS - 1) as f32 * CHEST_GAP;
    let total_h = GRID_ROWS as f32 * CHEST_H + (GRID_ROWS - 1) as f32 * CHEST_GAP;
    let start_x = (sw - total_w) * 0.5;
    let start_y = (sh - total_h) * 0.5 + 30.0; // décalé vers le bas pour le HUD

    let mut chests = Vec::with_capacity(CHEST_COUNT);

    for row in 0..GRID_ROWS {
        for col in 0..GRID_COLS {
            let x = start_x + col as f32 * (CHEST_W + CHEST_GAP);
            let y = start_y + row as f32 * (CHEST_H + CHEST_GAP);
            let points = gen_range(MIN_CHEST_POINTS, MAX_CHEST_POINTS + 1);
            chests.push(Chest::new(
                Rect::new(x, y, CHEST_W, CHEST_H),
                points,
                chest_closed,
                chest_open,
                chest_border,
            ));
        }
    }
    chests
}

// ── Dessin du fond et du HUD ──────────────────────────────────────────────

/// Fond de l'écran de jeu : affiche le sprite partagé.
fn draw_background(bg: Texture2D) {
    draw_texture(bg, 0.0, 0.0, WHITE);
}

/// HUD : objectif, coffres restants, score en cours.
fn draw_hud(selected: usize, score: i32) {
    let sw = screen_width();
    // Barre semi-transparente en haut.
    draw_rectangle(0.0, 0.0, sw, 48.0, Color::from_rgba(0, 0, 0, 180));

    let left  = format!("Objectif : {} pts", TARGET_SCORE);
    let mid   = format!("Coffres : {}/{}", selected, CHESTS_TO_OPEN);
    let right = format!("Score : {}", score);

    draw_text(&left,  16.0,       32.0, 22.0, Color::from_hex(0xffd700));
    let mw = measure_text(&mid, None, 22, 1.0).width;
    draw_text(&mid,   (sw - mw) * 0.5, 32.0, 22.0, WHITE);
    let rw = measure_text(&right, None, 22, 1.0).width;
    draw_text(&right, sw - rw - 16.0,  32.0, 22.0, Color::from_hex(0x00ff88));
}
```

---

## Ressources requises

Assurez-vous que le dossier `assets/` du projet contient :

```
assets/
├── background.png      ← fond partagé (800×600 px, ou votre résolution)
├── chest-closed.png    ← sprite coffre fermé (ex. 120×100 px)
├── chest-open.png      ← sprite coffre ouvert (mêmes dimensions)
├── chest-border.png    ← sprite contour/sélection semi-transparent
├── eye.png             ← sprite œil (ex. 120×100 px)
```

Les sprites sont chargés au démarrage du jeu et réutilisés pour chaque coffre/scène.

---

## Mise à jour de `src/main.rs`

```rust
// Au démarrage, chargez toutes les textures :
let bg_texture = load_texture("assets/background.png").await;
let chest_closed = load_texture("assets/chest-closed.png").await;
let chest_open = load_texture("assets/chest-open.png").await;
let chest_border = load_texture("assets/chest-border.png").await;
let eye_texture = load_texture("assets/eye.png").await;

// Ajoutez en haut de main.rs :
use game::{GameBoard, GameResult};

// Dans main(), avant la loop :
let mut board = GameBoard::new(bg_texture, chest_closed, chest_open, chest_border);

// Dans la loop, bras Playing :
GameState::Playing => {
    let dt = get_frame_time();
    board.update();
    board.draw();

    match board.result {
        GameResult::Win  => {
            let s = board.total_score;
            board = GameBoard::new(bg_texture, chest_closed, chest_open, chest_border);
            GameState::Win { final_score: s }
        }
        GameResult::Lose => {
            board = GameBoard::new(bg_texture, chest_closed, chest_open, chest_border);
            GameState::GameOver
        }
        GameResult::InProgress => GameState::Playing,
    }
}
```
```

---

## Explication du code

### `draw_texture_ex` pour le scaling

```rust
draw_texture_ex(
    sprite,
    x, y,
    WHITE,
    DrawTextureParams {
        dest_size: Some(vec2(width, height)),
        ..Default::default()
    },
);
```

`draw_texture_ex` permet de redimensionner le sprite à la volte. Le sprite
s'affiche à la taille `(CHEST_W, CHEST_H)` peu importe sa résolution originelle.

### Teintage des sprites

```rust
let border_tint = match self.state {
    ChestState::Hovered  => Color::from_hex(0xffd700), // or
    ChestState::Selected => Color::from_hex(0x00ff66), // vert
    _                    => WHITE,
};
draw_texture_ex(self.texture_border, ..., border_tint, ...);
```

En multipliant la couleur d'un sprite, vous pouvez le teinter. `WHITE` laisse le sprite
inchangé, tandis qu'une autre couleur le colore. Idéal pour les effets visuels
de sélection.

Chaque struct gère ses responsabilités : `Chest` s'occupe de lui-même,
`GameBoard` gère la grille et les interactions, les fonctions libres s'occupent du dessin.

---

## Structure de ce chapitre

```
chest-quest/
└── src/
    ├── main.rs    ← utilise GameBoard
    ├── intro.rs
    └── game.rs    ← Chest + GameBoard + dessin
```

---

## Défis

```admonish note title="Défi 1"
Expliquez pourquoi `Rect::contains` est préférable à des comparaisons manuelles
de coordonnées dans ce contexte.
```

```admonish note title="Défi 2"
Décrivez précisément ce qu'il se passe si le joueur clique après avoir déjà
sélectionné 3 coffres.
```

```admonish note title="Défi 3"
Justifiez pourquoi `board = GameBoard::new()` est exécuté avant la transition d'état.
```

## Corrections

```admonish example title="Correction 1"
`Rect::contains` améliore la lisibilité, réduit les erreurs de bornes,
et évite de dupliquer des conditions sur tous les coffres.
```

```admonish example title="Correction 2"
Le clic est ignoré : `handle_click` sort immédiatement quand
`selected_count >= CHESTS_TO_OPEN`.
```

```admonish example title="Correction 3"
Le nouveau plateau doit être prêt avant d'entrer à nouveau dans `Playing`.
Sinon, l'ancienne partie risque d'être relue une frame de trop.
```

---

## Challenge avancé

Ajoutez un effet de **survol progressif** : au lieu de changer instantanément
de couleur, le contour du coffre devient progressivement plus lumineux
quand la souris le survole (interpolation linéaire sur 0.15 s).

```admonish tip title="Indice"
Ajoutez un champ `hover_t: f32` dans `Chest` et utilisez
`get_frame_time()` + `lerp` (ou interpolation manuelle).
```
