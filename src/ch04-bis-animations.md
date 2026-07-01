# Les animations : sprites en séquence

Jusqu'à présent, nos coffres changent d'état instantanément : fermé → ouvert.
C'est fonctionnel, mais encore peu abouti visuellement.

## Objectifs du chapitre

- Durée estimée : 1 h à 1 h 30
- Livrable : des animations lisibles qui augmentent la qualité perçue
- Compétence validée : animer un système de sprites avec timing indépendant du framerate

Ce chapitre ajoute de la **vie** aux coffres avec des animations fluides :
- **Hover** → légère pulsation ou changement de sprite
- **Opening** → séquence d'images qui se succèdent
- **Open** → état final stable

Les animations transforment une interface statique en expérience engageante, c'est
le **détail qui fait la différence**.

---

## Concept : Frame-by-Frame Animation

Une animation est une **séquence de sprites** affichée en boucle à une certaine **fréquence (FPS)**.

```
Frame 0: chest_opening_01.png
Frame 1: chest_opening_02.png
Frame 2: chest_opening_03.png
Frame 3: chest_opening_04.png  ← répète ou reste sur cet état
```

Avec un delta-time, nous contrôlons la **vitesse** de l'animation indépendamment
du framerate du jeu.

---

## Structure des assets

Pour que cela fonctionne, nous avons besoin de plusieurs sprites :

```
assets/
├── background.png
├── eye.png
│
├── chest-closed.png           ← état idle
├── chest-hover-01.png         ← animation hover frame 1
├── chest-hover-02.png         ← animation hover frame 2
├── chest-hover-03.png         ← animation hover frame 3 (optionnel : boucle ou fusion)
│
├── chest-opening-01.png       ← animation d'ouverture frame 1
├── chest-opening-02.png       ← animation d'ouverture frame 2
├── chest-opening-03.png       ← animation d'ouverture frame 3
├── chest-opening-04.png       ← animation d'ouverture frame 4 (état final "open")
└── chest-border.png           ← contour/sélection (optionnel si inclus dans sprites)
```

```admonish tip title="Astuce"
Si vos ressources sont limitées, vous pouvez utiliser un
**atlas de textures** (une seule image avec plusieurs frames) et découper
les régions. Pour simplifier, ce chapitre utilise des fichiers séparés.
```

---

## Code, Struct `AnimatedChest`

Remplacez ou étendez la struct `Chest` pour inclure les animations :

