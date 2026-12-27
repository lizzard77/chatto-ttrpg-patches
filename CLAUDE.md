# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

`lizzard77/chatto-ttrpg-patches` is a **patch overlay** on [Chatto](https://github.com/chattocorp/chatto), not a fork of its source. It holds only what is needed to build the modified Chatto (AGPL-3.0 corresponding source): `patches/*.patch` (`git am` format), the image build and the scripts to apply, build and export the patches. `CHATTO_VERSION` pins the upstream tag (`v<version>`) the patches apply to.

Everything else (bots, dev server, update automation, deployment, agent skills) lives in a separate private repository (`chatto-ttrpg`, see its `CLAUDE.md`). Keep this repo minimal: **this repo is public** — no bots, tooling, deployment details, secrets or private IDs here.

Upstream source lives in `upstream/` (gitignored), a **git worktree** on branch `lizzard-patched` = upstream tag + one commit per patch. For anything inside `upstream/` (Go backend in `cli/`, SvelteKit frontend in `apps/frontend/`, protos, upstream tests), follow `upstream/AGENTS.md`.

## Patch workflow

Never edit files in `patches/` by hand. Edit code in `upstream/`, then export:

```sh
scripts/upstream.sh                # (re)create upstream/ = v$(cat CHATTO_VERSION) + patches (git am --3way); refuses if upstream/ is dirty
# edit + commit in upstream/ — one commit per patch; amend an existing patch with
#   git commit --fixup <commit> && git rebase -i --autosquash v<version>
scripts/export-patches.sh          # writes v<version>..HEAD back to patches/, keeping existing NNNN-name.patch filenames
```

Then commit `patches/` in the repo root. Constraint: **each patch must apply on its own and in any order** — the Docker build uses plain `git am` on a fresh clone, no `--3way`.

Rebasing onto a new upstream release: `scripts/upstream.sh <new>` → resolve conflicts in `upstream/` (`git am --continue`) → `CHATTO_VERSION=<new> scripts/build.sh --check` → `scripts/export-patches.sh <new>` → write `<new>` to `CHATTO_VERSION`.

## Build

```sh
scripts/build.sh            # pnpm install, build frontend, embed it, go build → upstream/cli/bin/chatto
scripts/build.sh --check    # additionally svelte-check (only meaningful after the frontend build)
```

`scripts/lib.sh` wraps `pnpm`: it runs the version pinned in `upstream/mise.toml` via `npx`, under Node 24 through `fnm` if installed. Go version also comes from `upstream/mise.toml`. `.dev/` (gitignored) is the state directory of the external dev-server script.

Known expected failures with the patches applied: upstream's `catalogs.spec.ts` (new i18n strings exist only in en-GB and de-DE). Also failing: two Slow-Mode/Markdown-editor tests in `MessageComposer.svelte.spec.ts` (fail upstream too).

## Patches (summary — details in README.md)

- `0001-iframe-sidebar-links` — sidebar links flagged via URL fragment `#chatto-embed` open in an iframe at `/chat/<server>/embed/<linkId>`; the page receives Chatto's active colours via `postMessage` (`embedTheme.ts`; used by the gallery sidecar). The iframes live in the app shell (`EmbedFrameHost`, `embedFrames.svelte.ts`), so a page that reports a call survives navigation. For room groups with an embedded gallery sidecar link, `DiceBridgeHost` also mounts the shared gallery dice bridge (`#/bridge-bar/<game>` anchored to the left side of the room composer or embed bottom-left, plus a full-viewport `pointer-events: none` `#/bridge-3d/<game>` overlay) and notifies the embed via `?diceHosted=1` and `chatto-embed:dice-hosted`. Frontend only.
- `0003-image-annotations` — pins/highlighter on images, each annotation stored as a thread reply with a hidden marker link. Server part: `cli/internal/core/image_annotations.go` + one line in `messages.go`: "quiet" thread replies don't auto-follow the thread — annotation replies, dice bot replies (`#chatto-dice…` markers) and `!…` bot commands, so dice threads cause no notifications unless someone follows them on purpose.
- `0004-nachtgold-scheme` — "Nachtgold" colour scheme: surface tone `navy`, accent `gold`, and a `colorSchemes.nachtgold` preset in `userPreferences.svelte.ts` shown in App Preferences → Appearance; `app.html` applies it once per browser as the default. Frontend only.
- `0009-source-link` — About dialog links this repo as source of the modified version (AGPL section 13). Frontend only.
- `0010-sidebar-link-permissions` — the server returns a group's sidebar links only with `room.list` (or `room.manage`) at the group: `CanSeeSidebarLinks` in `cli/internal/core/can.go`, used in `room_directory_read_model.go`. Server only.

Dropped because upstream covers them: `0005-room-links` (room autocomplete #3342, entity link pills #3124/#3331), `0007-tombstone-backfill` (#3343) and `0008-deleted-threads` (#3344, since 0.5.0-beta.27). Dropped because replaced by the gallery sidecar dice bridge in `0001`: `0002-3d-dice` and `0006-dice-tray`. Patch numbers stay as they are; `export-patches.sh` matches file names by subject, so the remaining patches keep their names.

Fork features communicate through **marker links in message bodies** rather than new server APIs, so unpatched clients just see a plain link:
- Dice: `[🎲](#chatto-dice:<kind>.<sides>.<value>,…;by=<userId>)` — the bot ↔ frontend contract; full spec in README.md. Changing it means changing the dice bot too.
- Dice system: `[\u200b](#chatto-dice-system:<system>)` in the bot's pinned message (channels); `<system>` is `dh`, `swade` or `dnd`.
- Dice mode: `[\u200b](#chatto-dice-mode:by=<userId>;gm=0|1)` in the bot's replies to `!gm`, `!player`.
- Annotations: `[⌖](#chatto-annot:v1:<assetId>:pin|hl|mv:…)`, coordinates 0…10000.

## CI / image

`.github/workflows/images.yml` runs on pushes to `main` touching `CHATTO_VERSION` or `patches/` (or `gh workflow run images.yml`). It mirrors upstream's `build-image` job in `.github/workflows/release.yml`: check out the upstream tag → `git am` patches → upstream's `.github/actions/setup` → `mise build-frontend` → `go build` → image from upstream's `docker/Dockerfile.goreleaser`. No Dockerfile of our own. Tags: `ghcr.io/lizzard77/chatto:<version>`, `:<version>-<sha>` and `:latest` (the most recent build on `main`). The image build runs no upstream tests.

Only the steps "Frontend bauen" and "Docker-Kontext" are copied from upstream's `release.yml` (incl. the `go build -tags`); compare them on each update. `Dockerfile.goreleaser` runs `/chatto --version` as a smoke test.

## Conventions

- Talk to the user in German. Comments in scripts are German; README and this file are English.
- Commit as `Phil Reif <pr@sambal.net>`.
- Publishing a new version = commit directly on `main` and `git push origin main`; the push triggers the image build. No feature branches or PRs.
