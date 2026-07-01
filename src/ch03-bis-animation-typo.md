# Animation et typographie de l'intro

L'intro n'est pas juste du dialogue : c'est une **première impression** visuelle.
Ce chapitre ajoute de la **vie** aux yeux (animations fluides) et du **style** au texte
(polices cyberpunk, contours, effets lumineux).

## Objectifs du chapitre

- Durée estimée : 1 h à 1 h 30
- Livrable : une intro plus premium, visuellement différenciante
- Compétence validée : renforcer la direction artistique d'un jeu indépendant

```admonish info title="Concept"
Bonne typographie + animations simples = immersion immédiate.
```

---

## Partie 1 : Animations des yeux

### Structure des assets pour les yeux

Au lieu d'un simple sprite statique, nous utilisons une **séquence de frames** pour
exprimer des émotions :

```
assets/
├── eye-neutral-01.png         ← état neutre (peut-être blink frame 1)
├── eye-neutral-02.png         ← état neutre (blink frame 2)
├── eye-neutral-03.png         ← état neutre (retour à normal)
│
├── eye-happy-01.png           ← fermé heureux (optionnel : réaction)
├── eye-happy-02.png
├── eye-happy-03.png
│
├── eye-shocked-01.png         ← surprise au début du dialogue
└── eye-shocked-02.png
```

### Code, `Eye` avec animations multi-états

```rust
// src/intro.rs

/// État émotionnel de l'œil.
#[derive(Debug, Clone, Copy, PartialEq)]
enum EyeExpression {
    Neutral,
    Happy,
    Shocked,
}

/// Œil animé avec support des expressions.
pub struct Eye {
    pub pos: Vec2,
    
    // Frames pour chaque expression
    neutral_frames: Vec<Texture2D>,   // 3 frames : blink cycle
    happy_frames:   Vec<Texture2D>,   // 2 frames : happy
    shocked_frames: Vec<Texture2D>,   // 2 frames : shocked
    
    // État d'animation
    expression:     EyeExpression,
    current_frame:  usize,
    anim_timer:     f32,
    frame_duration: f32,              // 0.1 s par frame = 10 FPS
    
    // Blink aléatoire
    blink_cooldown: f32,
    is_blinking:    bool,
}

impl Eye {
    pub fn new(
        pos: Vec2,
        neutral_frames: Vec<Texture2D>,
        happy_frames: Vec<Texture2D>,
        shocked_frames: Vec<Texture2D>,
    ) -> Self {
        Self {
            pos,
            neutral_frames,
            happy_frames,
            shocked_frames,
            expression: EyeExpression::Neutral,
            current_frame: 0,
            anim_timer: 0.0,
            frame_duration: 0.1,
            blink_cooldown: 0.0,
            is_blinking: false,
        }
    }

    pub fn set_expression(&mut self, expr: EyeExpression) {
        if expr != self.expression {
            self.expression = expr;
            self.current_frame = 0;
            self.anim_timer = 0.0;
        }
    }

    pub fn update(&mut self, dt: f32) {
        // Blink aléatoire en mode neutre
        if self.expression == EyeExpression::Neutral {
            self.blink_cooldown -= dt;
            if self.blink_cooldown <= 0.0 && gen_range(0.0_f32, 1.0) < 0.01 {
                self.is_blinking = true;
                self.blink_cooldown = 3.0; // re-blink dans 3 secondes
            }
        }

        // Avance l'animation
        self.anim_timer += dt;
        if self.anim_timer >= self.frame_duration {
            self.anim_timer = 0.0;
            self.current_frame += 1;

            // Récupère le nombre de frames pour l'expression courante
            let max_frames = self.get_frames().len();
            if self.current_frame >= max_frames {
                if self.is_blinking && self.expression == EyeExpression::Neutral {
                    // Blink terminé, revenir au premier frame neutre
                    self.is_blinking = false;
                    self.current_frame = 0;
                } else {
                    self.current_frame = 0; // Boucle
                }
            }
        }
    }

    fn get_frames(&self) -> &Vec<Texture2D> {
        match self.expression {
            EyeExpression::Neutral => &self.neutral_frames,
            EyeExpression::Happy   => &self.happy_frames,
            EyeExpression::Shocked => &self.shocked_frames,
        }
    }

    fn get_current_texture(&self) -> Texture2D {
        let frames = self.get_frames();
        if self.current_frame < frames.len() {
            frames[self.current_frame]
        } else {
            frames[0]
        }
    }

    pub fn draw(&self) {
        let texture = self.get_current_texture();
        draw_texture(texture, self.pos.x, self.pos.y, WHITE);
    }
}
```

