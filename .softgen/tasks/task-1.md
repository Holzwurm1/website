---
title: Design System und Core Models
status: in_progress
priority: urgent
type: chore
tags: [setup, design-system]
created_by: agent
created_at: 2026-06-05
position: 1
---
## Notes
Design-System auf Dark-Industrial mit Emerald-Grün einrichten. Tailwind-Config und globals.css anpassen. Core TypeScript-Typen für Plugin-Daten definieren. localStorage-Hook bauen.

## Checklist
- [ ] globals.css: Dark Theme mit Emerald Primary, Gold Accent
- [ ] tailwind.config.ts: Custom colors und fontFamily (JetBrains Mono für Code)
- [ ] src/types/plugin.ts: Plugin, Command, Permission, Item, Recipe Typen
- [ ] src/hooks/usePlugins.ts: localStorage CRUD für Plugins
- [ ] src/lib/pluginParser.ts: Text-Decoder für verschiedene Formate

## Acceptance
- Design-System ist konsistent dunkel mit Emerald-Grün Akzenten
- Typen decken alle Plugin-Aspekte ab
- localStorage speichert und lädt Plugins korrekt