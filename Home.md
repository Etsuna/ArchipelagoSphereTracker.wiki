Welcome to the ArchipelagoSphereTracker wiki!

<details>
<summary>🇫🇷 Français</summary>

## 📚 Commandes Slash – Bot Archipelago - FR
Voici la liste complète des commandes disponibles via les **slash commands**, regroupées par catégorie pour une meilleure lisibilité.

---

## 🧩 Alias Management

| Commande | Description | Action |
|----------|-------------|-------------|
| `/get-aliases` | Récupère la liste des alias | Thread |
| `/add-alias` | Ajoute un alias avec l’option `skip_useless_mention` (le skip est disponible qu'en mode Archipelago) | Thread |
| `/delete-alias` | Supprime un alias | Thread |
| `/get-patch` | Récupère un patch pour un alias | Thread |
| `/list-items` | Liste les items associés à un alias | Thread |
| `/hint-from-finder` | Obtiens un indice depuis le donneur | Thread |
| `/hint-for-receiver` | Obtiens un indice pour le receveur | Thread |

---

## 🔁 Recap & Clean

| Commande | Description | Action |
|----------|-------------|-------------|
| `/recap` | Récapitulatif des objets pour un jeu spécifique | Thread |
| `/recap-and-clean` | Récapitulatif + nettoyage pour un alias | Thread |
| `/clean` | Nettoyage pour un alias | Thread |
| `/recap-all` | Récapitulatif global pour tous les jeux | Thread |
| `/clean-all` | Nettoyage global pour tous les jeux | Thread |

---

## 🌐 Gestion des URLs & Threads

| Commande | Description | Action |
|----------|-------------|-------------|
| `/add-url` | Ajoute une URL et crée un thread (options : `url`, `thread-name`, `thread-type`, `silent`) | Channel |
| `/delete-url` | Supprime une URL, les alias et le récap associé | Thread |

---

## 🎮 Statuts et Informations

| Commande | Description | Action |
|----------|-------------|-------------|
| `/status-games-list` | Affiche le statut de tous les jeux | Thread |
| `/info` | Donne les informations de ton Archipelago | Thread |

---

## 📄 Fichiers YAML / APWorld (Seulement pour le Mode Archipelago)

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
| `/test-generate` | Test la génèration un multiworld à partir des fichiers YAML déjà présents sur le serveur | Channel |


---

## ✅ Remarques

- Plusieurs commandes utilisent l’option `alias` en autocomplétion.
- Certaines commandes acceptent des fichiers en pièce jointe (`Attachment`).
- Pour les threads, l'option `thread-type` propose `"Public"` ou `"Privé"` comme choix.

---

</details>

<details open>
<summary>🇬🇧 English</summary>

## 📚 Slash Commands – Archipelago Bot - EN

This page lists all available **slash commands**, grouped by category for clarity and ease of use.

---

## 🧩 Alias Management

| Commande | Description | Action |
|----------|-------------|-------------|
| `/get-aliases` | Get the list of aliases | Thread |
| `/add-alias` | Add a new alias with the `skip_useless_mention` option (this option is only available for Archipelago Mode) | Thread |
| `/delete-alias` | Delete an alias | Thread |
| `/get-patch` | Get a patch for an alias | Thread |
| `/list-items` | List all items linked to an alias | Thread |
| `/hint-from-finder` | Get a hint from the finder | Thread |
| `/hint-for-receiver` | Get a hint for the receiver | Thread |

---

## 🔁 Recap & Clean

| Commande | Description | Action |
|----------|-------------|-------------|
| `/recap` | Recap of items for a specific game | Thread |
| `/recap-and-clean` | Recap and clean items for a specific alias | Thread |
| `/clean` | Clean items for a specific alias | Thread |
| `/recap-all` | Recap items across all games | Thread |
| `/clean-all` | Clean recap list across all games | Thread |

---

## 🌐 URL & Thread Management

| Commande | Description | Action |
|----------|-------------|-------------|
| `/add-url` | Add a URL and create a thread (options: `url`, `thread-name`, `thread-type`, `silent`) | Channel |
| `/delete-url` | Delete a URL along with its aliases and recap info | Thread |

---

## 🎮 Game Status & Info

| Commande | Description | Action |
|----------|-------------|-------------|
| `/status-games-list` | Show status for all games | Thread |
| `/info` | Get all Archipelago-related information | Thread |

---

## 📄 YAML & APWorld File Management (Only for Archipelago Mode)

| Commande | Description | Action |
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

## ✅ Notes

- Most alias-related commands use the `alias` option with **autocomplete**.
- Some commands require **file attachments** (e.g., YAML, ZIP, APWorld).
- The `/add-url` command includes a `thread-type` option, with choices between `"Public"` and `"Private"`.

---
</details>





