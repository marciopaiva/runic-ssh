# Changelog

Notable changes, kept by hand. The commits are conventional and the history is
linear, so a generated list is always available from `git log`; this file is for
the things a person needs to know before installing or upgrading, which is a
different list and a much shorter one.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and
versions follow [semantic versioning](https://semver.org/spec/v2.0.0.html),
from 1.0.0. Releases before it could break, and some did.

## [Unreleased]

## [1.0.4] - 2026-12-30

Dependency updates for advisories published after 1.0.2. The advisories concern
the Linux build; the Tauri update that comes with them reaches every platform.
Nothing a person does in the application changes, and no key needs rotating.

This is what 1.0.3 was meant to be. That version was tagged and never
published: its build stopped before the release page, so there are no 1.0.3
installers. The application is the same apart from the version number.

### Security

- `zbus` 5.19.2 fixes RUSTSEC-2026-0724 and RUSTSEC-2026-0740, where a D-Bus message can cut a program off from the bus or use up its memory. The application uses D-Bus to reach the system keyring.
- `zvariant` 5.15.2 fixes RUSTSEC-2026-0741, where untrusted data can use up memory or cause a panic. It arrives with `zbus`.
- `tao` 0.38.0 fixes RUSTSEC-2026-0717, a null pointer dereference when no X11 display can be opened. The advisory does not look reachable in 1.0.2. It arrives with Tauri 2.13.1, which also brings newer GTK and WebKit bindings.
- `field-offset` moves off a yanked version.

### Known limitations

- **The installers are not code-signed.** Windows shows SmartScreen and macOS refuses an unsigned application until it is allowed by hand. Each release carries a `SHA256SUMS` file, and `docs/installing.md` says what to expect on each platform. This is a decision, not an oversight: no Windows or Apple signing identity is being bought.
- **The `.msi` has not been installed by anyone.** The `.exe` was, on Windows. Both install the same application.
- **A release candidate sorts above its release for `dpkg`**, so `apt` will not upgrade a `1.0.0-rc` package to 1.0.0. `docs/installing.md` says how to get past it.
- **macOS has never been opened by anyone**, so the Keychain-backed vault, the Cmd clipboard shortcuts and the window chrome there are unexercised. Only Apple Silicon is built.
- **A Space is a guard, not a boundary.** Holding the button for about 800ms before a command reaches two or more hosts in a production Space stops a slip. It does not stop anyone who wants to send the command, and the core enforces nothing with it.
- **A host is in one Space.** There is no way yet to reorder Spaces or to move several hosts at once from the interface, and the Space chip does not show how many hosts it holds.
- **The Logbook does not record file transfers**, has no filters or search, and is read when it opens, not kept current. It keeps 500 events and 64 KiB per host, oldest dropped first. A host that is deleted takes its Logbook with it.
- **The Bar is a window over the application, not a field in the title row**, and what it remembers as recent lasts until the window closes.
- **The Hall shows state, not output.** A host's last line is not shown on its plate: that is host output outside a terminal, and ADR-0032 needs its own review first.
- **`workspace.json` from a version with the map stays on disk**, unread and never deleted. The `previewFeatures` setting is still written and does nothing.
- **The Spanish copy of the strings added since v0.2.1 has not been reviewed by a native speaker.** English is normative where they disagree.

## [1.0.3] - 2026-12-30, not published

Tagged, but the build stopped before publishing anything. Everything in it is
in 1.0.4.

## [1.0.2] - 2026-12-21

Dependency updates for advisories published after 1.0.1. Nothing a person
does in the application changes, and no key needs rotating.

### Security

- `serde_json` 1.0.157 fixes RUSTSEC-2026-0649, RUSTSEC-2026-0650 and RUSTSEC-2026-0659. The application parses JSON only from its own files in the configuration folder and from its own webview, never from a host, so none of the three is reachable from a server.
- `p521` 0.14.1 fixes RUSTSEC-2026-0662, a key recovery through `sign_prehash` with a prehash of 66 bytes or more. Nothing here calls it: `ssh-key` signs P-521 keys with SHA-512, which is 64 bytes. No P-521 key needs rotating.
- `curve25519-dalek` 5.1.0 fixes RUSTSEC-2026-0620, in the AVX-512 backend. The released builds do not compile that backend.
- `ecdsa`, `elliptic-curve`, `serde` and `pin-project-lite` move off yanked versions.

### Known limitations

- **The installers are not code-signed.** Windows shows SmartScreen and macOS refuses an unsigned application until it is allowed by hand. Each release carries a `SHA256SUMS` file, and `docs/installing.md` says what to expect on each platform. This is a decision, not an oversight: no Windows or Apple signing identity is being bought.
- **The `.msi` has not been installed by anyone.** The `.exe` was, on Windows. Both install the same application.
- **A release candidate sorts above its release for `dpkg`**, so `apt` will not upgrade a `1.0.0-rc` package to 1.0.0. `docs/installing.md` says how to get past it.
- **macOS has never been opened by anyone**, so the Keychain-backed vault, the Cmd clipboard shortcuts and the window chrome there are unexercised. Only Apple Silicon is built.
- **A Space is a guard, not a boundary.** Holding the button for about 800ms before a command reaches two or more hosts in a production Space stops a slip. It does not stop anyone who wants to send the command, and the core enforces nothing with it.
- **A host is in one Space.** There is no way yet to reorder Spaces or to move several hosts at once from the interface, and the Space chip does not show how many hosts it holds.
- **The Logbook does not record file transfers**, has no filters or search, and is read when it opens, not kept current. It keeps 500 events and 64 KiB per host, oldest dropped first. A host that is deleted takes its Logbook with it.
- **The Bar is a window over the application, not a field in the title row**, and what it remembers as recent lasts until the window closes.
- **The Hall shows state, not output.** A host's last line is not shown on its plate: that is host output outside a terminal, and ADR-0032 needs its own review first.
- **`workspace.json` from a version with the map stays on disk**, unread and never deleted. The `previewFeatures` setting is still written and does nothing.
- **The Spanish copy of the strings added since v0.2.1 has not been reviewed by a native speaker.** English is normative where they disagree.

## [1.0.1] - 2026-11-25

A fix to the way out of a window that cannot be moved or resized. Nothing else
changes since 1.0.0.

### Fixed

- The switch between the application's title bar and the system's is a Bar action again ("Use the system title bar" and its opposite). Its button left Home's toolbar in 0.9.0 and nothing replaced it, so the way out for a window that cannot be moved or resized, which `docs/installing.md` describes, was reachable only by editing `settings.json`. It is not offered on macOS, where the traffic lights are the platform's own.

### Known limitations

- **The installers are not code-signed.** Windows shows SmartScreen and macOS refuses an unsigned application until it is allowed by hand. Each release carries a `SHA256SUMS` file, and `docs/installing.md` says what to expect on each platform. This is a decision, not an oversight: no Windows or Apple signing identity is being bought.
- **The `.msi` has not been installed by anyone.** The `.exe` was, on Windows. Both install the same application.
- **A release candidate sorts above its release for `dpkg`**, so `apt` will not upgrade a `1.0.0-rc` package to 1.0.0. `docs/installing.md` says how to get past it.
- **macOS has never been opened by anyone**, so the Keychain-backed vault, the Cmd clipboard shortcuts and the window chrome there are unexercised. Only Apple Silicon is built.
- **A Space is a guard, not a boundary.** Holding the button for about 800ms before a command reaches two or more hosts in a production Space stops a slip. It does not stop anyone who wants to send the command, and the core enforces nothing with it.
- **A host is in one Space.** There is no way yet to reorder Spaces or to move several hosts at once from the interface, and the Space chip does not show how many hosts it holds.
- **The Logbook does not record file transfers**, has no filters or search, and is read when it opens, not kept current. It keeps 500 events and 64 KiB per host, oldest dropped first. A host that is deleted takes its Logbook with it.
- **The Bar is a window over the application, not a field in the title row**, and what it remembers as recent lasts until the window closes.
- **The Hall shows state, not output.** A host's last line is not shown on its plate: that is host output outside a terminal, and ADR-0032 needs its own review first.
- **`workspace.json` from a version with the map stays on disk**, unread and never deleted. The `previewFeatures` setting is still written and does nothing.
- **The Spanish copy of the strings added since v0.2.1 has not been reviewed by a native speaker.** English is normative where they disagree.

## [1.0.0] - 2026-11-25

The first release that makes no promise about being unfinished. It is not signed
(see Known limitations), and what it adds since 0.9.0 is below: Spaces, the Bar
and the Logbook, the end of the map, and the fixes a review of the whole
repository found.

### Added

- The Logbook (ADR-0081, slice 4): each host keeps a local record of what happened to it, opened from its plate in the Hall. It holds a connection made, lost, retried and restored, a server key trusted or replaced, and a script macro run on several hosts with how it ended. Never keystrokes, host output, passwords or addresses. 500 events and 64 KiB per host, oldest dropped first, and a Clear button. File transfers are not recorded yet.
- Spaces (ADR-0081, slice 2): a Space is an environment with a name and a weight. Switch with the toolbar or `Ctrl+1` to `9`; the Bar and the hosts panel list the hosts of the Space in front. A production Space shows a band, and a command that reaches two or more hosts with any in production has to be held to confirm for about 800ms. It is a guard against a slip, not a security control. The Home screen is a Hall with a plate per host. The groups can be offered as Spaces once, behind a preview.
- The Bar (ADR-0081, slice 1): `Ctrl+Shift+P` (`Cmd+K` on a Mac) opens one field for hosts, actions and saved macros, with the ranking the command palette had. `@` puts hosts in the scope as chips, `>` chooses a saved macro (with hosts in the scope only script macros are listed, and the fleet run dialog shows the targets before anything is sent), `/` opens a host's files. Recents come first while the field is empty, kept in memory only. Plain `Ctrl+K` is left to the terminal.
- Right-click a terminal pane in Sessions for Copy and Paste, each with its shortcut, in place of the webview's own menu (#460). Paste stays greyed on Linux, where a scripted paste does not work (`docs/measurements/terminal-menu-clipboard.md`), and the shortcut is the way in.
- Run a saved script macro on several connected hosts and compare what they answered (ADR-0078, #467). Answers are grouped by identical output, the largest group first, and lines that differ from it are marked. Always asks first, showing the script and every host. Only script macros, only sessions that are already connected, stdout and stderr capped at 64 KiB per host with a 30 second deadline.
- A fleet run can start from a group of hosts (#469, and ADR-0080): the dialog offers each group as a preset that ticks its connected hosts and names the members that are not connected and so are left out. It began as a preset per map vision, and the visions went with the map.
- Fleet run results: a tie no longer calls one answer the most common, the differing-line marker is a real line diff so one inserted line marks itself and not every line after it, and the dialog no longer draws an empty header strip above its heading (#471).
- Connections set `TCP_NODELAY`. A small request no longer waits on the kernel's delayed acknowledgement: an exec on loopback went from a 44 ms median to 1.6 ms, and the same wait was added to every keystroke (#470).
- A host can turn its keepalive off (ADR-0079, #477): a checkbox in the host editor, on by default and stored per host, absent from the file while on. With it off the host is left to time out when idle, and a silent drop is not noticed (a closed connection still is).
- The SFTP pane of a connected host can jump to the folder its terminal is in (#474). It reads the OSC 7 sequence the shell prints at each prompt, so nothing is run on the host; a shell that does not print it gets a two line snippet for `~/.bashrc` or `~/.zshrc` instead.
- The local SFTP pane gets the same button for this machine's own shells (#476): it goes to the folder of the local shell that reported one last, and falls back to the previous one when that shell closes. It is limited today by #492, which closes a local shell when the workspace changes.
- A session whose connection drops reconnects by itself (ADR-0079). The terminal stays where it is with its history, a banner counts the attempts (1 s, 2 s, 4 s, up to 30 s, 8 tries), and saved forwards start again. An SFTP pane on that host follows it onto the new connection and lists the folder it was in. Each attempt resolves the saved credential from the keychain again and decides the host key first, so nothing is held in memory between a drop and a retry. A host with no saved credential, a changed or unknown host key, or a credential the host refuses stops the retries and says why. Connections now send a keepalive every 30 s so a silent drop is noticed in about two minutes; that also keeps an idle session alive that a server might have timed out.
- A host can open its shell inside tmux or screen (ADR-0079, #477). The host editor has a Terminal multiplexer choice, off by default. The core opens the shell as `tmux new-session -A -s runic-<id>` (or `screen -xRR -S`), so the first connection creates the session and every reconnect lands back in it. A host without the multiplexer gets its normal login shell. Only the first shell of a connection is attached; a second shell stays a plain one.
- The connecting screen lists the steps and marks the one under way, and a failure marks the step it stopped in. The two steps are the ones the interface can tell apart for certain: reaching the host (which includes checking its key, since the call only succeeds once the key is accepted) and signing in with the saved credential. Nothing new crosses IPC.
- Each saved host has a sigil, a stem and four levels of branches drawn from its id, and the connecting screen cuts it as the steps really finish: the stem while reaching the host, the lower half once signing in starts, and on a failure the next stroke in red where it stopped. It comes from the local id, never from the host key, so it identifies nothing and is not a check. Still without motion under reduced-motion settings.
- Behind a jump host the connecting screen shows a step for each hop (#481). The core emits `session://connect-stage` (`bastionReady`) once the jump host is open and authenticated, and a failure marks the hop it stopped at. Direct hosts are unchanged.
- The tab of a session also carries its sigil, faint while the host is not connected and bright once it is, so the light belongs to what is alive.
- The sigil also leads each host in the Bar and in both host lists (Home and the hosts manager), with the same rule: faint until connected.
- Every installer carries the licence text of what is inside it, under a `licenses` folder: `THIRD-PARTY-LICENSES.html` for the Rust crates and `THIRD-PARTY-NOTICES.md` for the 44 frontend packages and the two fonts. Both are generated and checked in CI, so a changed dependency cannot leave them stale.
- Each file on a release has a build provenance attestation, which says which workflow run and which commit built it. Check a download with `gh attestation verify <file> --repo marciopaiva/runic-ssh`, which needs the GitHub CLI 2.49 or later. It is not a code signature and the installers stay unsigned. Only a tag's release is attested.
- `SECURITY.md` says how to report a vulnerability privately, through GitHub's private reporting, and what is and is not in scope. The installers also carry a macOS icon and their publisher, copyright, homepage and licence, so they no longer show empty fields.

### Changed

- The fleet run starts from host groups instead of map visions (ADR-0080). Each group button ticks the group's connected hosts and names the ones it leaves out, as the vision buttons did. The group is the one set on a host in its editor.
- Upgrade `russh` from 0.63 to 0.65 (#473). The client now enforces the negotiated host key algorithm against the key and signature the server sends, calls `kex_done` only after the host key is verified, and bounds several allocations a hostile server could grow. Host key verification in this application is unchanged. The one breaking change is on the server side of the library, which only the test server uses. The RUSTSEC-2026-0495 ignore is removed from `audit.toml`.
- The webview no longer holds `core:webview:allow-internal-toggle-devtools`. It called a command that a release build does not contain, so it did nothing once packaged. In `pnpm tauri dev`, Ctrl+Shift+I no longer opens the inspector. The capability file now names five commands.
- A tag below 1.0, or with a suffix such as `-rc.1`, is still listed as a pre-release. A plain version from 1.0.0 up is listed as a release.

### Fixed

- Trusting a host key could wipe every other trusted key. It read `known_hosts` with a default on any error, so a file that could not be read (a permission error, a lock on Windows, bytes that are not UTF-8) was taken for an empty one, one key was added and the file was replaced. Every other host then came back as unknown instead of changed. Only a missing file means nothing is trusted yet; any other read failure now stops the decision and leaves the file alone. Two decisions answered at once are also serialised, since they shared one temporary file name.
- Removing or renaming a local file in the SFTP pane checks the name it acts on. Only the new name of a rename was checked, so `..` as the old name, or as the name to remove, reached `remove_dir_all` on the parent directory. The remote side already refused these. The pane never sends such a name, so this is defence in depth against a webview that does.
- The Monitor, Processes, Ports, Systemd, journal, log tail and system information reads are bounded. They ran a command on the host and read its answer with no limit on how much, and no deadline, so a host that streamed without end or never closed the channel could grow the application's memory without limit, taking every other open session with it. They now stop at 4 MiB and at 30 seconds, the same kind of limits a fleet run already had, and report that they were cut, which the readings treat as a short answer.
- The files the application keeps (the saved hosts, the Logbook, macros, Spaces, settings, `known_hosts` and the internal vault) were written with the default modes, usually 0644 files in a 0755 directory, so any other account on the machine could read which servers you log in to and as whom, when, the macros (which can hold a token) and the vault file, which is protected only by its password. On Linux and macOS they are now created 0600 in a 0700 directory, and a directory from an earlier install is tightened the next time anything is written to it. A file is rewritten, and so tightened, on its next save. Windows is unchanged: its profile already excludes other accounts.


### Removed

- The map workspace (ADR-0080). The "Map" pill, the preview opt-in and its prompt, and the map's windows, lines, visions and layers are gone from the interface. The toolbar now switches between Home, SSH and SFTP. Your `workspace.json` stays on disk and is no longer read, so the visions and layouts you built there are not shown anywhere. Host groups are the closest replacement, and the fleet run already starts from them. The `previewFeatures` setting is kept for one release and does nothing. The `load_workspace` and `save_workspace` commands and the `invalidWorkspace` error are gone from the core.

### Known limitations

- **The installers are not code-signed.** Windows shows SmartScreen and macOS refuses an unsigned application until it is allowed by hand. Each release carries a `SHA256SUMS` file, and `docs/installing.md` says what to expect on each platform. This is a decision, not an oversight: no Windows or Apple signing identity is being bought.
- **The `.msi` has not been installed by anyone.** The `.exe` was, over 0.9.0, on Windows. Both install the same application.
- **A release candidate sorts above its release for `dpkg`**, so `apt` will not upgrade a `1.0.0-rc` package to 1.0.0. `docs/installing.md` says how to get past it.
- **macOS has never been opened by anyone**, so the Keychain-backed vault, the Cmd clipboard shortcuts and the window chrome there are unexercised. Only Apple Silicon is built.
- **A Space is a guard, not a boundary.** Holding the button for about 800ms before a command reaches two or more hosts in a production Space stops a slip. It does not stop anyone who wants to send the command, and the core enforces nothing with it.
- **A host is in one Space.** There is no way yet to reorder Spaces or to move several hosts at once from the interface, and the Space chip does not show how many hosts it holds.
- **The Logbook does not record file transfers**, has no filters or search, and is read when it opens, not kept current. It keeps 500 events and 64 KiB per host, oldest dropped first. A host that is deleted takes its Logbook with it.
- **The Bar is a window over the application, not a field in the title row**, and what it remembers as recent lasts until the window closes.
- **The Hall shows state, not output.** A host's last line is not shown on its plate: that is host output outside a terminal, and ADR-0032 needs its own review first.
- **`workspace.json` from a version with the map stays on disk**, unread and never deleted. The `previewFeatures` setting is still written and does nothing.
- **The Spanish copy of the strings added since v0.2.1 has not been reviewed by a native speaker.** English is normative where they disagree.

## [0.9.0] — 2026-09-24

Cuts the Sessions, SFTP and Monitor workspaces as v0.8.0 already warned they
would (ADR-0071, ADR-0072): the activity rail collapses into a single fixed
toolbar, and opening a saved host into a rectangle or a fan-out slot is now
a search action through a "+" palette rather than a panel toggle. Home kept
its own pill on that same toolbar rather than folding into the palette: an
early draft of ADR-0072 retired it, then restored it once removing it left
the general command palette with no other route to Home's screen at all
(ADR-0072 addendum, 2026-09-22). The map resolves the classic-versus-map
question the v0.7.0 preview was gathering evidence for (ADR-0073, ADR-0075):
it stops being a second shell behind a setting and becomes the toolbar's
fourth pill, MAP, sitting next to Home, SSH and SFTP, still gated by the
same preview prompt on a fresh install. Hosts gain a manager sidebar of
their own, built to the same shape
macros already have (ADR-0076). A connected session can open a second shell
multiplexed over the same transport, deliberately this time, capped at
exactly two (ADR-0077, amends ADR-0014). Local shells, PTYs with no SSH
connection behind them, join Sessions and the map as their own kind of
session (ADR-0074).

### Added

- The chrome collapses by default and comes back as an overlay summoned on
  demand (ADR-0071); Sessions and SFTP fold into one SSH/SFTP toolbar switch,
  and the saved host book opens into a rectangle or a fan-out slot through a
  "+" palette instead of a list panel (ADR-0072). Home keeps its own pill on
  that toolbar rather than folding into the palette, restored once an early
  draft's removal left the general command palette with no route to Home's
  screen at all (ADR-0072 addendum, 2026-09-22). Home briefly grew a
  "Connected now" list that jumped a live session straight to its tab in
  Sessions, reusing the same `activate` path the palette and the retry
  button already drove; it was pulled again before release ("design: reduce
  Home to its logo and version"), so Home stays its own logo pill with
  nothing else, and a live session is reached through Sessions or the "+"
  palette instead.
- The map becomes a fixed workspace pill next to Home, SSH and SFTP
  (ADR-0073), then stops being a shell-level choice entirely and joins the
  ordinary workspace switch (ADR-0075): a fresh install still meets the
  preview prompt before the map opens, but accepting it now switches a
  workspace, not the whole window.
- The map's search reaches every level, not just the one in view (#441), and
  its "+" gained the same grouped, searchable host palette Sessions and SFTP
  now share, unifying what used to be three different ways to start a
  connection into one (#438, #442).
- Local shell sessions: a PTY with no SSH connection behind it, opened from
  the host palette next to saved hosts, living in Sessions and on the map
  like any other session (ADR-0074, #437, #438).
- A connected session can open a second shell on the same connection,
  multiplexed over the transport already open rather than a second socket
  and a second login; the cap is exactly two, by construction, never three
  (ADR-0077, amends ADR-0014, #449).
- Hosts gain their own manager sidebar, docked the same way macros already
  are (ADR-0076, #435).
- Connection attempts now run concurrently, one per session, instead of
  queued behind each other (#448).
- Remote and dynamic port forwards are driven live rather than only
  documented as working (#446).
- Consistent chrome across the map's own surfaces: one shared node shape,
  keyboard navigation through menus, and the monolith's glass finish now
  matches the rest (#455). Escape now routes through one ranked listener
  instead of several competing handlers (#454). A "Fit all" button was added
  to the map toolbar, giving the double-click-empty-canvas gesture a visible,
  discoverable affordance for the first time (#459).
- The map's ring measures and documents its own honeycomb crowding at high
  node counts (#386, #458).

### Fixed

- A session's forwards split into a Terminal/Tunnels facet bar instead of
  one crowded panel (#414).
- A forward row's bind port no longer reads together with its kind picker;
  the two are visually distinguished (#447, #334).
- Placing a new host on the map no longer skips it when the host was saved
  without running a connection test first (#444).
- A dragged node on the map no longer overlaps its own label with a drop
  target's (#452).
- The Windows build's local-shell test helpers are gated behind
  `cfg(not(windows))`, clearing a clippy failure specific to that target
  (#443).
- A round of icon-consistency fixes across the toolbar, macros sidebar and
  map crumb, found by systematic audit rather than one at a time (#402,
  #404 through #409, #425, #427, #428).
- `design/canvas/` is retired (CLAUDE.md §4): visual decisions are now
  reviewed by running the app, not by maintaining a second, hand-authored
  copy of the UI in Python.

### Known limitations

- The terminal's own context menu (#115) still only reaches the map; a
  Sessions pane keeps the webview's default menu. v0.8.0 said this would be
  cut over in this release; it was not, and is tracked as its own follow-up
  rather than carried as a silent gap.
- Session import from OpenSSH and PuTTY will not be implemented (#128,
  closed as a scope decision, not deferred). It no longer appears on the
  roadmap.
- The map is a fixed workspace pill now, but a fresh install still meets it
  behind the `previewFeatures` prompt (ADR-0073, ADR-0075); it is not the
  default until that setting's own default changes.
- A script macro's interpreter still has to already exist on the remote
  host; nothing checks or falls back beyond defaulting to `sh`.
- On Linux, pasting into a map terminal's menu still only works from
  Ctrl-Shift-V, not the menu entry itself (`docs/measurements/terminal-menu-clipboard.md`).
  Windows has not been measured.
- macOS remains unbuilt and untested; no signed installer exists for any
  platform.

## [0.8.0] — 2026-09-13

Visions and layers finish the map's spatial model this release (ADR-0067,
ADR-0068): a named set of components that lays itself out and fills the
screen, and a map nested inside the map. Macros gain a script type alongside
today's sequential behavior (ADR-0070), edited in a popup instead of the
sidebar's own textarea. Five lower-severity findings from the v0.7.0 line UI
review (#381) are cleared on the way. The Sessions, SFTP and Monitor
workspaces stay exactly as they were until v0.9.0 cuts them.

### Added

- Visions on the map (ADR-0067). Hold the rune, or right-click the floor,
  for Vision and name it. Closed, a vision is an aperture with its member
  count and a mark per kind; click opens it into a region that lays its
  members out in the shape Sessions uses for that count (ADR-0022), sized
  to them and never resized by hand. Drop a component in the region, or on
  the aperture, to put it in; a member dropped inside stays where it was
  left, one dropped outside leaves. The bar drags the whole vision, fits the
  view to it, fills the screen with it and closes it with the sessions
  alive. Filling the screen opens every member in that shape, 1:1, and
  Escape gives the map back exactly as it was; a member maximizes inside its
  region like a child window. Filling the screen never connects: a member
  without a session shows its saved state and one button, and Connect all
  on the vision's menu is the action that asks (#119).
- Layers on the map (ADR-0068), one level deep. Hold the rune for Layer and
  name it; the monolith it draws shares the ring with components and
  visions. Click enters it: the crumb grows by its name, the hub becomes
  the monolith and holds what the rune holds outside one, and Escape or the
  crumb's own back arrow returns, gliding there the same way opening a
  window already does rather than cutting. A line never crosses a layer.
  Drop a free component or a whole vision onto a layer's monolith to move
  it in, the same gesture joining a vision already teaches; every component
  and vision menu also gained a "Move to" section, every layer plus the
  rune, and the layer's own menu removes it, moving what it held back to
  the outermost map without closing anything.
- A shell switch, classic or the map (ADR-0069), behind the preview the
  fifth rail slot used to be. Choosing Map swaps the rail to Home and Map
  alone; choosing Classic brings the four workspaces back. The map's own
  crumb, search, zoom and Recenter moved into the one shared toolbar every
  workspace already had, in place of a second bar under it.
- Each node on the map's ring keeps a stable slot across renders: moving one
  component, into a vision or out of one, no longer reflows every other
  node to a new position (#387).
- Macros reach every workspace, not just the classic tab strip. The toolbar
  button and docked sidebar work from the map too, targeting whichever
  terminal is focused there, and a macro run against an armed broadcast
  line reaches everything on it, the same way a typed keystroke already
  does.
- A macro gains a kind: sequential, today's behavior, unchanged; or script,
  which pipes its text into a fresh interpreter through a heredoc instead
  of typing it into the open shell, so `$host`/`$port`/`$username` are that
  interpreter's own variables and a `cd` or an export inside it does not
  outlive the macro (ADR-0070). The interpreter is read off a leading `#!`
  line, `sh` by default. The sidebar's inline form is now a popup, its text
  edited with line numbers and shell syntax highlighting instead of a plain
  textarea.

### Fixed

- The User and Port fields in the host form sat a couple of pixels out of
  line under WebKitGTK, a CSS grid quirk; both render at the same height
  now (#381).
- A Monitor component on the map stopped rendering below roughly 60-75%
  zoom, the floor that blanks an illegible terminal grid; a monitor's own
  dashboard isn't a fixed-glyph grid, so it keeps rendering at any zoom.
- A map line's own switch and knot no longer carry a native tooltip that
  outlived the click, lingering over the menu or the send confirmation
  underneath it (#381).
- The map's broadcast switch, off, no longer reads as a disabled control;
  the two now carry a real visual difference (#381).
- "Paste" in the map terminal's menu is disabled on Linux instead of doing
  nothing: WebKitGTK still refuses a paste driven by a script there (#381).
- An SFTP browser mounted on the map no longer draws its own header
  underneath the window's strip, which already said the same thing (#381).
- A file's modified date no longer wraps onto a second line in the SFTP
  column that shows it (#381).

### Known limitations

- The map is still a preview, off by default; "Show the map (preview)" in
  the command palette reveals it (ADR-0066).
- Opening a vision to fill the screen still cuts to it instead of gliding,
  unlike every other map transition now: fullscreen renders in a different
  coordinate system than the rest of the map and needs its own scoping
  before it can animate the same way (#387).
- Dragging a component over an open vision can overlap the dragged item's
  own label with the vision's name at the same point, both illegible until
  you drop (#387).
- A script macro's interpreter, read off a leading `#!` line, has to
  already exist on the remote host; nothing checks or falls back beyond
  defaulting to `sh`.
- On Linux, pasting into the map terminal's menu still only works from
  Ctrl-Shift-V, not the menu entry itself, for the reason above
  (`docs/measurements/terminal-menu-clipboard.md`). Windows has not been
  measured.

## [0.7.0] — 2026-09-10

Draws the lines the map's broadcast and fan-out travel on (ADR-0065): a line
between two terminals carries synchronised typing, a directed line between two
file browsers carries a transfer, and the machine Runic runs on joins the map
as a component of its own. The map moves behind a preview this release
(ADR-0066): a fresh install shows the classic navigation and no map, and a
setting reveals it. Classic is the default because it is the finished half, and
the map is built in the open across the releases still to come. Visions and
layers follow in v0.8.0 and v0.9.0, and the Sessions, SFTP and Monitor
workspaces stay exactly as they were until v0.9.0 cuts them.

### Added

- Lines between terminals on the map (ADR-0065). Right-click or hold a
  terminal, pick "Broadcast", click another: a line joins them, with a
  switch at its midpoint. On, what is typed into any window on the line
  reaches every open window on it, under the same rules as Sessions'
  synchronised typing: off by default, off again whenever the set changes,
  each window able to spare itself from its strip (its glyph struck through
  while spared), and one receiving window treated as no broadcast at all,
  which the switch shows by going hollow: armed, reaching nobody. The map's switch and Sessions' are two
  switches: a keystroke is routed by where it was typed, never through both.
  Lines are saved in `workspace.json`; whether one is armed is not.
- Lines between file browsers on the map, and this machine as a component.
  "This machine", created from the floor's menu, is the file browser of the
  computer Runic runs on, one per map, with no host. Hold or right-click a
  file browser, pick "Transfer to", click another: a directed line, and a
  send arrow in the origin window's strip. The arrow sends what is selected
  on the origin to the folder every destination's open window is showing,
  asking first when more than one will receive; a line from this machine is an upload, a line
  to it a download. Transfers show in the same bar the SFTP workspace has,
  now under the map too.
- A menu on the terminal window of the map, on the right button: Copy and
  Paste with their shortcuts beside them, Broadcast when another terminal
  is free to join, and the window's own spare and include on an armed
  line. Sessions' panes keep the webview's menu until v0.9.0 (#115).
- The map behind a preview setting, classic navigation the default (ADR-0066).
  A fresh install shows Home, Sessions, SFTP and Monitor, and no map; the
  command palette's "Show the map (preview)" reveals its rail slot, and turning
  it off hides it again. Off by default, because the map is built across three
  releases and is unfinished until the last of them.

### Fixed

- The title bar's close button is drawn like the other two at rest, turning
  red only under the pointer; adopting the design system had left it red at
  rest.
- Double-click on a map window's strip maximizes the window, as 0.6.0 said
  it did; it fitted the whole map to the view instead, because the press was
  captured on the stage and the browser sent the click there (#363).
- A map window's name no longer wraps onto two lines in the strip when the
  map is zoomed out; the address gives way first, then the name truncates
  (#364).

### Known limitations

- The map is off by default. If you used it on 0.6.0, it is gone from the rail
  after upgrading until you run "Show the map (preview)" from the command
  palette (`Ctrl+Shift+P`). Your map is not lost; `workspace.json` is untouched
  and the components come back when you reveal it (ADR-0066).
- On Linux, "Paste" in the map terminal's menu does nothing: WebKitGTK
  refuses a paste asked by a script, even from a click. Ctrl-Shift-V pastes,
  and the entry is where the shortcut is written down
  (`docs/measurements/terminal-menu-clipboard.md`). Windows has not been
  measured.

## [0.6.0] — 2026-09-10

Opens the spatial map the 1.0 line is built on (`docs/plans/map.md`): a fifth
workspace on the rail where a saved host becomes a component, an icon that
expands into a window in place. This release ships the component alone;
lines, visions and layers follow in their own releases, and the Sessions,
SFTP and Monitor workspaces stay exactly as they were until v0.9.0 cuts them.
Session import, which carried this milestone's name, is dropped from the
roadmap rather than moved again (#128 stays open, unscheduled).

### Added

- A Map workspace, fifth on the rail. Hold the centre mark or right-click
  the floor to create an SSH terminal, an SFTP browser or a monitor on a
  saved host; components sit in a ring around the mark and are joined to it
  by a wire. Click an icon and it expands into its window where it stands;
  the window drags, resizes on any edge, snaps to the stage's left, right or
  whole, maximizes on double-click, and minimizes back to its icon with the
  session still open. Right-click and hold on a component give the same
  actions: open, change host, edit the host's details, reset position,
  remove. The map pans by drag with inertia, zooms with the wheel, and
  double-click on the floor fits everything in view.
- The map is saved in `workspace.json` beside `sessions.json`, one component
  per host and kind; a component whose host is deleted from the book is
  dropped on the next load (ADR-0064).
- Glass, depth and map surface tokens in `tokens.css`, in every theme.
- Registering or changing a host from the map happens over the map: the
  picker's "Register" row, a window's title and the component's context
  menu open Home's own host editor in a glass popup on the stage, without
  the Group field. A host saved for a component lands on the map as that
  component the moment its proof settles, and a connection the map asked
  for that finds no credential is answered in the same popup and resumes
  in its window (#357).

### Changed

- A terminal opened from the map connects the same session the Sessions
  workspace would, but opens no tab there; the connection lives in the
  component's window and survives the window being minimized (ADR-0014,
  ADR-0053).
- The interface now builds on Headless UI and Framer Motion (ADR-0063):
  shared primitives under `src/components/ui/`, and motion, shadow, radius
  and layering tokens in every theme beside the colours. Ten existing
  components moved onto the primitives without changing what they show;
  the map is the first surface drawn on them. Motion respects
  `prefers-reduced-motion`, where every transition becomes a cut.

### Fixed

- A connection redirected to the host editor for a missing credential left
  the attempt running, so the editor's Save stayed on "Proving" and no other
  connection could start until the application was restarted. The attempt
  now ends the moment the redirect happens, from Sessions and from the map
  alike (#358).

### Known limitations

- A terminal in a window below 75% zoom is drawn as a thumbnail and takes no
  input until zoomed back in (`docs/measurements/terminal-under-zoom.md`).
- The map's own toolbar (crumb, search, zoom, recenter) sits inside the
  workspace rather than in the shared toolbar row, unlike the other four.
- Nothing on the map is reachable from the keyboard alone yet beyond the
  context menu; the radial is a pointer gesture.
- The host popup over the map holds the editor's inline credential field
  while the map's terminals stay mounted underneath it, which is the
  document ADR-0032 checked was never shared. Editing a host from Home
  keeps that guarantee; the map's popup does not, until ADR-0032 is
  revisited with the v0.9.0 cut (#360). `docs/security-model.md`, "What
  the map stores", says what still holds.

## [0.5.0] — 2026-09-08

Opens the ground v0.4.0's own roadmap named next: a live system monitor per
host, CPU, RAM, disk and uptime, read over the SSH connection already open,
no agent installed on the server. Macros, the maintainer's own top request,
shipped in the same window and is not held back for a release of its own,
the way v0.4.0 bundled the host book's topology reorganization alongside the
forwarding it was named for. Session import carried this release's own
milestone name until now; it did not ship and moves to v0.6.0 rather than
holding a shipped monitor and macros back for it (#128).

### Added

- **A fourth workspace, Monitor: a host's own vital signs, no agent
  installed anywhere, ever** (#346, #349). Everything it shows is a
  standard command's output, `/proc`, `ps`, `ss`, `journalctl`, `find`,
  parsed on this side of the connection that is already open.
  - **Home**, system info, uptime and CPU/memory as ring gauges in one
    card, full-width CPU and memory trend charts colored by the same
    ok/warn/danger tone as the gauges, swap/load/network grouped as a
    row of three, disk usage and disk I/O throughput paired beside each
    other, every mounted filesystem as a usage bar below. Disk I/O
    aggregates every real disk the way network throughput already
    aggregates interfaces, partitions excluded by the kernel's own
    `/sys/class/block` marker rather than a name guess.
  - **Processes**, the host's busiest processes, sortable by CPU or
    memory client side from one poll.
  - **Ports**, every listening TCP/UDP socket, with the owning process
    where the session has privilege to see it.
  - **Systemd**, a read-only, filterable unit list, a selected unit's
    own recent journal lines open in a collapsible pane below.
  - **Logs**, a path tailed the same way as a systemd unit's own
    journal, for a service such as Apache, nginx or Postgres that logs
    to a plain file instead of, or as well as, the journal. The path
    field suggests files `find` actually located under `/var/log` on
    the connected host rather than a per-service, per-distro guess;
    typing any absolute path still works for anything the scan misses.
  - Every reading degrades independently: a host missing one tool, a
    BusyBox `ps` or `ss` with no `systemd`, reports nothing for that
    reading rather than failing the whole poll, verified against a real
    BusyBox fixture carrying none of these tools and, for disk I/O,
    against a new fixture running directly on the WSL2 host with real,
    moving disk counters rather than the container fixtures' zeroed
    ones.
  - Starting, stopping or signaling anything Monitor shows is
    deliberately not here. Monitor reads; it does not act. That is a
    later, separate decision needing its own confirmation and
    privilege story, not an oversight in this one.

- **Macros** (#347, #348): a name and a block of text, sent to a
  session's terminal exactly as saved, as though typed, with `$host`,
  `$port` and `$username` resolved against the session it runs in.
  Reached from the command palette's own Snippets section, reserved
  there since the palette was built, and from a toolbar icon beside
  Broadcast that opens a docked sidebar rather than a modal, so running
  one does not interrupt whatever else is on screen. With typing
  synchronised, every receiving session resolves its own variables and
  gets its own bytes the moment the macro is picked: picking it was
  already the deliberate act, and a "run on N hosts?" step in between
  added a click without adding a decision. Storage mirrors
  `SessionStore` exactly, `macros.json`, a tmp-file-then-rename write,
  a missing file reading as no macros rather than a failure.

- **The MOTD art redrawn as plain dashes, no colour** (ADR-0051): a
  smaller, sixteen-row conversion of the brand mark using only dashes
  and spaces, replacing the shaded Unicode block characters an earlier
  version used. Closes ADR-0051's own risk that those characters are
  not guaranteed to sit in a given terminal font at a clean single-row
  height.

### Fixed

- **The unknown-host-key decision moved inline into the Access section**
  of the Home host editor; ADR-0058 moved the flow there in v0.4.0 but
  left the card itself in its old standalone-banner shape, reported
  live against a fixture: "fizemos todo o fluxo de cadastro e alteracao
  do host, mas nao incluimos esse card no fluxo." A changed or blocked
  host key still shows through the old banner slot; only the plain
  unknown-key case moved.
- A second full-screen overlay, the macros editor, exposed two focus
  bugs that only exist once there are two: Escape presses that never
  reached the editor because nothing inside it took focus on open, and
  the palette's own shortcut stacking a second overlay instead of
  reaching the first already open.

### Known limitations

- **Session import from OpenSSH and PuTTY still has not shipped**,
  despite carrying this release's own milestone name until now. Moved
  to v0.6.0 (#128); nothing about this window's work narrows what it
  will still need to do.
- **The command palette's shortcut is suspended while the macros sidebar
  is docked** (#352). `usePalette` still takes the flag #347 added for
  the full-screen editor #348 retired; close the sidebar and the same
  key opens the palette. The palette's own Snippets section is
  unaffected once it is open.
- Everything v0.4.0 listed that is not named above is still true,
  including remote and dynamic port forwards proven only by unit tests
  rather than the same live, driven confirmation local forwarding got
  (#344), and the local-port field in the Forwarding row reading as a
  fourth segmented option rather than a distinct input (#334).

## [0.4.0] — 2026-09-04

Opens the ground v0.3.0's roadmap named next: port forwarding. Everything
else below shipped in the same window and is not held back for a release
of its own, including a reorganization of the host book itself, prompted
by the same question the forwarding work kept raising: what a saved host
actually is, structurally, was never something the list showed. Session
import (OpenSSH and PuTTY), also named in v0.3.0's roadmap, did not make
this window and moves to v0.5.0 rather than holding the rest back
(#128).

### Added

- **Port forwarding: local, remote and dynamic** (ADR-0054, #301
  through #305). Saved per host, alongside its own credential, and
  started the instant that host's session connects, no separate command
  to remember and nothing left running once it disconnects.
  - **Local** forwards, the direction with the most production mileage
    already: `open_forward` is the same call site every jump chain has
    used since v0.2.0.
  - **Remote** forwards, the server initiating a channel back to this
    machine rather than the reverse, new surface for `ssh/connection.rs`'s
    own handler.
  - **Dynamic** forwards, a local SOCKS4/SOCKS4a/SOCKS5 listener whose
    destination is read from the handshake itself rather than fixed when
    the forward was saved; documented in `docs/security-model.md` as the
    one wider grant of the three, since where it can reach is chosen live
    by whatever client uses the proxy rather than named once by a person.
  - The host editor's own Forwarding section is where one is added,
    edited or removed; the status bar says how many are running for the
    session in front of you.

- **The host book organized by topology, not a free-text group**
  (ADR-0060). `proxyJump`, not a typed-in label, decides where a host
  lists: **Bastions**, a host carrying at least one other, its own
  riders nested directly beneath it, recursively; **Direct**, flat,
  everything else. `group` moves off the section axis onto a small pill
  per row instead. A bastion's own fold state survives closing the
  application, the first use of `localStorage` anywhere in this
  frontend, and a name search auto-expands whichever folded bastion
  holds the match it is reporting.

- **The host editor is one screen**, General, Topology, Access and
  Forwarding together (ADR-0056, #295 through #297, #308, #309, #311),
  the credential read and proven in the same click that saves everything
  else (ADR-0057) rather than a step reached after. A failed credential
  test reports inline, next to the field it is actually about, and Save
  is the retry (ADR-0058). Topology and Forwarding each fold to one bare
  line when a host's data says neither is in use, and open on their own
  the instant it is, driven by the same fields for a fresh draft and an
  existing host alike (ADR-0061).

- **Theme and language are reachable from every toolbar** (ADR-0059,
  ADR-0062), not Home's alone: each folds behind one button showing the
  current choice, the same fold `ShapeControl`/`SftpSplitControl`
  already used for "which one of several is this," rather than drawn as
  a flat row of chips.

- **A brand MOTD prints into the terminal on connect** (#294, ADR-0051),
  the same mark the empty states already carry, now the first thing a
  fresh shell shows too.

- **SFTP: rows select by click**, the way a file manager's already do,
  not a checkbox per row (#291). Rename and delete gained their own icons
  in the nav bar, F2 and Delete as shortcuts, and delete asks first
  (#292). The upload-from-dialog icon and its `tauri-plugin-dialog`
  dependency are gone, dragging in from the host's own listing having
  made it redundant (#293).

- **Home's own host list can hide**, the same rail click that already
  toggled Sessions' and SFTP's sidebars, and its empty state carries the
  brand mark the others always had (#325).

### Fixed

- Deleting a host asks first; it used to happen on the spot (#326).
- The wizard closes itself the instant a save succeeds, instead of
  waiting on a card and then a Finish click for an ending that needed
  neither (#329).
- A wrong password now reports inline, next to the password field, the
  way an ordinary form does; it used to open a separate card (#330).
- Reopening an editor mid-save no longer loses the credential form that
  was on screen (#322); a bastion's own credential listener no longer
  outlives the wizard that registered it (#324).
- SFTP's source pane can clear itself, the way every destination already
  could (#332).
- **Three visual regressions found in a pre-release audit** (#333): a
  banner in the host editor was narrower than the panel it should have
  spanned (ADR-0056's own rule); a locale string used first-person
  voice ("I remove it") where every other system message in the tree is
  impersonal; `hostKind.jumpServer` was translated per locale when it
  names the same technical term this project keeps untranslated
  everywhere else, "JumpServer."
- **Four more reported live after that pass**, none caught by it: the
  host editor's two columns were fixed at 440px/340px, inherited from
  the old single-column wizard, leaving a void on a wide window; the
  Access column's own input style was copied from a floating card and
  never restyled to match the rest of the form; a fresh draft's first
  field never actually received focus, an unrelated effect stealing it
  every time; the Delete/Cancel/Save row had no separator from the form
  above it.
- SFTP's empty source and destination drop targets drew a generic folder
  glyph and one line of text, the one empty rectangle in the app without
  the brand mark every other one already carries.
- `wnaf`, pulled in transitively through `russh`'s elliptic-curve stack,
  bumped past a version crates.io yanked the same day it landed.

### Known limitations

- **Session import from OpenSSH and PuTTY did not ship**, despite being
  named in v0.3.0's own roadmap entry for this release. Moved to v0.5.0
  rather than held back further (#128); nothing about this window's work
  narrows what it will need to do.
- **Remote and dynamic forwards are proven by their own unit tests, not
  by the same live, driven confirmation local forwarding got.** A local
  forward was driven end to end against a real fixture and its bind port
  checked to genuinely tunnel traffic; remote (the server-initiated
  channel) and dynamic (the SOCKS listener) are new surface this window
  did not drive the same concrete way.
- **A saved forward binds on every connection regardless of whether the
  service on the far end still exists.** The same cost OpenSSH's own
  config directives already carry, not a new one this design invents,
  but nothing here detects or reports it.
- Everything v0.3.0 listed that is not named above is still true,
  including SFTP having no resume and a folder copy that fails partway
  leaving no cleanup.

## [0.3.0] — 2026-09-01

Opens the ground v0.2.1's roadmap named next: SFTP, moving files over the
connection that is already open. Everything else below shipped in the same
window and is not held back for a release of its own.

### Added

- **SFTP, as a workspace of its own** (ADR-0041, ADR-0044 through ADR-0049).
  Reached from the activity rail, third icon, locked shut while synchronised
  typing is armed the same way Home is.

  - **Source and destination are both free.** Either side is `localhost` or
    any saved host, dragged in from the same sidebar Sessions uses
    (ADR-0046). Remote-to-remote is a real path, not local-only with a
    remote label: two different connections, neither one this machine.
  - **One source, up to four destinations**, each independently browsable,
    each filled by its own drag. A drop on an empty slot adds it; a drop on
    an occupied one replaces it outright, no confirmation (ADR-0045).
  - **A file sent from the source lands in every occupied, receiving
    destination at once.** A destination can be spared from a broadcast
    Send without being removed, and a direct drag onto one specific
    destination reaches it regardless of that switch (ADR-0047).
  - **A folder copies recursively**, depth first, one file at a time inside
    itself, and keeps going past a single file's failure rather than
    aborting the tree: it finishes and says how many files did not make it,
    not which ones (ADR-0049).
  - **Create, rename and delete**, on any pane, source or destination
    (ADR-0048). A directory deletes with everything inside it; there is no
    "must be empty" refusal SFTP v3 would have forced otherwise.
  - **Every name a server sends is checked before it is trusted**, the same
    instinct host key verification already uses for a different kind of
    server-supplied value: no path separator, no `.` or `..`, no control
    character, length capped. A name that fails this is dropped from the
    listing rather than shown mangled.
  - **Navigation carries a back stack, no forward**, a breadcrumb, and a
    shared toolbar with Sessions for the split control and select-all
    (ADR-0046, ADR-0047).

- **An opt-in internal vault, behind a master password** (ADR-0035). A
  machine with no OS keychain, a container, a minimal Linux install, WSL,
  used to mean retyping every password on every restart, with only a
  for-this-run credential as the alternative. The vault is a second,
  explicitly chosen store: nothing is written to it until it is turned on,
  and everything already resolvable through it is checked before it is
  trusted.

- **Home is a portal of its own**, split out of Sessions (ADR-0029). A card
  per domain, Sessions and Hosts among them, rather than Sessions carrying
  the settings and host management screens it never was designed to hold
  alongside a working terminal.

- **Saved hosts go through one wizard**, for both creating and editing
  (ADR-0030, ADR-0032 through ADR-0034, ADR-0039). A host's credential is
  set once, on the wizard's own Access step, and an ordinary Sessions
  connect that finds none saved is sent to that step directly rather than
  through a separate recovery screen, closing a path ADR-0034 had
  deliberately left open when this replaced it.

- **A bastion already open is found and ridden**, closing v0.2.1's own
  written limitation (#200). A chain opened by Sessions itself is now
  registered the same way a bastion opened as its own session already was,
  so a second chain to the same host shares the connection instead of
  opening another one against the same `MaxSessions`.

- **Sessions with nothing open names itself.** The mark beside the empty
  state now carries the wordmark next to it, the same brand mark and the
  same `app.name` string the title bar already uses, drawn larger. Purely
  decorative; nothing about the empty state's behaviour changed.

### Fixed

- **A shell that exits with no explicit status now shows the closed
  banner** (#281). `exitStatus: null` meant two different things, never
  closed and closed with nothing reported, and a plain `exit` on this
  session's own fixture produces exactly the second. A separate `closed`
  field replaces the overload.
- **The vault's remaining commands run off the IPC thread** (#284). Seven
  command bodies and one shared helper called into the keychain
  synchronously from async functions; each now goes through the same
  `spawn_blocking` wrapper `resolve_credential_async` already used.
- `chacha20` bumped past a version crates.io yanked.

### Security

- **npm dependencies are checked against known advisories** (#92). The
  Rust tree has been checked daily since v0.2.1; the frontend tree had a
  committed, frozen lockfile and nothing consulting a vulnerability
  database against it. `audit.yml` gained a `pnpm audit` job doing what
  `cargo audit` already does for the other side. Version drift with no
  advisory attached stays unwatched on purpose: a 16-dependency tree does
  not yet justify a bot opening one pull request per outdated package.
- **A credential is no longer collected in a document of its own**
  (ADR-0039, superseding ADR-0008). The dedicated window this used to open,
  its own webview, its own script, unreachable from the one rendering a
  remote host's hostile output, is retired: nothing but an already-obsolete
  recovery path still opened it. The credential now lives in a plain,
  uncontrolled field on the wizard's Access step, read once through
  `FormData` and never bound to application state, which keeps the secret
  out of the render tree the way `CLAUDE.md` already requires regardless of
  how many documents there are. What is genuinely narrower: the separate
  document meant an XSS anywhere else in the frontend could not reach this
  field even if one existed; that boundary is gone, and nothing since has
  re-argued the trade. Written into `docs/security-model.md` rather than
  left implicit.

### Known limitations

- **Two concurrent `sftp_list` calls on one connection were once observed
  to return a truncated listing** (#252). The frontend site that produced
  it, a sidebar's own ancestor-tree cache, has since been removed by two
  unrelated redesigns (ADR-0045, ADR-0046), and the generic mechanism has
  now been tested two different ways against the real fixture with nothing
  to show for it. Closed without a confirmed root cause, on the strength of
  the reachable site being gone; the regression tests stay as a guard if
  the shape ever resurfaces.
- **A folder copy that fails partway leaves no cleanup.** A subdirectory
  already created at the destination, with some or all of its files never
  sent, stays exactly as far as the walk got when it was cancelled or
  finished with failures. Disclosed in ADR-0049 rather than found later.
- **SFTP has no resume.** An interrupted upload or download starts over
  from nothing the next time, the same as every transfer in this release.
- Everything v0.2.1 listed that is not named above, or closed by #200
  above, is still true, including a locked keychain refusing rather than
  prompting, a credential kept for this run being invisible in the editor,
  and macOS remaining unopened by anyone.

## [0.2.1] — 2026-08-26

Finishes what v0.2.0 claimed. Three of the limitations that release wrote down
are closed: a machine with no keychain can now reach a host through a bastion,
a chain no longer opens a connection nothing on screen admits exists, and a host
already serving as a jump host can no longer be given one of its own. The
credential window, which v0.2.0 made people see far more often, was rebuilt
around that fact.

One thing v0.2.0 claimed that was not true is corrected below rather than
fixed, and is written into the limitations with the issue that will fix it.

### Added

- **Spanish is offered in the language selector** (ADR-0007, #4). It has been
  complete in the tree and held to the same key-parity tests as the other two
  since v0.1.0, and held out of the selector that whole time because a
  mistranslated host key warning is a vulnerability rather than a typo and
  nobody here could check it. A native speaker has now read the copy that
  describes a security decision to the user: both host key screens, the vault
  failures, and the authentication errors that say what to do next. Exposing it
  was the one-line change ADR-0007 said it would be.

- **A password can be saved for a host from its own form** (#189). "Connect once
  and save a password" opens the connection, verifies the host key, collects the
  credential in the window every other host uses, and closes the connection as
  soon as the server accepts it. There is still no password field on a form, and
  there never will be: the form is rendered in the document that also renders
  hostile output from a remote host, and ADR-0008 keeps every secret out of it.
  The block says whether a password is stored, and offers to replace it or to
  forget it.

- **A host carrying somebody else's session says so** (#168). Connecting to a
  host behind a bastion opens a second connection, to the bastion, which is
  authenticated. Nothing on screen admitted it existed: no tab, no marker, and
  the bastion's own row read "saved, not connected" while the application was
  logged in to it. Its row now has a state of its own, and the status bar of the
  session riding it names the host it travels through. Those are two different
  questions, "what is open" and "where does this go", and they are answered in
  the two places somebody looks for each.

- **A jump host asks for its own credential when it has none** (ADR-0027, #165).
  It came from the keychain and only from the keychain, so a machine with no
  secret service could not use a jump host at all: the chain was the one feature
  that hard-required one. It now opens the same prompt window every other host
  uses, and the answer kept for the life of the run serves every host behind
  that bastion until the application closes. The prompt says which hop it is
  asking about, in the heading as well as in the body, because two prompts
  arrive in a row for two different machines and telling them apart is the
  condition ADR-0023 attached to allowing this at all.

  A jump host is asked about **once** for one click, including when accepting
  the far host's key rebuilds the chain. Cancelling a host key prompt now tells
  the core, so a decision nobody answered stops holding what was typed for it.

  A keychain that exists and refuses is deliberately not covered. A locked
  keyring is a different problem from an empty one, and prompting past it would
  teach people to retype a password instead of unlocking it, so that case still
  refuses and now says why.

### Fixed

- **A host already serving as a jump host is no longer offered one of its own**
  (#171). The check refused a jump host that was itself behind one at the moment
  it was chosen, and did not refuse the other order, so a two-deep chain could be
  built by saving the pieces in the wrong sequence, and the hosts it broke were
  ones the user never opened. The core refuses it now, and the form says which
  hosts are reached through this one instead of offering a control that would be
  turned down. A session already saved in that state can still be repaired,
  because the value it holds stays in the list until it is cleared.

- **Forgetting a password forgets both copies** (#189). A credential kept for the
  life of the run is answered before the keychain is read, so clearing only the
  keychain left the next connection finding it anyway. The button would have said
  something it had not done.

- **A jump host says when its password was not kept** (#191, #167). The keychain
  refusing was reported for the host the user clicked and silently dropped for
  the hop with no tab, including on the rebuild that follows accepting a host
  key. The badge on the status bar now says which of the two it was about, rather
  than hiding the difference behind a hover.

- **The host form says when the core refused an action** (#198). `submitIn` had
  no `catch`: a save the core turned down was a rejected promise nobody read, and
  the form said nothing at all. There is now a line above the fields naming what
  did not happen and why, a failed save leaves the tab open holding what was
  typed, and a delete closes the form when the host is gone rather than before.

- **The credential prompt belongs to the application now** (#188). It was
  centred on the screen with no parent, so the desktop treated it as a stray
  dialog: it did not group with Runic SSH in the task switcher, and with the
  main window pushed to a corner it opened somewhere else entirely. It is now a
  child of the main window and opens in the middle of it. On Windows that also
  means the prompt is hidden while the main window is minimised, and comes back
  with it.

- **The credential prompt has no title bar of the desktop's** (ADR-0028, #193,
  #188). It carried one, against the chrome every other window in this
  application uses, because it was the only way to close a prompt whose script
  never ran, and a prompt that cannot be closed is a connection that hangs. The
  way out is now Cancel in the main window, which is a control in a different
  document with a different script and survives the same failure. That had to be
  built anyway: cancelling used to leave the prompt standing, on top of
  everything, asking for a connection that no longer existed.

- **The credential prompt speaks the same shape as the host key screens**
  (#188). It had one of its own: a bare heading, a different type scale, its own
  buttons. ADR-0015 replaced five shapes with one for exactly this reason, and
  this window escaped the rule because the rule was written about surfaces
  inside the main window and this one is not inside anything. It now renders
  through the same `SessionSurface`, at the same 560 points wide, filling a
  window rather than floating in a panel.

- **The credential prompt is one size, and nothing in it scrolls** (#188). It
  had two heights, picked from whether a jump host was being asked about, and
  neither had room for a private key with its passphrase and every keep option.
  There is now one height, measured rather than estimated by opening the window
  oversized and reading off where the content stopped. A password prompt carries
  the difference as space under the fields: empty space reads as a dialog with
  room in it, and a scrollbar over a credential form does not.

- **Every way of keeping a credential is on screen again** (#188). The prompt
  showed one of its three answers on desktops that draw a window's title bar
  inside the size the window was given: 47 points of the 340 asked for went to
  the decoration, and what fell off the bottom was two thirds of a control that
  still looked complete. The window is now sized with an allowance for that, the
  action row sits outside the part that scrolls so nothing can push it off, and
  a placement that would land under a task bar is pulled back into the work
  area. Asking for a private key was worse than clipped: the field collapsed to
  nothing and its label printed over the passphrase label, so a key could not be
  pasted at all.

- **Right clicking no longer offers to reload the window** (#179). WebKit's own
  menu carried Reload, which restarted the document and emptied the window while
  every connection stayed authenticated on the far side, reachable by nothing on
  screen. The menu is kept where it can only edit, which is the only way to
  paste with the pointer.
- **Arming and disarming synchronised typing is announced** (#154). Every marker
  for it was visual, so somebody using a screen reader was told nothing at all
  about the one control whose blast radius is larger than the host in front of
  them.
- **The copy no longer describes the anatomy ADR-0020 replaced** (#180). Ten
  strings called a group a pane, and the one shown while confirming a paste to
  several hosts described the older broadcast rule, which reached more sessions
  than the current one does.

### Security

- A bastion's credential is asked for in the same window every other host uses,
  and the window says which hop it is asking about, in its heading as well as in
  its body. Two prompts arrive in a row for two different machines, and telling
  them apart is the condition ADR-0023 attached to letting a bastion prompt at
  all. The far host's credential is still never sent to the bastion: the two
  hops authenticate end to end, and the bastion forwards ciphertext it cannot
  read.
- A host carrying a chain is now visible, which `docs/security-model.md` asks
  for: an open authenticated session on a bastion is a live credential in use,
  and a client holding one without saying so asks somebody to reason about what
  it has hidden.
- **The Portuguese security copy was reviewed for this release**, including the
  thirty strings added since the last review: the editor's password block, the
  four endings a kept credential can have, the jump host's refused keep, and the
  copy about a host carrying somebody else's session. The same pass replaced
  `keychain` with `chaveiro` throughout, which is the word somebody using the
  application in Portuguese would actually reach for. `src/lib/i18n/locales.ts`
  records what was covered and when; nothing in the tree fails when that note
  goes stale, which is #192, and it had gone stale twice by then.
- **The Spanish security copy was reviewed by a native speaker**, which is what
  ADR-0007 attached to offering it and what #4 tracked. The reviewer verified
  rather than translated, which is the job that issue describes, and the English
  stayed normative. What it changed was mostly consistency: the catalogue
  addressed the reader as `tú` in some strings and `usted` in others.

  The reviewer asked not to be named, and #4 asks for a named one, so that part
  of its wording is not met. What a name carries is somebody to ask, and the
  maintainer confirmed this review and stands behind it. That is weaker than a
  name and stronger than nothing, and it is written down as the middle thing it
  is.
- Two English strings lost a long dash used as a connector, which is the house
  rule in section 1 of `CLAUDE.md` and which the Portuguese pass had already
  applied to its side of them. English is normative and was the only one of the
  three still breaking it.

### Known limitations

- **A bastion is not shared as widely as v0.2.0 said it was** (#200). That
  release claimed three hosts behind one jump host open one connection to it.
  That is true only for a bastion already open as a session of its own, which is
  what a chain looks for. A bastion the chain opens itself is not registered, so
  the next chain to the same host cannot find it and opens another. ADR-0024
  says it should be registered and that part was never built; doing it needs a
  decision about when the registry lets go of a connection nobody asked for,
  which is why it is an issue rather than a line in this release.
- **A locked keychain still refuses rather than prompting** (#165, in part). A
  machine with no credential store at all now prompts, and the answer kept for
  the life of the run serves every host behind that bastion. A store that exists
  and says no is a different problem: prompting past it would teach people to
  retype a password instead of unlocking their keyring.
- **A credential kept for this run is invisible in the editor** (#197). The
  password block reads what is on disk, so a password held in memory until the
  application closes shows as no password at all. Nothing is wrong with the
  connection; the form is answering a narrower question than it appears to.
- **The bastion cannot be closed on its own.** Its row says it is carrying
  something and offers no way to drop it, because there is no honest one yet: the
  connection closes when the last session riding it leaves, so a button there
  would change the row and leave the connection up.
- Everything v0.2.0 listed that is not named above is still true, including the
  password typed with synchronised typing armed, the arrangements of six and
  nine, and macOS remaining unopened by anyone.

## [0.2.0] — 2026-08-26

### Added

- **The window has an anatomy, and it is written down** (ADR-0020). A top strip
  of mark, drag surface and window controls; a rail of activities down the
  leading edge that never closes; the session list beside it, which does; and a
  main area of groups. Four surfaces used to be decided one at a time, and the
  next one inherits this instead of deciding again.
- **Groups.** The main area divides into two columns, two rows or a grid of
  four, and every rectangle is a strip of tabs over the body of whichever tab
  it is showing. Six sessions in four rectangles is now expressible. The strip
  is the tab bar and the pane header at once: those were two objects naming the
  same rectangle, and nothing failed when they disagreed.
- **Everything opened is a tab.** A terminal, a host form and the settings page
  all live in a group. A session's questions, the host key prompt included, are
  drawn inside the group whose active tab that session is, and nowhere else, so
  a question about one host leaves the terminals around it readable.
- **A group's own controls.** The `+` opens a host form in that rectangle. The
  trailing button, and right-clicking a tab, open a menu that sends a tab to
  another rectangle or closes every tab in this one. Closing says how many
  connections it is about to drop before it is clicked, and never throws out
  unsaved work in bulk: a form holding changes stays where it is and asks.
- **Typing into every group at once.** One switch, off by default, reaching the
  active tab of each group. A session sitting behind another tab in the same
  group is connected and is not receiving. It disarms itself whenever the set
  of sessions on screen changes.
- **Any group can be spared**, from the check box on the tab that would
  receive, so three of four machines in a pool can take a command while the
  database does not. Typing into a spared group reaches only that group.
- **Every surface says who is receiving.** The whole top edge of the status bar
  turns amber and carries the count and the way off. Every receiving group is
  outlined. The sidebar marks each receiving host and labels every connected
  host that is not receiving `SPARED`, which is the only place two of the three
  ways to be spared can be read. The rail turns amber and holds the settings
  gear shut. The switch is a safety decision and not a convenience.
- Every paste is shown before it is sent while that switch is armed, single
  lines and bracketed pastes included. Bracketed paste stops the remote shell
  running the lines; nothing stops a paste reaching four machines because the
  wrong group had focus.
- **A host reached through a bastion** (ADR-0023). A saved session names
  another saved session as the host it is reached through, rather than
  repeating its address, because a bastion is a host in its own right: it has
  its own key to verify and its own credential to answer. The whole sequence,
  verify, authenticate, forward, verify, authenticate, runs in the core, which
  is where this feature's entire security content lives.
- **One bastion, shared by everything behind it** (ADR-0024). Three hosts
  behind the same jump host open one connection to it, not three, and it closes
  when the last of them does. The sidebar marks both ends of a chain, and a
  host with no chain is marked too, so the absence of a mark never has to be
  read as an answer.

  **Corrected in v0.2.1**: the sharing holds only for a bastion already open as
  a session of its own. A bastion a chain opens itself is not registered, so the
  next chain to the same host opens another connection to it. The claim above is
  left as it was written; the state of it is #200.
- **A credential can be kept for the life of the run** (ADR-0025). Three
  answers rather than a tick box: used once, held in memory until the
  application closes, or written to the OS keychain. The middle one needs no
  keychain, which is the only thing a machine without one can be offered, and
  it is written nowhere, so a restart asks again.
- **The theme is chosen in settings** (#149). Follow the system, light, or
  dark, remembered on this machine and sent nowhere. The palette is composed in
  dark and light is the same tokens with the values swapped, which the settings
  page says out loud so nobody reads light as an afterthought.
- **Randomart beside the host key fingerprint**, drawn the way `ssh-keygen -lv`
  draws it. Its whole value is being the same picture, since the way it gets
  used is comparing what is on screen against what OpenSSH printed somewhere
  you already trust, so the tests pin twelve pictures captured from the real
  command rather than twelve this code produced.
- **The status bar says which host it is describing**, from the same label a
  tab carries, so the two cannot come to call one session by two names.
- **The main area can be divided with a pointer** (ADR-0021). Four shapes at
  the trailing edge of the top strip, which is the only surface in the window
  that belongs to the window rather than to something inside it.
- **Three, six and nine rectangles** (ADR-0022), including both arrangements of
  six: three columns by two rows, and two by three. Three columns at full
  height is the shape with the most lines of terminal of any that divides the
  area, 43 x 34 at 1440x900. Three columns by two rows is the shape
  the area ADR-0020 freed actually bought: six rectangles at the same fifteen
  lines of terminal that four give today. Nine is for the fleet being restarted
  and watched rather than the fleet streaming; the measurement behind that
  distinction is in `docs/measurements/terminal-throughput.md` and the
  assumption is stated in the decision record.
- **Four terminals painting at once has been measured** (#123). Fed at the rate
  the transport actually delivers, they hold a 16 ms median gap between frames,
  with the worst gap in 620 frames at 24 ms. The four-rectangle limit rests on
  a number now rather than on a guess.

### Changed

- **The interface palette is the denser navy and cyan** the design canvas has
  been drawn in since ADR-0020. The canvas said its colours came from the token
  file and the token file still carried what came before them, so the record
  and the application disagreed about what colour the product is. A test reads
  the canvas generator and fails when they drift again.

### Fixed

- **A credential the keychain refused is reported rather than swallowed**
  (#167). A locked keyring must not undo a connection that worked, and the old
  code was right about that and then said nothing at all, so the tick box
  looked honoured when it was not.
- **The language select is drawn by the application** rather than left to the
  platform, which rendered it in the desktop's own colours in the middle of a
  window that had none of them.
- **Two writes to one session can no longer interleave.** Input was split to
  stay inside what the core accepts, which ordered the pieces of one write and
  nothing between two of them. Nobody hit it with one terminal and one person
  typing; typing into several at once makes overlapping writes ordinary.

### Security

- **One type holds every secret** (ADR-0026). Passwords, private keys and
  passphrases are carried in a type with a redacting `Debug`, no `Display` and
  no `Serialize`, so the rule that nothing secret reaches a formatter is held
  by the compiler rather than by remembering. Three hand-written `Debug`
  implementations were deleted when it landed, which is the check on whether it
  works: the rule now holds in those three places without anybody having
  decided that it should.

### Known limitations

- **A password typed with the switch armed goes to every receiving group.**
  There is no way to notice: the remote pty turns the echo off on the far side
  of the channel, so nothing here can tell a password prompt from any other
  output. The switch being loud and off by default is the whole of the
  protection. A session sitting in a group's background is connected without
  receiving, which is a second way to be surprised by where a keystroke went,
  and the sidebar is where that one is read.
- **A machine with no keychain cannot reach a host through a bastion** (#165).
  Both hosts prompt on every connection, which works, and the chain then asks
  for the bastion's credential again on the next connection through it. The
  credential kept for the life of the run narrowed this to a single run and did
  not close it.
- **A chain leaves a connection nothing on screen names** (#168). Connecting to
  a host behind a bastion opens a session on the bastion too, and the sidebar
  shows one connected host rather than two. It closes with the last host behind
  it, so nothing leaks; what is missing is the admission that it is there.
- **A host already serving as a jump host can be given one of its own** (#171).
  The check refuses a jump host that is itself behind one at the moment it is
  chosen, and does not refuse the other order, so a two-deep chain can be built
  by saving the pieces in the wrong sequence.
- **Nine rectangles is offered on an assumption rather than on a measurement.**
  Nine hosts all streaming at once ask for more than the renderer draws, and
  nothing on screen says so when it happens. Nine hosts being restarted and
  watched are nowhere near it. ADR-0022 says which is which and why the shape
  is offered anyway.
- Two columns by three rows gives nine lines of terminal at 1440x900, which is
  fewer than `top` wants. It is offered because which arrangement of six suits
  the work is not something the application can know.
- Groups hold sessions that are already connected. A second terminal on a host
  you are already on is not possible yet, and would need a second connection.
- No draggable divider, and no keyboard shortcut for splitting or for moving
  between groups. Both go through the command palette.
- SFTP has no code behind it, so the rail carries one view rather than the three
  the design canvas draws. The icon arrives with the feature.
- **macOS is still unopened by anyone.** The `.dmg` builds on every run and
  that remains the whole of what can be said about it. `docs/installing.md`
  tracks which packages a person has installed, per platform, which is not the
  list CI produces.
- **Windows 11 Snap Layouts is not coming**, and that is now a decision rather
  than a gap (#28). The drawn title bar cannot answer `WM_NCHITTEST` with
  `HTMAXBUTTON` without a window procedure Tauri does not expose, which was
  measured rather than argued. Snapping into a zone works by every other route,
  and ADR-0005 has been amended to withdraw the claim it used to make.

## [0.1.1] — 2026-08-23

Copy and paste, which v0.1.0 shipped without. A terminal you cannot get text out
of is not one you can work in, and this was the first thing the release ran into
in daily use.

### Added

- **Copy and paste in the terminal.** Ctrl-C copies when text is selected and
  interrupts when nothing is, which is the behaviour of every terminal that
  offers both. Ctrl-V pastes. Ctrl-Shift-C and Ctrl-Shift-V always mean the
  clipboard whatever is on screen, so there is a binding that never has to
  choose. On macOS the command key does the clipboard and Ctrl-C is left alone.
- **A confirmation before a multi-line paste** the remote shell has not
  bracketed, showing the lines that are about to run. A shell executes each line
  of a paste as it arrives, so pasted text with a line break in it runs without
  anybody pressing Return.
- The exit line under a closed session is translated, rather than English in
  every locale.

### Fixed

- **A paste larger than 32 KiB no longer disappears.** The core refuses any
  single input above that limit, and the refusal landed on a promise nobody
  awaited, so pasting a private key did nothing at all and said nothing about
  it. Input is now split to stay inside the limit and delivered in order.

### Security

- Copy and paste use the browser's own clipboard events, raised by the
  keystroke. No clipboard plugin, no new permission, and the capability set is
  still the six entries ADR-0013 settled on. The plugin route was refused
  because it grants the ability to read the system clipboard at any moment to
  the document that renders hostile output (ADR-0018).
- Copying moves terminal contents to the system clipboard, where any local
  process can read them. That is deliberate, asked for by the person at the
  keyboard, and now written into `docs/security-model.md` rather than left
  implicit.
- The Spanish string for the paste confirmation describes a security decision
  and has not been reviewed by a native speaker. Spanish is still held out of
  the language selector for exactly this reason (#4).

### Known limitations

- A selection left on screen costs one Ctrl-C: the first press copies it, and
  the second interrupts. Ctrl-Shift-C always copies for anyone who would rather
  never spend that press. ADR-0018 records why clearing the selection on every
  write from the host was rejected.
- There is no context menu on the terminal yet, so copy and paste are
  keyboard-only and a person who does not know the convention will not find
  them.

## [0.1.0] — 2026-08-23

First packaged release. It connects, and that is the claim: an SSH client that
opens a verified session and gives you a terminal on it. Pre-release, and
deliberately labelled one.

### Added

- **SSH sessions** over `russh`, with no OpenSSH process spawned (ADR-0003).
  One terminal per session, kept mounted across tab switches, and a second shell
  on one connection is refused rather than silently abandoning the first
  (ADR-0014).
- **Host key verification** with a screen per outcome. An unknown key prompts
  with its fingerprint and the trust button starts inert until you confirm you
  checked it out of band. A changed key blocks and takes the host name typed
  back before it will replace anything. `@revoked` and `@cert-authority` refuse
  outright, with no override offered. `known_hosts` is parsed here rather than
  shelled out to (ADR-0009).
- **Credentials collected in a window of their own**, destroyed after use, and
  referenced across the IPC boundary by opaque id. The secret is resolved
  against the OS keychain at the moment of use and never travels toward the
  frontend (ADR-0004, ADR-0008). Password or private key, with optional storage
  in the system keychain.
- **Saved hosts**, grouped, with a form per host on its own tab (ADR-0017) and
  unsaved work marked on the tab it belongs to.
- **A command palette** on `Ctrl+Shift+P`, reaching sessions, the host editor,
  the window controls and the settings.
- **Three locales**, English, Brazilian Portuguese and neutral Spanish, from
  typed error codes, with no i18n dependency (ADR-0007). Spanish ships in the
  tree and is **not offered in the selector**: its security copy has not been
  reviewed by a native speaker (#4).
- **Light and dark themes** resolved from one token set, following the system.
- **Our own window chrome**, with the native title bar available as a setting
  for anyone whose window manager needs it (ADR-0005).
- **A status bar** carrying connection state, round-trip latency, bytes moved,
  and the terminal's grid. Every connection state is distinguished by shape
  before colour, so it survives greyscale and colour blindness.
- Installers for Linux (`.deb`, `.rpm`, `.AppImage`), Windows (`.msi`, `.exe`)
  and macOS (`.dmg`, `.app`), with a `SHA256SUMS` that is checked against the
  bytes after they leave the build machines.

### Security

- **RSA private keys are refused.** RUSTSEC-2023-0071 is a timing attack on RSA
  private key operations with no fixed version available, and signing is the
  operation it reaches. Verifying an RSA *host* key stays supported, because
  that is a public-key operation and is not what the advisory attacks
  (ADR-0010). An Ed25519 or ECDSA key works.
- **No telemetry, no crash reporting, no update ping.** Nothing leaves the
  machine that was not asked for.
- **Nothing secret is logged**, at any level, including in errors returned to
  the interface.
- Tauri permissions are named one by one rather than taken as plugin default
  sets (ADR-0013).
- **The installers are not signed.** Windows will show SmartScreen and macOS
  will call the application damaged. Both are described, with the commands to
  work around them, in `docs/installing.md`.

### Known limitations

- **No SFTP and no port forwarding.** Both are designed and neither is built.
- **Nobody has installed a release build.** The packages that have been run were
  built on the machines that ran them, which is a different claim.
  `docs/installing.md` keeps the two apart, per platform.
- **macOS is entirely unexercised.** The `.dmg` builds on every run and no
  human has opened it.
- Windows 11 **Snap Layouts** does not offer its flyout from the maximise
  button, because the drawn title bar does not answer `WM_NCHITTEST`. Snapping
  into a zone works by every other route (#28).
- A connection gives up after twenty seconds (ADR-0016). That number is a
  choice, not a measurement, and there is no setting for it yet.

[Unreleased]: https://github.com/marciopaiva/runic-ssh/compare/v1.0.4...HEAD
[1.0.4]: https://github.com/marciopaiva/runic-ssh/compare/v1.0.3...v1.0.4
[1.0.3]: https://github.com/marciopaiva/runic-ssh/compare/v1.0.2...v1.0.3
[1.0.2]: https://github.com/marciopaiva/runic-ssh/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/marciopaiva/runic-ssh/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/marciopaiva/runic-ssh/compare/v0.9.0...v1.0.0
[0.9.0]: https://github.com/marciopaiva/runic-ssh/compare/v0.8.0...v0.9.0
[0.8.0]: https://github.com/marciopaiva/runic-ssh/compare/v0.7.0...v0.8.0
[0.7.0]: https://github.com/marciopaiva/runic-ssh/compare/v0.6.0...v0.7.0
[0.6.0]: https://github.com/marciopaiva/runic-ssh/compare/v0.5.0...v0.6.0
[0.5.0]: https://github.com/marciopaiva/runic-ssh/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/marciopaiva/runic-ssh/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/marciopaiva/runic-ssh/compare/v0.2.1...v0.3.0
[0.2.1]: https://github.com/marciopaiva/runic-ssh/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/marciopaiva/runic-ssh/compare/v0.1.1...v0.2.0
[0.1.1]: https://github.com/marciopaiva/runic-ssh/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/marciopaiva/runic-ssh/releases/tag/v0.1.0
