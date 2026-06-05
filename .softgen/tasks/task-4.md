---
title: "InfinityFree Static Export"
status: in_progress
priority: urgent
type: feature
tags: [hosting, static-export, infinityfree]
created_by: agent
created_at: 2026-06-05
position: 4
---
## Notes
InfinityFree unterstützt nur statisches Hosting (Apache, PHP). Next.js muss als statische HTML-Seiten exportiert werden. Dynamische Routen (`/plugin/[id]`) müssen auf Query-Parameter umgebaut werden.

## Checklist
- [ ] Update next.config.mjs: `output: 'export'`, `trailingSlash: true`
- [ ] Refactor `/plugin/[id].tsx` → `/plugin.tsx` mit Query-Param `?id=`
- [ ] Update alle Links im Dashboard von `/plugin/${id}` → `/plugin?id=${id}`
- [ ] Build ausführen: `npm run build`
- [ ] `out/` Ordner als ZIP packen und im public/ ablegen
- [ ] Download-Button auf Static-Site-ZIP umstellen

## Acceptance
- `npm run build` erzeugt einen `out/` Ordner mit reinen HTML/CSS/JS Dateien
- Download-Button liefert die fertige Static-Site als ZIP
- Upload auf InfinityFree (htdocs) funktioniert ohne Node.js