# Lumina

When I read a summary in Korean or English, I want to be able to check the original wording. Lumina splits the source into numbered passages and asks Gemini to cite them in the brief. I can then read the passage alongside the summary.

The [generation route](src/app/api/generate/route.ts) shows the prompts for briefs, study notes and decision memos. A separate [citation check](src/lib/future/citation-audit.ts) catches broken references in deterministic briefs. A citation can point to a real passage and still misrepresent it. That part needs a reader.

## Run locally

```bash
npm ci
npm run dev
```

Open [the workspace](http://localhost:3000/workspace). For live Gemini generation, copy [.env.example](.env.example) to `.env.local` and set `GEMINI_API_KEY`. Live requests send the supplied passages to Gemini.

## Checks

```bash
npm run typecheck
npm test
npm run lint
```

The [end-to-end suite](e2e/workspace.spec.ts) covers the workspace, with separate [accessibility checks](e2e/accessibility.spec.ts).
