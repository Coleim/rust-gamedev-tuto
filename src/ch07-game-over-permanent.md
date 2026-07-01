# Game Over permanent : les deux drapeaux

![Two flags](images/placeholder-image.png)

C'est le chapitre le plus original du tutoriel. Nous allons implémenter
une mécanique unique : **une fois en Game Over, le joueur ne peut plus jamais
rejouer, même en réinstallant le jeu**, à moins de comprendre comment
réinitialiser la sauvegarde.

## Valeur pro de ce chapitre

- Durée estimée : 2 h
- Livrable : une mécanique signature mémorable
- Compétence validée : concevoir une contrainte de gameplay cohérente et persistante

Le puzzle pour le joueur :
1. Il voit l'écran "c'est fini"
2. Il réinstalle le jeu → toujours bloqué
3. Il cherche… et trouve le **fichier de sauvegarde** (`save.json`)
4. Il le supprime → toujours bloqué ! (car l'autre drapeau survit)
5. Il cherche encore… et trouve le **drapeau caché**
6. Il le supprime → peut enfin rejouer

---

## Conception des deux drapeaux

### Flag 2, Le drapeau visible (trouvable)

C'est le `save.json` du chapitre précédent. Le joueur qui fouille son système
peut le trouver, le lire et le supprimer.

**Emplacement :** `{data_dir}/chest-quest/save.json`

### Flag 1, Le drapeau caché (sécurisé)

Un second fichier, stocké dans un emplacement moins évident, avec :
- Un **nom non descriptif** (pas `game_over.json`)
- Un **contenu encodé** en Base64 (pas lisible directement)
- Des **permissions restreintes** (lecture seule sur le fichier)
- Éventuellement **plusieurs emplacements** pour la redondance

**Emplacement :** `{cache_dir}/.sys/{hash_machine}/state`

> **Note sécurité :** Cette approche est de la **sécurité par obscurcissement**.
> Elle n'est pas infaillible (rien ne l'est côté client), mais elle est
> suffisante pour un mini-puzzle de jeu. Ne l'utilisez pas pour protéger
> des données sensibles réelles.

---

## Code, `src/persistence.rs` (version complète)

