# Persistance : sauvegardes et sérialisation

![Persistance](images/placeholder-image.png)

Un jeu sans sauvegarde perd toute mémoire entre deux sessions.
Dans ce chapitre, nous construisons le module `persistence` qui :

- Définit les structures de données persistantes
- Les **sérialise** en JSON avec `serde_json`
- Les stocke dans les **bons répertoires système** selon la plateforme
- Prépare l'infrastructure pour les deux drapeaux du chapitre suivant

## Objectifs du chapitre

- Durée estimée : 1 h 30 à 2 h
- Livrable : une sauvegarde locale robuste, multi-plateforme
- Compétence validée : gérer la persistance proprement dans un projet réel

---

## Où sauvegarder ?

Le chemin de sauvegarde doit être **stable entre les réinstallations du jeu**.
Un fichier dans le dossier de l'exécutable serait effacé à la réinstallation,
c'est exactement ce que nous voulons éviter.

La crate `dirs` expose les chemins recommandés par chaque OS :

| OS | `dirs::data_dir()` | Exemple |
|----|--------------------|---------|
| macOS | `~/Library/Application Support` | `~/Library/Application Support/chest-quest/` |
| Linux | `~/.local/share` | `~/.local/share/chest-quest/` |
| Windows | `%APPDATA%\Roaming` | `C:\Users\Alice\AppData\Roaming\chest-quest\` |

---

## Structures de données

Avant d'écrire le code de sérialisation, définissons ce que nous voulons sauvegarder.

```
SaveData
├── high_scores     : Vec<i32>, les 5 meilleurs scores (tous temps)
├── total_runs      : u32, nombre de parties jouées
└── game_over_flag  : bool, true = le joueur a perdu définitivement
```

```admonish info title="Portée de la sauvegarde"
Nous sauvegardons uniquement ce dont le jeu a besoin : les meilleurs scores,
le nombre de parties, et le drapeau game-over permanent.
```

---

## Code, `src/persistence.rs`

```rust
// src/persistence.rs
use std::fs;
use std::path::{Path, PathBuf};
use serde::{Deserialize, Serialize};

// ── Structures sérialisables ──────────────────────────────────────────────

/// Données de sauvegarde visibles et modifiables par le joueur.
/// Stockées dans le répertoire de configuration standard de l'OS.
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct SaveData {
    /// Les 5 meilleurs scores, triés du plus grand au plus petit.
    pub high_scores:    Vec<i32>,
    /// Nombre total de parties commencées.
    pub total_runs:     u32,
    /// `true` = le joueur est en game over permanent.
    pub game_over_flag: bool,
}

impl Default for SaveData {
    fn default() -> Self {
        Self {
            high_scores:    Vec::new(),
            total_runs:     0,
            game_over_flag: false,
        }
    }
}

impl SaveData {
    /// Enregistre un nouveau score et maintient la liste à 5 entrées max.
    pub fn record_score(&mut self, score: i32) {
        self.high_scores.push(score);
        self.high_scores.sort_unstable_by(|a, b| b.cmp(a)); // décroissant
        self.high_scores.truncate(5);
    }
}

// ── Chemins de fichiers ───────────────────────────────────────────────────

/// Répertoire de sauvegarde principal (affiché dans les erreurs éventuelles).
fn save_dir() -> PathBuf {
    dirs::data_dir()
        .unwrap_or_else(|| PathBuf::from("."))
        .join("chest-quest")
}

/// Chemin complet du fichier de sauvegarde principal (Flag 2, trouvable).
pub fn save_file_path() -> PathBuf {
    save_dir().join("save.json")
}

// ── Lecture ───────────────────────────────────────────────────────────────

/// Charge la sauvegarde depuis le disque.
/// Retourne `SaveData::default()` si le fichier est absent ou corrompu.
pub fn load_save() -> SaveData {
    let path = save_file_path();
    read_json(&path).unwrap_or_default()
}

/// Lit et désérialise un fichier JSON. Retourne `None` en cas d'erreur.
fn read_json<T: for<'de> Deserialize<'de>>(path: &Path) -> Option<T> {
    let content = fs::read_to_string(path).ok()?;
    serde_json::from_str(&content).ok()
}

// ── Écriture ──────────────────────────────────────────────────────────────

