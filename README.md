# spotGO

Followspot tracking documentation with EOS integration, by Davis Entertainment, LLC.
Based on the FileMaker solution by Cory Pattak.

spotGO runs in a web browser with no installs. Show files (`.spotgo`) live wherever you keep them,
so every show picks up app updates automatically.

## Made for Spot On users

spotGO is an unofficial evolution of Spot On, the FileMaker followspot solution by Cory Pattak. It keeps Spot On's
sheets, terms and workflow, so there is nothing to relearn:

- **Bring shows straight in.** Drag a Spot On FileMaker file (`.fmp12`), or its Merge, Excel or `.csv` exports, onto the app
  and the show opens with its setup, characters, tracking, scenes and logo.
- **Send them back.** Export writes Merge files that Spot On's Import Records lines up by field name.
- **Familiar paperwork.** The Classic print layouts follow the Spot On sheets.

## Download

Get **[spotGO.zip](dist/spotGO.zip)** and unzip it. Inside:

| File | What it does |
| --- | --- |
| `spotGO.html` | The app. Open it in Chrome or Edge. |
| `Start spotGO (Mac).command` | Double-click to follow Eos live (Mac). |
| `Start spotGO (Windows).bat` | Double-click to follow Eos live (Windows). |
| `eos-bridge.js` | The helper the Start files run. Keep it in the same folder. |
| `READ ME FIRST.txt` | Setup steps, including the Eos OSC settings. |

Following Eos live needs [Node.js](https://nodejs.org) installed once.

## Desktop app (Mac and Windows)

The desktop app is the same spotGO in its own window, with the Eos helper built in:
no Node.js, no Terminal window. Show files get their own icon and open with a double-click.
Get it from [Releases](https://github.com/jeffadavis/spotGO/releases/latest):

| Download | For |
| --- | --- |
| `spotGO-<version>-mac.dmg` | macOS 13 Ventura or later (Intel and Apple Silicon) |
| `spotGO-<version>-windows-setup.exe` | Windows 10 or later |

**Older Macs (OS X 10.11 El Capitan to macOS 10.14 Mojave).** The current desktop app needs macOS 10.15 or later. The last version for older Macs is [desktop 1.0.5](https://github.com/jeffadavis/spotGO/releases/tag/desktop-v1.0.5) (`spotGO-1.0.5-mac-10.11-and-later.zip`). It is no longer updated as an app, but the show editor inside still updates itself each time it opens online.

- **Same files everywhere.** The desktop app and the browser read and write the same `.spotgo` files.
  On an iPad, use the browser version and File › Open.
- **Updates.** Each time the app opens online it checks GitHub, the same as `spotGO.html` in a
  browser, and downloads a newer show editor and Eos helper. It uses its own certificates, so this
  works on old macOS too. A version that fails to start is set aside and the previous one runs. When a new version of the desktop
  app itself comes out (rare), it shows a message with a Download button.
- **First launch.** The Mac app is signed and notarized by Apple, so macOS may only ask you to confirm that you want to open an app
  downloaded from the internet. The Windows installer is signed too, but on a new release SmartScreen can still ask: choose
  More info > Run anyway.
- **Operator screens.** Help > Operator Screen Addresses lists the addresses to open on phones and iPads.

## Features

- Cue sheet with tracking for character, color, size and intensity per spot
- Display options (per device): light or dark, tracking highlights, and spot order left to right or right to left.
  Drag the edge of a spot heading to widen that column; double-click the edge to reset it
- Command line for fast cue entry with Eos keyboard habits (`A 75 I 3 W nell L DSR`). Press `~` to turn it on,
  `?` for the keys. As you type, each key reads as its full name (A reads Level, I Time, Q Cue). Leave the action off and it is
  worked out from what changed (pick up, fade out, bump, swap, iris)
- Scenes and songs: tick Song or Act break on a scene in Show setup to color its heading differently on the cue sheet and
  printed sheets. These come in from, and go back to, Spot On's SceneList file. Jump to scene scrolls the cue sheet to a scene's first cue
- Eos import from ASCII (USITT) or CSV exports, with palette names and color swatches
- Gel swatches: type a gel number in a spot's color frames, perm color or the Colors table (`R02`, `r2`, `L201`) and the swatch
  will attempt to be autofilled with an estimated color. Change it to anything you like, give it your own name under Description,
  and reorder the Colors table with the up and down arrows
- FileMaker Spot On import and export: open a show straight from its setup, characters and tracking FileMaker files
  (`.fmp12`), plus its SceneList file, or from File › Export Records exports (Merge `.mer`, Excel, or `.csv`). Export writes four Merge files
  that FileMaker's Import Records lines up by field name
- spotGO and Classic print layouts on letter paper (portrait per spot, landscape master), with the show graphic (logo) from Show setup
  at the top. It comes in from Spot On's Logo Small field, and export saves it as a picture file to insert back into FileMaker
- Live Eos follow over OSC (TCP, SLIP) with cue highlight, and Compare cues with Eos (Tools, or the Eos pill): adds the console's new cues, corrects labels, deletes cues deleted on the console, and flags those with spot cards so they can be moved first. Cues recorded or deleted on the console are picked up as they happen, from the console's own change notices (no polling; Eos menu › Pick up cues recorded or deleted on the console)
- Show setup (File › Show setup, or click the show name) opens over the cue sheet: production, followspots, characters, color frames, beam sizes,
  scenes and songs, and actions, with edits showing on the cue sheet behind it
- Tools menu, next to File: Delete empty cue rows (asks first, and Undo brings them back), Eos sync and Eos sync setup. Tools are off in Show mode
- Eos sync, in two screens. Tools › Eos sync setup: each spot's Eos channel, cue list and cue part, every character, color and iris
  size mapped to a palette, and optional part labels from a template (by default `<spot> | <action> | <who> | <where> | <size>`). Tools › Eos sync:
  push one spot, one cue or every cue after a preview (also from Tools and by right-clicking a cue or spot cell, with part labels
  for one part, one cue or every cue). A push sends everything typed on each card, even a value that matches what tracks
  in, so Eos records it as typing it in Blind would; tracked values are not sent. Compare as we run reads each spot channel's live intensity on each Go and while in the cue,
  flags differences on the cue sheet, and can fill blank levels (and add missing cues) from the console. Palettes are not compared:
  Eos reports the numbers on stage, not which palette they came from
- Operator screens for iPad and iPhone served by the helper on the show network
- Show/Edit switch in the status bar (Cmd+E / Ctrl+E): Show locks the sheet while Follow Eos and Compare as we run keep going.
  The host can lock every other computer to Show
- Shared editing: other computers open the host's address, view the show live, and can switch to Edit
  (optionally behind an edit PIN). The helper keeps the master copy and passes changes to everyone.

## Updates

See [what's new](CHANGELOG.md) in each version. Every release is also listed under
[Releases](https://github.com/jeffadavis/spotGO/releases).

`spotGO.html` carries a full copy of the app and checks this repository for a newer version
each time it opens online. The helper does the same when started. Offline, both run the newest
version they already have. Updates never modify show files.

spotGO used to be called spotONgo. Show files saved as `.spoton` still open: save once
and spotGO writes a `.spotgo` copy next to it.

© Davis Entertainment, LLC