```rust
// src/persistence.rs, version complète (chapitres 6 + 7)
use std::fs;
use std::path::{Path, PathBuf};
use serde::{Deserialize, Serialize};

// ── Constantes ────────────────────────────────────────────────────────────

/// Nombre maximum de nouvelles tentatives après suppression du Flag 2.
const MAX_RETRIES: u32 = 1;

/// "Clé" de brouillage simple (XOR + Base64).
/// Pas du chiffrement sérieux, juste assez pour décourager un coup d'œil rapide.
const OBFUSCATION_KEY: u8 = 0x5A;

// ── Structures ────────────────────────────────────────────────────────────

/// Données de sauvegarde, Flag 2 (visible, `save.json`).
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct SaveData {
    pub high_scores:    Vec<i32>,
    pub total_runs:     u32,
    /// `true` = le joueur a atteint le game over.
    pub game_over_flag: bool,
}

impl Default for SaveData {
    fn default() -> Self {
        Self { high_scores: Vec::new(), total_runs: 0, game_over_flag: false }
    }
}

impl SaveData {
    pub fn record_score(&mut self, score: i32) {
        self.high_scores.push(score);
        self.high_scores.sort_unstable_by(|a, b| b.cmp(a));
        self.high_scores.truncate(5);
    }
}

/// Données du drapeau caché, Flag 1 (fichier obfusqué).
#[derive(Debug, Clone, Serialize, Deserialize)]
struct HiddenFlag {
    /// `true` = game over enregistré de façon permanente.
    sealed:       bool,
    /// Nombre de fois que le joueur a supprimé le Flag 2 et réessayé.
    retry_count:  u32,
}

impl Default for HiddenFlag {
    fn default() -> Self {
        Self { sealed: false, retry_count: 0 }
    }
}

// ── Résultat du chargement au démarrage ───────────────────────────────────

/// Ce que le jeu doit savoir au démarrage.
#[derive(Debug)]
pub struct StartupState {
    pub save:      SaveData,
    /// `true` = le jeu doit passer directement à `PermanentGameOver`.
    pub permanent: bool,
}

// ── Chemins ───────────────────────────────────────────────────────────────

fn save_dir() -> PathBuf {
    dirs::data_dir()
        .unwrap_or_else(|| PathBuf::from("."))
        .join("chest-quest")
}

pub fn save_file_path() -> PathBuf {
    save_dir().join("save.json")
}

/// Chemin du Flag 1, caché dans le répertoire de cache système.
fn hidden_flag_path() -> PathBuf {
    // Utilise le répertoire de cache (moins évident que data_dir).
    let base = dirs::cache_dir()
        .unwrap_or_else(|| PathBuf::from("."))
        .join(".sys");

    // Sous-dossier basé sur un identifiant de machine simple
    // (nom de la machine + hash fixe pour paraître aléatoire).
    let machine_id = machine_identifier();
    base.join(machine_id).join("state")
}

/// Retourne un identifiant court et stable pour cette machine.
/// Simple et portable : on utilise le nom d'hôte haché naïvement.
fn machine_identifier() -> String {
    let hostname = std::env::var("HOSTNAME")
        .or_else(|_| std::env::var("COMPUTERNAME"))
        .unwrap_or_else(|_| "unknown".to_string());

    // Hash naïf : somme des octets modulo 0xFFFF, exprimé en hex.
    let hash: u32 = hostname.bytes().fold(0u32, |acc, b| acc.wrapping_add(b as u32));
    format!("{:04x}", hash & 0xFFFF)
}

// ── Obfuscation ───────────────────────────────────────────────────────────

/// Encode les données : JSON → XOR octet par octet → Base64.
fn obfuscate(data: &[u8]) -> Vec<u8> {
    let xored: Vec<u8> = data.iter().map(|&b| b ^ OBFUSCATION_KEY).collect();
    base64_encode(&xored)
}

/// Décode les données : Base64 → XOR inverse.
fn deobfuscate(data: &[u8]) -> Option<Vec<u8>> {
    let xored = base64_decode(data)?;
    Some(xored.iter().map(|&b| b ^ OBFUSCATION_KEY).collect())
}

// Base64 minimal (implémentation en pur Rust).
fn base64_encode(input: &[u8]) -> Vec<u8> {
    const ALPHABET: &[u8] = b"ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/";
    let mut out = Vec::with_capacity((input.len() + 2) / 3 * 4);
    for chunk in input.chunks(3) {
        let b0 = chunk[0] as u32;
        let b1 = chunk.get(1).copied().unwrap_or(0) as u32;
        let b2 = chunk.get(2).copied().unwrap_or(0) as u32;
        let n  = (b0 << 16) | (b1 << 8) | b2;
        out.push(ALPHABET[((n >> 18) & 0x3F) as usize]);
        out.push(ALPHABET[((n >> 12) & 0x3F) as usize]);
        out.push(if chunk.len() > 1 { ALPHABET[((n >> 6) & 0x3F) as usize] } else { b'=' });
        out.push(if chunk.len() > 2 { ALPHABET[(n & 0x3F) as usize]        } else { b'=' });
    }
    out
}

fn base64_decode(input: &[u8]) -> Option<Vec<u8>> {
    let table: Vec<i8> = (0u8..=255).map(|c| {
        match c {
            b'A'..=b'Z' => (c - b'A') as i8,
            b'a'..=b'z' => (c - b'a' + 26) as i8,
            b'0'..=b'9' => (c - b'0' + 52) as i8,
            b'+'        => 62,
            b'/'        => 63,
            b'='        => 0,
            _           => -1,
        }
    }).collect();

    let clean: Vec<u8> = input.iter().filter(|&&b| b != b'\n' && b != b'\r').cloned().collect();
    if clean.len() % 4 != 0 { return None; }

    let mut out = Vec::with_capacity(clean.len() / 4 * 3);
    for chunk in clean.chunks(4) {
        let v: Vec<i8> = chunk.iter().map(|&b| table[b as usize]).collect();
        if v.iter().any(|&x| x < 0) { return None; }
        let n = ((v[0] as u32) << 18) | ((v[1] as u32) << 12)
              | ((v[2] as u32) << 6)  | (v[3] as u32);
        out.push(((n >> 16) & 0xFF) as u8);
        if chunk[2] != b'=' { out.push(((n >> 8) & 0xFF) as u8); }
        if chunk[3] != b'=' { out.push((n & 0xFF) as u8); }
    }
    Some(out)
}

// ── Lecture du Flag 1 ─────────────────────────────────────────────────────

fn load_hidden_flag() -> HiddenFlag {
    let path = hidden_flag_path();
    let raw = match fs::read(&path) {
        Ok(data) => data,
        Err(_)   => return HiddenFlag::default(),
    };
    let decoded = match deobfuscate(&raw) {
        Some(d) => d,
        None    => return HiddenFlag::default(),
    };
    let json = match String::from_utf8(decoded) {
        Ok(s)  => s,
        Err(_) => return HiddenFlag::default(),
    };
    serde_json::from_str(&json).unwrap_or_default()
}

// ── Écriture du Flag 1 ────────────────────────────────────────────────────

fn write_hidden_flag(flag: &HiddenFlag) -> Result<(), String> {
    let path = hidden_flag_path();
    if let Some(parent) = path.parent() {
        fs::create_dir_all(parent)
            .map_err(|e| e.to_string())?;
    }

    let json  = serde_json::to_string(flag).map_err(|e| e.to_string())?;
    let encoded = obfuscate(json.as_bytes());
    fs::write(&path, &encoded).map_err(|e| e.to_string())?;

    // Rendre le fichier en lecture seule pour décourager la suppression directe.
    #[cfg(unix)]
    {
        use std::os::unix::fs::PermissionsExt;
        let perms = fs::Permissions::from_mode(0o444); // r--r--r--
        let _ = fs::set_permissions(&path, perms);
    }

    Ok(())
}

// ── Lecture du Flag 2 ─────────────────────────────────────────────────────

pub fn load_save() -> SaveData {
    let path = save_file_path();
    let content = match fs::read_to_string(&path) {
        Ok(s)  => s,
        Err(_) => return SaveData::default(),
    };
    serde_json::from_str(&content).unwrap_or_default()
}

// ── Écriture du Flag 2 ────────────────────────────────────────────────────

pub fn write_save(data: &SaveData) -> Result<(), String> {
    let dir = save_dir();
    fs::create_dir_all(&dir).map_err(|e| e.to_string())?;
    let json = serde_json::to_string_pretty(data).map_err(|e| e.to_string())?;
    fs::write(save_file_path(), json).map_err(|e| e.to_string())?;
    Ok(())
}

// ── API principale ────────────────────────────────────────────────────────

/// À appeler au démarrage du jeu.
/// Détermine si le joueur peut jouer ou est définitivement bloqué.
pub fn check_startup() -> StartupState {
    let hidden = load_hidden_flag();
    let save   = load_save();

    if hidden.sealed {
        if save.game_over_flag {
            // Les deux drapeaux indiquent game over → permanent.
            return StartupState { save, permanent: true };
        }
        // Le joueur a supprimé Flag 2 mais pas Flag 1.
        // On vérifie si il a encore des tentatives.
        if hidden.retry_count >= MAX_RETRIES {
            // Plus de tentatives → réécrire Flag 2 et bloquer.
            let mut new_save = save;
            new_save.game_over_flag = true;
            let _ = write_save(&new_save);
            return StartupState { save: new_save, permanent: true };
        }
        // On lui accorde une dernière chance, on incrémente le compteur.
        let mut new_hidden = hidden;
        new_hidden.retry_count += 1;
        let _ = write_hidden_flag(&new_hidden);
        // Recréer Flag 2 sans le flag game_over pour cette tentative.
        return StartupState { save, permanent: false };
    }

    StartupState { save, permanent: false }
}

/// À appeler quand le joueur perd définitivement.
pub fn seal_game_over(save: &mut SaveData) {
    save.game_over_flag = true;
    let _ = write_save(save);

    let flag = HiddenFlag { sealed: true, retry_count: 0 };
    let _ = write_hidden_flag(&flag);
}
```

