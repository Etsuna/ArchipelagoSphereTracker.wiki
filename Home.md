# ArchipelagoSphereTracker Wiki

<details>
<summary>🇫🇷 Français</summary>

# 🧭 Gestion du bot en **Mode Normal** et **Mode Archipelago**

> Guide d’usage complet du bot, du premier `/add-url` jusqu’aux recaps, portail web et génération.

---

## 🚀 Démarrage rapide
1. **Ajouter l’URL de la room**
   - Commande : `/add-url`
   - Paramètres :
     - `url` *(ex : `https://archipelago.gg/room/trackerID`)*
     - `thread-name`
     - `thread-type` *(Public/Privé)*
     - `auto-add-members` *(optionnel, thread public uniquement)*
     - `silent` *(optionnel)*
     - `update-frequency-check` *(5m/15m/30m/1h/6h/12h/18h/1d)*
   - Effet : crée le **thread** dédié et initialise le suivi.
2. **Ajuster la fréquence**
   - Dans le thread : `/update-frequency-check`.
3. **Ajuster le mode silencieux**
   - Dans le thread : `/update-silent-option`.
4. **Vérifier l’état**
   - `/status-games-list` (thread) pour voir les jeux suivis et leur statut.
   - `/info` (thread) pour les informations de l’instance.
5. **Gérer alias, hints et items**
   - `/get-aliases`, `/add-alias`, `/delete-alias`, `/get-patch`, `/list-items`, `/hint-from-finder`, `/hint-for-receiver`.
6. **Récap / Nettoyage**
   - `/recap`, `/recap-and-clean`, `/clean`, `/recap-all`, `/clean-all`.
7. **Filtrer des items**
   - `/excluded-item`, `/excluded-item-list`, `/delete-excluded-item`.
8. **(Archipelago)** Fichiers et génération
   - `/list-yamls`, `/list-apworld`, `/apworlds-info`, `/backup-yamls`, `/backup-apworld`, `/download-template`, `/delete-yaml`, `/clean-yamls`, `/send-yaml`, `/send-apworld`, `/test-generate`, `/generate`, `/generate-with-zip`.
9. **Portail web**
   - `/ast-user-portal`, `/ast-room-portal`, `/ast-portal`.

---

## 🧩 Modes et périmètre

| Capacité | Mode Normal | Mode Archipelago |
|---|:--:|:--:|
| Suivi via `/add-url` | ✅ | ✅ |
| Gestion alias/hints/items | ✅ | ✅ |
| Recap & Clean | ✅ | ✅ |
| Items ignorés (`/excluded-item`) | ✅ | ✅ |
| Réglage fréquence (`/update-frequency-check`) | ✅ | ✅ |
| Réglage silencieux (`/update-silent-option`) | ✅ | ✅ |
| Portail web (`/ast-*`) | ✅ | ✅ |
| Fichiers **YAML/APWorld** | ❌ | ✅ |
| Génération Multiworld | ❌ | ✅ |

**Différence clé** : le **Mode Archipelago** ajoute la **gestion de fichiers** (YAML/APWorld), les **sauvegardes** et la **génération** côté serveur.

---

## 🔁 Cycle de vie d’une room

1. **Création** : `/add-url` en **Channel** → création d’un **thread**.
2. **Initialisation** : indexation de l’URL, contrôle via `/status-games-list`, lien support via `/discord`.
3. **Alias & items** : maintenance des alias, hints, exclusions et inventaires.
4. **Suivi courant** : fréquence/silent, recap & clean dans le thread.
5. **(Archipelago)** **Fichiers** : envoi/remplacement YAML/APWorld, sauvegardes, nettoyage.
6. **(Archipelago)** **Génération** : `/test-generate` puis `/generate`.
7. **Portail** : `/ast-user-portal` (profil utilisateur), `/ast-room-portal` (thread), `/ast-portal` (entrée globale).
8. **Archivage** : `/delete-url` supprime l’URL, ses alias et données de récap.

---

## 🧩 Alias : bonnes pratiques
- Un **alias** = un joueur (ou identité de patch). Utilisez des noms stables.
- **Autocomplétion** disponible sur les options alias.
- Pour `/add-alias`, `skip_useless_mention` permet de filtrer les mentions inutiles.
- Vérifiez `/list-items` pour contrôler l’inventaire associé.