### Mise à jour de `IntroScene`

```rust
pub struct IntroScene {
    eye_left:        Eye,
    eye_right:       Eye,
    background:      Texture2D,
    dialogue_index:  usize,
    click_cooldown:  f32,
}

impl IntroScene {
    pub fn new(
        neutral_frames: Vec<Texture2D>,
        happy_frames: Vec<Texture2D>,
        shocked_frames: Vec<Texture2D>,
        background: Texture2D,
    ) -> Self {
        let cx = screen_width() * 0.5;
        let cy = screen_height() * 0.42;
        
        let eye_w = if !neutral_frames.is_empty() {
            neutral_frames[0].width()
        } else {
            120.0
        };

        Self {
            eye_left:  Eye::new(
                vec2(cx - 120.0 - eye_w * 0.5, cy),
                neutral_frames.clone(),
                happy_frames.clone(),
                shocked_frames.clone(),
            ),
            eye_right: Eye::new(
                vec2(cx + 120.0 - eye_w * 0.5, cy),
                neutral_frames,
                happy_frames,
                shocked_frames,
            ),
            background,
            dialogue_index: 0,
            click_cooldown: 0.5,
        }
    }

    pub fn update(&mut self, dt: f32) -> bool {
        self.eye_left.update(dt);
        self.eye_right.update(dt);

        self.click_cooldown -= dt;

        // Change l'expression des yeux selon le dialogue
        match self.dialogue_index {
            0 => {
                // Première ligne : shocked (surprise)
                self.eye_left.set_expression(EyeExpression::Shocked);
                self.eye_right.set_expression(EyeExpression::Shocked);
            }
            1..=3 => {
                // Milieu du dialogue : neutre
                self.eye_left.set_expression(EyeExpression::Neutral);
                self.eye_right.set_expression(EyeExpression::Neutral);
            }
            4..=5 => {
                // Fin du dialogue : heureux/mysterieux
                self.eye_left.set_expression(EyeExpression::Happy);
                self.eye_right.set_expression(EyeExpression::Happy);
            }
            _ => {}
        }

        let advance = self.click_cooldown <= 0.0
            && (is_mouse_button_pressed(MouseButton::Left)
                || is_key_pressed(KeyCode::Enter)
                || is_key_pressed(KeyCode::Space));

        if advance {
            self.click_cooldown = 0.3;
            self.dialogue_index += 1;
        }

        self.dialogue_index >= DIALOGUE.len()
    }

    pub fn draw(&self) {
        draw_texture(self.background, 0.0, 0.0, WHITE);
        self.eye_left.draw();
        self.eye_right.draw();
        self.draw_dialogue();
        self.draw_hint();
    }
}
```

---

## Partie 2 : Typographie cyberpunk

### Polices et ressources

Macroquad supporte les fichiers `.ttf` (TrueType). Pour un style cyberpunk,
utilisez une police monospace stylisée ou pixelisée :

```
assets/
├── fonts/
│   ├── courier-prime-bold.ttf     ← police standard
│   └── cyberspace-monospace.ttf   ← police cyberpunk (optionnel)
```

```admonish info title="Sources gratuites"
Google Fonts, DaFont (recherchez "cyberpunk", "pixel"),
itch.io font packs.
```

### Code, Texte avec contours et glow

Puisque Macroquad n'a pas de shaders de glow natifs simples, nous simulons
l'effet avec des **décalages** :