```rust
// src/game.rs, mise à jour de Chest

use std::collections::HashMap;

/// État d'une animation.
#[derive(Debug, Clone, Copy, PartialEq)]
enum AnimationState {
    Idle,
    Hovering,      // animation de survol
    Opening,       // animation d'ouverture
    Open,          // état final (coffre ouvert)
}

/// Chest avec support des animations.
#[derive(Debug, Clone)]
pub struct Chest {
    pub rect:            Rect,
    pub points:          i32,
    pub state:           ChestState,
    
    // Textures statiques (fallback)
    texture_closed:      Texture2D,
    texture_open:        Texture2D,
    
    // Textures d'animation
    animation_state:     AnimationState,
    hover_frames:        Vec<Texture2D>,      // 2-3 frames
    opening_frames:      Vec<Texture2D>,      // 4-5 frames
    
    // Timing de l'animation
    anim_timer:          f32,
    anim_frame_duration: f32,                 // durée d'une frame (en secondes)
    current_frame:       usize,
}

impl Chest {
    /// Crée un nouveau coffre avec animations.
    fn new(
        rect: Rect,
        points: i32,
        closed: Texture2D,
        open: Texture2D,
        hover_frames: Vec<Texture2D>,
        opening_frames: Vec<Texture2D>,
    ) -> Self {
        Self {
            rect,
            points,
            state: ChestState::Closed,
            texture_closed: closed,
            texture_open: open,
            animation_state: AnimationState::Idle,
            hover_frames,
            opening_frames,
            anim_timer: 0.0,
            anim_frame_duration: 0.1,  // 100 ms par frame → 10 FPS d'anim
            current_frame: 0,
        }
    }

    /// Met à jour l'animation.
    pub fn update(&mut self, dt: f32) {
        // Détermine le nouvel état d'animation basé sur l'état du coffre.
        let new_anim_state = match self.state {
            ChestState::Closed   => AnimationState::Idle,
            ChestState::Hovered  => AnimationState::Hovering,
            ChestState::Selected => AnimationState::Hovering, // même animation
            ChestState::Revealed => AnimationState::Open,
        };

        // Si le state d'anim change, réinitialise le timer.
        if new_anim_state != self.animation_state {
            self.animation_state = new_anim_state;
            self.anim_timer = 0.0;
            self.current_frame = 0;
        }

        // Avance le timer et change de frame si nécessaire.
        self.anim_timer += dt;
        if self.anim_timer >= self.anim_frame_duration {
            self.anim_timer = 0.0;
            self.current_frame += 1;

            // Gère les limites (boucle ou arrêt selon l'animation).
            match self.animation_state {
                AnimationState::Hovering => {
                    if self.current_frame >= self.hover_frames.len() {
                        self.current_frame = 0; // boucle
                    }
                }
                AnimationState::Opening => {
                    if self.current_frame >= self.opening_frames.len() {
                        self.current_frame = self.opening_frames.len() - 1; // reste sur dernière frame
                    }
                }
                _ => {}
            }
        }
    }

    /// Retourne la texture courante selon l'état d'animation.
    fn get_current_texture(&self) -> Texture2D {
        match self.animation_state {
            AnimationState::Idle => self.texture_closed,
            AnimationState::Hovering => {
                if self.current_frame < self.hover_frames.len() {
                    self.hover_frames[self.current_frame]
                } else {
                    self.texture_closed
                }
            }
            AnimationState::Opening => {
                if self.current_frame < self.opening_frames.len() {
                    self.opening_frames[self.current_frame]
                } else {
                    self.texture_open
                }
            }
            AnimationState::Open => self.texture_open,
        }
    }

    /// Dessine le coffre avec sa texture animée.
    pub fn draw(&self) {
        let sprite = self.get_current_texture();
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

        // Affiche le score si ouvert.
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
```

---

## Mise à jour de `GameBoard`

Maintenant, `GameBoard` doit charger tous les frames d'animation et les passer
aux coffres :

```rust
// src/game.rs

pub struct GameBoard {
    pub chests:         Vec<Chest>,
    pub selected_count: usize,
    pub total_score:    i32,
    pub result:         GameResult,
    background:         Texture2D,
}

impl GameBoard {
    pub fn new(
        bg: Texture2D,
        chest_closed: Texture2D,
        chest_open: Texture2D,
        hover_frames: Vec<Texture2D>,
        opening_frames: Vec<Texture2D>,
    ) -> Self {
        let chests = build_chest_grid(chest_closed, chest_open, hover_frames, opening_frames);
        Self {
            chests,
            selected_count: 0,
            total_score:    0,
            result:         GameResult::InProgress,
            background:     bg,
        }
    }

    pub fn update(&mut self, dt: f32) {
        for chest in &mut self.chests {
            chest.update(dt);  // ← important : met à jour les animations
        }
        // … reste de la logique …
    }

    pub fn draw(&self) {
        draw_background(self.background);
        draw_hud(self.selected_count, self.total_score);
        for chest in &self.chests {
            chest.draw();
        }
    }
}

fn build_chest_grid(
    chest_closed: Texture2D,
    chest_open: Texture2D,
    hover_frames: Vec<Texture2D>,
    opening_frames: Vec<Texture2D>,
) -> Vec<Chest> {
    let sw = screen_width();
    let sh = screen_height();
    let total_w = GRID_COLS as f32 * CHEST_W + (GRID_COLS - 1) as f32 * CHEST_GAP;
    let total_h = GRID_ROWS as f32 * CHEST_H + (GRID_ROWS - 1) as f32 * CHEST_GAP;
    let start_x = (sw - total_w) * 0.5;
    let start_y = (sh - total_h) * 0.5 + 30.0;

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
                hover_frames.clone(),
                opening_frames.clone(),
            ));
        }
    }
    chests
}
```

---

## Mise à jour de `src/main.rs`

