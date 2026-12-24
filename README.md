# Milestone 2: Policy ingestion and knowledge base

## Included code

Policy Vault upload UI, sample policy records, generated sample chunks, search and chunk inspection.

These are unchanged files from the existing frontend demo, grouped by relevance to this milestone. Shared files appear in multiple milestones because they support more than one feature.

## File map

- `src/components/pg/role.tsx` — In-memory demo role context; not real sign-in or authorization.
- `src/components/pg/ui.tsx` — Shared verdict badges, risk styles, headers, KPI cards, and CSV helper.
- `src/components/ui/input.tsx` — Supporting source/configuration file; original path preserved.
- `src/components/ui/progress.tsx` — Supporting source/configuration file; original path preserved.
- `src/components/ui/sheet.tsx` — Supporting source/configuration file; original path preserved.
- `src/lib/pg-data.ts` — Shared sample policies, generated chunks, keyword-based assessment function, citations, audit records, and benchmark cases. See POLICIES/chunksFor for M2, assess/Assessment for M3, and BENCH for M5.
- `src/lib/utils.ts` — Shared class-name helper.
- `src/routes/vault.tsx` — Policy upload feedback, policy search/grid, and chunk drawer.

## Not implemented in the current project

No PDF text extraction, semantic chunking, embeddings, or ChromaDB storage is implemented. The upload UI does not create a real vector knowledge base.

## How to use

Extract code.zip to inspect the files at their original paths. This milestone ZIP is a focused source selection, not an independently runnable application; imports may rely on other milestones. Use Full Project.zip at the top level to run the complete demo, following START-HERE.md.