```rust
// src/intro.rs

/// Affiche du texte avec contour (outline) et glow optionnel.
fn draw_text_with_style(
    text: &str,
    x: f32,
    y: f32,
    font_size: u16,
    font: Option<&Font>,
    text_color: Color,
    outline_color: Color,
    outline_width: f32,
    use_glow: bool,
) {
    // Glow : plusieurs cercles semi-transparents autour du texte
    if use_glow {
        for i in 1..=3 {
            let glow_alpha = (255 * (3 - i) / 4) as u8;
            let glow_color = Color::new(
                outline_color.r,
                outline_color.g,
                outline_color.b,
                (glow_alpha as f32) / 255.0 * outline_color.a,
            );
            for dx in -2..=2 {
                for dy in -2..=2 {
                    if dx * dx + dy * dy <= (i as i32) * (i as i32) {
                        draw_text_ex(
                            text,
                            x + dx as f32,
                            y + dy as f32,
                            TextParams {
                                font,
                                font_size,
                                color: glow_color,
                            },
                        );
                    }
                }
            }
        }
    }

    // Contour (outline) : dessine le texte en couleur sombre autour
    if outline_width > 0.0 {
        let offsets = [
            (-1.0, -1.0), (0.0, -1.0), (1.0, -1.0),
            (-1.0,  0.0),              (1.0,  0.0),
            (-1.0,  1.0), (0.0,  1.0), (1.0,  1.0),
        ];
        for (dx, dy) in offsets.iter() {
            draw_text_ex(
                text,
                x + dx * outline_width,
                y + dy * outline_width,
                TextParams {
                    font,
                    font_size,
                    color: outline_color,
                },
            );
        }
    }

    // Texte principal
    draw_text_ex(
        text,
        x,
        y,
        TextParams {
            font,
            font_size,
            color: text_color,
        },
    );
}

/// Affiche le dialogue avec style cyberpunk.
fn draw_dialogue_styled(
    text: &str,
    x: f32,
    y: f32,
    font: Option<&Font>,
    font_size: u16,
) {
    let text_color = Color::from_hex(0x00ff88);    // vert luminescent
    let outline_color = Color::from_hex(0x0a0a2e); // bleu nuit
    
    draw_text_with_style(
        text,
        x,
        y,
        font_size,
        font,
        text_color,
        outline_color,
        2.0,      // outline width
        true,     // use glow
    );
}
```

### Mise à jour d'`IntroScene::draw_dialogue()`

```rust
impl IntroScene {
    fn draw_dialogue(&self, font: Option<&Font>) {
        if self.dialogue_index >= DIALOGUE.len() {
            return;
        }

        let text = DIALOGUE[self.dialogue_index];
        let font_size = 26u16;
        
        // Mesure approximative du texte (varie selon la police)
        let text_w = measure_text(text, font, font_size, 1.0).width;
        let x = (screen_width() - text_w) * 0.5;
        let y = screen_height() * 0.72;

        // Halo derrière pour lisibilité
        draw_rectangle(x - 20.0, y - 30.0, text_w + 40.0, 50.0,
                       Color::from_rgba(0, 0, 0, 200));

        // Texte stylisé avec contour et glow
        draw_dialogue_styled(text, x, y, font, font_size);
    }

    fn draw_hint(&self, font: Option<&Font>) {
        let hint = if self.dialogue_index + 1 < DIALOGUE.len() {
            "[ CLIC / ENTRÉE ] suite"
        } else {
            "[ CLIC / ENTRÉE ] démarrer"
        };
        
        let font_size = 16u16;
        let text_w = measure_text(hint, font, font_size, 1.0).width;
        
        draw_text_with_style(
            hint,
            (screen_width() - text_w) * 0.5,
            screen_height() * 0.88,
            font_size,
            font,
            Color::from_hex(0x888888),
            Color::from_hex(0x1a1a2e),
            1.0,
            false,  // no glow for hint
        );
    }
}
```

---

## Mise à jour de `src/main.rs`

