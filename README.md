# Architecture Portfolio website

Two pages:

- **index.html** is the home page. A 3D model of the café builds itself and spins at an axonometric angle as you scroll, then a cover links to the portfolio.
- **portfolio.html** shows the portfolio as a flipbook.

The colors use the Soft Serenity palette (#FAF9F2, #E4E4E2, #CFD1CC, #A5A2A1, #817577). Headings use Cormorant Garamond and body text uses Jost, both from Google Fonts.

## The flipbook

The flipbook shows the portfolio as a booklet. On a computer the pages turn like a book: the cover sits alone, then the pages open in spreads (2–3, 4–5, …). On a phone it shows one page at a time and you swipe between them.

## 1. Add your pages

1. In Canva, open **Architecture Portfolio** and choose **Share → Download**.
2. Set **File type** to **JPG**, select all pages and download.
3. Unzip the download. Rename the files **1.jpg, 2.jpg, 3.jpg …** in page order, if Canva hasn't named them that way already.
4. Replace the placeholder images in the `pages` folder with your files.

The site counts the pages on its own, so you don't need to edit any code when you add or remove pages.

## Controls

- **Arrow keys** or the **← →** buttons turn pages.
- **Click** the right page to go forward, or the left page to go back.
- **Swipe** on a phone or tablet.
- **Full screen** hides the browser bars.

## The 3D model

The home page loads **model.stl**, exported from Shapr3D. To change the model, export a new STL from Shapr3D (File → Export to → Export… → STL), name it `model.stl`, and replace the file. Each separate body in the model appears in turn as you scroll, from the ground up.

In `index.html`, near the top of the script:
- `CAPTIONS` sets the scroll captions. `from` is the height in the model, from 0 (ground) to 1 (top), at which each caption starts.
- `ELEVATION`, `SPIN` and `START_ANGLE` control the camera.
- `Z_UP` is for files where Z points up, as in Shapr3D. Set it to `false` if the model appears on its side.

