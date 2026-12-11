# Production runbook

## Release sequence

1. Freeze and review the diff; complete the local checks in [Project status](PROJECT-STATUS.md). Do not commit during this step.
2. Stage the approved release files, commit on `feature/mvp-foundation` (merge first only if working on another branch), and push. Exclude local handoff files and secrets.
3. Run `npm run db:migrate` in the approved production environment and verify migration status. This release diff contains no new migration files; existing unapplied migrations must still be checked.
4. Redeploy the approved Git commit on Vibe. Verify startup logs. Production startup also runs `prisma migrate deploy` and seeds reference data; it does not sync learning resources.
5. Open PostgreSQL External Access temporarily, restricted to the operator's fixed IP.
6. Verify the production database target; run `npm run content:sync` for a database dry-run, review all creates/updates, then apply the approved diff with `npm run content:sync -- --apply --confirm-active`. Keep the output as release evidence. Sync is transactional and does not delete records outside the manifest.
7. Close External Access immediately after the import; if review or apply fails, close access before investigating.
8. Redeploy Vibe again according to the operating workflow and verify startup logs.
9. Complete the production smoke test below.
10. Create and push the selected release tag only after the production smoke test passes.

## Production configuration

- `DATABASE_URL`: approved production PostgreSQL connection; never include credentials in Git or release reports.
- `NODE_ENV=production`.
- `NEXT_PUBLIC_SITE_URL`: the production HTTPS origin, set before build.
- `HEYZINE_ALLOWED_HOSTS`: `heyzine.com,mamnonangelkids.aflip.in`.
- `THUMBNAIL_ALLOWED_HOSTS`: `i.ytimg.com,cdnm.heyzine.com`.
- Keep host allowlists consistent between build, runtime, and sync. CSP permits YouTube embeds on `www.youtube-nocookie.com`, the allowed Heyzine readers, and the allowed thumbnail hosts. Google Drive cards open external tabs; they are not embedded frames.

## Smoke test

Verify that all 200 manifest resources exist in production and are `ACTIVE`. The catalog contains Watch 94, Read 56, Songs & Poems 33, Digital Flashcards 16, and Print and Plays 1. Report any database records outside the manifest. Sync preserves them.

Verify the 52 resources under `12 - Gia đình | Mùa Đông yêu thương`: 17 Watch Dialogues, 4 Watch Stories, 2 Virtual Teacher Guide videos, 17 Dialogue Books, 8 Songs & Poems, and 4 Digital Flashcards. Check the Level, Product Name where available, and Curriculum Unit filters on the corresponding routes. Verify thumbnails and check representative YouTube playback and Heyzine readers.

Confirm the home page and each category route load. On Print and Plays, verify that the December card displays its illustration and opens the supplied folder in a new tab. Check deployment logs, CSP behavior, and that External Access is closed. [December Google Drive folder](https://drive.google.com/drive/folders/1Ukt9DHvoBpZfP9tT59mhlYN4zGUyIayJ?usp=drive_link)

## Rollback

`npm run content:rollback-draft` connects to the database and previews the scope. Applying it with `--confirm-draft` changes every currently ACTIVE resource whose slug is in the manifest to DRAFT. Use an earlier reviewed manifest to restore prior catalog values.

For a code rollback, redeploy the last known-good Git commit. Restore earlier catalog values through a separately reviewed sync; treat migration rollback as a separate operation.
