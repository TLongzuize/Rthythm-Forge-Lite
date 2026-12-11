<div align="center">

<img src="https://raw.githubusercontent.com/TLongzuize/Rhythm-Forge/main/public/favicon.svg" width="88" alt="Rhythm Forge logo" />

# Rhythm Forge Lite Edition v0.5.0

### FORGE UNIVERSE

**Play four-lane rhythm charts and turn your own songs into a portable library.**

![Version 0.5.0](https://img.shields.io/badge/version-v0.5.0-7a5cff?style=flat-square)
![Status Alpha](https://img.shields.io/badge/status-Alpha-f59e0b?style=flat-square)
![Single HTML 7.66 MB](https://img.shields.io/badge/single%20HTML-7.66%20MB-0891b2?style=flat-square)
![License MIT](https://img.shields.io/badge/license-MIT-2563eb?style=flat-square)

[**Play Lite online**](https://rflite.vercel.app/) · [Alternate Lite domain](https://rthythm-forge-lite.vercel.app/) · [Lite on GitHub Pages](https://tlongzuize.github.io/Rthythm-Forge-Lite/) · [Play the full Winter Forge campaign](https://rf4k.vercel.app/)

[**Download Lite HTML**](https://raw.githubusercontent.com/TLongzuize/Rthythm-Forge-Lite/main/index.html) · [Main project](https://github.com/TLongzuize/Rhythm-Forge/tree/main) · [Changelog](https://github.com/TLongzuize/Rhythm-Forge/blob/main/CHANGELOG.md) · [Report an issue](https://github.com/TLongzuize/Rhythm-Forge/issues/new)

</div>

## Contents

| Play | Create | Keep or host |
|---|---|---|
| [About and editions](#about) | [Generate and edit charts](#generate-and-edit-charts) | [Transfer your library](#transfer-your-library) |
| [Start playing](#start-playing) | [Practice, scores and replays](#practice-scores-and-replays) | [Host or update Lite](#host-or-update-lite) |
| [Mobile and accessibility](#mobile-and-accessibility) | [Troubleshooting](#troubleshooting) | [Credits](#credits) |

## About

Rhythm Forge Lite is a four-lane rhythm game for playing charts and creating them from your own music. It includes the NEON CIRCUIT demo, three chart generators, an editor, practice tools, replays and the Content Pack Manager in one 7.66 MB HTML file. Play online or save the file for offline use. RF-USP backups let you move your library and progress between Lite, Web and Full.

**Project status: Alpha.**

### Choose an edition

| Edition | Included music | How to open |
|---|---|---|
| **Lite** | Original NEON CIRCUIT demo, your imported songs and any compatible packs you install | [Play on rflite.vercel.app](https://rflite.vercel.app/) |
| **Web** | Demo, imported songs and the Winter Forge campaign with media loaded as needed | [Play on rf4k.vercel.app](https://rf4k.vercel.app/) · [GitHub Pages](https://tlongzuize.github.io/Rhythm-Forge/) |
| **Full** | Complete Winter Forge campaign and its 23 recordings, plus the demo and imported songs | Open the Full HTML from disk |

The Lost Aurora campaign and Frost Warden are available in Web and Full. Lite retains seasonal progress in RF-USP backups for a later return to either edition. [Edition guide and benchmark](https://github.com/TLongzuize/Rhythm-Forge/blob/main/docs/development/V040_EDITIONS.md)

### Install optional content packs

Download a `.rfpack` from the v0.5.0 release and install it from **Song Select → Content Packs**. **Lunar Forge 2027 · Early Access** opens from **Events → Enter Lunar Forge** after installation. **First Signal** is a small sample pack. [v0.5.0 downloads and Lunar soundtrack credits](https://github.com/TLongzuize/Rhythm-Forge/releases/tag/v0.5.0)

## Start playing

1. Save the Lite `index.html` and open it in a browser. Use **Skip intro** to go straight to the menu.
2. Choose **Song Select → Quick demo** to play NEON CIRCUIT.
3. Press when the note reaches its receptor. For a hold note, press at the head, keep holding, and release at the tail.
4. Open the results screen to inspect accuracy, combo and timing. Use **Practice & setlists** to rehearse a section.

| Lane | Default key |
|:---:|:---:|
| 1 | `D` |
| 2 | `F` |
| 3 | `J` |
| 4 | `K` |

## Mobile and accessibility

Tap or hold the matching lane on a touchscreen. **Song Select → Options → Screen orientation** lets you choose Automatic, Portrait or Landscape. Automatic follows the device. Explicit orientation requires browser support. If a touch browser refuses the lock, play continues in the page.

Use **Settings** to change key bindings, timing offset, scroll speed, lane colors, note and receptor sizes, HUD scale and motion. Mobile layout and rotation were tested with browser emulation. Physical-device coverage is tracked in the main repo. [Verification and device coverage](https://github.com/TLongzuize/Rhythm-Forge/blob/main/docs/development/V040_RELEASE_GATES.md)

## Generate and edit charts

Open **Generator**, choose a local audio file, select an engine and generate a chart set. Each engine offers Easy, Normal, Hard and Expert.

| Engine | Use |
|---|---|
| V1 | Original generator |
| **V2** | Default for regular chart generation |
| V3 | Experimental engine for comparing timing and patterns |

Open a chart in **Edit** to add, move or remove notes, adjust holds, use grid snapping and validate the result. You can import or export chart JSON separately. Chart JSON stores the chart data only. Use an RF-USP backup with media to carry the recording too.

## Practice, scores and replays

- **Practice & setlists** offers drills, adaptive retries and custom sets. The game can also loop the selected section of a song.
- **Autoplay** demonstrates the chart. **Autoplay like human** can approximate a target accuracy.
- **Local rank** lists saved results for a song. When a replay is saved and the original audio is available, a result can be replayed.
- **Performance analysis** shows timing spread, early or late bias and consistency. Eligible completed plays can earn Rhythm Points and progress. Share Performance exports a PNG.

## Transfer your library

Your library and local profiles live in storage for the current browser and site. A hosted Lite site and a locally opened copy can have separate libraries.

1. Open **Save Manager** in the source copy and export an **RF-USP** backup.
2. Include media if the destination should receive your imported recordings. Use an encrypted backup if you want password protection.
3. Open the destination copy, import the backup and review the merge before applying it.
4. Check the library and progress before discarding your original backup.

Smart Merge previews incoming changes. Time Machine can restore a local checkpoint. Imported audio is analyzed on your device. [RF-USP format and compatibility](https://github.com/TLongzuize/Rhythm-Forge/blob/main/docs/development/RF_USP_1_0.md)

Install compatible content packs separately on the destination. The account save carries progress and references to pack content.

## Host or update Lite

This repo distributes the generated `index.html`. Game changes belong in the main project. From its root, run:

```sh
npm run release:local
```

Copy `artifacts/v0.5.0/Lite-Web/index.html` here. For a published version, use the corresponding Lite HTML from the official release and verify its SHA-256 against `qualification-sha256.json`. To host Lite elsewhere, serve the folder containing that entry point with any static HTTPS host. To use Lite offline, save the HTML file and open that copy in a browser. [Official v0.5.0 release](https://github.com/TLongzuize/Rhythm-Forge/releases/tag/v0.5.0)

## Troubleshooting

| Symptom | What to check |
|---|---|
| Audio starts silent | Tap or click once to let the browser start playback. |
| Hits feel consistently early or late | Check the timing offset or run calibration in Settings. |
| The phone stays in one orientation | Set the game to Automatic and check the phone’s rotation lock. |
| A song is missing on another site or device | Import an RF-USP backup with media from the original browser. |
| A song will not import | Check whether the browser plays that codec and has enough local storage. |

## Credits

- **Project and code** — TLongzuize. [MIT license](LICENSE)
- **Gameplay and interface inspiration** — osu!mania and osu!lazer.
- **NEON CIRCUIT** — original synthesized demo created for Rhythm Forge.
- **Bundled fonts** — Nunito by the Nunito Project Authors and Orbitron by the Orbitron Project Authors, both under the SIL Open Font License 1.1. [Nunito license](https://github.com/TLongzuize/Rhythm-Forge/blob/main/public/fonts/nunito-OFL.txt) · [Orbitron license](https://github.com/TLongzuize/Rhythm-Forge/blob/main/public/fonts/orbitron-OFL.txt)
- **Winter Forge soundtrack and artwork credits for Web and Full** are listed in the main repository. [Full credits](https://github.com/TLongzuize/Rhythm-Forge/tree/main#credits)

## License

The game code is released under the [MIT License](LICENSE). Bundled fonts retain their listed licenses.
