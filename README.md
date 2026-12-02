# Pocket Scanner

A phone-friendly web app that turns photos of documents into flat, straight scans, saved as photos or as a PDF.

1. **Take a photo** (opens the camera) or **choose from your gallery**, where you can pick
   **several photos at once**: each one is cropped and straightened automatically.
2. **Corners**: the page edges are **detected automatically**, including colored bands and logos printed
   at the page's edge. Drag any circle to fine-tune; a magnifier shows exactly where it lands.
   **Folded pages** (folded in half or in three, like a letter) are recognized from the bends in the page
   edges: each fold is shown as a dashed line with a small handle at each end that you can drag too.
   *Auto* re-applies the detection, *Reset* starts over. **Rotate** turns the photo a quarter turn while you
   crop, and the page comes out the way you see it.
   Optionally lock the shape to A4, US Letter, ID card or square.
3. **Straighten**: the page is perspective-corrected into a rectangle. Its real proportions are worked
   out from the perspective (and snapped to A4 / US Letter when close). On folded pages, each flat panel
   is straightened separately, so text stays level on both sides of a fold.
4. **Look**:
   - *Original*: as photographed.
   - *Magic color*: removes shadows and color casts (warm light), turns the paper white and text black,
     and keeps colored print (stamps, logos, highlighter, photos) in color.
   - *Grayscale*: the same clean-up, in grays.
   - *Black & white*: crisp black on white with smooth letter edges; stamps and signatures stay visible.
   **Adjust**: sliders for exposure, brightness, contrast, saturation and warmth (double-click a slider to
   zero it). *Use this look on all pages* applies the look and sliders to every page. New pages start with
   the look you picked last. *Crop* goes back to the corners, *Rotate* turns the page.
5. **Pages**: all pages as thumbnails. **Press and hold a page, then drag it** to change the order
   (with a mouse, just drag). Tap a page to edit it, × to remove it (with Undo), ⟳ to turn it.
   *Add* scans more pages.
6. **Save**:
   - **Photo** (on a page) saves that page as a JPEG; **Photos** (on the Pages screen) saves every page.
     iPhone: tap *Save Image(s)* in the share sheet to put them in Photos.
     Android: pick your gallery app in the share sheet, or they land in *Downloads*.
   - **PDF** saves all pages, in order, as one PDF. iPhone: tap *Save to Files*.
   - *New scan* clears the pages to start another document.

The app is in **English or French**, following the browser's preferred languages.

Everything runs in the browser: the photo is never uploaded anywhere. No libraries are used.
Page detection (Canny edges, brightness and background-color segmentation, convex hull,
best-fit quadrilateral, then sub-pixel edge fitting and fold detection), the perspective
warp, the looks (a paper/lighting model fitted per page, then separate tone curves for
neutral ink and colored print, plus light sharpening) and the PDF writer are all plain
JavaScript in `index.html`.

## Run it

Static site, no build step: `index.html`, `manifest.webmanifest`, `icon.svg`.

- Locally: `python3 -m http.server` in this folder, then open `http://localhost:8000`.
- GitHub Pages: **Settings → Pages → Build and deployment**, Source "Deploy from a branch",
  branch `main`, folder `/ (root)`. The app is then at `https://hichamabd.github.io/scanner/`.

Saving through the share sheet needs HTTPS (GitHub Pages provides it). On a phone you can use
"Add to Home Screen" to launch it like an app.

## Tips for good auto-detection

- Put the page on a surface that contrasts with it (a dark table under white paper is ideal).
- Keep all four corners inside the photo.
- If detection misses, just drag the corners; it falls back to manual placement automatically.
