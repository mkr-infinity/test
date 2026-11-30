# Repository Rules

This repo is the clean-room side of the MovieBox research. The analysis
workspace (APK, dumps, decoded resources) lives outside this repo.

## Hard rules

1. **No proprietary artifacts.** Never commit the APK/AAB, `classes.dex`,
   decompiled source, smali, memory dumps, extracted assets, keystores,
   tokens, or credentials.
2. **Clean-room only.** Implement from behavioral notes, not from copied
   class names, routes, resources, layouts, or assets.
3. **Licensed content only.** The app serves the owner's own media library
   or licensed/public-domain content. No unlicensed aggregation.
4. **No bypass.** Do not implement payment, DRM, license, or region-lock
   bypasses.
5. **GitHub Actions only.** No local Android builds, no emulator, no SDK
   assembly on the analysis laptop.
6. **Minimal permissions.** No install-packages, overlay, contacts, or
   calendar permissions in the clean-room app.

## Branch workflow

Never commit directly to `main`. For every change:

1. `git checkout main && git pull origin main`
2. `git checkout -b <type>/<short-name>`
3. Commit the change.
4. Push the branch.
5. Open a PR against `main`.
6. Merge the PR.
7. `git checkout main && git pull origin main`

One logical change per branch. Delete the branch after merge.

## Commit style

Conventional commits: `docs:`, `feat:`, `fix:`, `chore:`, `ci:`.