```rust
use macroquad::text::load_ttf_font;

#[macroquad::main("Chest Quest")]
async fn main() {
    // Charger la police
    let font = load_ttf_font("assets/fonts/courier-prime-bold.ttf")
        .await
        .ok();

    // Charger les animations d'yeux
    let eye_neutral = vec![
        load_texture("assets/eye-neutral-01.png").await,
        load_texture("assets/eye-neutral-02.png").await,
        load_texture("assets/eye-neutral-03.png").await,
    ];
    let eye_happy = vec![
        load_texture("assets/eye-happy-01.png").await,
        load_texture("assets/eye-happy-02.png").await,
        load_texture("assets/eye-happy-03.png").await,
    ];
    let eye_shocked = vec![
        load_texture("assets/eye-shocked-01.png").await,
        load_texture("assets/eye-shocked-02.png").await,
    ];

    let background = load_texture("assets/background.png").await;

    let mut intro_scene = IntroScene::new(
        eye_neutral.clone(),
        eye_happy.clone(),
        eye_shocked.clone(),
        background,
    );

    // Dans la loop, bras Intro :
    GameState::Intro => {
        let dt = get_frame_time();
        if intro_scene.update(dt) {
            intro_scene.draw(font.as_ref());
            // L'intro est finie → transition
            intro_scene = IntroScene::new(eye_neutral.clone(), eye_happy.clone(), eye_shocked.clone(), background);
            GameState::Playing
        } else {
            intro_scene.draw(font.as_ref());
            GameState::Intro
        }
    }
}
```

---

## Effets avancés (optionnels)

### Texte clignotant (effet cyberpunk)

```rust
fn draw_blinking_text(
    text: &str,
    x: f32,
    y: f32,
    font: Option<&Font>,
    font_size: u16,
    frequency: f32,  // Hz (blink toutes les 1/fréquence secondes)
) {
    let time = get_time() as f32;
    let blink = (time * frequency * 2.0 * std::f32::consts::PI).sin() > 0.0;
    
    if blink {
        draw_text_ex(
            text, x, y,
            TextParams { font, font_size, color: Color::from_hex(0x00ff88) },
        );
    }
}
```

### Scanlines (effet CRT)

```rust
fn draw_scanlines(alpha: f32) {
    let line_spacing = 2.0;
    for y in (0..).step_by(line_spacing as usize) {
        let y = y as f32;
        if y > screen_height() {
            break;
        }
        draw_line(0.0, y, screen_width(), y,
                  Color::from_rgba(0, 0, 0, (255.0 * alpha) as u8));
    }
}
```

---

## Structure finale

```
chest-quest/
├── src/
│   ├── main.rs
│   ├── intro.rs          ← Eye + expressions + texte stylisé
│   ├── game.rs
│   └── ...
└── assets/
    ├── fonts/
    │   └── courier-prime-bold.ttf
    ├── eye-neutral-01.png
    ├── eye-neutral-02.png
    ├── eye-neutral-03.png
    ├── eye-happy-01.png
    ├── eye-happy-02.png
    ├── eye-happy-03.png
    ├── eye-shocked-01.png
    ├── eye-shocked-02.png
    └── background.png
```

---

## Résumé : Une intro vivante et expressive

| Avant | Après |
|---|---|
| Yeux statiques, texte blanc ennuyeux | Yeux qui changent d'expression, animations en boucle |
| Pas de police personnalisée | Police cyberpunk avec contours + glow |
| Pas d'ambiance sonore | (optionnel : ajouter du son par la suite) |
| Interface générique | Interface mémorable et immersive |

---

## Challenge avancé

Combinez les deux chapitre précédents (4.5 animations coffres + 3.5 animations intro) :

**Créez une transition animée :** Quand le dialogue se termine et que vous passez
à `GameState::Playing`, les yeux **ferment progressivement** (fade out sur 1s)
pendant que la caméra **zoom** sur le plateau de jeu (transition de 30% à 100% de zoom).

```admonish tip title="Indice"
Ajoutez un enum `TransitionState` et une durée d'animation.
Utilisez `lerp(from, to, t)` avec `t = elapsed_time / total_duration`.
```
