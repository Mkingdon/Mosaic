# Mosaic

A browser-based layout previewer for photo albums. Arrange a year of photos across cover and page collage layouts, see which layouts and how many images you have used, then build the final pages in Photoshop.

Concept and direction by Mike Kingdon ([www.takingthemike.com](https://www.takingthemike.com), Instagram [@taking_the_mike](https://www.instagram.com/taking_the_mike)). Designed, built and tested by Claude (Anthropic).

**Your photos never leave your computer.** Everything runs in the browser, with no uploads, no accounts and no internet connection needed.

## Use it

- **Online:** open the GitHub Pages link for this repo (see the repo's About box).
- **Offline:** download `index.html`, then double-click it. It is one self-contained file. Chrome or Edge are recommended.

## What it does

- Add photos (pick many at once with Ctrl + A in the file window). Add pages from 29 cover and page layouts (landscape and portrait), and drag photos into frames. Drag a photo from one frame to another, or between sheets.
- **Best matches:** select photos in the tray and Mosaic suggests layouts that crop them least. They appear in the **Suggested** tab of the right-hand panel. Selected photos show a numbered badge in the order you tapped them.
- **Clear photos:** the **Clear photos** button in the tray, or **Remove all photos** in Settings, removes every photo from the tray and the previews saved in this browser, and empties every frame. **Reset everything** in Settings also removes the sheets and puts the album settings back to their defaults. Both ask first and can't be undone. Your files on disk are never touched.
- **JPEG size:** Settings lets you pick Small (2000 px), Standard (4000 px) or Large (6000 px) on the long edge. Large isn't offered on iPhone or iPad, where the browser limits image size. For very large or print-lab work, use **Frame list** in the Export menu to rebuild a sheet in Photoshop.
- **Fill sheet:** select one sheet, tap photos in the tray, then press **Fill sheet**. The photos go into the sheet's empty frames in tap order. Existing photos stay, and any extras stay selected.
- **Stars and rejects:** star favourites, reject the ones you never want.
- **Auto arrange:** builds a random cover, then pages in file order from your starred photos (or all photos if none are starred), never using rejected ones. It opens a small dialogue first with two tick boxes: **Group by day** (photos from different days never share a sheet) and **Chronological** (photos run in the order they were taken). Both are off by default.
- **Photos by date:** in the tray, **By date** groups photos under a subheader for the day they were taken. Capture dates come from the JPEG's EXIF data; photos without one use the file's date.
- **Per sheet:** randomise, lock (freeze photos and crop), pin (stay in place when sheets are moved), flip mirrored layouts, copy to another album tab.
- **Album tabs:** up to three versions of the album, like timelines. Each photo shows a blue, orange or green number for where it is used. Click a number to show only the sheets that use that photo.
- **Caption:** each page layout has a caption strip. Switch the caption off and the rows stretch evenly to fill the page, so frames stay the same height as each other either way.
- **Page size:** Original 4:3, 4x6, 5x7, 8x10 or Square, set for the whole album, with an optional override on any single sheet. The border and gaps stay the same percentage of the page at every size. Every layout stays available; its crop is shown on the layout card and on the sheet header, amber at 30% or more and red at 40% or more, so you can see which layouts suit which size.
- **Page colour:** White, Off-white, Charcoal or Black, for the whole album or per sheet. It carries into the PDF and JPEG exports.
- Reorder sheets by dragging, select several at once.
- **Settings:** the album name, caption (on or off, and its text), page size and paper colour live in the Settings panel. Sheets are added with the Add sheet tile in the album area.
- **Export:** the Export button lists a PDF of all sheets and a JPEG of every sheet (at the size set in Settings, 4000 px by default, zipped when there is more than one) first, then the album file, frame list and layout data. JPEGs use your original photo files while they are loaded in the current session, and fall back to a 2000 px preview otherwise.
- Save and load the whole album as a small file.
- **On a phone:** it works, but a desktop is better. Tap **Photos** to open the tray, tap a photo (or several), then tap a frame to place it. Tap a filled photo to zoom, reset, swap or remove it, or drag it to reposition. Sheets move with the up and down buttons, and **Panel** opens the stats and templates.

## Good to know

- The 29 layouts were measured from the author's own Photoshop templates, so they suit that style of album.
- Photos are not stored. After reopening, add the same photos again and they match up by file name. The layout autosaves in your browser; use **Export > Save / load album** to move it between computers.
- **Export > Layout data (JSON)** and **Frame list** give you the page and frame data as text, for use in other tools such as Photoshop. There is no Photoshop script yet.
- The layouts were drawn for 4:3 pages and are rescaled for the other sizes, so some (the wide two-frame stacks, for example) crop photos heavily at certain sizes. Treat the crop figures as your guide. The panorama sheet keeps its own 16:9 shape at every size.
- This is version 1.6. It was tested in headless Chrome (desktop, and phone touch emulation) with synthetic photos, not yet on a real phone, so expect rough edges. Bug reports are welcome as GitHub issues.

## Licence

[MIT](LICENSE). Free to use, change and share.
