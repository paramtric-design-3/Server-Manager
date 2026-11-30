# Server Manager — project instructions for Claude

Server Manager is my Windows app (Electron) for the game servers on my
Synology DS918+ NAS. Today it runs one server: ARK: Survival Evolved
"LuFri" (The Island, private LAN), in Docker (`hermsi/ark-server`),
controlled by `/usr/local/bin/ark-ctl` on the NAS. Later it should manage
other game servers on the same NAS too, such as Minecraft.

The README describes what the app does for a user. This file describes how
to work on it.

## Product decisions (respect these)

- **Self-hosted only.** No paid panels, rented hosting, accounts or outside
  services. Everything runs on the NAS and this PC.
- **The NAS does the work, the app asks.** Real actions (lock, countdown,
  verified save, tar-checked backups, game updates) live in `ark-ctl`.
  Automations run on the NAS through DSM's Task Scheduler, not in the app.
  The app shows status and sends allowed commands.
- **No phone notifications.** The tray and the window are the only signals.
- **Same SSH route as Notch.** Windows' own OpenSSH, with a key the app
  creates itself. The NAS limits that key to `ark-ctl` and to this PC's IP.
  Open SSH (an admin terminal) uses my own account, never the app key.
- **More games through adapters.** A new game is a new file in `adapters/`
  with the same methods as `adapters/ark.js`, registered in `ADAPTERS` in
  `main.js`. Settings are per server; key, tray and Windows settings are
  shared. Don't build game-specific logic into `main.js` or the renderer.
- Later the game servers should sit under a `Servers` folder in the NAS
  docker share. Don't move anything on the NAS for that unasked.
- I find extra NAS/DSM setup time-consuming. Prefer solutions that need no
  new steps in DSM; when one is unavoidable, say so and keep it short.

## This repo is public

Nothing about my own setup goes into the repo: no NAS IP address, hostname,
user name, password, SSH key, host fingerprint, port or share path. Not in
code, not in comments, not in commit messages, not in test data. The NAS
address and user are entered in Settings and stored on the PC; the server
name, map and join command come from the NAS. If you find such a value in
the code or history, say so at the top of your report. Rotating credentials
is something I do myself.

## Folder layout

```
server-manager/
├── main.js            ← main process: windows, tray, settings, IPC, updater
├── preload.js         ← bridge between window and main process
├── adapters/ark.js    ← talks to ark-ctl on the NAS over SSH
├── renderer/          ← the window: index.html, style.css, app.js, icons.js, fonts/
├── build/             ← app icon and tray icons (online, off, busy, error, unset)
├── .github/workflows/release.yml
└── package.json       ← version + electron-builder config
```

- Only add files the app loads, and list new ones in `build.files` in
  `package.json`, otherwise the installer leaves them out.
- No `.bak`, `-v2`, `-old` or dated copies. Git history is the backup.
- Remove dead code in the same session as the change that orphaned it.
- **Ask before removing a file**, and name it in the report.
- Scratch scripts go outside the repo.

## Security rules

- Keep `contextIsolation: true` and `nodeIntegration: false`. The renderer
  only reaches the main process through `preload.js`.
- Every command that goes to the NAS is built in the adapter from a fixed
  list (`allowed`). Never pass text from the window or from the NAS into a
  shell command unchecked.
- Check the NAS host key (`scanHost`, `trust`, `forget`); never turn off
  host key checking.
- Updates come only from this repo's GitHub releases via
  `electron-updater`.

## Design

- Fonts: **BDO Grotesk** for everything, **Geist Mono** only for the NAS
  log and the key fingerprint. Both are in `renderer/fonts/` and loaded with
  `@font-face`. No other fonts, no system default, no CDN.
- Use the variables in `:root` in `renderer/style.css` (`--bg`, `--card`,
  `--text`, `--text-2`, `--accent`, `--radius`, `--shadow`, `--ease` …)
  instead of loose values. A missing colour gets a new variable there, not
  a hardcoded value.
- The look follows my mobile-app dashboard design: light grey background,
  soft cards with a large radius, orange accent.
- `.impeccable/config.json` holds the design checker's settings; keep it.

## Copy

UI text, reports and commit messages follow my tone of voice: factual,
concrete, short sentences, no exclamation marks, no emoji, no sales
language. The app's UI is in English.

## Releases and git workflow

The repo is `paramtric-design-3/Server-Manager`. GitHub is the source of
truth; there is no local copy to keep in sync.

- **A version change in `package.json` on `main` is a release.** The
  Release action builds the installer on Windows and publishes `vX.Y.Z`.
  Installed copies update themselves within the hour. A push that doesn't
  change the version publishes nothing.
- Start every task from the latest `main` and rebase again right before
  pushing.
- **One change per commit**, pushed straight to `main`. A user-visible
  change raises the version in the same commit: patch for a fix or small
  tweak, minor for a new feature. Commit subject: `X.Y.Z: what changed`.
  A change that doesn't touch the app (docs, this file) keeps the version.
- Stage files by name, never `git add -A`.
- Before pushing, at least run `node --check` on every changed `.js` file.
  The installer can't be built in a Linux sandbox without Wine, so say in
  the report what was and wasn't tested.
- Report the hash, the version and the files touched. A mistake is undone
  with a revert plus a new version, never with a force-push.
- Never change the Release workflow, the `appId` or the `publish` block
  unasked: that can break updates for installed copies.
