# Repository Rules & Versioning Policy

## Versioning Policy
- Only release **major.minor** versions (e.g. `0.3`, `0.4`, `1.0`) to `main`, GitHub Releases, and tags. The current target milestone is `1.0`.
- While developing a feature on a branch / Pull Request, mark it as a **release candidate** (`v<major>.<minor>-rc<N>`, starting at `v0.X-rc1`):
  - Use the RC label in commit messages (e.g. `Feat v0.3-rc1: ...`, `Fix v0.3-rc2: ...`).
  - Use the RC label in the PR title (e.g. `Feat v0.3-rc1: Skip fullscreen monitors`) and update the PR title whenever the RC increments.
  - Set `@version` in `keyboard-action-osd-all-monitors.wh.cpp` (plus `Wh_ModInit` log and docs references) to `0.X-rc<N>`.
- Each time the user requests fixes or changes on an open PR, increment the RC number (`rc1` -> `rc2` -> `rc3`, etc.) on the next commit and update the PR title.
- Do **not** drop the `-rc<N>` suffix until the user explicitly asks to finalize/rename to `0.X` for merging into `main`.