---

## 🧼 Recap, Clean et items exclus
- **But** : garder une vue claire des items par jeu et par alias.
- **Unitaires** : `/recap`, `/clean`.
- **Groupés** : `/recap-and-clean`, `/recap-all`, `/clean-all`.
- **Filtrage** : `/excluded-item`, `/excluded-item-list`, `/delete-excluded-item`.

---

## 🌐 Threads, Channel, fréquence et option `silent`
- **`/add-url`** s’exécute en **Channel** puis crée un **thread** de travail.
- **`thread-type`** : `Public` ou `Private`.
- **`auto-add-members`** : ajoute automatiquement les membres du channel au thread (public).
- **`silent`** : réduit la verbosité.
- **Fréquence** : définie à la création puis modifiable via `/update-frequency-check`.
- **Silent après création** : modifiable via `/update-silent-option`.

---

## 🗂️ Gestion de fichiers *(Mode Archipelago uniquement)*
- **Lister** : `/list-yamls`, `/list-apworld`.
- **Inspecter** : `/apworlds-info`.
- **Sauvegarder** : `/backup-yamls`, `/backup-apworld`.
- **Nettoyer** : `/clean-yamls`, `/delete-yaml`.
- **Envoyer/Remplacer** : `/send-yaml`, `/send-apworld`, `/download-template`.
- **Générer** : `/generate-with-zip` (ZIP de YAMLs) ou `/generate` (YAMLs serveur).
- **Tester** : `/test-generate` pour valider avant génération réelle.

**Flux recommandé** :
```mermaid
flowchart TD
  A[/Préparer YAMLs/APWorlds/] --> B[send-yaml / send-apworld]
  B --> C[list-yamls / list-apworld / apworlds-info]
  B --> F[backup-yamls / backup-apworld]
  B --> D[test-generate]
  D --> E[generate]
  E --> |ok| G[Return Zip]
```

---

## 🌍 Portail web
- `/ast-user-portal` *(Thread)* : accès utilisateur (alias, recap, etc.).
- `/ast-room-portal` *(Thread)* : page web des commandes du thread.
- `/ast-portal` *(Channel)* : portail principal du serveur.

---

## 🧪 Exemples
- **Ajouter une room** :
  - `/add-url url:https://archipelago.gg/room/trackerID thread-name:Majora thread-type:Public auto-add-members:true silent:true update-frequency-check:15m`
- **Créer un alias** :
  - `/add-alias alias:Link skip_useless_mention:filler`
- **Récap global** :
  - `/recap-all`
- **Filtrer un item** :
  - `/excluded-item added-alias:Link items:"Arrow"`
- **Basculer silent** :
  - `/update-silent-option silent:true`
- **Archiver** :
  - `/delete-url` *(dans le thread concerné)*

---

## 🛠️ Dépannage
- **Pas d’autocomplétion alias** : vérifiez que l’URL est bien ajoutée et que vous êtes dans le bon thread.
- **Génération échoue** : lancez `/test-generate` pour le détail puis corrigez les YAMLs.
- **Items manquants** : utilisez `/recap` puis `/clean` sur l’alias ciblé.
- **Trop de bruit** : utilisez `silent:true`, réduisez la fréquence, ou ajustez avec `/update-silent-option`.

---

## 📚 Référence des commandes

### 🧩 Gestion des Alias, Hints et Items
| Commande | Description | Action |
|----------|-------------|--------|
| `/get-aliases` | Récupère la liste des alias | Thread |
| `/add-alias` | Ajoute un alias avec `skip_useless_mention` | Thread |
| `/delete-alias` | Supprime un alias | Thread |
| `/get-patch` | Récupère un patch pour un alias | Thread |
| `/list-items` | Liste les items associés à un alias | Thread |
| `/hint-from-finder` | Obtiens un indice depuis le finder | Thread |
| `/hint-for-receiver` | Obtiens un indice pour le receiver | Thread |
| `/excluded-item` | Ignore un item pour un alias (autocomplétion) | Thread |
| `/excluded-item-list` | Liste les items ignorés par alias (utilisateur courant) | Thread |
| `/delete-excluded-item` | Supprime un item ignoré pour un alias | Thread |

