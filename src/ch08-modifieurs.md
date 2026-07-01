# Les modifieurs (extension future)

![Modifieurs](images/placeholder-image.png)

Le jeu de base est complet. Ce chapitre pose les fondations pour les modifieurs
sans implémenter leur logique complète. Les bases seront là pour des extensions futures.

## Valeur pro de ce chapitre

- Durée estimée : 1 h
- Livrable : une architecture d'extension propre pour le post-lancement
- Compétence validée : préparer une roadmap de fonctionnalités monétisables

---

## Qu'est-ce qu'un modifieur ?

Un **modifieur** est un bonus que le joueur peut gagner et activer.
Il change les règles du jeu de façon temporaire ou permanente.

Exemples de modifieurs envisagés :

| Modifieur | Effet |
|-----------|-------|
| `DoublePoints` | Le score de la prochaine sélection est multiplié par 2 |
| `RevealOne` | Révèle les points d'un coffre avant de choisir |
| `ExtraChest` | Permet de choisir 4 coffres au lieu de 3 |
| `Reroll` | Redistribue aléatoirement les valeurs de tous les coffres |
| `LowerTarget` | Réduit le score cible de 15 points pour cette partie |

---

## Architecture du module `src/modifiers.rs`

```rust
// src/modifiers.rs
use serde::{Deserialize, Serialize};

// ── Définition des modifieurs ─────────────────────────────────────────────

/// Tous les types de modifieurs disponibles dans le jeu.
/// Chaque variante peut embarquer ses paramètres propres.
#[derive(Debug, Clone, PartialEq, Serialize, Deserialize)]
pub enum ModifierKind {
    /// Multiplie le score des coffres choisis.
    DoublePoints,
    /// Révèle les points d'un coffre choisi aléatoirement.
    RevealOne,
    /// Permet de choisir un coffre supplémentaire.
    ExtraChest,
    /// Redistribue les valeurs de tous les coffres.
    Reroll,
    /// Réduit le score cible d'un montant fixe.
    LowerTarget { amount: i32 },
}

impl ModifierKind {
    /// Nom affiché dans l'interface utilisateur.
    pub fn display_name(&self) -> &str {
        match self {
            Self::DoublePoints         => "Double Points",
            Self::RevealOne            => "Révélation",
            Self::ExtraChest           => "Coffre Bonus",
            Self::Reroll               => "Nouvelle Donne",
            Self::LowerTarget { .. }   => "Objectif Réduit",
        }
    }

    /// Description courte affichée dans l'inventaire.
    pub fn description(&self) -> String {
        match self {
            Self::DoublePoints => "×2 sur votre prochain coffre ouvert.".to_string(),
            Self::RevealOne    => "Révèle les points d'un coffre au hasard.".to_string(),
            Self::ExtraChest   => "Ouvrez 4 coffres au lieu de 3.".to_string(),
            Self::Reroll       => "Redistribue toutes les valeurs.".to_string(),
            Self::LowerTarget { amount } =>
                format!("Réduit l'objectif de {} points.", amount),
        }
    }
}

// ── Instance d'un modifieur possédé ──────────────────────────────────────

/// Un modifieur dans l'inventaire du joueur.
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct Modifier {
    pub kind: ModifierKind,
    /// Un modifieur peut être à usage unique ou permanent.
    pub uses_left: Option<u32>, // None = illimité
}

impl Modifier {
    pub fn single_use(kind: ModifierKind) -> Self {
        Self { kind, uses_left: Some(1) }
    }

    pub fn permanent(kind: ModifierKind) -> Self {
        Self { kind, uses_left: None }
    }

    /// `true` si ce modifieur peut encore être utilisé.
    pub fn is_available(&self) -> bool {
        self.uses_left.map(|u| u > 0).unwrap_or(true)
    }

    /// Consomme une utilisation. Retourne `false` si plus de charges.
    pub fn consume(&mut self) -> bool {
        match &mut self.uses_left {
            Some(u) if *u > 0 => { *u -= 1; true }
            Some(_)           => false,
            None              => true, // illimité
        }
    }
}

// ── Inventaire ────────────────────────────────────────────────────────────

/// L'ensemble des modifieurs du joueur.
#[derive(Debug, Clone, Default, Serialize, Deserialize)]
pub struct Inventory {
    pub modifiers: Vec<Modifier>,
}

impl Inventory {
    /// Ajoute un modifieur à l'inventaire.
    pub fn add(&mut self, modifier: Modifier) {
        self.modifiers.push(modifier);
    }

    /// Retire les modifieurs épuisés.
    pub fn cleanup(&mut self) {
        self.modifiers.retain(|m| m.is_available());
    }

    /// Retourne les modifieurs actifs (encore disponibles).
    pub fn available(&self) -> Vec<&Modifier> {
        self.modifiers.iter().filter(|m| m.is_available()).collect()
    }
}

// ── Application des modifieurs au jeu ────────────────────────────────────

/// Paramètres de jeu modifiés pour une partie.
/// Calculés à partir de l'inventaire avant chaque partie.
#[derive(Debug, Clone)]
pub struct GameParams {
    pub chests_to_open:  usize,
    pub target_score:    i32,
    pub score_multiplier: f32,
    pub reveal_count:    usize,
}

impl Default for GameParams {
    fn default() -> Self {
        Self {
            chests_to_open:   crate::game::CHESTS_TO_OPEN,
            target_score:     crate::game::TARGET_SCORE,
            score_multiplier: 1.0,
            reveal_count:     0,
        }
    }
}

impl GameParams {
    /// Construit les paramètres en appliquant tous les modifieurs actifs.
    pub fn from_inventory(inventory: &Inventory) -> Self {
        let mut params = Self::default();
        for modifier in inventory.available() {
            match &modifier.kind {
                ModifierKind::DoublePoints         => params.score_multiplier *= 2.0,
                ModifierKind::ExtraChest           => params.chests_to_open  += 1,
                ModifierKind::RevealOne            => params.reveal_count    += 1,
                ModifierKind::LowerTarget { amount } =>
                    params.target_score -= amount,
                ModifierKind::Reroll               => {} // géré côté GameBoard
            }
        }
        // Garde-fous.
        params.chests_to_open = params.chests_to_open.min(crate::game::CHEST_COUNT);
        params.target_score   = params.target_score.max(1);
        params
    }
}
```