/// Sauvegarde les données sur le disque.
/// Crée le répertoire si nécessaire.
pub fn write_save(data: &SaveData) -> Result<(), String> {
    let dir = save_dir();
    fs::create_dir_all(&dir)
        .map_err(|e| format!("Impossible de créer {}: {}", dir.display(), e))?;

    let path = save_file_path();
    let json = serde_json::to_string_pretty(data)
        .map_err(|e| format!("Sérialisation échouée: {}", e))?;
    fs::write(&path, json)
        .map_err(|e| format!("Écriture échouée {}: {}", path.display(), e))?;
    Ok(())
}
```

---

## Intégration dans `src/main.rs`

```rust
// Ajout en haut de main.rs :
use persistence::{load_save, write_save, SaveData};

// Dans main(), avant la loop :
let mut save = load_save();
save.total_runs += 1;
let _ = write_save(&save); // erreurs ignorées silencieusement (KISS)

// Dans le bras Win :
GameState::Win { final_score } => {
    save.record_score(final_score);
    let _ = write_save(&save);
    // ... reste du bras
}

// Dans le bras GameOver :
GameState::GameOver => {
    // Au chapitre 7, on écrira ici les drapeaux permanents.
    // ...
}
```

---

## Tester la sauvegarde manuellement

Après avoir lancé une partie, vérifiez que le fichier existe :

```bash
# macOS
cat ~/Library/Application\ Support/chest-quest/save.json

# Linux
cat ~/.local/share/chest-quest/save.json

# Windows (PowerShell)
cat $env:APPDATA\chest-quest\save.json
```

Vous devriez voir quelque chose comme :

```json
{
  "high_scores": [92, 78, 65],
  "total_runs": 4,
  "game_over_flag": false
}
```

---

## Explication du code

### `#[derive(Serialize, Deserialize)]`

Ces deux derives de la crate `serde` génèrent automatiquement le code de
sérialisation et de désérialisation. Aucune implémentation manuelle n'est requise
pour des structures simples.

### `unwrap_or_default()`

```rust
pub fn load_save() -> SaveData {
    read_json(&save_file_path()).unwrap_or_default()
}
```

Si le fichier n'existe pas (premier lancement) ou est corrompu, nous
retournons des valeurs par défaut propres. Pas de panique, pas de crash,
le jeu démarre toujours.

### `serde_json::to_string_pretty`

On utilise le format "pretty" (indenté) plutôt que compact, pour deux raisons :
1. Le fichier est **lisible par un humain** (utile pour déboguer)
2. Le joueur qui trouve le fichier peut le lire et éventuellement le modifier
   (c'est voulu, c'est le **Flag 2** !)

### `dirs::data_dir()`

```rust
dirs::data_dir()
    .unwrap_or_else(|| PathBuf::from(".")) // repli sur le répertoire courant
    .join("chest-quest")
```

`unwrap_or_else` avec un repli sur `"."` garantit que le jeu fonctionne
même sur un système non conventionnel. Le chemin de repli est moins
sécurisé mais évite un crash.

---

## Structure de ce chapitre

```
chest-quest/
└── src/
    ├── main.rs         ← charge/sauvegarde au démarrage et à la fin
    ├── intro.rs
    ├── game.rs
    ├── persistence.rs  ← SaveData + load_save + write_save
    └── ui.rs
```

---

## Défis

```admonish note title="Défi 1"
Expliquez pourquoi `serde_json::to_string_pretty` est utilisé ici au lieu de
`to_string`.
```

```admonish note title="Défi 2"
Que doit retourner `load_save()` au premier lancement (fichier absent) ?
```

```admonish note title="Défi 3"
Pourquoi `sort_unstable_by` est un bon choix pour trier une liste de scores ?
```

## Corrections

```admonish example title="Correction 1"
Le JSON pretty est lisible par un humain, pratique pour déboguer et comprendre
l'état sauvegardé.
```

```admonish example title="Correction 2"
`load_save()` retourne `SaveData::default()` : score vide, `total_runs = 0`,
`game_over_flag = false`.
```

```admonish example title="Correction 3"
`sort_unstable_by` est souvent plus rapide car il n'a pas besoin de conserver
l'ordre des éléments égaux, ce qui convient bien à des scores.
```

---

## Challenge avancé

Gérez proprement les erreurs d'écriture en affichant un message à l'écran
(en overlay) pendant 3 secondes si `write_save` retourne une `Err`.

```admonish tip title="Indice"
Ajoutez un `Option<(String, f32)>` dans l'état global pour
stocker `(message, temps_restant)` et dessinez-le dans la boucle principale.
```
