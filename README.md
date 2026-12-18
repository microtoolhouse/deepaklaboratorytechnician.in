# Deepak Nayak — Portfolio

Single-page static portfolio website for Deepak Nayak, Laboratory Technician in Gorakhpur, Uttar Pradesh, India. Built with plain HTML, CSS, and minimal vanilla JavaScript—no build step, frameworks, or trackers.

## Files

- `index.html` — semantic single-page layout, metadata, Open Graph tags, and JSON-LD `Person` schema
- `styles.css` — mobile-first styles, light palette, hairline lab-report table, and `prefers-reduced-motion` support
- `script.js` — mobile menu toggle and gentle section reveal
- `assets/favicon.svg` — monogram favicon
- `assets/fonts/` — self-hosted variable Latin `.woff2` fonts (`Source Serif 4` and `IBM Plex Sans`, zero external requests)

## Placeholders to Replace Before Publishing

| File | Current status | What to do |
| --- | --- | --- |
| `assets/deepak.jpg` | Not yet added (shows clean `DN` initials fallback) | Add a square/cropped portrait photo at `assets/deepak.jpg`, then follow the comment inside `<figure class="portrait">` in `index.html` to swap in the `<img>` tag. |
| `assets/Deepak-Nayak-Resume.pdf` | Placeholder PDF | Replace with Deepak’s final résumé PDF using the exact filename. |
| `assets/experience-certificate.pdf` | Placeholder PDF | Replace with the scanned Pulse Care Pathology experience certificate PDF using the exact filename. |

Before publishing, also confirm with Deepak whether to add an “open to relocation” note in the hero availability line and contact section (currently omitted).

## Local Preview

Open `index.html` directly in a browser, or serve the folder locally:

```sh
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Free Deployment

### Netlify
1. Push this folder to a GitHub repository (or drag-and-drop the folder at https://app.netlify.com/drop).
2. Leave build command empty and set publish directory to `.`.
3. Deploy.

### Vercel
1. Import the repository at https://vercel.com/new.
2. Framework preset: **Other**. Leave build command empty and output directory blank (`.` / root).
3. Click **Deploy**.

### GitHub Pages
1. Push this folder to a public GitHub repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**, choose `main` and `/ (root)`, then click **Save**.
