# Rhythm Forge Lite Edition v0.4.0

**WINTER FORGE 2026**

The official Lite Edition includes the four-lane rhythm game, local demo audio, chart generator V1/V2/V3, chart editor, practice, replays and RF-USP saves. The site consists of one self-contained index.html, approximately 7.19 MB.

## Play

Open index.html in a browser. Choose Song Select → Quick demo, or open Generator and import your own song. On a phone, Song Select → Options → Screen orientation controls rotation during play. Automatic follows the device. Explicit orientation depends on browser support.

## Transfer a library

Export an RF-USP backup from Save Manager before changing devices or switching between this site and the Full edition. Include media to transfer the recordings. Import the backup in the destination browser and review the merge. Lite preserves previously earned Winter progress. The campaign, its 23 recordings and Frost Warden are available in Web and Full.

## Maintain the site

The [main repository](https://github.com/TLongzuize/Rhythm-Forge) owns the source, issue tracker, release notes and build instructions. Run `npm run release:local` there and copy the generated `artifacts/v0.4.0/Lite-Web/index.html` here. Serve this directory as a static website. Opening the HTML locally also works offline.