### 🔁 Recap & Clean
| Commande | Description | Action |
|----------|-------------|--------|
| `/recap` | Récapitulatif des objets pour un alias | Thread |
| `/recap-and-clean` | Récapitulatif + nettoyage pour un alias | Thread |
| `/clean` | Nettoyage pour un alias | Thread |
| `/recap-all` | Récapitulatif global pour tous les jeux | Thread |
| `/clean-all` | Nettoyage global pour tous les jeux | Thread |

### 🌐 Gestion des URLs, Threads et options
| Commande | Description | Action |
|----------|-------------|--------|
| `/add-url` | Ajoute une URL et crée un thread (`url`, `thread-name`, `thread-type`, `auto-add-members`, `silent`, `update-frequency-check`) | Channel |
| `/update-frequency-check` | Modifie la fréquence de vérification des items | Thread |
| `/update-silent-option` | Modifie l’option silencieuse du suivi | Thread |
| `/delete-url` | Supprime une URL, les alias et le récap associé | Thread |

### 🎮 Statuts, Support et portail
| Commande | Description | Action |
|----------|-------------|--------|
| `/status-games-list` | Affiche le statut de tous les jeux | Thread |
| `/info` | Donne les informations de ton Archipelago | Thread |
| `/discord` | Donne le lien Discord de support | Channel |
| `/ast-user-portal` | Lien vers le portail utilisateur | Thread |
| `/ast-room-portal` | Page web des commandes du thread | Thread |
| `/ast-portal` | URL du portail principal | Channel |

### 📄 Fichiers YAML / APWorld *(Mode Archipelago seulement)*
| Commande | Description | Action |
|----------|-------------|--------|
| `/list-yamls` | Liste tous les fichiers YAML du channel | Channel |
| `/list-apworld` | Liste tous les fichiers APWorld du channel | Channel |
| `/apworlds-info` | Donne les informations APWorld disponibles | Channel |
| `/backup-yamls` | Sauvegarde tous les YAMLs du channel | Channel |
| `/backup-apworld` | Sauvegarde tous les APWorlds | Channel |
| `/download-template` | Télécharge un template YAML | Channel |
| `/delete-yaml` | Supprime un fichier YAML spécifique | Channel |
| `/clean-yamls` | Nettoie tous les fichiers YAML | Channel |
| `/send-yaml` | Envoie/remplace un fichier YAML sur le serveur | Channel |
| `/send-apworld` | Envoie/remplace un fichier APWorld sur le serveur | Channel |
| `/generate-with-zip` | Génère un multiworld à partir d’un ZIP | Channel |
| `/generate` | Génère un multiworld depuis les YAMLs présents sur le serveur | Channel |
| `/test-generate` | Teste la génération multiworld côté serveur | Channel |

</details>

<details open>
<summary>🇬🇧 English</summary>

# 🧭 Bot Management in **Normal Mode** and **Archipelago Mode**

> Complete usage guide from first `/add-url` through recap, web portal, and generation.

---

## 🚀 Quick start
1. **Add room URL**
   - Command: `/add-url`
   - Params:
     - `url` *(e.g. `https://archipelago.gg/room/trackerID`)*
     - `thread-name`
     - `thread-type` *(Public/Private)*
     - `auto-add-members` *(optional, public thread only)*
     - `silent` *(optional)*
     - `update-frequency-check` *(5m/15m/30m/1h/6h/12h/18h/1d)*
   - Effect: creates a dedicated **thread** and initializes tracking.
2. **Adjust frequency**
   - Use `/update-frequency-check` in thread.
3. **Adjust silent mode**
   - Use `/update-silent-option` in thread.
4. **Check status**
   - `/status-games-list` and `/info` in thread.
5. **Manage aliases, hints, and items**
   - `/get-aliases`, `/add-alias`, `/delete-alias`, `/get-patch`, `/list-items`, `/hint-from-finder`, `/hint-for-receiver`.
6. **Recap / Clean**
   - `/recap`, `/recap-and-clean`, `/clean`, `/recap-all`, `/clean-all`.
