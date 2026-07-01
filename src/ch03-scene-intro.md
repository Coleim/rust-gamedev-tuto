# La scène d'intro : les yeux numériques

![Scène d'intro](images/placeholder-image.png)

L'intro est la première impression que le joueur aura de votre jeu.
Nous allons afficher deux **yeux numériques** (sprites) qui clignotent et
affichent un dialogue ligne par ligne, comme si une entité vous observait
et vous prépare au défi qui vous attend.

## Objectifs du chapitre

- Durée estimée : 1 h 30 à 2 h
- Livrable : une scène d'introduction narrative, jouable et réutilisable
- Compétence validée : soigner l'onboarding joueur et la perception qualité

---

## Conception

Avant de coder, esquissons ce que nous voulons :

- Deux yeux numériques (sprites pré-rendus)
- Un background visuel (sprite partagé avec le jeu principal)
- Un **dialogue** qui s'affiche ligne par ligne
- Un **clic souris** (ou `Entrée`) pour avancer dans le dialogue
- Explication claire : il faut atteindre un **score cible**
- Quand le dialogue est terminé → transition vers `GameState::Playing`

```admonish note title="Note"
Les yeux et le background sont maintenant des sprites plutôt que
des formes géométriques. Cela crée une meilleure cohérence visuelle avec
le jeu principal et l'écran de victoire.
```

---

## Code, `src/intro.rs`

```rust
// src/intro.rs
use macroquad::prelude::*;

// ── Données du dialogue ───────────────────────────────────────────────────

/// Lignes de dialogue affichées séquentiellement.
const DIALOGUE: &[&str] = &[
    "Je vous attendais…",
    "Ces coffres renferment des secrets.",
    "Accumulez assez de points pour réussir.",
    "Échouez… et c'est fini.",
    "Pour toujours.",
    "Bonne chance.",
];

// ── Structs ───────────────────────────────────────────────────────────────

/// Un œil numérique (sprite) avec animation de clignotement.
pub struct Eye {
    /// Position de l'œil.
    pub pos: Vec2,
    /// Texture de l'œil (chargée au démarrage).
    pub texture: Texture2D,
    /// État du clignotement [0.0 = ouvert, 1.0 = fermé].
    blink: f32,
    /// Vitesse et direction du clignotement.
    blink_speed: f32,
}

impl Eye {
    pub fn new(pos: Vec2, texture: Texture2D) -> Self {
        Self {
            pos,
            texture,
            blink: 0.0,
            blink_speed: 0.0,
        }
    }

    /// Met à jour l'animation de clignotement.
    pub fn update(&mut self, dt: f32) {
        // Déclenchement aléatoire du clignotement.
        if self.blink_speed == 0.0 && gen_range(0.0_f32, 1.0) < 0.005 {
            self.blink_speed = 3.0; // fermeture rapide
        }

        if self.blink_speed != 0.0 {
            self.blink += self.blink_speed * dt;
            if self.blink >= 1.0 {
                self.blink = 1.0;
                self.blink_speed = -3.0; // réouverture
            } else if self.blink <= 0.0 {
                self.blink = 0.0;
                self.blink_speed = 0.0; // terminé
            }
        }
    }

    /// Dessine l'œil avec effet de clignotement (overlay semi-transparent).
    pub fn draw(&self) {
        // Dessine le sprite de l'œil.
        draw_texture(self.texture, self.pos.x, self.pos.y, WHITE);

        // Simule le clignotement avec un rectangle semi-transparent
        // qui "descend" depuis le haut du sprite.
        let eye_h = self.texture.height();
        let lid_h = eye_h * self.blink;
        if lid_h > 0.0 {
            draw_rectangle(
                self.pos.x,
                self.pos.y,
                self.texture.width(),
                lid_h,
                Color::from_hex(0x1a1a2e), // même couleur que le fond
            );
        }
    }
}

// ── État de la scène d'intro ──────────────────────────────────────────────

pub struct IntroScene {
    eye_left:       Eye,
    eye_right:      Eye,
    /// Texture du background partagé.
    background:     Texture2D,
    /// Index de la ligne de dialogue courante.
    dialogue_index: usize,
    /// Compteur pour éviter les doubles-clics trop rapides.
    click_cooldown: f32,
}

impl IntroScene {
    /// Crée une nouvelle scène d'intro.
    /// Les textures des yeux et du background doivent être chargées au préalable.
    pub fn new(eye_texture: Texture2D, background: Texture2D) -> Self {
        let cx = screen_width()  * 0.5;
        let cy = screen_height() * 0.42;
        let eye_w = eye_texture.width();
        Self {
            eye_left:  Eye::new(vec2(cx - 120.0 - eye_w * 0.5, cy), eye_texture),
            eye_right: Eye::new(vec2(cx + 120.0 - eye_w * 0.5, cy), eye_texture),
            background,
            dialogue_index: 0,
            click_cooldown: 0.5,
        }
    }

    /// Retourne `true` quand l'intro est terminée.
    pub fn update(&mut self, dt: f32) -> bool {
        self.eye_left.update(dt);
        self.eye_right.update(dt);

        self.click_cooldown -= dt;

        // Avancer dans le dialogue au clic ou à la touche Entrée.
        let advance = self.click_cooldown <= 0.0
            && (is_mouse_button_pressed(MouseButton::Left)
                || is_key_pressed(KeyCode::Enter)
                || is_key_pressed(KeyCode::Space));

        if advance {
            self.click_cooldown = 0.3;
            self.dialogue_index += 1;
        }

        // L'intro est finie quand toutes les lignes ont été affichées.
        self.dialogue_index >= DIALOGUE.len()
    }

    pub fn draw(&self) {
        // Dessine le background.
        draw_texture(self.background, 0.0, 0.0, WHITE);

        // Dessine les yeux.
        self.eye_left.draw();
        self.eye_right.draw();
        self.draw_dialogue();
        self.draw_hint();
    }

    fn draw_dialogue(&self) {
        if self.dialogue_index >= DIALOGUE.len() {
            return;
        }
        let text = DIALOGUE[self.dialogue_index];
        let font_size = 26.0_f32;
        let text_w = measure_text(text, None, font_size as u16, 1.0).width;
        let x = (screen_width() - text_w) * 0.5;
        let y = screen_height() * 0.72;

        // Halo derrière le texte pour la lisibilité.
        draw_rectangle(x - 16.0, y - font_size, text_w + 32.0, font_size + 16.0,
                       Color::from_rgba(0, 0, 0, 160));
        draw_text(text, x, y, font_size, Color::from_hex(0x00ff88));
    }

    fn draw_hint(&self) {
        let hint = if self.dialogue_index + 1 < DIALOGUE.len() {
            "[ clic / Entrée ] suite"
        } else {
            "[ clic / Entrée ] commencer"
        };
        let font_size = 18.0_f32;
        let w = measure_text(hint, None, font_size as u16, 1.0).width;
        draw_text(
            hint,
            (screen_width() - w) * 0.5,
            screen_height() * 0.88,
            font_size,
            Color::from_rgba(200, 200, 200, 180),
        );
    }
}
```

---

## Mise à jour de `src/main.rs`

Remplacez le squelette `draw_intro` par l'utilisation de `IntroScene` :

```rust
// Dans main.rs, ajoutez en haut :
use intro::IntroScene;

// Chargement des textures au démarrage (avant la loop) :
let eye_texture = load_texture("assets/eye.png").await;
let background_texture = load_texture("assets/background.png").await;

// Variable partagée (ajoutée dans main avant la loop) :
let mut intro_scene = IntroScene::new(eye_texture, background_texture);

// Dans la loop, remplacez le bras Intro :
GameState::Intro => {
    let dt = get_frame_time();
    if intro_scene.update(dt) {
        // L'intro est terminée → on réinitialise pour la prochaine partie.
        intro_scene = IntroScene::new(eye_texture, background_texture);
        GameState::Playing
    } else {
        intro_scene.draw();
        GameState::Intro
    }
}
```

```admonish note title="Comportement"
Nous **réinitialisons** `IntroScene` quand l'intro se termine,
afin que la prochaine fois que vous y revenez (ex. : après une victoire)
tout recommence depuis le début. DRY : une seule `IntroScene`, réutilisée.
```

---

## Explication du code

### `Eye`, Sprites et clignotement

```rust
let texture = load_texture("assets/eye.png").await;
let eye = Eye::new(vec2(x, y), texture);
eye.draw(); // Affiche le sprite + l'overlay de clignotement
```

Le sprite de l'œil est chargé une seule fois au démarrage. Le clignotement
est simulé par un **rectangle semi-transparent** qui descend depuis le haut,
comme une paupière opaque.

### Ressources requises

Assurez-vous que le dossier `assets/` du projet contient :

```
assets/
├── eye.png           ← sprite d'un œil (ex. 120×100 px)
└── background.png    ← fond partagé entre l'intro et le jeu (ex. 800×600 px)
```

Si vous n'avez pas encore les visuels définitifs, vous pouvez démarrer
avec `assets/placeholder-image.png` (dupliqué puis renommé en `eye.png`
et `background.png`).

### `load_texture` avec `await`

```rust
let texture = load_texture("assets/eye.png").await;
```

Macroquad charge les textures de façon asynchrone (`.await`). Cela permet
au jeu de rester réactif pendant le chargement.

### Delta-time et framerate stable

```
blink = 0.0  →  œil ouvert
blink = 1.0  →  œil fermé
```

La progression `blink` est mise à jour avec `get_frame_time()` (delta-time),
ce qui rend l'animation **indépendante du framerate**.

### `measure_text` et centrage

```rust
let text_w = measure_text(text, None, font_size as u16, 1.0).width;
let x = (screen_width() - text_w) * 0.5; // centrage horizontal
```

Centrer du texte manuellement : vous mesurez sa largeur, puis vous calculez
la position X pour le mettre au milieu de l'écran.

### Animation de clignotement

```
blink = 0.0  →  œil ouvert
blink = 1.0  →  œil fermé
```

Le clignotement est géré indépendamment du framerate grâce à `get_frame_time()`.
Cela garantit que l'animation dure toujours le même temps, peu importe
le nombre de FPS.

---

## Structure de ce chapitre

```
chest-quest/
└── src/
    ├── main.rs    ← utilise IntroScene
    └── intro.rs   ← Eye + IntroScene
```

---

## Défis

```admonish note title="Défi 1"
Expliquez pourquoi la paupière est dessinée avec la couleur du fond plutôt qu'en noir.
```

```admonish note title="Défi 2"
Décrivez le rôle de `click_cooldown` dans `IntroScene`.
```

```admonish note title="Défi 3"
Que risque-t-on si `screen_width()` est évalué avant la création effective de la fenêtre ?
```

## Corrections

```admonish example title="Correction 1"
Utiliser la couleur du fond permet de simuler un clignement simple : la paupière
"efface" visuellement le haut de l'œil sans sprite supplémentaire.
```

```admonish example title="Correction 2"
`click_cooldown` évite les doubles clics trop rapides qui sautent plusieurs lignes
de dialogue d'un coup. Il impose un délai minimal entre deux avancées.
```

```admonish example title="Correction 3"
Avant initialisation de la fenêtre, `screen_width()`/`screen_height()` peuvent
renvoyer des valeurs incorrectes. Il faut créer `IntroScene` après l'init de `main`.
```

---

## Challenge avancé

Ajoutez un effet de **scan-line** sur les yeux : des lignes horizontales
semi-transparentes qui "balayent" l'écran de haut en bas en boucle,
comme un vieux moniteur CRT. Utilisez `draw_rectangle` avec une boucle
et `get_time()` pour synchroniser l'animation.
