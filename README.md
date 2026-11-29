<p align="center">
  <img src="icon.png" width="96" alt="Artist Reference Studio icon">
</p>

<h1 align="center">Artist Reference Studio</h1>

<p align="center">
  <b>A reference board built for painting studies — values, notan, color picking, straight into Photoshop.</b><br>
  Keep your references beside the canvas, study them, and sample colors without leaving your painting.
</p>

<p align="center">
  <a href="https://github.com/Lgnzzz/Artist-Reference-Studio-download/releases/latest/download/ArtistReferenceStudio-Portable-win-x64_2.zip"><b>⬇ Download for Windows</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/Lgnzzz/Artist-Reference-Studio-download/releases/latest/download/com.artistrefstudio.photoshop.sync_PS.ccx">Photoshop plugin</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/Lgnzzz/Artist-Reference-Studio-download/releases">All versions</a>
  &nbsp;·&nbsp;
  <a href="README.it.md">🇮🇹 Italiano</a>
</p>

<p align="center"><img src="screenshot.png" width="900" alt="Artist Reference Studio"></p>

---

## Why Artist Reference Studio

- **A board for your references.** Drag in or paste images, move, scale, rotate, flip, crop, group and arrange them. Boards save as a single `.arsboard` file with the originals inside, so they travel between computers.
- **Study tools, one click away.** Quick Studies for **Values**, **Notan 2**, **Notan 3**, **Masses** and **Squint**, plus posterize, simplify color, reduce detail, blur, exposure, contrast, saturation, temperature and composition grids.
- **Compare with the original.** Tap `O` to lock the comparison, or hold it for a quick look.
- **An eyedropper for painters.** Pixel magnifier, HEX/RGB/HSV/HSL, and the **value** on a 0–10 scale with its matching gray. Averages are computed in linear light.
- **Straight into Photoshop.** With the free panel, the sampled color becomes Photoshop's foreground color. Point at a reference, tap `Alt`, and keep painting.
- **Painting mode.** `Ctrl+M` keeps the board compact and always on top of Photoshop. Click-through lets your clicks pass to the window behind.
- **Palettes.** Save named palettes per board and export them as `.ase` for Photoshop's Swatches panel.
- **Offline and portable.** No account, no internet connection, nothing to install.

## How to use it

1. **Download** the zip, extract the whole folder somewhere you can write to (for example Documents) and run `ArtistReferenceStudio.exe`.
2. **Drag** your images onto the board, or paste them with `Ctrl+V`.
3. Open **Adjustments** to study a reference, or press **Eyedropper** to sample colors.

### Photoshop panel (optional)

Requires Photoshop 25.10 or later.

1. Download `com.artistrefstudio.photoshop.sync_PS.ccx` and double-click it: Creative Cloud installs the panel. Restart Photoshop.
2. In the app open **Photoshop Sync**, turn on **Enable local communication** and copy the code.
3. In Photoshop open **Plugins → Artist Reference Studio**, paste the code and press **Connect with Code**.
4. Press **Send Test Color** in the app: the panel shows `#DF1F96`. From now on, tap `Alt` over a reference to send its color.

The link is saved on both sides, so you only do this once. If the code link doesn't work on your computer, the panel can also link through a local file: see **Photoshop Sync** in the app.

## Requirements

Windows 11, 64-bit. Nothing else to install.

> **On first launch** Windows may show *"Windows protected your PC"*, because the app isn't digitally signed.
> Click **More info → Run anyway**.
>
> [VirusTotal scan](https://www.virustotal.com/gui/file/3e7a2a2c1c40831d91ead26328c35db8e2f4d13b344ae302ff84454fe26dc8fa/detection) of `ArtistReferenceStudio.exe` (v1.1.5) and of the [Photoshop plugin](https://www.virustotal.com/gui/file/56023707595230ca182f17e53abf6b5e1b48371d94bde3523a3ada3a3e313fbe/detection) (1.1.2).

## Privacy

Artist Reference Studio works only on your computer and collects no data. The Photoshop link stays on your machine (`localhost` or a local file).
Settings, boards and the Photoshop link file are stored only in the `Data` folder next to the exe; nothing is written elsewhere on your PC. The local link accepts only requests from this computer that carry your pairing code, and refuses web pages.

The [source code](https://github.com/Lgnzzz/Artist-Reference-Studio) is public for review.
