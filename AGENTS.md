# AGENTS.md

This is a generated ditto.site clone app for https://www.piramicasa.com/. It is a static Next.js App Router project produced from captured DOM, CSS, assets, metadata, and interaction recipes.

## Run

- `npm install`
- `npm run dev`
- `npm run build`
- `npm run start`

## Safe Edit Areas

- `src/app/content.ts` or `src/app/content.tsx`: editable structured content extracted from repeated components and sections when present.
- `src/app/components/`: generated component modules. Edit copy, links, and simple JSX structure with care.
- `src/app/sections/`: generated section modules for single-page section splits when present.
- `src/app/svgs/`: hoisted inline SVG modules. Edit only when intentionally changing artwork.
- `src/app/ditto.css`: fidelity CSS for captured layout, pseudos, keyframes, and interaction states. Small visual tweaks are reasonable; broad rewrites can break clone fidelity.
- Root SEO/docs files such as `AGENTS.md`, `ARCHITECTURE.md`, and `src/app/robots.ts`, `src/app/sitemap.ts`, and `src/app/llms.txt/route.ts`.

## Generated Runtime

`src/app/ditto` contains generated runtime utilities for captured interactions and motion. Current runtime utilities: none emitted for this capture. Do not casually rewrite these files; they are plumbing that maps captured recipes to stable `data-ditto-id` anchors in delivered apps.

## File Meanings

- `src/app/page.tsx` and nested route `page.tsx` files: generated route bodies.
- `src/app/content.ts`: structured data extracted from repeated clone regions.
- `src/app/components/`: reusable JSX components promoted from repeated captured subtrees.
- `src/app/sections/`: page sections split from the captured body.
- `src/app/svgs/`: inline SVGs hoisted out of page/section files.
- `src/app/ditto.css`: generated CSS that preserves source layout and visual details not represented by Tailwind utilities.
- `src/app/ditto-meta.ts`: delivered-app metadata for anchors that still need runtime or stylesheet targeting after validation-only ids are stripped.

## Routes

- / - VISITA PIRAMICASA.ES Ciencia y Técnica de las Pirámides
- /anillos.html - 404 Not Found
- /index2-menu.html - VISITA PIRAMICASA.ES Ciencia y Técnica de las Pirámides
- /joyas-exclusivas.htm - 404 Not Found
- /JOYAS/joyas.htm - LAS JOYAS M�S BELLAS

## Do Not Edit Casually

- `src/app/ditto/` runtime utilities.
- Generated anchor metadata such as `ditto-meta.ts`.
- Validation-only files in working captures, including `_cids.ts` and `_styles.ts` before export stripping.
- Framework shell plumbing unless you are intentionally changing global metadata or page mounting behavior.


---

## ⚠️ FUENTE DE VERDAD: la rama `gh-pages` (declarado 23-dic-2026)

**Esta rama `master` es histórica/archivo.** La web viva (piramicasa.com) se
mantiene y despliega desde los artefactos estáticos de la rama **`gh-pages`**.
Las correcciones de seguridad y contenido de 2026 se aplicaron directamente
sobre esos artefactos y **no están reflejadas en el código fuente de master**.

- NO reconstruir ni desplegar desde master sin antes portar las correcciones.
- Dependencias actualizadas (next 15.5.31) por higiene, pero el build desde
  master no reproduce la web actual.
- Auditoría de seguridad: la superficie real a auditar es `gh-pages` y el
  hosting de producción, no este código.