```rust
// Chargement des textures au démarrage

// Frames d'animation hover (boucle : 3 frames)
let hover_frames = vec![
    load_texture("assets/chest-hover-01.png").await,
    load_texture("assets/chest-hover-02.png").await,
    load_texture("assets/chest-hover-03.png").await,
];

// Frames d'animation ouverture (pas de boucle : 4 frames → reste sur la dernière)
let opening_frames = vec![
    load_texture("assets/chest-opening-01.png").await,
    load_texture("assets/chest-opening-02.png").await,
    load_texture("assets/chest-opening-03.png").await,
    load_texture("assets/chest-opening-04.png").await,  // = open state
];

// Créer la board avec les animations
let mut board = GameBoard::new(
    bg_texture,
    chest_closed,
    chest_open,
    hover_frames,
    opening_frames,
);

// Dans la loop, au bras Playing :
GameState::Playing => {
    let dt = get_frame_time();
    board.update(dt);    // ← MAJ les animations
    board.draw();
    // … reste de la logique …
}
```

---

## Explication du code

### Animation State Machine

```rust
match self.state {
    ChestState::Closed   => AnimationState::Idle,
    ChestState::Hovered  => AnimationState::Hovering,
    ChestState::Revealed => AnimationState::Open,
}
```

L'**état d'animation** dépend de l'**état du coffre**. C'est une transformation
d'état basique : les états du coffre sont mappés vers les états d'animation.

### Timer pour changer de frame

```rust
self.anim_timer += dt;
if self.anim_timer >= self.anim_frame_duration {
    self.anim_timer = 0.0;
    self.current_frame += 1;
}
```

Au lieu de baser les frames sur l'index du dessin (60 FPS × frame = pas indépendant),
nous utilisons un **timer** qui s'écoule en temps réel. Cela rend l'animation
**stable à tout FPS**.

### Boucle vs arrêt

```rust
AnimationState::Hovering => {
    if self.current_frame >= self.hover_frames.len() {
        self.current_frame = 0; // boucle continuellement
    }
}

AnimationState::Opening => {
    if self.current_frame >= self.opening_frames.len() {
        self.current_frame = self.opening_frames.len() - 1; // reste sur dernière frame
    }
}
```

- **Hover** : boucle infinie (tant que la souris est dessus)
- **Opening** : joue une fois puis s'arrête sur le dernier frame (le coffre ouvert)

### DRY : Réutiliser les frames dans tous les coffres

```rust
hover_frames.clone()        // clonage "gratuit" (les Texture2D sont des handles)
opening_frames.clone()
```

Tous les coffres partagent les **mêmes** vecteurs de textures. Le `clone()`
ne duplique que les handles (pointeurs), pas les images elles-mêmes en mémoire.

---

## Assets Taille Recommandée

Pour éviter d'étirer / écraser les sprites :

| Asset | Taille | Notes |
|---|---|---|
| `chest-closed.png` | 120 × 100 px | idéal pour `CHEST_W = 120`, `CHEST_H = 100` |
| `chest-hover-0X.png` | 120 × 100 px | même taille pour les anims |
| `chest-opening-0X.png` | 120 × 100 px | progression naturelle vers l'ouverture |
| `background.png` | 800 × 600 px | fond plein écran |

---

## Résumé : Du statique à l'animé

| Avant | Après |
|---|---|
| Chest = 3 sprites (closed, open, border) | Chest = closed + open + 3 hover + 4 opening frames |
| État change instantanément | Animations fluides avec timing |
| Pas de retour visuel pendant l'interaction | Hover animé + ouverture progressive |
| Code simple | Code = state machine + timer |

L'ajout d'animations **double la complexité** du code de `Chest`, mais
**quintuple** la qualité perçue du jeu.

---

## Challenge avancé

**Animation d'éclosion progressive :**

Ajoutez une animation de "pulse" lors du `Revealed` : le coffre ouvert **pulse**
(grossit et se réduit légèrement) en boucle. Utilisez `draw_texture_ex` avec
un `dest_size` qui varie selon `sin(time * frequency)` pour un effet de respiration.

```admonish tip title="Indice"
```rust
let pulse = 1.0 + 0.1 * sin(self.anim_timer * 6.28);  // sin(2π·t)
draw_texture_ex(..., DrawTextureParams {
    dest_size: Some(vec2(w * pulse, h * pulse)),
    ...
});
```
```
