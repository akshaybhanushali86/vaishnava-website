# Vaishnava — Rooted in Tradition

A free, static website starter for the Vaishnava Bilona Cow Ghee brand.

## Files
- `index.html` — page structure and content
- `styles.css` — responsive design and visual styling
- `script.js` — scroll reveal and in-view video playback
- `assets/` — place your real photos and videos here

## Add your media
Place your approved media in `assets/` using these exact filenames:
- `countryside.mp4` — hero countryside video
- `bilona-churning.mp4` — Bilona churning video
- `ghee-cooking.mp4` — ghee cooking video
- `ghee-pouring.mp4` — ghee pouring video
- `vaishnava-jar.jpg` — actual product jar photograph

Optional poster images:
- `countryside-poster.jpg`
- `churning-poster.jpg`
- `cooking-poster.jpg`
- `pouring-poster.jpg`

If a video or image is not added yet, its section will show a plain background. Replace the WhatsApp link in `index.html` with the brand's actual WhatsApp number in international format (India: 91 followed by the 10-digit number; digits only).

## Preview locally
Open `index.html` in a browser. For best results, use a simple local server or deploy to Cloudflare Pages.

## Deploy to Cloudflare Pages from GitHub
1. Create a GitHub repository named `vaishnava-website`.
2. Upload the contents of this folder (not the ZIP file itself) to the repository root.
3. In Cloudflare, choose Workers & Pages → Create application → Pages → Connect to Git.
4. Select the repository.
5. Framework preset: `None`; Build command: leave blank; Build output directory: `/` or `.` as prompted.
6. Deploy.

This is a static site and requires no paid framework, plugin, database, or payment gateway.