7. **Filter items**
   - `/excluded-item`, `/excluded-item-list`, `/delete-excluded-item`.
8. **(Archipelago)** Files and generation
   - `/list-yamls`, `/list-apworld`, `/apworlds-info`, `/backup-yamls`, `/backup-apworld`, `/download-template`, `/delete-yaml`, `/clean-yamls`, `/send-yaml`, `/send-apworld`, `/test-generate`, `/generate`, `/generate-with-zip`.
9. **Web portal**
   - `/ast-user-portal`, `/ast-room-portal`, `/ast-portal`.

---

## 🧩 Modes and scope

| Capability | Normal Mode | Archipelago Mode |
|---|:--:|:--:|
| Tracking via `/add-url` | ✅ | ✅ |
| Alias/hints/items management | ✅ | ✅ |
| Recap & Clean | ✅ | ✅ |
| Ignored items (`/excluded-item`) | ✅ | ✅ |
| Frequency tuning (`/update-frequency-check`) | ✅ | ✅ |
| Silent mode tuning (`/update-silent-option`) | ✅ | ✅ |
| Web portal (`/ast-*`) | ✅ | ✅ |
| **YAML/APWorld** files | ❌ | ✅ |
| Multiworld generation | ❌ | ✅ |

**Key difference**: **Archipelago Mode** adds **file management**, **backups**, and **server-side multiworld generation**.

---

## 🔁 Room lifecycle
1. **Creation**: `/add-url` in **Channel** creates a **thread**.
2. **Initialization**: check `/status-games-list`, inspect `/info`, share support via `/discord`.
3. **Thread operations**: aliases, hints, recap/clean, exclusions, frequency/silent settings.
4. **(Archipelago) File lifecycle**: upload/maintain YAML/APWorld, then `/test-generate` → `/generate`.
5. **Portal access**: `/ast-user-portal` (user page), `/ast-room-portal` (room page), `/ast-portal` (global portal).
6. **Archiving**: `/delete-url` removes URL, aliases, and recap data.

---

## 🧩 Alias best practices
- One **alias** = one player (or patch identity). Keep names stable.
- Alias options support **autocomplete**.
- Use `skip_useless_mention` on `/add-alias` to reduce noisy mentions.
- Use `/list-items` to audit alias inventory.

---

## 🧼 Recap, Clean, and excluded items
- **Goal**: keep item visibility clear per game and alias.
- **Per-target**: `/recap`, `/clean`.
- **Batch**: `/recap-and-clean`, `/recap-all`, `/clean-all`.
- **Noise filtering**: `/excluded-item`, `/excluded-item-list`, `/delete-excluded-item`.

---

## 🌐 Threads, Channel, frequency, and `silent`
- `/add-url` runs in **Channel** and creates a **thread**.
- `thread-type`: `Public` or `Private`.
- `auto-add-members`: auto-add channel members to the new public thread.
- `silent`: reduces output verbosity.
- Frequency can be set at creation and changed via `/update-frequency-check`.
- Silent option can be updated later with `/update-silent-option`.

---

## 🗂️ File management *(Archipelago Mode only)*
- **List**: `/list-yamls`, `/list-apworld`.
- **Inspect**: `/apworlds-info`.
- **Backup**: `/backup-yamls`, `/backup-apworld`.
- **Clean/Delete**: `/clean-yamls`, `/delete-yaml`.
- **Upload/Replace**: `/send-yaml`, `/send-apworld`, `/download-template`.
- **Generate**: `/generate-with-zip` (ZIP) or `/generate` (server-side YAMLs).
- **Test**: `/test-generate` before final generation.

**Recommended flow**:
```mermaid
flowchart TD
  A[/Prepare YAMLs/APWorlds/] --> B[send-yaml / send-apworld]
  B --> C[list-yamls / list-apworld / apworlds-info]
  B --> F[backup-yamls / backup-apworld]
  B --> D[test-generate]
  D --> E[generate]
  E --> |ok| G[Return Zip]
```

---

## 🌍 Web portal
- `/ast-user-portal` *(Thread)*: user page for alias/recap operations.
- `/ast-room-portal` *(Thread)*: room command web page.
- `/ast-portal` *(Channel)*: main portal URL.

