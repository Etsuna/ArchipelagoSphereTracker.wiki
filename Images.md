# Diagrammes / Diagrams

Les anciennes captures liées à `/add-url` et aux commandes séparées ne correspondent plus à l’interface actuelle. Le Wiki utilise maintenant des diagrammes Mermaid natifs, qui restent à jour plus facilement et peuvent être modifiés directement dans les fichiers Markdown.

The old `/add-url` and separate-command screenshots no longer match the current interface. The Wiki now uses native Mermaid diagrams that are easier to keep current and edit directly in Markdown.

## Vue d’ensemble / Overview

```mermaid
flowchart LR
    U["Discord /ast"] --> B["AST"]
    P["Portail privé"] --> B
    B --> W["WebHost Archipelago"]
    B --> D[("AST.db")]
    B --> N["Notifications Discord"]
    B -. "Archipelago Mode" .-> F["YAML · APWorld · génération"]
```

## Navigation `/ast`

```mermaid
flowchart TD
    A["/ast"] --> P["Mon espace / My space"]
    A --> R["La room / The room"]
    A --> M["Gérer / Manage"]
    A --> G["Administration AST"]
    A --> I["Instance AST"]
```

## Autres diagrammes / More diagrams

- [[Création et polling adaptatif|Suivi-des-rooms]]
- [[Portails et rotation des tokens|Portail-Web]]
- [[Workflow YAML/APWorld/génération|Mode-Archipelago]]
- [[Niveaux d’autorisation|Administration-et-securite]]
- [[Stockage et migration|Donnees-et-migrations]]
