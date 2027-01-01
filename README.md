<p align="center"><a href="https://dispatch911.vercel.app"><img src=".github/banner.jpg" alt="DISPATCH 911: A 911 emergency dispatch simulator. Answer calls and send police, fire and ambulance crews across a 3D city." width="100%"></a></p>

<p align="center"><b>A free desktop game for Windows and macOS by <a href="https://boseitstudio.vercel.app">Boseit Studio</a>.</b> It is not a browser game.</p>
<p align="center"><a href="https://dispatch911.vercel.app"><b>Website</b></a> · <a href="https://dispatch911.vercel.app/download"><b>Download</b></a> · <a href="https://boseit.itch.io/dispatch-911"><b>itch.io</b></a> · <a href="https://www.youtube.com/watch?v=0twtew_1x48"><b>Trailer</b></a> · <a href="https://github.com/boseit-dev/boseit-builds/releases?q=dispatch-911"><b>All releases</b></a></p>

> [!NOTE]
> This is the public showcase for DISPATCH 911. The game is free to play but it is not open source: the source code is private, and this repository holds no game code. Downloads come from [boseit-builds](https://github.com/boseit-dev/boseit-builds).

## Download

Latest version: **<!-- sync:version:dispatch-911 -->1.2.4<!-- /sync -->**, released <!-- sync:date:dispatch-911 -->1 January 2027<!-- /sync -->.

<!-- sync:downloads:dispatch-911 -->
| Build | Download | Size |
|---|---|---|
| Windows installer (64-bit) | [DISPATCH911-1.2.4-windows-x64-setup.exe](https://github.com/boseit-dev/boseit-builds/releases/download/dispatch-911-1.2.4/DISPATCH911-1.2.4-windows-x64-setup.exe) | 184 MB |
| macOS, Apple silicon | [DISPATCH911-1.2.4-macos-arm64.dmg](https://github.com/boseit-dev/boseit-builds/releases/download/dispatch-911-1.2.4/DISPATCH911-1.2.4-macos-arm64.dmg) | 201 MB |
<!-- /sync -->

Installed copies update themselves. Installing steps are [below](#installing).

<details><summary>SHA-256 checksums</summary>

<!-- sync:checksums:dispatch-911 -->
| File | SHA-256 |
|---|---|
| `DISPATCH911-1.2.4-windows-x64-setup.exe` | `c67e7c933d6a37dfea39bb6f65e45436871b70f8b720e5ae367a28eb272d89a9` |
| `DISPATCH911-1.2.4-macos-arm64.dmg` | `130b07839040c3b6dc336faab47441929ad35d72dfc4add0ce64950a8d52e5af` |
<!-- /sync -->

To check a download on a Mac, run `shasum -a 256` followed by the file name in Terminal. On Windows, run `certutil -hashfile` followed by the file name and `SHA256` in Command Prompt. The result should match the table.
</details>

## Trailer

<a href="https://www.youtube.com/watch?v=0twtew_1x48"><img src="https://img.youtube.com/vi/0twtew_1x48/maxresdefault.jpg" alt="DISPATCH 911 official trailer on YouTube" width="100%"></a>

## Screenshots

<img src="screenshots/01-fire-engines-at-central-highrise-fire.jpg" alt="DISPATCH 911: fire engines at central highrise fire" width="49%"> <img src="screenshots/02-live-call-house-fire-caller.jpg" alt="DISPATCH 911: live call house fire caller" width="49%"> <img src="screenshots/03-dispatch-recommended-units-house-fire.jpg" alt="DISPATCH 911: dispatch recommended units house fire" width="49%"> <img src="screenshots/04-harbourside-district-map-hospital-and-cranes.jpg" alt="DISPATCH 911: harbourside district map hospital and cranes" width="49%"> <img src="screenshots/05-ambulance-and-police-car-on-scene-central.jpg" alt="DISPATCH 911: ambulance and police car on scene central" width="49%"> <img src="screenshots/06-industrial-explosion-ironworks-units-en-route.jpg" alt="DISPATCH 911: industrial explosion ironworks units en route" width="49%">

<img src="screenshots/dispatch-911-gameplay-1.gif" alt="DISPATCH 911 gameplay clip 1" width="49%"> <img src="screenshots/dispatch-911-gameplay-2.gif" alt="DISPATCH 911 gameplay clip 2" width="49%">

**DISPATCH 911** is a free downloadable desktop game for Windows and macOS by Boseit Studio. It is not a browser game.

Answer 911 calls in a made-up city, work out what is really going on, and send the right police, fire and ambulance crews. Every minute you take, the incident gets worse. Start as a Trainee Dispatcher and work up to Citywide Emergency Commissioner. Everything in the game is fiction.

## Features
- 113 incident types across 17 emergency and city departments
- Question callers and talk them through CPR, bleeding control and fire escapes
- 82 vehicles with working lights and sirens, driving real roads through live traffic
- A 3D metro city with downtown, a harbour, an airport, industry and countryside
- Day and night, and weather that changes how calls play out
- Career mode with 8 ranks, plus sandbox, endless shifts, timed challenges, scenarios and custom cities
- LAN co-op for up to four dispatchers with a shared call queue
- Pop-out panels for a second monitor, Low to Ultra graphics presets, rebindable keys and mod support

## Multiplayer

DISPATCH 911 is a single-player game with LAN co-op. Up to four dispatchers can share one city on the same local network, with a shared call queue and team chat. LAN co-op sends your dispatcher name, chat and game actions only to the other players on your network, and nothing goes through Boseit servers. There is no online multiplayer.

## Platforms and system requirements
- **Windows:** Windows 10 or 11, 64-bit (x64), with a WebGL 2 capable GPU and up-to-date drivers.
- **macOS:** macOS 13 Ventura or later, **Apple silicon only** (M1 or newer). Intel Macs aren't supported.
- **Older Macs:** on macOS 12, use [version 1.2.3](https://github.com/boseit-dev/boseit-builds/releases/tag/dispatch-911-1.2.3). It has the same game, and it's the last version for older Macs.
- **Storage:** about 400 MB free.
- **Internet:** not needed to play. It is used for cloud saves, signing in and bug reports.
- Linux and phones aren't supported.

## Controls
- Answer next call: Space. Dispatch recommended units: R. Create incident from call: Enter
- Pause or resume: P. Game speed: 1, 2 and 3
- Cameras: F1 overview, F2 tactical, F3 street, F4 top-down. Full-screen map: M
- Panels: U units, J personnel, B stations, H hospitals, G finance, T radio
- Cycle incidents: Tab. Follow selected unit: F. Recall selected unit: Backspace
- Quick save: F5. Quick load: F9

These are the defaults, and every key can be rebound in Settings. Gamepad support isn't listed on the official site.

## Accessibility
- Every key can be rebound in Settings.
- You can pause with P and set the game speed with 1, 2 and 3.
- Graphics presets run from Low to Ultra.
- Pop-out panels let you move parts of the interface to a second monitor.

## Installing

DISPATCH 911 isn't code-signed or notarised, so Windows SmartScreen and macOS each show a warning the first time you open it. That means the file has no publisher certificate, not that a problem was found. You only need to approve it once.

### Mac
- Open the .dmg and drag DISPATCH 911 into Applications. With the .zip, double-click it and move the app to Applications.
- The first time, right-click (or Control-click) the app and choose Open, then Open again.
- If macOS still blocks it, go to System Settings, then Privacy & Security, and click Open Anyway.

### Windows
- Run the installer and follow the steps. With the .zip, extract it anywhere and run DISPATCH911.exe.
- If SmartScreen shows "Windows protected your PC", click More info, then Run anyway.

## Content warnings

The game is about emergency calls, including medical emergencies, fires and crashes. It states that everything in the game is fiction, that it is not training for real emergency work, and that in a real emergency you should call your local emergency number.

## FAQ

### Is it free?

Yes. There are no ads and nothing to buy.

### Is it a browser game?

No. It is a downloadable desktop game for Windows and Apple silicon Macs. There is no Linux, phone or console version.

### Why does my Mac or PC warn me?

The Windows files are not code-signed and the Mac app is ad-hoc signed only, not notarised. On Mac, right-click the app, choose Open, then Open again, or use System Settings → Privacy & Security → Open Anyway. On Windows, click More info, then Run anyway. You only need to do this once.

### Do I need an account or internet?

No. The whole game works offline. A free Boseit account adds cloud saves, so your career, settings and achievements follow you between computers.

### Does it update itself?

Versions 1.2.0 and newer update themselves. The game offers the new version on its next start, or you can use Check for updates in Settings.

### Where are my saves?

In the game's own data folder on your computer, and in the cloud too if you are signed in. Deleting the game does not delete them.

### How do I earn money in the game?

The city pays you for every real incident you resolve. Higher priority and better handling pay more. Pranks and non-emergencies pay nothing.

## Free Boseit account

The game works fully offline. A free Boseit account adds cloud saves, so your career, settings and achievements follow you between computers.

## Support and bug reports

In the game, open the pause menu and choose Report a bug. This attaches your game version. You can also use the [DISPATCH 911 support page](https://dispatch911.vercel.app/support) or the [Boseit Studio support page](https://boseitstudio.vercel.app/support). To delete your Boseit account, see [account deletion](https://dispatch911.vercel.app/account-deletion).

## Credits and licences

DISPATCH 911 is made by Boseit Studio (Aarush). Many of the 3D vehicle models are based on free models by other artists, used under Creative Commons Attribution licences (CC BY 4.0 and CC BY 3.0) and modified for the game. The full list of works, authors and licences is in the game under Credits. The game also uses open-source software including Electron, React, Three.js and supabase-js. See the [software information page](https://dispatch911.vercel.app/software).

## Privacy

Without an account, your saves, settings and achievements stay on your computer. With a Boseit account, the game stores your email, username, display name, optional picture, cloud saves, settings and achievements. Bug reports include what you write and basic system details. Nothing is sold. Read the [DISPATCH 911 privacy policy](https://dispatch911.vercel.app/privacy) and [terms](https://dispatch911.vercel.app/terms).

## Version history

<!-- sync:history:dispatch-911 -->
| Version | Released | Release notes |
|---|---|---|
| 1.2.4 | 1 January 2027 | [What's new in 1.2.4](https://github.com/boseit-dev/boseit-builds/releases/tag/dispatch-911-1.2.4) |
| 1.2.3 | 1 January 2027 | [What's new in 1.2.3](https://github.com/boseit-dev/boseit-builds/releases/tag/dispatch-911-1.2.3) |
| 1.2.2 | 7 December 2026 | [What's new in 1.2.2](https://github.com/boseit-dev/boseit-builds/releases/tag/dispatch-911-1.2.2) |
| 1.2.1 | 6 December 2026 | [What's new in 1.2.1](https://github.com/boseit-dev/boseit-builds/releases/tag/dispatch-911-1.2.1) |
| 1.2.0 | 23 November 2026 | [What's new in 1.2.0](https://github.com/boseit-dev/boseit-builds/releases/tag/dispatch-911-1.2.0) |
| 1.1.0 | 22 November 2026 | [What's new in 1.1.0](https://github.com/boseit-dev/boseit-builds/releases/tag/dispatch-911-1.1.0) |
| 1.0.0 | 28 October 2026 | [What's new in 1.0.0](https://github.com/boseit-dev/boseit-builds/releases/tag/dispatch-911-1.0.0) |
<!-- /sync -->

Every release, with full notes and checksums, is on the [releases page](https://github.com/boseit-dev/boseit-builds/releases?q=dispatch-911).

## Security

Please report security problems privately, as described in the [security policy](https://github.com/boseit-dev/dispatch-911-game/security/policy). Don't post them in a public issue.

---

DISPATCH 911 © Boseit Studio. All rights reserved. Screenshots and clips are from the real game.
