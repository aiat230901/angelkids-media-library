# Project status

Local freeze review for December began on 2026-12-12.

- Production deploy source documented in this repository: Git branch `feature/mvp-foundation`.
- The freeze diff is based on `08184c8` (`feat: add November learning catalog`).
- Package version stays at `1.2.0` by the owner's decision. No release tag is created before production smoke testing passes.
- The release target is 200 unique ACTIVE manifest resources. September has 36 resources, October 62, November 50, and December 52.
- The catalog contains Watch 94, Read 56, Songs & Poems 33, Digital Flashcards 16, and Print and Plays 1.
- December includes 17 Watch Dialogues, 4 Watch Stories, 2 Virtual Teacher Guide videos, 17 Dialogue Books, 8 Songs & Poems, and 4 Digital Flashcards.
- Print and Plays displays four monthly cards from September through December. The December card is rendered from page content and opens the supplied Drive folder in a new tab.
- No Prisma schema or migration files changed in this diff. Check applied production migrations during the production release.
- Production startup automatically executes `prisma migrate deploy` and seeds navigation, levels, and curriculum units. It does not import learning resources.

## Verification

Run these before release:

```powershell
git status --short --branch
git log -5 --oneline --decorate
npm run typecheck
npm run lint
npm run test
npm run test:e2e
npm run build
npm run content:sync -- --validate
```

The December sync was applied to local PostgreSQL. The December batches were checked on localhost for Level, Curriculum Unit, and Product Name where available, with thumbnails and the video or reader destinations verified. The December Print and Play card was checked at desktop, tablet, and mobile widths and opens its Drive folder in a new tab.

`content:sync` without `--apply` connects to a database even in dry-run mode. Verify the database host before running it; never point it at production outside the approved import window. `--validate` exits before creating the database client.

Follow [Production runbook](PRODUCTION-RUNBOOK.md) for the approved release sequence.
