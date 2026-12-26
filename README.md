# Chatto TTRPG patches

Modified [Chatto](https://github.com/chattocorp/chatto) (AGPL-3.0): patches on top of the upstream code
and the GitHub Action that builds the container image. This repository is the complete corresponding
source of the modified version.

This repository (`lizzard77/chatto-ttrpg-patches`, branch `main`) contains **no** upstream code. Upstream
is checked out locally as a git worktree in `upstream/` (gitignored); `scripts/upstream.sh` brings it
to the version in `CHATTO_VERSION` with all patches applied as commits.

| Path | Contents |
|---|---|
| `CHATTO_VERSION` | Upstream version the patches apply to |
| `patches/` | Changes to the upstream code (`git am` format), see below |
| `.github/workflows/images.yml` | Builds the upstream tag plus patches the way upstream does and pushes `ghcr.io/lizzard77/chatto` |
| `scripts/` | Check out upstream, build, export patches |

## Development

```sh
scripts/upstream.sh            # upstream/ = tag v$(cat CHATTO_VERSION) + patches as commits
scripts/build.sh --check       # build (→ upstream/cli/bin/chatto), plus svelte-check
scripts/export-patches.sh      # write the commits in upstream/ back to patches/
```

Workflow: change and commit in `upstream/` (one commit per patch; fix an existing patch with
`git commit --fixup <commit>` and `git rebase -i --autosquash v<version>`), then run
`scripts/export-patches.sh`, commit here and push.

Requirements: git, Go (version in `upstream/mise.toml`), Node 24 (used through `fnm` when installed);
pnpm is fetched with `npx`. To run the result, follow upstream's docs with the built binary.

## Image

Every push to `main` that changes `CHATTO_VERSION` or `patches/` runs `.github/workflows/images.yml`
(also manually: `gh workflow run images.yml`). It follows upstream's own image job: upstream's setup action,
`mise build-frontend`, `go build` and upstream's `docker/Dockerfile.goreleaser`, so the image matches the
official one apart from the patches. Tags:
`ghcr.io/lizzard77/chatto:<CHATTO_VERSION>` (latest build of that version), `…:<version>-<sha>` and `…:latest` (most recent build).
Use it in place of the official image, e.g. `image: ghcr.io/lizzard77/chatto:0.5.0-beta.23` in Docker
Compose. Take a backup before changing versions:
`docker exec chatto /chatto backup --include-keys -o /backups/<name>.tar.gz`.

## Updating to a new Chatto release

```sh
scripts/upstream.sh 0.5.0-beta.13      # apply the patches with --3way to the new tag; resolve conflicts in upstream/
CHATTO_VERSION=0.5.0-beta.13 scripts/build.sh --check
scripts/export-patches.sh 0.5.0-beta.13
echo 0.5.0-beta.13 > CHATTO_VERSION    # commit + push → the action builds the image
```

Then point your deployment at the new image tag. If the realtime protocol changed, bots built on
`@chatto/client` may need a newer client version.

## Patches

Each patch applies on its own and in any order (the image build uses plain `git am`).

- `0001-iframe-sidebar-links.patch` – sidebar links with the **"Open in Chatto"** option open as an
  iframe in the chat area (route `/chat/<server>/embed/<linkId>`) instead of a new tab. The flag is
  stored as the fragment `#chatto-embed` in the saved link URL, so the server needs no change. The
  embedded site must allow framing (no `X-Frame-Options: DENY`, a matching `frame-ancestors`).
  Embedded pages may ask for camera, microphone and speaker selection and autoplay sound, so only embed sites you trust.
  Chatto sends the page its resolved colours so companion pages can match the active scheme:
  `postMessage({ type: 'chatto-embed:theme', colorScheme, colors })` on load, after a theme change and
  in reply to `{ type: 'chatto-embed:ready' }` (contract in `lib/navigation/embedTheme.ts`).
  A page that reports `{ type: 'chatto-embed:call', active: true }` keeps running hidden when the user navigates
  away. The app header then shows it with a button to end it.
  The sidebar link shows an animated speaker during the call. Pages that send nothing behave as before.

- `0002-3d-dice.patch` – 3D dice for dice bots (Daggerheart, Savage Worlds, D&D). When a bot message with a dice marker link arrives
  live in the open room or thread, the dice tumble across the window; the 🎲 in the message replays
  the roll. Per device under **Settings → Appearance → 3D dice**: *All rolls*, *Only my rolls* or
  *Off* (off by default with "reduce motion"). Own dependency-free WebGL renderer, loaded on the
  first roll only (no lockfile change). Code in `apps/frontend/src/lib/dice/`. Upstream's
  `catalogs.spec.ts` fails because the new strings exist only in en-GB and de-DE (as with 0001);
  the image build does not run it.

- `0003-image-annotations.patch` – annotations on images. In the full-screen viewer of any image:
  **numbered pins** (counting up in posting order) and a **highlighter**, each participant in their
  own colour (legend in the toolbar). **Tap/click** an annotation to select it (bounding box with
  anchors), **drag** to move it – with any tool; everyone may move every annotation, number and
  colour stay. The **trash** button (or the Delete key) removes the selected annotation – your own
  always, others' only with `message.manage`. **Undo** takes back your last annotation or move, the
  eye hides all annotations. Each annotation is a reply in the image's thread
  (`📍 3 [⌖](#chatto-annot:v1:<assetId>:pin:<x>,<y>)`, highlighter `…:hl:<x>,<y>;…`, coordinates
  0…10000 relative to the image; moves: `…:mv:<eventId>:pin:<x>,<y>`, the latest move wins). The
  marker link is hidden when rendering, so the thread shows only "📍 3" or "🖍️". Live for everyone;
  the chat timeline itself shows nothing extra. Deleting a pin renumbers the later pins.
  **Server part:** annotation replies do not auto-follow the thread (neither for the annotator nor
  for the image's author), so they cause no thread notifications. The same applies to dice bot
  replies (any `#chatto-dice…` marker) and `!…` bot commands, so a dice collection thread notifies
  only people who follow it on purpose (`cli/internal/core/image_annotations.go` plus one line in
  `messages.go`). Existing follows stay; unfollow with the bell in the thread.

- `0004-nachtgold-scheme.patch` – the **Nachtgold** colour scheme of the Rollenspiel server:
  a new surface tone **Navy** (hue 250, chroma 0.075), a new accent colour **Gold**
  (`oklch(50% 0.105 78)` / `oklch(83% 0.14 85)`), and a one-click preset under **Settings →
  Appearance → Theme customisation → Colour scheme** that sets the dark theme, the gold accent and the
  navy tone for both themes. The choice stays per browser like every appearance setting.
  Every browser starts in Nachtgold once (new and existing users, marker
  `chatto:nachtgold-default` in localStorage, set in `app.html`); later choices are kept.
  Frontend only, strings in en-GB and de-DE (as with 0001/0002). Upstream's
  appearance page spec expects 3 panels and already fails with 0002 (dice panel); 0004 adds none.

- `0006-dice-tray.patch` – dice bar. A floating panel above the right edge of the composer: pick
  d4–d100 (a badge counts each die), −1/+1, in Daggerheart and D&D rooms **Advantage**/**Disadvantage**
  (in D&D only for a single d20 or a bare modifier), in Savage Worlds rooms **Wild Die** (on for players, off once the viewer's own latest roll was a
  GM roll; only for a single die → `!r wild d8` / `!r extra d8`) and **Damage** (`!r dmg …`). The
  room's system comes from a pinned message with the system marker, which the room's dice bot pins on
  its first roll. The panel shows only in rooms with such a pin and in a direct message with a dice bot
  (DMs have no pins). There is one bot account per system: `themis` (Daggerheart), `pantheon` (Savage
  Worlds), `tyche` (D&D 5e); see `DICE_BOTS` in `diceTray.svelte.ts`. The panel shows the command; **Send** puts it into an empty composer and sends it, or
  posts it directly when the composer has other text. After any sent `!r`/`!roll` – clicked or
  typed – the panel shows the bot's answer to it: the total, the outcome next to it (Daggerheart
  (H)/(F)/(!), Savage Worlds 👍 plus a green arrow per raise, 👎, 👎! for a critical failure), the dice
  in the colours of the 3D dice (dice that do not count struck through) and the modifier;
  **New roll** goes back to the picker. A viewer whose own latest roll was a GM roll (`;gm=1`) also sees,
  at the top of the panel, the latest roll of each other player (name, coloured dice, total and outcome;
  newest first, at most five; a new roll flashes briefly). The 🎲 button in the composer hides or shows the panel per
  room (device-local, shown by default) and separately for the threads of the room (hidden by default). While it is hidden, a small card above the room composer
  shows the latest result; a viewer whose own latest roll was a GM roll (`;gm=1`) sees the latest
  result per player instead. Results come from live events, thread replies included, and from the
  known dice thread on open; the thread of the pinned message collects all rolls of the room, `!dice` in
  another thread moves them there. Code in `apps/frontend/src/lib/diceTray/` and
  `lib/components/composer/ComposerDiceTray.svelte`. Frontend only, independent of 0002.

- `0009-source-link.patch` – the About dialog links this repository as the source of the modified version
  (AGPL-3.0, section 13). If you run your own fork, change the URL in `AboutChattoModal.svelte`.
  Frontend only, strings in en-GB and de-DE.

- `0010-sidebar-link-permissions.patch` – sidebar links follow the permissions of their room group. Upstream
  shows every link to every signed-in user. With this patch the server returns a group's links only to viewers
  with `room.list` at the group (or `room.manage`, so managers can still edit them). The rooms in the group and
  their permissions play no part. A group with nothing visible disappears from the sidebar. The link target
  itself is not protected. Server only.

### Dice marker (bot ↔ frontend interface)

The only coupling between a dice bot and the renderer is this text format in the message body:

```
[🎲](#chatto-dice:<kind>.<sides>.<value>,<kind>.<sides>.<value>,…;by=<userId>;sw=<outcome>;gm=1)
```

- `;by=<userId>` (optional): Chatto user ID of the person who rolled – the message author is the bot.
  Without `by`, the roll does not play with "Only my rolls".
- `;sw=<outcome>` (optional): result of a Savage Worlds trait roll, shown as a banner: `cf` (critical
  failure), `fail`, `ok` (success), `r1`…`r9` (success with raises). Parameters may come in any order.
- `;gm=1` (optional): the roll was made in the bot's GM mode (the dice tray shows GMs the latest roll
  per player).
- `;sys=<system>` (optional): the bot's dice system: `dh`, `swade` or `dnd`. Informational; the renderer ignores
  it. Other `;<name>=<value>` parameters are ignored too, so bots can add parameters safely.

A reply to a roll command without dice (an error such as "too many dice", or a hint) carries an
invisible note marker instead: `[\u200b](#chatto-dice-note:by=<userId>)` (the link text is a
zero-width space, so no client shows it; it may carry `;sys=` too). The dice tray (0006) shows such a
note to the roller only. In a channel the bot pins a message with
`[\u200b](#chatto-dice-system:<system>)` and collects the rolls in its thread; the tray reads the room's
system from the pin, and offers the dice bar only where such a pin exists (or in the DM with a dice bot).
A reply to the bot's mode commands (`!gm`, `!player`) carries
`[\u200b](#chatto-dice-mode:by=<userId>;gm=0|1)`, so the tray switches between GM and player view
(and the Wild Die default) at once; otherwise it learns the mode from the viewer's newest own roll.
- `kind`: `hope`, `fear` (Daggerheart duality dice, gold/violet and labelled; together they produce
  the "with Hope / with Fear / Critical success" banner), `adv`/`dis` (d6 advantage/disadvantage),
  `gm` (GM's die), `wild` (Savage Worlds Wild Die, orange and labelled), `std`, `drop` (discarded die,
  grey). Exploding dice are listed once per roll.
- `sides`: 4, 6, 8, 10, 12, 20, 100 (d100 = tens and units d10); other sizes are ignored
- at most 24 dice; an invalid marker stays an ordinary (dead) link

Without the patch clients see a plain 🎲 link; without a bot nothing happens – each side works alone.

## License

[GNU Affero General Public License v3.0](LICENSE), the same as upstream Chatto. The patches are modifications
of AGPL-licensed code; the scripts and workflow in this repository are under the same license.