---

## 🧪 Examples
- **Add room**:
  - `/add-url url:https://archipelago.gg/room/trackerID thread-name:Majora thread-type:Public auto-add-members:true silent:true update-frequency-check:15m`
- **Add alias**:
  - `/add-alias alias:Link skip_useless_mention:filler`
- **Global recap**:
  - `/recap-all`
- **Exclude item**:
  - `/excluded-item added-alias:Link items:"Arrow"`
- **Toggle silent option**:
  - `/update-silent-option silent:true`
- **Archive**:
  - `/delete-url` *(inside target thread)*

---

## 🛠️ Troubleshooting
- **No alias autocomplete**: ensure URL is added and command is run in the correct thread.
- **Generation fails**: run `/test-generate`, inspect output, fix YAML/APWorld.
- **Missing items**: run `/recap` then `/clean` for target alias.
- **Too noisy**: use `silent:true`, adjust frequency, or update with `/update-silent-option`.

---

## 📚 Command reference

### 🧩 Alias Management, Hints, and Items
| Command | Description | Action |
|----------|-------------|--------|
| `/get-aliases` | Get alias list | Thread |
| `/add-alias` | Add alias with `skip_useless_mention` | Thread |
| `/delete-alias` | Delete alias | Thread |
| `/get-patch` | Get patch for alias | Thread |
| `/list-items` | List items linked to alias | Thread |
| `/hint-from-finder` | Get hint from finder | Thread |
| `/hint-for-receiver` | Get hint for receiver | Thread |
| `/excluded-item` | Ignore an item for an alias (autocomplete) | Thread |
| `/excluded-item-list` | List ignored items by alias (current user) | Thread |
| `/delete-excluded-item` | Remove ignored item for alias | Thread |

### 🔁 Recap & Clean
| Command | Description | Action |
|----------|-------------|--------|
| `/recap` | Recap items for an alias | Thread |
| `/recap-and-clean` | Recap + clean for alias | Thread |
| `/clean` | Clean for alias | Thread |
| `/recap-all` | Recap all tracked games | Thread |
| `/clean-all` | Clean all tracked games | Thread |

### 🌐 URL, Thread, and options
| Command | Description | Action |
|----------|-------------|--------|
| `/add-url` | Add URL and create thread (`url`, `thread-name`, `thread-type`, `auto-add-members`, `silent`, `update-frequency-check`) | Channel |
| `/update-frequency-check` | Change item check frequency | Thread |
| `/update-silent-option` | Update silent tracking option | Thread |
| `/delete-url` | Delete URL, aliases, and recap data | Thread |

### 🎮 Status, Support, and portal
| Command | Description | Action |
|----------|-------------|--------|
| `/status-games-list` | Show all tracked game statuses | Thread |
| `/info` | Get Archipelago instance info | Thread |
| `/discord` | Get support Discord link | Channel |
| `/ast-user-portal` | User portal URL | Thread |
| `/ast-room-portal` | Thread command web page | Thread |
| `/ast-portal` | Main portal URL | Channel |

### 📄 YAML / APWorld Files *(Archipelago Mode only)*
| Command | Description | Action |
|----------|-------------|--------|
| `/list-yamls` | List all channel YAML files | Channel |
| `/list-apworld` | List all channel APWorld files | Channel |
| `/apworlds-info` | Show APWorld information | Channel |
| `/backup-yamls` | Backup all channel YAML files | Channel |
| `/backup-apworld` | Backup all APWorld files | Channel |
| `/download-template` | Download YAML template | Channel |
| `/delete-yaml` | Delete a specific YAML file | Channel |
| `/clean-yamls` | Clean all channel YAML files | Channel |
| `/send-yaml` | Upload or replace YAML on server | Channel |
| `/send-apworld` | Upload or replace APWorld on server | Channel |
| `/generate-with-zip` | Generate multiworld from ZIP | Channel |
| `/generate` | Generate multiworld from server YAML files | Channel |
| `/test-generate` | Test generation from server YAML files | Channel |

---

## 🧷 Key reminder
Everything starts with **`/add-url`**. The created **thread** is your workspace for aliases, recap/clean, excluded items, and most day-to-day operations.

</details>
