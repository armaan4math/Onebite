# One Bite India: premium placeholder website

Plain HTML, CSS and vanilla JavaScript. No build step, no dependencies.

## Run it
Open `index.html`, or serve the folder: `python3 -m http.server 8000` and visit http://localhost:8000.
Google Fonts, YouTube and One Bite's product photos need an internet connection; the site falls back gracefully offline.

## Pages
index, about, influencers, gallery, franchise-model, menu, launching-soon, franchise-enquiry, news (all `.html`)

## Where to edit
- `js/data.js`: contact details, franchise numbers, menu items (no prices), states, districts, outlets, videos, news. Everything is sample or placeholder data.
- `css/style.css`: colours and spacing are variables at the top.
- `assets/hero/*.svg`: the illustrated hero backgrounds, one per page.

## Real photos
- Hero backgrounds: run `tools/extract-frames.sh` (needs yt-dlp and ffmpeg) to grab a frame from a One Bite outlet video into `assets/hero/<page>.jpg` (home, about, influencers, gallery, model, menu, launching, enquiry, news). A frame replaces that page's illustration automatically. Use only footage One Bite owns or has permission to reuse.
- Menu photos: run `tools/fetch-onebite-images.sh` to download One Bite's own product photos into `assets/menu/`, or drop `assets/menu/<dish-slug>.jpg` / `<category-slug>.jpg` files yourself. Order tried: dish photo, category photo, One Bite's hosted photo, built-in illustration.

## Menu flow (like Wendy's, without prices)
`menu.html` shows categories; `menu.html#/burger` lists a category; `menu.html#/burger/classic-burger` is the dish page.

## Our presence (franchise-enquiry.html)
Pick a state to see districts, the three-step process and outlets. Add outlet rows in `outlets` inside `data.js`; samples are marked.

## Before launch
Replace sample data, add the FSSAI licence number, confirm numbers that conflict across the current site (investment, outlet and state counts, royalty wording, phone numbers), connect the enquiry form to a back-end (the form currently saves to this browser only), set `contact.whatsapp`.
