Welcome to the ArchipelagoSphereTracker wiki!

<details>
<summary>🇫🇷 Français</summary>

# 🧭 Gestion du bot en **Mode Normal** et **Mode Archipelago**

> Cette page explique **comment fonctionne le bot** dans les deux modes, du premier `/add-url` jusqu’au récap et à la génération. Elle sert de guide d’usage et d’exploitation.

---

## 🚀 Démarrage rapide
1. **Ajouter l’URL de la room** :
   - Commande : `/add-url`
   - Paramètres : `url` *(ex : https://archipelago.gg/room/trackerID)*, `thread-name`, `thread-type` *(Public/Privé)*, `silent` *(optionnel)*
   - Effet : crée le **thread** dédié au jeu et initialise le suivi.
2. **Vérifier l’état** :
   - `/status-games-list` dans le **thread** pour voir les jeux suivis et leur statut.
   - `/info` pour les méta‑informations de votre Archipelago.
3. **Gérer les alias** :
   - `/get-aliases`, `/add-alias`, `/delete-alias`, `/get-patch`, `/list-items`.
   - **Note** : l’option `skip_useless_mention` de `/add-alias` est **disponible uniquement en Mode Archipelago**.
4. **Récap / Nettoyage** :
   - `/recap`, `/recap-and-clean`, `/clean`, `/recap-all`, `/clean-all`.
5. **(Archipelago)** Gérer YAML/APWorld et **générer** :
   - Lister, envoyer, sauvegarder, nettoyer, puis `/generate` ou `/generate-with-zip`.

---

## 🧩 Modes et périmètre

| Capacité | Mode Normal | Mode Archipelago |
|---|:--:|:--:|
| Suivi via `/add-url` | ✅ | ✅ |
| Gestion d’alias | ✅ | ✅ *(avec `skip_useless_mention`)* |
| Récap & Clean | ✅ | ✅ |
| Fichiers **YAML/APWorld** | ❌ | ✅ |
| Génération Multiworld | ❌ | ✅ |

**Différence clé** : le **Mode Archipelago** ajoute la **gestion de fichiers** (YAML/APWorld), la **sauvegarde**, et la **génération** de multiworlds côté serveur.

---

## 🔁 Cycle de vie d’une room

1. **Création** : `/add-url` en **Channel** → création d’un **thread**.
2. **Initialisation** : le bot indexe l’URL, affiche l’état via `/status-games-list`.
3. **Alias** : création et maintenance d’alias pour lier joueurs et items.
4. **Suivi courant** : utilisation des commandes **Recap & Clean** dans le thread.
5. **(Archipelago)** **Fichiers** : envoi/maintenance YAML & APWorld, sauvegardes.
6. **(Archipelago)** **Génération** : `/test-generate` → `/generate`.
7. **Archivage** : `/delete-url` supprime l’URL, ses alias et données de récap.

---

## 🧩 Alias : bonnes pratiques
- Un **alias** = un joueur ou une identité de patch. Utilisez des noms stables.
- **Autocomplétion** disponible sur l’option `alias` pour éviter les erreurs.
- **Archipelago** : utilisez `skip_useless_mention` lors de `/add-alias` si vous voulez ignorer les ping inutiles au sein du thread.
- Vérifiez `/list-items` pour contrôler l’inventaire associé à un alias.

---

## 🧼 Recap & Clean
- **But** : garder une vision claire des items par jeu et par alias.
- **Unitaires** : `/recap`, `/clean` sur un alias/jeu donné.
- **Groupés** : `/recap-and-clean` pour enchaîner, `/recap-all` et `/clean-all` pour balayer tout le suivi.

---

## 🌐 Threads, Channel, et option `silent`
- **Lieu d’exécution** indiqué dans les tableaux : *Channel* ou *Thread*.
- **`thread-type`** : `Public` ou `Privé` à la création via `/add-url`.
- **`silent`** : réduit la verbosité lors de la création, utile pour limiter le bruit.

---

## 🗂️ Gestion de fichiers *(Mode Archipelago uniquement)*
- **Lister** : `/list-yamls`, `/list-apworld`.
- **Inspecter** : `/apworlds-info`.
- **Sauvegarder** : `/backup-yamls`, `/backup-apworld`.
- **Nettoyer** : `/clean-yamls`.
- **Envoyer/Remplacer** : `/send-yaml`, `/send-apworld`.
- **Générer** : `/generate-with-zip` (ZIP de YAMLs) ou `/generate` (YAMLs côté serveur).
- **Tester** : `/test-generate` pour valider avant génération réelle.

**Flux recommandé** :
```mermaid
flowchart TD
  A[/Préparer YAMLs/APWorlds/] --> B[send-yaml / send-apworld]
  B --> F[backup-yamls / backup-apworld]
  B --> D[test-generate]
  B --> E[generate]
  E --> |ok| G[Return Zip]
```

---

## 🧪 Exemples
- **Ajouter une room** :
  - `/add-url url:https://archipelago.gg/room/trackerID thread-name:Majora thread-type:Public silent:true`
- **Créer un alias** :
  - `/add-alias alias:Link skip_useless_mention:true`
- **Récap global** :
  - `/recap-all`
- **Archiver** :
  - `/delete-url` *(dans le thread concerné)*

---

## 🛠️ Dépannage
- **Aucune autocomplétion d’alias** : vérifiez que l’URL a bien été ajoutée et que le thread est le bon.
- **Génération échoue** : utilisez `/test-generate` pour obtenir le détail, puis corrigez les YAMLs.
- **Items manquants** : lancer `/recap` puis `/clean` sur l’alias ciblé.
- **Bruit excessif** : recréez via `/add-url` avec `silent:true` et `thread-type:Privé` si nécessaire.

---

## 📚 Référence des commandes

<details>
<summary>🇫🇷 Français</summary>

### 🧩 Alias Management
| Commande | Description | Action |
|----------|-------------|-------------|
| `/get-aliases` | Récupère la liste des alias | Thread |
| `/add-alias` | Ajoute un alias avec l’option `skip_useless_mention` *(disponible qu'en mode Archipelago)* | Thread |
| `/delete-alias` | Supprime un alias | Thread |
| `/get-patch` | Récupère un patch pour un alias | Thread |
| `/list-items` | Liste les items associés à un alias | Thread |
| `/hint-from-finder` | Obtiens un indice depuis le donneur | Thread |
| `/hint-for-receiver` | Obtiens un indice pour le receveur | Thread |

### 🔁 Recap & Clean
| Commande | Description | Action |
|----------|-------------|-------------|
| `/recap` | Récapitulatif des objets pour un jeu spécifique | Thread |
| `/recap-and-clean` | Récapitulatif + nettoyage pour un alias | Thread |
| `/clean` | Nettoyage pour un alias | Thread |
| `/recap-all` | Récapitulatif global pour tous les jeux | Thread |
| `/clean-all` | Nettoyage global pour tous les jeux | Thread |

### 🌐 Gestion des URLs & Threads
| Commande | Description | Action |
|----------|-------------|-------------|
| `/add-url` | Ajoute une URL et crée un thread *(options : `url`, `thread-name`, `thread-type`, `silent`)* | Channel |
| `/delete-url` | Supprime une URL, les alias et le récap associé | Thread |

### 🎮 Statuts et Informations
| Commande | Description | Action |
|----------|-------------|-------------|
| `/status-games-list` | Affiche le statut de tous les jeux | Thread |
| `/info` | Donne les informations de ton Archipelago | Thread |

### 📄 Fichiers YAML / APWorld *(Mode Archipelago seulement)*
| Commande | Description | Action |
|----------|-------------|-------------|
| `/list-yamls` | Liste tous les fichiers YAML du channel | Channel |
| `/list-apworld` | Liste tous les fichiers APWorld du channel | Channel |
| `/apworlds-info` | Donne les informations d’un APWorld spécifique | Channel |
| `/backup-yamls` | Sauvegarde tous les YAMLs du channel | Channel |
| `/backup-apworld` | Sauvegarde tous les APWorlds | Channel |
| `/download-template` | Télécharge un template YAML | Channel |
| `/delete-yaml` | Supprime un fichier YAML spécifique | Channel |
| `/clean-yamls` | Nettoie tous les fichiers YAML | Channel |
| `/send-yaml` | Envoie ou remplace un fichier YAML sur le serveur | Channel |
| `/send-apworld` | Envoie ou remplace un fichier APWorld sur le serveur | Channel |
| `/generate-with-zip` | Génère un multiworld à partir d’un fichier ZIP | Channel |
| `/generate` | Génère un multiworld à partir des fichiers YAML déjà présents sur le serveur | Channel |
| `/test-generate` | Teste la génération d’un multiworld à partir des YAMLs présents sur le serveur | Channel |

</details>

<details open>
<summary>🇬🇧 English</summary>

### 🧩 Alias Management
| Command | Description | Action |
|----------|-------------|-------------|
| `/get-aliases` | Get the list of aliases | Thread |
| `/add-alias` | Add a new alias with `skip_useless_mention` *(only in Archipelago Mode)* | Thread |
| `/delete-alias` | Delete an alias | Thread |
| `/get-patch` | Get a patch for an alias | Thread |
| `/list-items` | List all items linked to an alias | Thread |
| `/hint-from-finder` | Get a hint from the finder | Thread |
| `/hint-for-receiver` | Get a hint for the receiver | Thread |

### 🔁 Recap & Clean
| Command | Description | Action |
|----------|-------------|-------------|
| `/recap` | Recap of items for a specific game | Thread |
| `/recap-and-clean` | Recap and clean items for a specific alias | Thread |
| `/clean` | Clean items for a specific alias | Thread |
| `/recap-all` | Recap items across all games | Thread |
| `/clean-all` | Clean recap list across all games | Thread |

### 🌐 URL & Thread Management
| Command | Description | Action |
|----------|-------------|-------------|
| `/add-url` | Add a URL and create a thread *(options: `url`, `thread-name`, `thread-type`, `silent`)* | Channel |
| `/delete-url` | Delete a URL along with its aliases and recap info | Thread |

### 🎮 Game Status & Info
| Command | Description | Action |
|----------|-------------|-------------|
| `/status-games-list` | Show status for all games | Thread |
| `/info` | Get all Archipelago-related information | Thread |

### 📄 YAML & APWorld File Management *(Archipelago Mode only)*
| Command | Description | Action |
|----------|-------------|-------------|
| `/list-yamls` | List all YAML files in the channel | Channel |
| `/list-apworld` | List all APWorld files in the channel | Channel |
| `/apworlds-info` | Show information for a specific APWorld | Channel |
| `/backup-yamls` | Backup all YAML files in the channel | Channel |
| `/backup-apworld` | Backup all APWorld files | Channel |
| `/download-template` | Download a YAML template file | Channel |
| `/delete-yaml` | Delete a specific YAML file | Channel |
| `/clean-yamls` | Clean all YAML files in the channel | Channel |
| `/send-yaml` | Upload or replace a YAML file on the server | Channel |
| `/send-apworld` | Upload or replace an APWorld file on the server | Channel |
| `/generate-with-zip` | Generate a multiworld from a ZIP file containing YAMLs | Channel |
| `/generate` | Generate a multiworld from existing server-side YAMLs | Channel |
| `/test-generate` | Test generating a multiworld from the YAML files already present on the server | Channel |

</details>

---

## 🧷 Rappel clé
Tout commence par **`/add-url`** où l’on fournit l’URL de room *(ex : `https://archipelago.gg/room/trackerID`)*. Le **thread** créé devient l’espace de travail pour les alias, recaps et opérations associées.

---

</details>

<details open>
<summary>🇬🇧 English</summary>

# 🧭 Bot Management in **Normal Mode** and **Archipelago Mode**

> This page explains how the bot operates in both modes, from the first `/add-url` through recap and generation.

---

## 🚀 Quick start
1. **Add the room URL**
   - Command: `/add-url`
   - Params: `url` *(e.g., https://archipelago.gg/room/trackerID)*, `thread-name`, `thread-type` *(Public/Private)*, `silent` *(optional)*
   - Effect: creates a **thread** and initializes tracking.
2. **Check status**
   - `/status-games-list` in the **thread** to view tracked games and status.
   - `/info` for Archipelago meta information.
3. **Manage aliases**
   - `/get-aliases`, `/add-alias`, `/delete-alias`, `/get-patch`, `/list-items`.
   - **Note**: `/add-alias` option `skip_useless_mention` is **only available in Archipelago Mode**.
4. **Recap / Clean**
   - `/recap`, `/recap-and-clean`, `/clean`, `/recap-all`, `/clean-all`.
5. **(Archipelago)** Files and **generation**
   - List, upload, backup, clean, then `/generate` or `/generate-with-zip`.

---

## 🧩 Modes and scope

| Capability | Normal Mode | Archipelago Mode |
|---|:--:|:--:|
| Tracking via `/add-url` | ✅ | ✅ |
| Alias management | ✅ | ✅ *(with `skip_useless_mention`)* |
| Recap & Clean | ✅ | ✅ |
| **YAML/APWorld** files | ❌ | ✅ |
| Multiworld generation | ❌ | ✅ |

**Key difference**: **Archipelago Mode** adds **file management** (YAML/APWorld), **backups**, and **server‑side multiworld generation**.

---

## 🔁 Room lifecycle
1. **Creation**: `/add-url` in **Channel** → a **thread** is created.
2. **Initialization**: the bot indexes the URL and you can display status via `/status-games-list`.
3. **Aliases**: create and maintain aliases to bind players and items.
4. **Ongoing tracking**: use **Recap & Clean** commands inside the thread.
5. **(Archipelago) Files**: send/maintain YAML & APWorld files, make backups.
6. **(Archipelago) Generation**: `/test-generate` → `/generate`.
7. **Archiving**: `/delete-url` removes the URL, its aliases, and recap data.

---

## 🧩 Aliases: best practices
- One **alias** = one player or patch identity. Use stable names.
- **Autocomplete** available on the `alias` option to avoid typos.
- **Archipelago**: use `skip_useless_mention` with `/add-alias` to suppress unnecessary pings in the thread.
- Check `/list-items` to audit the inventory bound to an alias.

---

## 🧼 Recap & Clean
- **Goal**: clear view of items per game and per alias.
- **Per‑target**: `/recap`, `/clean` for a specific alias/game.
- **Batch**: `/recap-and-clean` to chain both, `/recap-all` and `/clean-all` to cover everything.

---

## 🌐 Threads, Channel, and `silent`
- **Execution location** is indicated in the tables: *Channel* or *Thread*.
- **`thread-type`**: `Public` or `Private` at creation via `/add-url`.
- **`silent`**: reduces verbosity at creation to limit noise.

---

## 🗂️ File management *(Archipelago Mode only)*
- **List**: `/list-yamls`, `/list-apworld`.
- **Inspect**: `/apworlds-info`.
- **Backup**: `/backup-yamls`, `/backup-apworld`.
- **Clean**: `/clean-yamls`.
- **Upload/Replace**: `/send-yaml`, `/send-apworld`.
- **Generate**: `/generate-with-zip` (ZIP of YAMLs) or `/generate` (server‑side YAMLs).
- **Test**: `/test-generate` to validate before the real run.

**Recommended flow**:
```mermaid
flowchart TD
  A[/Prepare YAMLs/APWorlds/] --> B[send-yaml / send-apworld]
  B --> F[backup-yamls / backup-apworld]
  B --> D[test-generate]
  B --> E[generate]
  E --> |ok| G[Return Zip]
  
```

---

## 🧪 Examples
- **Add a room**:
  - `/add-url url:https://archipelago.gg/room/trackerID thread-name:Majora thread-type:Public silent:true`
- **Create an alias**:
  - `/add-alias alias:Link skip_useless_mention:true`
- **Global recap**:
  - `/recap-all`
- **Archive**:
  - `/delete-url` *(run in the relevant thread)*

---

## 🛠️ Troubleshooting
- **No alias autocomplete**: ensure the URL was added and you are in the correct thread.
- **Generation fails**: run `/test-generate` for details, then fix YAMLs.
- **Missing items**: run `/recap` then `/clean` for the target alias.
- **Too noisy**: recreate via `/add-url` with `silent:true` and `thread-type:Private` if needed.

---

## 📚 Command reference

### 🧩 Alias Management
| Command | Description | Action |
|----------|-------------|-------------|
| `/get-aliases` | Get the list of aliases | Thread |
| `/add-alias` | Add a new alias with `skip_useless_mention` *(Archipelago only)* | Thread |
| `/delete-alias` | Delete an alias | Thread |
| `/get-patch` | Get a patch for an alias | Thread |
| `/list-items` | List all items linked to an alias | Thread |
| `/hint-from-finder` | Get a hint from the finder | Thread |
| `/hint-for-receiver` | Get a hint for the receiver | Thread |

### 🔁 Recap & Clean
| Command | Description | Action |
|----------|-------------|-------------|
| `/recap` | Recap of items for a specific game | Thread |
| `/recap-and-clean` | Recap and clean items for a specific alias | Thread |
| `/clean` | Clean items for a specific alias | Thread |
| `/recap-all` | Recap items across all games | Thread |
| `/clean-all` | Clean recap list across all games | Thread |

### 🌐 URL & Thread Management
| Command | Description | Action |
|----------|-------------|-------------|
| `/add-url` | Add a URL and create a thread *(options: `url`, `thread-name`, `thread-type`, `silent`)* | Channel |
| `/delete-url` | Delete a URL along with its aliases and recap info | Thread |

### 🎮 Game Status & Info
| Command | Description | Action |
|----------|-------------|-------------|
| `/status-games-list` | Show status for all games | Thread |
| `/info` | Get all Archipelago-related information | Thread |

### 📄 YAML & APWorld File Management *(Archipelago only)*
| Command | Description | Action |
|----------|-------------|-------------|
| `/list-yamls` | List all YAML files in the channel | Channel |
| `/list-apworld` | List all APWorld files in the channel | Channel |
| `/apworlds-info` | Show information for a specific APWorld | Channel |
| `/backup-yamls` | Backup all YAML files in the channel | Channel |
| `/backup-apworld` | Backup all APWorld files | Channel |
| `/download-template` | Download a YAML template file | Channel |
| `/delete-yaml` | Delete a specific YAML file | Channel |
| `/clean-yamls` | Clean all YAML files in the channel | Channel |
| `/send-yaml` | Upload or replace a YAML file on the server | Channel |
| `/send-apworld` | Upload or replace an APWorld file on the server | Channel |
| `/generate-with-zip` | Generate a multiworld from a ZIP file containing YAMLs | Channel |
| `/generate` | Generate a multiworld from existing server-side YAMLs | Channel |
| `/test-generate` | Test generating a multiworld from the YAML files already present on the server | Channel |

---

## 🧷 Key reminder
Everything starts with **`/add-url`** where you provide the room URL *(e.g., `https://archipelago.gg/room/trackerID`)*. The created **thread** is the workspace for aliases, recaps, and related operations.


</details>





