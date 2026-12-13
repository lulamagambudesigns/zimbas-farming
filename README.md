# Zimbas Farming website

One-page website for Zimbas Farming (Pty) Ltd, Highlands Farm, Mooi River.
Designed and built by Lulama Designs.

## What's inside

- `index.html`: the whole page. Its styles and scripts are inside it.
- `img/`: the farm photos, the depth maps for the moving 3D opening, the grain texture and `og.jpg`, the picture WhatsApp and Facebook show when the link is shared.
- `favicon.svg` and `apple-touch-icon.png`: the browser tab icon and the phone home-screen icon.
- `.nojekyll`: tells GitHub Pages to serve the files exactly as they are. It is optional.

## Publish on GitHub Pages

1. On GitHub, signed in as `lulamagambudesigns`, create a new **public** repository named `zimbas-farming`.
2. Upload everything in this folder to the top level of the repository, keeping the `img` folder as a folder.
3. Open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, then pick `main` and `/ (root)` and press **Save**.
4. After a minute or two, the site is live at https://lulamagambudesigns.github.io/zimbas-farming/

### Uploading from a phone

GitHub's upload page on a phone takes files, not folders. Do it in two rounds:

1. Upload `index.html`, `favicon.svg`, `apple-touch-icon.png` and `README.md` to the main folder, and commit.
2. Choose **Add file → Create new file**, type `img/note.txt` as the name, add any short text and commit. This creates the `img` folder.
3. Open the `img` folder, choose **Add file → Upload files**, select all the pictures from this zip's `img` folder and commit.

## If the address changes

The link preview uses the full web address. If you name the repository differently, or use the client's own domain, change the address in these lines near the top of `index.html`:

- `<meta property="og:url" ...>`
- `<meta property="og:image" ...>`
- the `"url"` and `"image"` values in the `application/ld+json` block

## Good to know

- The fonts load from Google Fonts, so the page needs an internet connection.
- The opening uses WebGL. If a phone can't run it, the first farm photo shows instead.
- People who turn on reduced motion on their phone get a still version with no animation.
