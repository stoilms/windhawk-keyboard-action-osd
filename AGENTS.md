# Repository Rules & Versioning Policy

## Versioning Policy
- Only release **major.minor** versions (e.g. `0.3`, `0.4`, `1.0`) to `main`, GitHub Releases, and tags. The current target milestone is `1.0`.
- While developing a feature on a branch / Pull Request, mark it as a **release candidate** (`v<major>.<minor>-rc<N>`, starting at `v0.X-rc1`):
  - Use the RC label in commit messages (e.g. `Feat v0.3-rc1: ...`, `Fix v0.3-rc2: ...`).
  - Use the RC label in the PR title (e.g. `Feat v0.3-rc1: Skip fullscreen monitors`) and update the PR title whenever the RC increments.
  - Set `@version` in `win11-multi-monitor-osd.wh.cpp` (plus docs references) to `0.X-rc<N>`. Do **not** hardcode the version string in `Wh_ModInit` logs.
- Each time the user requests fixes or changes on an open PR, increment the RC number (`rc1` -> `rc2` -> `rc3`, etc.) on the next commit and update the PR title.
- Do **not** drop the `-rc<N>` suffix until the user explicitly asks to finalize/rename to `0.X` for merging into `main`.

## Changelog Maintenance
- Maintain `CHANGELOG.md` in **reverse chronological order** (newest version at the top).
- Update `CHANGELOG.md` in the **same PR** whenever a new version or release candidate (`v<major>.<minor>-rc<N>`) is introduced or incremented:
  - Use heading format: ``### `v<version>` — YYYY-MM-DD ([PR #<N>](https://github.com/stoilms/windhawk-multi-monitor-osd/pull/<N>))`` (omit the PR link if a commit was not part of a PR).
  - List concise, user-facing and notable technical changes as `- ` bullet points.
- When a version is submitted to or updates a Windhawk mods gallery PR (`ramensoftware/windhawk-mods`), add a standalone note line right below that version's bullets linking to the gallery PR (e.g. `Submitted to Windhawk mods gallery in [ramensoftware/windhawk-mods#<N>](...)` or `Updated [ramensoftware/windhawk-mods#<N>](...)`).
- Keep in-progress release candidates under ``## Unreleased / Release Candidates (targeting `v<major>.<minor>`)``. When finalizing a milestone release (e.g. `v1.0` after gallery approval), add a dedicated release section for the final version while preserving prior version history below.
