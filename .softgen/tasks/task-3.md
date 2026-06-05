---
title: Import und Export
status: todo
priority: high
type: feature
tags: [import, export, parser]
created_by: agent
created_at: 2026-06-05
position: 3
---
## Notes
Import-Tab: Text-Decoder der Markdown, plugin.yml, JSON, TXT parsen kann und Daten in das Plugin übernimmt. Export-Tab: Generiert plugin.yml, Markdown-Spec, JSON.

## Checklist
- [ ] src/components/editor/ImportTab.tsx: Text-Area + File-Upload, Format-Erkennung
- [ ] src/components/editor/ExportTab.tsx: plugin.yml, Markdown, JSON Generatoren
- [ ] src/lib/pluginParser.ts: Parser für YAML-ähnliche plugin.yml, Markdown-Tabellen, JSON
- [ ] Export mit Download-Funktion

## Acceptance
- User kann DEVLOG.md oder plugin.yml pasten und Daten werden extrahiert
- Export erzeugt valide plugin.yml und lesbare Markdown-Spec
- JSON-Roundtrip funktioniert (Export → Import)