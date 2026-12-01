# This fork: web + CLI only

This fork maintains **only** the browser build (`apps/photocraft-web`,
`apps/photocraft-web-boot`, `packaging/web`) and the headless CLI/MCP
(`apps/photocraft-cli`). The desktop app (`apps/photocraft`), its installers
(`packaging/linux`, `packaging/macos`, `packaging/windows`,
`packaging/freebsd`) and the desktop release/nightly CI are intentionally
deleted. Everything those targets uniquely needed went with them
(`git_checkout.rs` lives in `apps/photocraft-cli` now).

## Never merge `upstream/main`

A full merge would resurrect the desktop app and drag in 15k+ commits of
mostly desktop work. So: **do not `git merge upstream/main`**. Instead, pluck
what you want:

```sh
git fetch upstream
# what landed since you last looked (engine, ui-egui, web, cli only):
git log --oneline upstream/main --not main -- crates/engine-core crates/ui-egui apps/photocraft-web apps/photocraft-cli crates/automation
# take a single fix/feature, keeping a pointer to where it came from:
git cherry-pick -x <sha>
# take a whole file when a commit is too tangled:
git checkout upstream/main -- <path>
```

Skip anything desktop-only (`apps/photocraft`, desktop packaging, desktop
workflows). If a cherry-pick touches deleted desktop paths, resolve by
dropping those hunks — the feature you want is in the surviving files.

`rerere` is enabled in this repo (`git config rerere.enabled=true`), so a
resolution you record once is replayed automatically next time.

## If a merge happens anyway

`git merge -X theirs upstream/main` is **wrong** here (it takes their
desktop files). Either abort it (`git merge --abort`) and go back to
cherry-picking, or finish it and re-delete before committing:

```sh
git rm -r apps/photocraft   # plus any resurrected desktop packaging/workflows
git commit
```

## Keeping score

`docs/scorecard.md` is regenerated with `cargo xtask scorecard` as usual;
expect "settings that do nothing" and the never-crash crate count to differ
from upstream — five audited prefs (`system_title_bar`, `tablet_input`,
`gpu_adapter`, `low_latency_drawing`, `linux_display_server`) were read only
by the desktop app, and there is one fewer crate.
