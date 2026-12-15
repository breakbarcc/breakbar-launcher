# Changelog

All notable changes to Breakbar Launcher. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), the version numbers follow
[Semantic Versioning](https://semver.org/) (see [CONTRIBUTING.md](CONTRIBUTING.md#versioning)).

Everything before 0.2.0 is in the git history and in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## [0.14.1] - 2026-12-15

### Changed

- Updated the `serde_json` library to 1.0.157, which fixes three security advisories
  (RUSTSEC-2026-0649, -0650 and -0659: a stack overflow on deeply nested input and two
  deserialization flaws). Breakbar only reaches it through Slint's build tooling and does not parse
  JSON from untrusted sources with it. Also moved `serde` and `pin-project-lite` to releases that
  are no longer yanked. No change in behavior.

## [0.14.0] - 2026-12-01

### Added

- A Nexus section in Settings, off by default. With it turned on, Breakbar installs
  [Nexus](https://raidcore.gg/gw2/nexus), the addon loader for Guild Wars 2 (`d3d11.dll` in the game
  folder), and can remove it again after a confirmation. If another `d3d11.dll` is already there
  (ArcDPS, for example), it is moved to `d3d11_chainload.dll` first, but only after you confirm. The
  download is checked against the SHA-256 that GitHub publishes for it.
- Breakbar checks for a new Nexus release (can be turned off) and shows a banner with an "Update"
  button. Nothing is updated without your click, and not while a game client is running.
- A "Reffect" button in the Nexus section that installs the Reffect addon into Nexus's addons
  folder. Nexus keeps it up to date itself afterward.
- Buttons now show a spinner while their action runs, which the Nexus install uses.

### Fixed

- The settings page had no space below its last section.

### Changed

- Updated the `url` library to 2.5.9, which fixes a stack overflow on specially crafted `blob:` URLs
  (RUSTSEC-2026-0592). Breakbar only reaches it through Slint.

## [0.13.0] - 2026-10-02

### Added

- A "Configure graphics & sound" action in each account's menu. Guild Wars 2 keeps these settings
  per account, but a normal start can't save them, so they were lost or ended up with the wrong
  account. This starts the account on its own (no other client may run), keeps its settings
  folder linked for the whole session, and saves everything once you close the game. Set up each
  account once this way; normal starts then use its settings.
- An "Update Guild Wars 2 now" button in Settings that starts the game directly to download a
  pending update, for a hotfix the online check can't tell apart from no update at all.

### Fixed

- A "Start now" that downloads nothing (the game is already up to date) now clears the "update
  available" banner instead of leaving it, with a misleading "no update installed" warning, until
  the next real patch. Build ids also change for server-only updates, so the banner can still
  appear for those; starting the game once clears it.
- Starting an account that shows "Login required" no longer minimizes Breakbar to the tray (or
  closes it) afterward, since that account has to be started again right away.

## [0.12.0] - 2026-09-30

### Added

- A "Delete all data" button in Settings: since there is no installer, there is no uninstaller
  either, so this removes everything Breakbar ever put on disk or in the registry - every
  account's saved login, the settings, the link to your Guild Wars 2 folder, its Steam link,
  desktop shortcuts and the start-with-Windows entry - and then closes Breakbar.
- A "Start Discord automatically" setting: starts Discord once the first account of a session
  launches, unless it's already running. Off by default; turning it on looks for Discord through
  its installation registry entry, or asks you to pick its `.exe` by hand if that fails. Breakbar
  never closes Discord again - that's up to you.
- A "Report a problem" link in the About section of Settings, next to the existing website and
  license links, opening a pre-filled GitHub bug report.

### Changed

- The instance switcher's default position and opacity, for anyone who hasn't dragged or adjusted
  it yet, now match the values that testing settled on (75% opacity) instead of the previous
  placeholder defaults.
- The "not an official product" disclaimer in Settings' About section now also notes that some
  content in the program was created with AI assistance.

### Fixed

- "Check for game updates online" and its help text had no German translation; the help text also
  still said the check runs "every few minutes" after it had already been slowed down to once an
  hour.

## [0.11.1] - 2026-09-30

### Changed

- The online update check now runs every hour instead of every 15 minutes, and the first check
  after startup runs after 3 seconds instead of 30.

### Fixed

- "Start now" now reliably notices that the update actually finished before closing the client: it
  no longer closes the client before it started patching, no longer gives up on closing it for good
  after the client restarts itself partway through, and Breakbar's own "game was updated" banner no
  longer appears while a patch is still downloading.
- A desktop shortcut (or `breakbar-launcher --launch`) used while Breakbar is already open now
  starts the account in the already-open window instead of an invisible second process the window
  never learns about.
- The selected account's highlight border was cut off at the top of the list.

## [0.11.0] - 2026-09-30

### Added

- The "a Guild Wars 2 update is available" banner has a "Start now" button: it starts the game
  directly (no account, the same as starting it outside Breakbar) so it can download the patch,
  then closes the client on its own once `Gw2.dat` has stopped changing for a few seconds (asked
  nicely first, then closed by force if it doesn't react), instead of leaving it open at the login
  screen for you to close by hand. Refused while another client is running, since patching needs
  exclusive access to the game archive, just like setting up a login does.

## [0.10.0] - 2026-09-29

### Added

- Online patch detection: every 15 minutes, Breakbar asks ArenaNet's public build API whether a
  new Guild Wars 2 update exists that the local client hasn't downloaded yet, and shows a banner
  for it (starting the game directly downloads the patch; Breakbar itself can't). Can be turned off
  in the settings ("Check for game updates online"), on by default.

## [0.9.1] - 2026-09-26

### Changed

- The link in the About section opens the Breakbar Launcher website, https://launcher.breakbar.cc/.
- The window no longer waits for the disk: settings are written by a background thread (changes
  that come in meanwhile are merged, and a failed write still shows a message), and deleting an
  account removes its profile folder in the background. A deleted account's folder that could not be
  removed before Breakbar ended is removed at the next start.
- A row of the account list is updated on its own instead of rebuilding the whole list on every
  change, which avoids flicker and keeps hover states.
- The instance switcher stops checking the account list and the foreground window while it is
  hidden. An idle Breakbar in the tray now wakes up only for the login check every 5 seconds.

### Fixed

- The temp folders of the accounts (`%LOCALAPPDATA%\Breakbar\profiles\<id>\Temp`), which only grew
  before, are cleaned at start: entries that were not touched for 14 days are removed (accounts that
  are running are skipped).

## [0.9.0] - 2026-09-26

### Added

- A log file, `%LOCALAPPDATA%\Breakbar\breakbar.log`, for problems that had no place to show up:
  failed starts (also from shortcuts), a launch lock that couldn't be taken, and the profile folder
  being pointed back after an unfinished start. It keeps at most about 512 KB (the current file and
  one `.old`) and never holds logins.

### Changed

- Internal clean-up only, nothing you can see: the window code is split into modules, the code
  passes Clippy's stricter `pedantic` checks, and outdated comments were brought up to date.

## [0.8.1] - 2026-09-26

### Fixed

- Setting up Steam accounts no longer runs `cmd` to create the link to the installation, so a game
  folder with `&` or `%` in its path can't be misread as a command.
- If Breakbar crashed or was killed while starting an account, `%APPDATA%\Guild Wars 2` stayed
  pointed at that account, and a game started outside Breakbar would have used its login. Breakbar
  now points it back at the shared profile the next time it starts.
- Closing Guild Wars 2's single-instance mutex no longer gives up when one of the game's other
  mutexes has a name that can't be read; it keeps looking for the right one.
- Internal: the buffers read from Windows' handle tables are properly aligned.

## [0.8.0] - 2026-09-25

### Added

- Game update detection: an account whose `Local.dat` is older than the installed game (its
  `Gw2.dat`) shows "Login required", and its start is a setup launch, which refreshes the login
  (a start with `-shareArchive` can't). A banner above the list, "The game was updated", names the
  affected accounts, and "Set up one after another" refreshes them one by one: the first starts at
  once, each further one is offered after the previous finished. The check runs locally every
  5 seconds, no network.

## [0.7.1] - 2026-09-25

### Fixed

- Fine tuning of the account row: the status icon sits a little lower next to its label, and the
  companion icon is 20 px and level with the action button.

## [0.7.0] - 2026-09-25

### Added

- The official "Made with Slint" badge in the About section (replacing the text placeholder), in a
  variant for each theme; a click opens slint.dev.

## [0.6.5] - 2026-09-25

### Fixed

- The status icon in the account rows sat about a pixel above the letters of its label (the text
  line has room for descenders below the letters); it is moved down to be level with them.

## [0.6.4] - 2026-09-25

### Fixed

- In the account list the grip, the checkbox, the companion icon and the status icon (ring, dot,
  key, ...) sat at the top of their row instead of being centered; the status icon is now level with
  the text behind it.

### Changed

- The companion apps are marked with the Blish HUD icon (dimmed, with an accent dot while they are
  running) instead of the generic layers icon.

## [0.6.3] - 2026-09-25

### Fixed

- The instance switcher was still see-through at 100 % opacity: its background was translucent by
  itself, on top of the opacity setting. The background is now opaque, so the setting alone decides
  (100 % is solid, the default of 58 % looks as designed).

## [0.6.2] - 2026-09-25

### Changed

- The instance switcher's position is only written to `config.toml` once the drag is over (the
  position stays the same for two updates in a row) instead of on every change while it is dragged.

## [0.6.1] - 2026-09-25

### Fixed

- The instance switcher could be unreachable after a restart: its position was saved while it was
  hidden, as the parked position (-32000, -32000) that Windows reports for a hidden window. Such a
  position is no longer saved, and a saved position that is not on any monitor is ignored.

## [0.6.0] - 2026-09-25

### Added

- Settings for the instance switcher: show it or not, only while a client is running, lock its
  position and its opacity at rest (30 to 100 percent, fully opaque under the pointer).

## [0.5.0] - 2026-09-25

### Added

- A language setting (System, English, Deutsch) in the settings. System follows the Windows display
  language, as before; the choice is applied at once and stored in `config.toml`.

## [0.4.0] - 2026-09-25

### Changed

- The application is called "Breakbar Launcher" everywhere: the program is now
  `breakbar-launcher.exe` (was `breakbar.exe`) and the crate `breakbar-launcher`, the file properties
  and the command line help use the full name. "breakbar" stays the name of the organization.
  Autostart entries and desktop shortcuts that point to `breakbar.exe` have to be created again.

## [0.3.0] - 2026-09-25

### Added

- Version information in `breakbar.exe` (file properties, task manager): file and product version,
  description, company and copyright.

## [0.2.0] - 2026-09-25

### Added

- The version number, shown in the new "About" section of the settings (with website and license
  links, the "Made with Slint" note and the trademark notice).
