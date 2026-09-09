# Diagrams / Diagrammes

The old `/add-url` and separate-command screenshots no longer match the current interface. The Wiki now uses native Mermaid diagrams that are easier to keep current and edit directly in Markdown.

Les anciennes captures liées à `/add-url` et aux commandes séparées ne correspondent plus à l’interface actuelle. Le Wiki utilise maintenant des diagrammes Mermaid natifs, qui restent à jour plus facilement et peuvent être modifiés directement dans les fichiers Markdown.

## Overview / Vue d’ensemble

```mermaid
flowchart LR
    U["Discord /ast"] --> B["AST"]
    P["Private portal / Portail privé"] --> B
    B --> W["WebHost Archipelago"]
    B --> D[("AST.db")]
    B --> N["Discord notifications / Notifications Discord"]
    B -. "Archipelago Mode" .-> F["YAML · APWorld · generation / génération"]
```

## Navigation `/ast`

```mermaid
flowchart TD
    A["/ast"] --> P["My space / Mon espace"]
    A --> R["The room / La room"]
    A --> M["Manage / Gérer"]
    A --> G["Administration AST"]
    A --> I["Instance AST"]
```

## More diagrams / Autres diagrammes

- [[Room creation and adaptive polling / Création et polling adaptatif|Room-tracking]]
- [[Portals and token rotation / Portails et rotation des tokens|Web-portal]]
- [[YAML/APWorld/generation workflow|Archipelago-mode]]
- [[Authorization levels / Niveaux d’autorisation|Administration-and-security]]
- [[Storage and migration / Stockage et migration|Data-and-migrations]]
