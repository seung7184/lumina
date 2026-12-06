# Lumina · Source-based research briefs

Lumina turns source material into English or Korean briefs, study notes and decision memos. Each source is split into indexed segments so a reader can check which passage a generated claim cites.

## Follow a claim through the code

1. The [generation route](src/app/api/generate/route.ts) accepts source segments, a document template and an output language. The executive brief prompt asks for citations in the overview and evidence for confidence ratings.
2. The [citation audit](src/lib/future/citation-audit.ts) checks references in a deterministic brief against known citation and segment IDs. Its [test cases](src/lib/future/citation-audit.test.ts) show how broken references are reported.
3. A valid reference identifies a passage. A reader still needs to check whether the passage supports the claim. The [workspace](src/app/workspace/page.tsx) is the entry point for reviewing the material.

## Run locally

```bash
npm ci
npm run dev
```

Open [the workspace](http://localhost:3000/workspace). For live Gemini generation, copy [.env.example](.env.example) to `.env.local` and set `GEMINI_API_KEY`. Use sample or public text when trying a provider-backed request.

## Checks

```bash
npm run typecheck
npm test
npm run lint
```

The [end-to-end suite](e2e/workspace.spec.ts) covers the workspace, with separate [accessibility checks](e2e/accessibility.spec.ts).
