# Web Verse

Single-file site: open `index.html` in a browser or upload it to any static host (Netlify, GitHub Pages, etc.).

## Edit contact links
Open `index.html`, find the `CONFIG` block near the bottom (inside `<script>`):
- `links` — WhatsApp, Facebook, Instagram, Email
- `messageVia` — which link "I Like This Template" uses
- `social` — link for "Follow Web Verse for new releases"

## Add a future template
In the same script, add an object to the `TEMPLATES` array:
`{id, category, label, title, description, tags:[...], url, image, alt}`
`category` must match one of the names in `CATEGORIES` so the filters work.
Use a real screenshot for `image` (a URL or data URI) and a real live demo for `url`.