---

## Mise à jour de `src/main.rs`

```rust
// Remplacer le chargement initial dans main() :
use persistence::{check_startup, seal_game_over, write_save};

let startup = persistence::check_startup();
let mut save = startup.save;
let mut state = if startup.permanent {
    GameState::PermanentGameOver
} else {
    GameState::Intro
};

// Dans le bras GameOver, appeler seal_game_over :
GameState::GameOver => {
    // Sceller définitivement la partie perdue.
    persistence::seal_game_over(&mut save);

    // Basculer vers l'écran permanent.
    GameState::PermanentGameOver
}
```

> À partir de maintenant, perdre une partie = **fin définitive** (sauf à
> trouver les deux fichiers).

---

## Le puzzle en pratique

Voici l'expérience du joueur :

```
1. Perd une partie → écran "C'est fini. Cherchez bien."
2. Relance le jeu → toujours bloqué
3. Réinstalle le jeu → toujours bloqué
4. Cherche dans ~/Library/Application Support/chest-quest/ → trouve save.json
5. Supprime save.json → relance → toujours bloqué !
   (car hidden flag.retry_count est maintenant 1 >= MAX_RETRIES)
6. Cherche dans ~/Library/Caches/.sys/<hash>/ → trouve "state"
7. Essaie de supprimer → parfois refusé selon l'OS / les droits
8. Rend le fichier modifiable puis le supprime → relance → peut rejouer !
```

