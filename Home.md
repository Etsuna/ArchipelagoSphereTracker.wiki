# ArchipelagoSphereTracker Wiki

<details>
<summary>🇫🇷 Français</summary>

# 🧭 Gestion du bot en **Mode Normal** et **Mode Archipelago**

Exemple : 

<img width="599" height="1014" alt="image" src="https://github.com/user-attachments/assets/96ac1a69-9824-4a2a-a7ec-d6acd42d9bab" />


> Guide d’usage complet du bot, du premier `/add-url` jusqu’aux recaps et à la génération.

---

## 🚀 Démarrage rapide
1. **Ajouter l’URL de la room**
   - Commande : `/add-url`
   - Paramètres : `url` (ex : https://archipelago.gg/room/trackerID), `thread-name`, `thread-type` *(Public/Privé)*, `silent` *(optionnel)*, `update-frequency-check` *(fréquence de vérification des items : 5m/15m/30m/1h/6h/12h/18h/1d)*
   - Effet : crée le **thread** dédié et initialise le suivi.
2. **Ajuster la fréquence**
   - Dans le thread, utilisez `/update-frequency-check` pour changer l’intervalle si besoin.
3. **Vérifier l’état**
   - `/status-games-list` dans le **thread** pour voir les jeux suivis et leur statut.
   - `/info` pour les méta‑informations de l’instance Archipelago.
4. **Gérer les alias**
   - `/get-aliases`, `/add-alias`, `/delete-alias`, `/get-patch`, `/list-items`.
5. **Récap / Nettoyage**
   - `/recap`, `/recap-and-clean`, `/clean`, `/recap-all`, `/clean-all`.
6. **Filtrer des items**
   - `/excluded-item`, `/excluded-item-list`, `/delete-excluded-item` pour ignorer ou revoir certains items par alias.
7. **(Archipelago)** Gérer YAML/APWorld et **générer**
   - Lister, envoyer, sauvegarder, nettoyer, puis `/generate`, `/test-generate` ou `/generate-with-zip`.

---

## 🧩 Modes et périmètre

| Capacité | Mode Normal | Mode Archipelago |
|---|:--:|:--:|
| Suivi via `/add-url` | ✅ | ✅ |
| Gestion d’alias | ✅ | ✅ |
| Recap & Clean | ✅ | ✅ |
| Items ignorés (/excluded-item) | ✅ | ✅ |
| Réglage fréquence (/update-frequency-check) | ✅ | ✅ |
| Lien support Discord | ✅ | ✅ |
| Fichiers **YAML/APWorld** | ❌ | ✅ |
| Génération Multiworld | ❌ | ✅ |

**Différence clé** : le **Mode Archipelago** ajoute la **gestion de fichiers** (YAML/APWorld), les **sauvegardes** et la **génération** de multiworlds côté serveur.

---

## 🔁 Cycle de vie d’une room

1. **Création** : `/add-url` en **Channel** → création d’un **thread**.
<img width="630" height="170" alt="image" src="https://github.com/user-attachments/assets/e0aee5e6-7135-4edf-9d73-f1066cbd55cd" />

<img width="599" height="349" alt="image" src="https://github.com/user-attachments/assets/da4d1703-d4d8-4766-8366-87cbff9c5d26" />

<img width="559" height="1105" alt="image" src="https://github.com/user-attachments/assets/22b6b62a-b530-43f6-9de4-b8d680e3e5cf" />

2. **Initialisation** : le bot indexe l’URL, affiche l’état via `/status-games-list` et envoie le lien Discord de support via `/discord`.
3. **Alias** : création et maintenance d’alias pour lier joueurs et items.
<img width="603" height="198" alt="image" src="https://github.com/user-attachments/assets/d0c273bc-455d-48b9-ae5e-8d1f83ca60f0" />

4. **Suivi courant** : réglage de la fréquence, utilisation des commandes **Recap & Clean** dans le thread.
5. **(Archipelago)** **Fichiers** : envoi/maintenance YAML & APWorld, sauvegardes.
6. **(Archipelago)** **Génération** : `/test-generate` → `/generate`.
7. **Archivage** : `/delete-url` supprime l’URL, ses alias et données de récap.

---

## 🧩 Alias : bonnes pratiques
- Un **alias** = un joueur ou une identité de patch. Utilisez des noms stables.
- **Autocomplétion** disponible sur l’option `alias` pour éviter les erreurs.
- **Archipelago** : utilisez `skip_useless_mention` lors de `/add-alias` pour ignorer les ping inutiles dans le thread.
- Vérifiez `/list-items` pour contrôler l’inventaire associé à un alias.

---

## 🧼 Recap, Clean et items exclus
- **But** : garder une vision claire des items par jeu et par alias.
- **Unitaires** : `/recap`, `/clean` sur un alias/jeu donné.
- **Groupés** : `/recap-and-clean` pour enchaîner, `/recap-all` et `/clean-all` pour balayer tout le suivi.
- **Filtrer du bruit** : utilisez `/excluded-item` pour ignorer des items spécifiques pour un alias, `/excluded-item-list` pour voir ce qui est filtré et `/delete-excluded-item` pour réactiver un item.

<img width="617" height="1242" alt="image" src="https://github.com/user-attachments/assets/5f954079-e058-4186-81d0-484a99deb993" />


---

## 🌐 Threads, Channel, fréquence et option `silent`
- **Lieu d’exécution** indiqué dans les tableaux : *Channel* ou *Thread* (les commandes de fichiers et `/add-url` se font en Channel, le reste dans le thread créé).
- **`thread-type`** : `Public` ou `Privé` à la création via `/add-url`.
- **`silent`** : réduit la verbosité lors de la création, utile pour limiter le bruit.
- **Fréquence** : choisissez un intervalle dès `/add-url` puis ajustez avec `/update-frequency-check` dans le thread.

---

## 🗂️ Gestion de fichiers *(Mode Archipelago uniquement)*
- **Lister** : `/list-yamls`, `/list-apworld`.
- **Inspecter** : `/apworlds-info`.
- **Sauvegarder** : `/backup-yamls`, `/backup-apworld`.
- **Nettoyer** : `/clean-yamls`.
- **Envoyer/Remplacer** : `/send-yaml`, `/send-apworld`, `/download-template`.
- **Générer** : `/generate-with-zip` (ZIP de YAMLs) ou `/generate` (YAMLs côté serveur).
- **Tester** : `/test-generate` pour valider avant génération réelle.

**Flux recommandé** :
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
- **Ajouter une room** :
  - `/add-url url:https://archipelago.gg/room/trackerID thread-name:Majora thread-type:Public silent:true update-frequency-check:15m`
- **Créer un alias** :
  - `/add-alias alias:Link skip_useless_mention:true`
- **Récap global** :
  - `/recap-all`
- **Filtrer un item** :
  - `/excluded-item added-alias:Link items:"Arrow"`
- **Archiver** :
  - `/delete-url` *(dans le thread concerné)*

---

## 🛠️ Dépannage
- **Aucune autocomplétion d’alias** : vérifiez que l’URL a bien été ajoutée et que le thread est le bon.
- **Génération échoue** : utilisez `/test-generate` pour obtenir le détail, puis corrigez les YAMLs.
- **Items manquants** : lancez `/recap` puis `/clean` sur l’alias ciblé.
- **Bruit excessif** : recréez via `/add-url` avec `silent:true`, `thread-type:Privé` et ajustez la fréquence.

---

## 📚 Référence des commandes

### 🧩 Gestion des Alias et Items
| Commande | Description | Action |
|----------|-------------|--------|
| `/get-aliases` | Récupère la liste des alias | Thread |
| `/add-alias` | Ajoute un alias avec l’option `skip_useless_mention` | Thread |
| `/delete-alias` | Supprime un alias | Thread |
| `/get-patch` | Récupère un patch pour un alias | Thread |
| `/list-items` | Liste les items associés à un alias | Thread |
| `/hint-from-finder` | Obtiens un indice depuis le donneur | Thread |
| `/hint-for-receiver` | Obtiens un indice pour le receveur | Thread |
| `/excluded-item` | Ignore un item pour un alias (autocomplétion) | Thread |
| `/excluded-item-list` | Liste les items ignorés par alias (utilisateur courant) | Thread |
| `/delete-excluded-item` | Supprime un item ignoré pour un alias | Thread |

### 🔁 Recap & Clean
| Commande | Description | Action |
|----------|-------------|--------|
| `/recap` | Récapitulatif des objets pour un jeu spécifique | Thread |
| `/recap-and-clean` | Récapitulatif + nettoyage pour un alias | Thread |
| `/clean` | Nettoyage pour un alias | Thread |
| `/recap-all` | Récapitulatif global pour tous les jeux | Thread |
| `/clean-all` | Nettoyage global pour tous les jeux | Thread |

### 🌐 Gestion des URLs, Threads et fréquence
| Commande | Description | Action |
|----------|-------------|--------|
| `/add-url` | Ajoute une URL et crée un thread *(options : `url`, `thread-name`, `thread-type`, `silent`, `update-frequency-check`)* | Channel |
| `/update-frequency-check` | Modifie la fréquence de vérification des items | Thread |
| `/delete-url` | Supprime une URL, les alias et le récap associé | Thread |

### 🎮 Statuts, Informations et support
| Commande | Description | Action |
|----------|-------------|--------|
| `/status-games-list` | Affiche le statut de tous les jeux | Thread |
| `/info` | Donne les informations de ton Archipelago | Thread |
| `/discord` | Donne le lien Discord de support | Channel |

### 📄 Fichiers YAML / APWorld *(Mode Archipelago seulement)*
| Commande | Description | Action |
|----------|-------------|--------|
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
| `/generate` | Génère un multiworld à partir des fichiers YAML présents sur le serveur | Channel |
| `/test-generate` | Teste la génération d’un multiworld à partir des YAMLs présents sur le serveur | Channel |

</details>

<details open>
<summary>🇬🇧 English</summary>

# 🧭 Bot Management in **Normal Mode** and **Archipelago Mode**

Exemple: 
<img width="599" height="1014" alt="image" src="https://github.com/user-attachments/assets/96ac1a69-9824-4a2a-a7ec-d6acd42d9bab" />

> Complete usage guide from the first `/add-url` through recap and generation.

---

## 🚀 Quick start
1. **Add the room URL**
   - Command: `/add-url`
   - Params: `url` (e.g., https://archipelago.gg/room/trackerID), `thread-name`, `thread-type` *(Public/Private)*, `silent` *(optional)*, `update-frequency-check` *(item check interval: 5m/15m/30m/1h/6h/12h/18h/1d)*
   - Effect: creates a **thread** and initializes tracking.
2. **Adjust the frequency**
   - Inside the thread, use `/update-frequency-check` to change the interval later if needed.
3. **Check status**
   - `/status-games-list` in the **thread** to view tracked games and status.
   - `/info` for Archipelago meta information.
4. **Manage aliases**
   - `/get-aliases`, `/add-alias`, `/delete-alias`, `/get-patch`, `/list-items`.
5. **Recap / Clean**
   - `/recap`, `/recap-and-clean`, `/clean`, `/recap-all`, `/clean-all`.
6. **Filter items**
   - `/excluded-item`, `/excluded-item-list`, `/delete-excluded-item` to mute or restore specific items per alias.
7. **(Archipelago)** Files and **generation**
   - List, upload, back up, clean, then `/generate`, `/test-generate` or `/generate-with-zip`.

---

## 🧩 Modes and scope

| Capability | Normal Mode | Archipelago Mode |
|---|:--:|:--:|
| Tracking via `/add-url` | ✅ | ✅ |
| Alias management | ✅ | ✅ |
| Recap & Clean | ✅ | ✅ |
| Ignored items (/excluded-item) | ✅ | ✅ |
| Frequency tuning (/update-frequency-check) | ✅ | ✅ |
| Discord support link | ✅ | ✅ |
| **YAML/APWorld** files | ❌ | ✅ |
| Multiworld generation | ❌ | ✅ |

**Key difference**: **Archipelago Mode** adds **file management** (YAML/APWorld), **backups**, and **server‑side multiworld generation**.

---

## 🔁 Room lifecycle
1. **Creation**: `/add-url` in **Channel** → a **thread** is created.
<img width="630" height="170" alt="image" src="https://github.com/user-attachments/assets/ee427039-7add-4413-8266-d2a2179ca126" />

<img width="599" height="349" alt="image" src="https://github.com/user-attachments/assets/da4d1703-d4d8-4766-8366-87cbff9c5d26" />

<img width="559" height="1105" alt="image" src="https://github.com/user-attachments/assets/22b6b62a-b530-43f6-9de4-b8d680e3e5cf" />

2. **Initialization**: the bot indexes the URL, displays status via `/status-games-list`, and posts the support link with `/discord`.
3. **Aliases**: create and maintain aliases to bind players and items.

<img width="603" height="198" alt="image" src="https://github.com/user-attachments/assets/c424ddd1-0170-4b7d-b51a-62fd50ced75e" />

4. **Ongoing tracking**: tune frequency, and use **Recap & Clean** commands inside the thread.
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

## 🧼 Recap, Clean, and excluded items
- **Goal**: clear view of items per game and per alias.
- **Per‑target**: `/recap`, `/clean` for a specific alias/game.
- **Batch**: `/recap-and-clean` to chain both, `/recap-all` and `/clean-all` to cover everything.
- **Reduce noise**: use `/excluded-item` to ignore specific items for an alias, `/excluded-item-list` to review them, and `/delete-excluded-item` to re-enable an item.

<img width="617" height="1242" alt="image" src="https://github.com/user-attachments/assets/5b34201e-24f6-4c47-9d5f-861f664292b7" />

---

## 🌐 Threads, Channel, frequency, and `silent`
- **Execution location** noted in the tables: *Channel* or *Thread* (file commands and `/add-url` run in Channel, everything else in the created thread).
- **`thread-type`**: `Public` or `Private` when creating the thread via `/add-url`.
- **`silent`**: reduces verbosity at creation to limit noise.
- **Frequency**: pick an interval during `/add-url`, then adjust with `/update-frequency-check` inside the thread.

---

## 🗂️ File management *(Archipelago Mode only)*
- **List**: `/list-yamls`, `/list-apworld`.
- **Inspect**: `/apworlds-info`.
- **Backup**: `/backup-yamls`, `/backup-apworld`.
- **Clean**: `/clean-yamls`.
- **Upload/Replace**: `/send-yaml`, `/send-apworld`, `/download-template`.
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
  - `/add-url url:https://archipelago.gg/room/trackerID thread-name:Majora thread-type:Public silent:true update-frequency-check:15m`
- **Create an alias**:
  - `/add-alias alias:Link skip_useless_mention:true`
- **Global recap**:
  - `/recap-all`
- **Filter an item**:
  - `/excluded-item added-alias:Link items:"Arrow"`
- **Archive**:
  - `/delete-url` *(run in the relevant thread)*

---

## 🛠️ Troubleshooting
- **No alias autocomplete**: ensure the URL was added and you are in the correct thread.
- **Generation fails**: run `/test-generate` for details, then fix YAMLs.
- **Missing items**: run `/recap` then `/clean` for the target alias.
- **Too noisy**: recreate via `/add-url` with `silent:true`, `thread-type:Private`, and tune the frequency.

---

## 📚 Command reference

### 🧩 Alias Management and Items
| Command | Description | Action |
|----------|-------------|--------|
| `/get-aliases` | Get the list of aliases | Thread |
| `/add-alias` | Add a new alias with `skip_useless_mention` | Thread |
| `/delete-alias` | Delete an alias | Thread |
| `/get-patch` | Get a patch for an alias | Thread |
| `/list-items` | List all items linked to an alias | Thread |
| `/hint-from-finder` | Get a hint from the finder | Thread |
| `/hint-for-receiver` | Get a hint for the receiver | Thread |
| `/excluded-item` | Ignore an item for an alias (autocomplete) | Thread |
| `/excluded-item-list` | List ignored items by alias (current user) | Thread |
| `/delete-excluded-item` | Remove an ignored item for an alias | Thread |

### 🔁 Recap & Clean
| Command | Description | Action |
|----------|-------------|--------|
| `/recap` | Recap of items for a specific game | Thread |
| `/recap-and-clean` | Recap and clean items for a specific alias | Thread |
| `/clean` | Clean items for a specific alias | Thread |
| `/recap-all` | Recap items across all games | Thread |
| `/clean-all` | Clean recap list across all games | Thread |

### 🌐 URL, Thread, and frequency management
| Command | Description | Action |
|----------|-------------|--------|
| `/add-url` | Add a URL and create a thread *(options: `url`, `thread-name`, `thread-type`, `silent`, `update-frequency-check`)* | Channel |
| `/update-frequency-check` | Change the item check frequency | Thread |
| `/delete-url` | Delete a URL along with its aliases and recap info | Thread |

### 🎮 Game Status, Info, and support
| Command | Description | Action |
|----------|-------------|--------|
| `/status-games-list` | Show status for all games | Thread |
| `/info` | Get all Archipelago-related information | Thread |
| `/discord` | Show the Discord support link | Channel |

### 📄 YAML & APWorld File Management *(Archipelago only)*
| Command | Description | Action |
|----------|-------------|--------|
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
Everything starts with **`/add-url`** where you provide the room URL *(e.g., `https://archipelago.gg/room/trackerID`)*. The created **thread** is the workspace for aliases, recaps, excluded items, and related operations.

</details>