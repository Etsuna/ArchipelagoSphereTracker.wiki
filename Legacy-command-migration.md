# Legacy slash command migration

[English](#english) · [Français](#français)

## English

AST replaces the 47 former public commands with `/ast`. Existing data is preserved; only the path used to access each feature changes.

### General commands

| Former command | Current location in `/ast` | Minimum permission |
|---|---|---|
| `/get-aliases` | The room → Associations | Member |
| `/add-alias` | My space → My slots → Associate | Member |
| `/delete-alias` | My space → My slots → Dissociate | Member, for their own association |
| `/update-frequency-check` | Manage room → Polling | Room manager |
| `/add-url` | AST Administration → Configure a room | Guild manager |
| `/ast-setup` | AST Administration → Configure a room | Guild manager |
| `/update-silent-option` | Manage room → More → Notifications | Room manager |
| `/delete-url` | Manage room → More → Delete room | Room manager |
| `/status-games-list` | The room → Progress | Member |
| `/ast-health` | AST Administration → AST health | Guild manager |
| `/ast-room-health` | The room | Member |
| `/ast-sync-now` | Manage room → Synchronize now | Room manager |
| `/ast-pause` | Manage room → Pause | Room manager |
| `/ast-resume` | Manage room → Resume | Room manager |
| `/ast-polling` | Manage room → Polling | Room manager |
| `/info` | The room → Information | Member |
| `/get-patch` | My space → My patch | Member, for their slots |
| `/recap-all` | My space → My recap → All my slots | Member |
| `/recap` | My space → My recap → One slot | Member |
| `/recap-and-clean` | My space → My recap → Display then clear | Member |
| `/clean` | My space → My recap → Clear one slot | Member |
| `/clean-all` | My space → My recap → Clear everything | Member |
| `/hint-from-finder` | My space → My hints → Found | Member |
| `/hint-for-receiver` | My space → My hints → Received | Member |
| `/list-items` | My space → My items | Member |
| `/analyze-spoiler-log` | My space → Analyze spoiler | Member |
| `/send-spoiler-log` | `/ast file:<spoiler.txt|json>` in the room | Member |
| `/apworlds-info` | Help | Member |
| `/discord` | Help | Member |
| `/excluded-item` | My space → My exclusions → Add | Member, for their slots |
| `/excluded-item-list` | My space → My exclusions | Member |
| `/delete-excluded-item` | My space → My exclusions → Remove | Member, for their slots |
| `/ast-user-portal` | My space → My portal | Member |
| `/ast-room-portal` | Manage room → More → Room portal | Room manager |
| `/ast-portal` | AST Administration → Portal | Guild manager |

### Archipelago mode

| Former command | Current location | Minimum permission |
|---|---|---|
| `/list-yamls` | AST Administration → YAML → List | Guild manager |
| `/list-apworld` | AST Administration → APWorld → List | Archipelago asset manager |
| `/backup-yamls` | AST Administration → YAML → Backup | Guild manager |
| `/backup-apworld` | AST Administration → APWorld → Backup | Archipelago asset manager |
| `/download-template` | AST Administration → YAML → Templates | Guild manager |
| `/delete-yaml` | AST Administration → YAML → Delete | Guild manager |
| `/clean-yamls` | AST Administration → YAML → Clean all | Guild manager |
| `/send-yaml` | `/ast file:<players.yaml>` | Guild manager |
| `/generate-with-zip` | `/ast file:<players.zip>` | Guild manager |
| `/send-apworld` | `/ast file:<world.apworld>` | Archipelago asset manager |
| `/generate` | AST Administration → Generation → Generate | Guild manager |
| `/test-generate` | AST Administration → Generation → Test | Guild manager |

### Useful differences

- Interactions are ephemeral, so navigation no longer clutters channels.
- Lists are paginated and filterable.
- Deletions require confirmation.
- Imports remain under `/ast file:` because Discord does not allow a button to request an attachment.
- Multiple users can now associate the same slot.

---

## Français

AST remplace les 47 anciennes commandes publiques par `/ast`. Les données existantes sont conservées ; seul le chemin d’accès aux fonctions change.

### Commandes générales

| Ancienne commande | Emplacement actuel dans `/ast` | Droit minimal |
|---|---|---|
| `/get-aliases` | La room → Associations | Membre |
| `/add-alias` | Mon espace → Mes slots → Associer | Membre |
| `/delete-alias` | Mon espace → Mes slots → Dissocier | Membre, pour sa propre association |
| `/update-frequency-check` | Gérer la room → Polling | Gestionnaire de room |
| `/add-url` | Administration AST → Configurer une room | Gestionnaire du serveur |
| `/ast-setup` | Administration AST → Configurer une room | Gestionnaire du serveur |
| `/update-silent-option` | Gérer la room → Plus → Notifications | Gestionnaire de room |
| `/delete-url` | Gérer la room → Plus → Supprimer la room | Gestionnaire de room |
| `/status-games-list` | La room → Progression | Membre |
| `/ast-health` | Administration AST → Santé AST | Gestionnaire du serveur |
| `/ast-room-health` | La room | Membre |
| `/ast-sync-now` | Gérer la room → Synchroniser maintenant | Gestionnaire de room |
| `/ast-pause` | Gérer la room → Pause | Gestionnaire de room |
| `/ast-resume` | Gérer la room → Reprendre | Gestionnaire de room |
| `/ast-polling` | Gérer la room → Polling | Gestionnaire de room |
| `/info` | La room → Informations | Membre |
| `/get-patch` | Mon espace → Mon patch | Membre, pour ses slots |
| `/recap-all` | Mon espace → Mon récap → Tous mes slots | Membre |
| `/recap` | Mon espace → Mon récap → Un slot | Membre |
| `/recap-and-clean` | Mon espace → Mon récap → Afficher puis vider | Membre |
| `/clean` | Mon espace → Mon récap → Vider un slot | Membre |
| `/clean-all` | Mon espace → Mon récap → Tout vider | Membre |
| `/hint-from-finder` | Mon espace → Mes hints → Trouvés | Membre |
| `/hint-for-receiver` | Mon espace → Mes hints → Reçus | Membre |
| `/list-items` | Mon espace → Mes objets | Membre |
| `/analyze-spoiler-log` | Mon espace → Analyser le spoiler | Membre |
| `/send-spoiler-log` | `/ast file:<spoiler.txt|json>` dans la room | Membre |
| `/apworlds-info` | Aide | Membre |
| `/discord` | Aide | Membre |
| `/excluded-item` | Mon espace → Mes exclusions → Ajouter | Membre, pour ses slots |
| `/excluded-item-list` | Mon espace → Mes exclusions | Membre |
| `/delete-excluded-item` | Mon espace → Mes exclusions → Retirer | Membre, pour ses slots |
| `/ast-user-portal` | Mon espace → Mon portail | Membre |
| `/ast-room-portal` | Gérer la room → Plus → Portail de room | Gestionnaire de room |
| `/ast-portal` | Administration AST → Portail | Gestionnaire du serveur |

### Mode Archipelago

| Ancienne commande | Emplacement actuel | Droit minimal |
|---|---|---|
| `/list-yamls` | Administration AST → YAML → Lister | Gestionnaire du serveur |
| `/list-apworld` | Administration AST → APWorld → Lister | Gestionnaire des assets Archipelago |
| `/backup-yamls` | Administration AST → YAML → Backup | Gestionnaire du serveur |
| `/backup-apworld` | Administration AST → APWorld → Backup | Gestionnaire des assets Archipelago |
| `/download-template` | Administration AST → YAML → Modèles | Gestionnaire du serveur |
| `/delete-yaml` | Administration AST → YAML → Supprimer | Gestionnaire du serveur |
| `/clean-yamls` | Administration AST → YAML → Tout nettoyer | Gestionnaire du serveur |
| `/send-yaml` | `/ast file:<players.yaml>` | Gestionnaire du serveur |
| `/generate-with-zip` | `/ast file:<players.zip>` | Gestionnaire du serveur |
| `/send-apworld` | `/ast file:<world.apworld>` | Gestionnaire des assets Archipelago |
| `/generate` | Administration AST → Génération → Générer | Gestionnaire du serveur |
| `/test-generate` | Administration AST → Génération → Tester | Gestionnaire du serveur |

### Différences utiles

- Les interactions sont éphémères : la navigation ne pollue plus les salons.
- Les listes sont paginées et filtrables.
- Les suppressions demandent une confirmation.
- Les imports restent sur `/ast file:` car Discord ne permet pas à un bouton de demander une pièce jointe.
- Plusieurs utilisateurs peuvent maintenant associer le même slot.
