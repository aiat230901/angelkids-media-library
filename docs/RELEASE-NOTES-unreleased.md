# Unreleased changes

The package remains at v1.2.0 by the owner's decision; this release does not bump the version. Release tagging remains deferred until production smoke testing passes.

## October Songs

Added four ACTIVE YouTube learning song resources under `10 - Bản thân | Tôi khác biệt`:

- L12: Poem - Me, me, me! (`me-me-me`).
- L3: Poem - I see, I see (`i-see-i-see`).
- L4: Poem - We're same but different (`were-same-but-different`).
- L5: Poem - Happy Me (`happy-me`).

Each uses the official YouTube thumbnail URL. Tests verify Level, Product Name, and Curriculum Unit filtering and video detail lookup.

## Print and Plays

The November and December cards use the supplied illustrations and open their Google Drive folders in new tabs. Both cards are rendered from page content. [November folder](https://drive.google.com/drive/u/2/folders/1Ukt9DHvoBpZfP9tT59mhlYN4zGUyIayJ), [December folder](https://drive.google.com/drive/folders/1Ukt9DHvoBpZfP9tT59mhlYN4zGUyIayJ?usp=drive_link)

## November catalog

Added 50 ACTIVE resources under `11 - Nghề nghiệp | Bé tài năng`: Watch 24 (Dialogues 14, Virtual Teacher Guide 6, Stories 4), Read 14 Dialogue Books, Songs & Poems 8, and Digital Flashcards 4. The YouTube items use official thumbnails; Flashcards and Dialogue Books use their supplied Heyzine first-page thumbnails.

## December catalog

Added 52 ACTIVE resources under `12 - Gia đình | Mùa Đông yêu thương`: 17 Watch Dialogues, 4 Watch Stories, 2 Virtual Teacher Guide videos, 17 Dialogue Books, 8 Songs & Poems, and 4 Digital Flashcards. Videos use YouTube thumbnails. The Heyzine resources use each flipbook's first-page thumbnail, landscape for Dialogue Books and portrait for Digital Flashcards.

The catalog sync transaction allows up to 120 seconds. Sync remains atomic.

## Release target

The manifest has 200 unique ACTIVE resources: Watch 94, Read 56, Songs & Poems 33, Digital Flashcards 16, and Print and Plays 1. September has 36 resources, October 62, November 50, and December 52. This release uses the existing Prisma schema and migrations.

Production migration, deployment, catalog sync, smoke test, and tagging are still pending.

## Local freeze verification — 2026-12-12

- Lint, typecheck, manifest validation, and the production build passed locally. The build used a placeholder PostgreSQL URL on an unused loopback port.
- All 96 unit tests and 48 desktop and mobile E2E tests passed. The Virtual Teacher Guide route lists 22 videos and the December filter returns two. The December Drive card was verified at desktop, tablet, and mobile widths.
- Local PostgreSQL contains 200 ACTIVE resources, 52 from December. The sync dry-run reported 200 unchanged resources.
- Live Vibe configuration and production PostgreSQL are pending verification during the release.
- Exclude the root `11.png` and the three local `SESSION*-HANDOFF.md` files from release staging.
