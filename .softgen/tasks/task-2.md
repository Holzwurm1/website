---
title: Dashboard und Plugin Editor UI
status: todo
priority: high
type: feature
tags: [ui, pages]
created_by: agent
created_at: 2026-06-05
position: 2
---
## Notes
Dashboard-Seite mit Plugin-Liste und Erstellen-Dialog. Plugin-Editor-Seite mit Tab-Navigation. Tabs: Übersicht, Commands, Permissions, Items, Recipes.

## Checklist
- [ ] src/pages/index.tsx: Dashboard mit Plugin-Karten, Erstellen-Formular
- [ ] src/pages/plugin/[id].tsx: Editor-Layout mit Tabs
- [ ] src/components/editor/OverviewTab.tsx: Plugin-Metadaten bearbeiten
- [ ] src/components/editor/CommandsTab.tsx: Commands mit Aliases/Usage/Permission
- [ ] src/components/editor/PermissionsTab.tsx: Permissions mit Default
- [ ] src/components/editor/ItemsTab.tsx: Custom Items
- [ ] src/components/editor/RecipesTab.tsx: Crafting Recipes

## Acceptance
- User kann Plugins erstellen, öffnen und bearbeiten
- Alle Editor-Tabs sind bedienbar und speichern in Echtzeit