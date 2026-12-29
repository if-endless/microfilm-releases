<p align="center">
  <img src="media/icon.png" width="76" alt="The microfilm icon, with a pine tree and blue mountain peaks">
</p>
<h1 align="center">microfilm · 菲林视野</h1>
<p align="center"><a href="README.md">简体中文</a>　·　<strong>English</strong></p>

<p align="center">A whole afternoon, one little roll of film.</p>

<p align="center">
  <a href="https://github.com/if-endless/microfilm-releases/releases/latest/download/microfilm.exe"><strong>Download for Windows · 64-bit</strong></a>　　<a href="https://github.com/if-endless/microfilm-releases/releases">Release notes</a>　　<a href="https://github.com/if-endless/microfilm-releases/releases/latest/download/SHA256SUMS.txt">Checksums</a>
</p>

![By the Pond, a hand-drawn strip of five photographs. A white bridge, a black swan, flowers, flecks of sunlight on water and a sleeping ginger cat.](media/by-the-pond-en.jpg)

<p align="center"><em>By the Pond　/　LUCKY 200　/　Forest Specimens</em></p>

Just past the white bridge, a black swan. A breeze came up and scattered the sunlight across the pond. On the bank, the cat slept through it all. Back home, I nearly cut the frame of nothing but water. Then I put it just before the cat and liked the way the afternoon slowed down.

**microfilm** is a desktop photo editor for making film strips. Pick a few photographs, put them in order and add a line in your own words. Save a long roll, a contact sheet or a single frame with its sprocket holes intact.

The Windows app is portable. Double-click the download to start. No installation or sign-in is required. **The Android APK is not available yet.** It will be listed here when ready.

The app interface is currently in Chinese. The guide includes the labels you’ll see on screen.

## 01　Leave a frame for the water

Open **胶片** (Film) and choose a folder, several photographs or a single image. Set **每行列数** (Columns) to 3 for two rows of three. To make one continuous strip, set the column count to the number of photos.

<p align="center">
  <img src="media/focus.gif" width="710" alt="The live preview zooms in on the black swan, moves across to the flowers and returns to the six-frame roll.">
</p>

| In the preview | How to do it |
| --- | --- |
| Look closely at feathers and ripples | Scroll to zoom, or right-click a frame and select **放大此张**. Hold Space and drag to pan. Press <kbd>0</kbd> to fit the roll. |
| Change the pace | Drag frames to reorder them. Annotations follow each photograph. |
| Set one frame aside | Select it and press <kbd>Delete</kbd>. Press <kbd>Ctrl</kbd> + <kbd>Z</kbd> to put it back. The original file stays on disk. |
| Watch the afternoon go by | Press <kbd>F11</kbd> for full screen, use the arrow keys to step through the roll and press <kbd>Esc</kbd> to return. |

## 02　One pond, six ways to draw it

Open **个性化** (Personalize) to try the classic strip or any of **10 hand-drawn styles**. Give the roll a pine-green border with Forest Specimens, or try the deep blue of a cyanotype. Switching styles keeps your sequence intact.

![Six styles in the microfilm editor, from Forest Specimens and Cherry Blossom Stationery to a cyanotype star chart, travel stamps, charcoal and seaside doodles.](media/sketchbook.gif)

> **Make the strip at the top of this page**<br>
> Choose five pictures and set the column count to 5. Select **森林标本** for the style and **跟随风格** for the film base. Turn on **暗盒** (Canister) and **卷尾** (Film end). Place the canister at the start of the first row and pick **乐凯C200**. Add the title “By the Pond” and a closing line, “Waiting for the cat to wake up.”

You can also choose a film base color or customize the canister label, ISO and color. Try 35 mm half-frame, panoramic XPan or square 120. For 35 mm, choose KS, BH or round perforations. The 120 layouts have plain edges.

## 03　A quiet caption for a sleeping cat

Double-click a photograph to write on it. Choose **文案** for the caption and **边字** for the lettering along the film edge. Each has its own choice of 16 lettering styles. Here, a tiny trail of hand-drawn Zs leads down to the sleeping cat.

<p align="center">
  <img src="media/a-midsummer-nap-en.jpg" width="520" alt="A sleeping ginger cat with a handwritten caption, a trail of Zs, a star sticker and the edge title A Midsummer Nap.">
</p>

Click **应用标注** (Apply) to return to the roll. The editor also includes stickers, emoticons and symbols. The exact lettering can vary with the fonts installed on your computer.

## 04　One to keep, one to send

- **Export a roll or a single frame.** Choose a lightbox print or a contact sheet, or save both. Export as JPG, PNG or TIF. JPG quality is adjustable.
- **Keep a record.** Under **信息** (Details), add a roll number, camera, film stock, date and processing or scanning notes.
- **Before you close the app**, open **导出** (Export), check the destination and choose a filename that won’t overwrite an original. Frame order and annotations last for the current Windows session. Export your work before quitting or updating.

---

### Downloads, updates and privacy

Save [microfilm.exe](https://github.com/if-endless/microfilm-releases/releases/latest/download/microfilm.exe) in a folder you can write to. If you’re using 1.1.2 or earlier, download the current version manually. If the app doesn’t reopen after an update, double-click the executable again.

Since 1.2.0, microfilm checks GitHub for stable Windows releases at startup. The gear in the lower left opens **设置** (Settings), where you can disable automatic checks or check manually. A download starts only after you confirm. Once the file is verified, restart immediately or finish your work and update on exit. Export your edits first.

<details>
<summary>How do I verify my download?</summary>

Open the release matching your download and get <code>SHA256SUMS.txt</code> from <strong>Assets</strong>. Open PowerShell in the folder containing the program and compare the result of this command with the SHA-256 value in the text file.

```powershell
Get-FileHash .\microfilm.exe -Algorithm SHA256
```

This is the official download repository. GitHub’s automatic “Source code” archives contain the public guides and sample media. The application source is private.

</details>

Photos are processed on your computer. You can edit and export offline. Update checks contact GitHub without uploading photographs, file paths or annotations. Windows Settings also includes a WeChat contact and an optional donation code. All features are available without a donation.

<p align="center"><em>May each roll bring back a little of how it felt to be there.</em></p>
<p align="center"><a href="README.md">简体中文</a>　·　<a href="https://github.com/if-endless/microfilm-releases/releases">All releases</a></p>