> Ce puzzle est intentionnellement **progressif**. Le joueur qui cherche
> sérieusement finira par trouver. C'est de la conception de jeu, pas de la sécurité.

---

## Où se trouvent les fichiers sur chaque OS

### macOS

```
Flag 2 (visible) :
  ~/Library/Application Support/chest-quest/save.json

Flag 1 (caché) :
  ~/Library/Caches/.sys/<hash>/state
```

### Linux

```
Flag 2 :  ~/.local/share/chest-quest/save.json
Flag 1 :  ~/.cache/.sys/<hash>/state
```

### Windows

```
Flag 2 :  %APPDATA%\chest-quest\save.json
Flag 1 :  %LOCALAPPDATA%\.sys\<hash>\state
         (optionnel : read-only via attrib +R sur Windows)
```

---

## Explication du code

### Obfuscation XOR + Base64

```rust
let xored: Vec<u8> = data.iter().map(|&b| b ^ OBFUSCATION_KEY).collect();
```

XOR avec une clé fixe est la forme d'obfuscation la plus simple possible.
Ce n'est pas du chiffrement, un développeur pourrait le reverser en quelques
minutes. Mais ça suffit pour cacher le contenu à un regard rapide.

```
JSON brut  : {"sealed":true,"retry_count":0}
Après XOR  : \x13\x7f\x16\x1a...  (octets non lisibles)
Après B64  : E38W... (chaîne base64 sans sens apparent)
```

### Permissions Unix

```rust
#[cfg(unix)]
{
    use std::os::unix::fs::PermissionsExt;
    let perms = fs::Permissions::from_mode(0o444); // r--r--r--
    let _ = fs::set_permissions(&path, perms);
}
```

`#[cfg(unix)]` compile ce bloc uniquement sur macOS/Linux.
Le mode `0o444` signifie "lecture seule pour tout le monde".

Important : sur Unix, la suppression dépend surtout des droits du dossier parent.
Selon l'environnement, `rm state` peut fonctionner même avec `0o444` sur le fichier.
Pour un puzzle plus stable, forcez d'abord la remise en écriture :
```bash
chmod 644 ~/.cache/.sys/<hash>/state
rm ~/.cache/.sys/<hash>/state
```

### `MAX_RETRIES = 1`

On accorde une seule tentative après suppression du Flag 2. Assez généreux
pour que le joueur ne soit pas découragé, mais assez restrictif pour que le
puzzle garde son sens.

---

## Quiz

**1.** Pourquoi le contenu du Flag 1 est-il encodé en Base64 après le XOR ?

<details>
<summary>Réponse</summary>

Les octets XORés peuvent contenir des valeurs arbitraires (y compris des
caractères non imprimables). Base64 les convertit en ASCII pur, lisible
et stockable dans n'importe quel système de fichiers.

</details>

**2.** Que se passe-t-il si `machine_identifier()` retourne des valeurs
différentes sur le même PC (ex. : hostname changé) ?

<details>
<summary>Réponse</summary>

Le Flag 1 serait introuvable (chemin différent) et le jeu penserait qu'il
n'y a pas de game over permanent. C'est une limite de cette approche.
Pour un vrai jeu, vous utiliseriez un identifiant matériel plus stable (adresse MAC,
UUID disque), mais pour un mini-puzzle, le hostname suffit.

</details>

**3.** Pourquoi `seal_game_over` écrit-il d'abord le Flag 2, puis le Flag 1 ?

<details>
<summary>Réponse</summary>

Si l'écriture du Flag 1 échoue (permissions, disque plein), le Flag 2 est
déjà en place. Au prochain démarrage, `check_startup` détectera au moins
le Flag 2. L'ordre garantit un état cohérent même en cas d'erreur partielle.

</details>

---

## Challenge avancé

Ajoutez une **troisième couche** : écrire également la valeur `game_over_flag`
dans les préférences système de l'OS.

- **macOS :** `defaults write com.chest-quest game_over -bool true`
  (via `std::process::Command`)
- **Linux :** Créer une entrée dans `~/.config/chest-quest/.pref`
- **Windows :** Écrire dans la registre via une clé `HKCU\Software\ChestQuest`

> Cette troisième couche est laissée comme exercice avancé.
> Elle illustre que vous pouvez multiplier les emplacements pour rendre
> la réinitialisation encore plus difficile.
