<p align="center">
  <img src="docs/icon.png" width="72" alt="Tap handle icon">
</p>

<h1 align="center">Tap Sticker Sheet Generator</h1>

<p align="center">
  Turn a brewery's tap handle sticker file into a print-ready sheet PDF for Tagify and a matching cut file for Cricut.<br>
  <a href="https://jchestnut.github.io/tap-sticker-generator/"><strong>Open the generator →</strong></a>
</p>

---

![The generator with a sticker loaded](docs/02-overview.png)

## What it does

- **Reads supplier PDFs.** It finds the die line in the PDF, so the sticker comes out at the exact size the brewery designed, with no CorelDRAW editing.
- **Fills a sheet.** It tiles as many stickers as fit on the page, nesting and rotating them when that fits more.
- **Adds Cricut Print Then Cut marks.** These are the black corner marks the Cricut scans, placed the way Design Space places them.
- **Makes the two files you need:**
  - **Sheet PDF for Tagify**, already named `Tap Stickers@Tap Stickers@Fixed@.pdf`
  - **Cut lines SVG for Cricut**, at the exact size of the sticker area
- **Keeps everything private.** It runs entirely in your browser. Your files never leave your computer.

## Quick start

1. Open **[jchestnut.github.io/tap-sticker-generator](https://jchestnut.github.io/tap-sticker-generator/)**.
2. Drag the supplier's PDF onto the sticker preview, or click the preview to choose a file.
3. Check the **Cut size** in the Sticker box. It comes from the die line.
4. Click **Download sheet PDF** and upload it to Tagify.
5. Click **Download cut lines SVG** and upload it to Cricut Design Space.

Want to try it first? Download a sample from the [`samples`](samples) folder.

---

## Step by step

### 1. Add your sticker files

![Empty page: drop files on the preview](docs/01-empty.png)

Drop files on the checkered preview, or click it to choose them. To add more later, use **+ Add files** in the Stickers list.

| File type | What happens |
| --- | --- |
| **Supplier PDF** (best) | The die line is found automatically and gives the exact size. Die and trim lines are painted out so they don't print, and the supplier's own bleed is used. |
| **PNG or WebP** with a transparent background | The cut line is traced around the artwork and bleed is added. Set the height yourself. |
| **JPG with bleed already in it** | Put the finished size in the file name, for example `Hush_2.25x2.25.jpg`. It's cut as a rectangle of that size. |

### 2. Check the sticker

<img src="docs/03-sticker-panel.png" width="380" alt="Sticker settings">

- **Cut line:** the die line the generator found. When a file has two lines, an inner cut line and an outer bleed guide (common in Firestone files), the inner one is picked. You can switch it here.
- **Cut size:** the exact finished width × height.
- **Brand preset:** saved sizes for each brewery. Picking one checks that a new file matches the size you saved before.
- **Height:** comes from the die line. Changing it scales the sticker.

In the preview, the pink line is the cut line. Tick **Original** to compare with the uploaded file, and use **Checker / White / Dark** to change the background.

### 3. Set up the sheet

<img src="docs/04-sheet-panel.png" width="380" alt="Sheet settings">

The defaults are set up for our tap sticker workflow:

| Setting | Default | Notes |
| --- | --- | --- |
| Paper | Tabloid (11 × 17 in) | TMS-MCD-8511, Letter and A4 are also available |
| Rotation | 180° only | Stickers can flip upside down to fit more |
| Margin / Gap | 0.17 in / 0 | Space inside the edge and between stickers |
| Cricut Print Then Cut marks | On | Sticker area 9.173 × 15.173 in |
| Area corner marks in the cut SVG | On | Two small L marks so Design Space keeps the exact size |

Hover over any **ⓘ** icon for a short explanation:

<img src="docs/10-info-tip.png" width="460" alt="Info tooltip">

### 4. Download

![Download buttons](docs/06-downloads.png)

- **Download sheet PDF (for Tagify):** the full page with Print Then Cut marks, named `Tap Stickers@Tap Stickers@Fixed@.pdf`.
- **Download cut lines SVG (for Cricut):** the cut paths for the sticker area, with the corner marks on their own `page-outline` layer.
- **More downloads:** print directly, sheet PNG, print + cut SVG, and single-sticker files.

This is the sheet PDF from the sample file:

<img src="docs/11-sheet-pdf.png" width="300" alt="Sheet PDF with Print Then Cut marks">

---

## Several beers at once

### Mixed on one sheet (default)

Add several files and they're nested together on one sheet. Use **−  Fill  +** in the Stickers list to set how many of each.

![Two files mixed on one sheet](docs/05-two-files-mixed.png)

### One sheet per file

Tick **One sheet per file** in the Sheet box. Each file then fills its own sheet. Click a sticker in the list to preview its sheet.

![One sheet per file](docs/07-one-sheet-per-file.png)

Then click **Download all sheets (ZIP)**. You get one ZIP with a folder for each beer:

```
tap-sticker-sheets.zip
├── Sample_Brewing_Hazy_IPA_TapHandle/
│   ├── Tap Stickers@Tap Stickers@Fixed@.pdf
│   └── Sample_Brewing_Hazy_IPA_TapHandle_sheet-tabloid_cut.svg
└── Sample_Brewing_Amber_Ale_TapHandle/
    ├── Tap Stickers@Tap Stickers@Fixed@.pdf
    └── Sample_Brewing_Amber_Ale_TapHandle_sheet-tabloid_cut.svg
```

The folders let every PDF keep the exact name Tagify needs.

---

## Cutting on the Cricut (Print Then Cut)

1. **Print** the sheet PDF through Tagify at **100% / actual size**, with no "fit to page".
2. In **Cricut Design Space**, upload the **cut lines SVG**.
3. Select it and type the exact size with the lock closed: **W 9.173 × H 15.173 in**. Design Space may shrink large uploads to 11.5 in when you upload them, so always check this.
4. In settings, set the **Print Then Cut page size to Tabloid (11 × 17)**, turn **bleed off**, and use the **12 × 24 mat**.
5. Click **Make It**, skip Design Space's own print step, and load the printed sheet.
6. The corner marks are on their own layer, so you can give them their own cut setting or hide them.

---

## Brand presets

Open **Add or edit brand sizes** under Brand preset.

- **Save a size.** Type the brand name, width and height, then click **Save brand**. **Use current size** fills in the sticker you have open.
- **Check new releases.** Pick the brand when a new release comes in. The page warns you if the new file's size doesn't match.
- **Keep a backup.** Presets are saved in your browser. Use **Back up brands** to save a file, and **Restore from file** on another computer.

## Advanced settings

<img src="docs/08-advanced.png" width="380" alt="Advanced settings">

| Setting | Default | What it's for |
| --- | --- | --- |
| Bleed | 0.079 in (2 mm) | How far the color extends past the cut. 0.06 to 0.08 in covers most cutters. |
| Cut line inset | 0.008 in | Moves the cut slightly inside the art, so small drift cuts through color instead of paper. |
| Smooth edges | 2 px | Smooths traced PNG outlines. |
| Merge nearby shapes | Off | Gives text or pieces in a PNG one outer cut. |
| Fill interior holes | On | Treats gaps like the middle of an "O" as solid. |
| Edge color trim | 2 px | Stops white streaks in the bleed when the art has a light edge. Try 3 if you still see streaks. |
| Arrangement | Nest to fit more | Or a plain grid. |
| Line up nested stickers | On | Snaps nearly-aligned stickers into rows and columns. |

## Themes

Click **Theme** in the top-right corner to choose **Original, Crimson, Midnight, Forest or Daylight**. Your choice is remembered in this browser.

<img src="docs/09-theme.png" width="260" alt="Theme menu">

---

## What to ask breweries for

Supplier files load best when each sticker comes as:

- **One vector PDF per sticker**
- **The exact finished size, with a die line and bleed**: a die line on its own layer, usually 100% magenta, or a spot color named "CutContour" or "Dieline", with about 1/8 in of bleed past it

These files load with the exact size and a clean cut, with no editing.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| "No die line or trim lines were found" | The PDF has no die line. Ask the supplier for one, or export the art as a PNG with a transparent background. |
| The wrong line is used as the cut | Pick the right one in the **Cut line** menu in the Sticker box. |
| Design Space shows the cut file smaller (for example 6.951 × 11.5 in) | Type the exact size back in with the lock closed (W 9.173 × H 15.173), and set the Print Then Cut page size to Tabloid. |
| The Cricut can't read the scan marks | Make sure Tagify printed at 100%, the Design Space size matches exactly, and the sheet sits square at the top-left of the mat. |
| White streaks along an edge | Open Advanced settings and raise **Edge color trim** to 3. |
| A nested sheet looks messy | Open Advanced settings and set **Arrangement** to Plain grid. |

## Use it offline

Click **Download this tool to use offline** at the bottom of the page. It saves one HTML file that works in any browser without internet. PDF reading uses [PDF.js](https://mozilla.github.io/pdf.js/) by Mozilla (Apache 2.0), which is built into the file.

---

<p align="center">Made by Jamie Chestnut</p>