---

## Intégration dans `SaveData`

Ajoutez le champ `inventory` dans `persistence.rs` :

```rust
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct SaveData {
    pub high_scores:    Vec<i32>,
    pub total_runs:     u32,
    pub game_over_flag: bool,
    /// Modifieurs accumulés par le joueur.
    #[serde(default)]
    pub inventory:      modifiers::Inventory,
}
```

> `#[serde(default)]` rend le champ optionnel : les anciennes sauvegardes
> sans ce champ chargeront sans erreur, avec un inventaire vide.

---

## Intégration dans `GameBoard`

Dans `game.rs`, faites en sorte que `GameBoard` accepte des `GameParams` :

```rust
use crate::modifiers::GameParams;

impl GameBoard {
    /// Crée un plateau avec des paramètres potentiellement modifiés.
    pub fn with_params(params: &GameParams) -> Self {
        let mut chests = build_chest_grid();

        // Révéler des coffres si le modifieur RevealOne est actif.
        for i in 0..params.reveal_count.min(chests.len()) {
            chests[i].state = ChestState::Revealed;
        }

        Self {
            chests,
            selected_count: 0,
            total_score:    0,
            result:         GameResult::InProgress,
            chests_to_open: params.chests_to_open,
            score_multiplier: params.score_multiplier,
        }
    }
}
```

---

## Quand le joueur gagne un modifieur ?

La distribution des modifieurs peut être déclenchée de plusieurs façons :
- **Score très élevé** (ex. : > 120 pts) → récompense un `DoublePoints`
- **Streak de victoires** (ex. : 3 victoires d'affilée) → récompense un `ExtraChest`
- **Découverte** (ex. : avoir trouvé et réinitialisé les drapeaux) → récompense un `Reroll`

```rust
// Exemple dans le bras Win de main.rs :
GameState::Win { final_score } => {
    save.record_score(final_score);

    // Récompense si score exceptionnel.
    if final_score >= 130 {
        save.inventory.add(Modifier::single_use(ModifierKind::DoublePoints));
    }

    let _ = write_save(&save);
    // ...
}
```

---

## Affichage de l'inventaire (ébauche)

Un écran d'inventaire simple peut être ajouté comme état dans la machine à états :

```rust
// Dans GameState :
pub enum GameState {
    // ...
    Inventory,
}

// Dans main.rs, avant Playing :
GameState::Inventory => draw_inventory(&save.inventory).await,
```

L'implémentation complète de l'UI d'inventaire est laissée comme extension.

---

## Ce que nous avons posé

| Élément | Statut |
|---------|--------|
| `ModifierKind`, types de modifieurs | Défini |
| `Modifier`, instance avec charges | Défini |
| `Inventory`, collection | Défini |
| `GameParams`, paramètres appliqués | Défini |
| Intégration `SaveData` | Ébauche |
| UI d'inventaire | Extension future |
| Système de récompense complet | Extension future |
| Animations de gain de modifieur | Extension future |

---

## Quiz

**1.** Pourquoi `uses_left: Option<u32>` plutôt qu'un booléen `is_permanent` ?

<details>
<summary>Réponse</summary>

`Option<u32>` est plus expressif : `None` = permanent, `Some(n)` = n utilisations
restantes. On peut ainsi avoir des modifieurs à 3 utilisations, à 1 utilisation,
ou illimités, avec la même structure.

</details>

**2.** Pourquoi `#[serde(default)]` sur le champ `inventory` ?

<details>
<summary>Réponse</summary>

Pour la rétrocompatibilité : les sauvegardes créées avant l'ajout des modifieurs
(sans ce champ JSON) seront désérialisées sans erreur. `Default::default()`
sera utilisé pour ce champ manquant.

</details>

**3.** `GameParams::from_inventory` accumule les effets de plusieurs `DoublePoints`.
Est-ce voulu ? Quel serait le comportement avec 3 `DoublePoints` actifs ?

<details>
<summary>Réponse</summary>

Oui, c'est voulu (chaque `DoublePoints` multiplie par 2). Avec 3 `DoublePoints`,
`score_multiplier = 1.0 * 2.0 * 2.0 * 2.0 = 8.0`. Le jeu doit s'assurer
de garder des bornes raisonnables (ex. : `score_multiplier.min(4.0)`).

</details>

---

## Challenge avancé

Implémentez un écran d'**inventaire minimal** : une liste des modifieurs actifs,
avec leur nom, description et charges restantes. Le joueur peut appuyer sur
un numéro pour sélectionner et activer un modifieur avant de commencer une partie.
