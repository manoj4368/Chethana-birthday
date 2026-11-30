# CHETHANA — A World Created Just for You ❤️

A responsive 17-chapter birthday adventure made for Chethana by Manoj. Built with HTML5, CSS3, JavaScript, Three.js and the Web Audio API.

## Files

- `index.html` — page structure and entry screen
- `style.css` — responsive luxury / fantasy styling and animations
- `script.js` — chapter navigation, interactions, 3D scenes, photo gallery and audio

## Open on a phone or computer

This project uses JavaScript modules and Three.js from a CDN, so the most reliable way to open it is through a web host or a local web server (not by opening `index.html` directly from the file manager).

### Publish free with GitHub Pages (Android-friendly)

1. Download and extract the ZIP.
2. Sign in at [github.com](https://github.com) and create a **Public** repository named `chethana-birthday`.
3. In the repository, choose **Add file → Upload files**.
4. Upload `index.html`, `style.css`, `script.js`, and `README.md` directly into the repository root (do not upload only the ZIP).
5. Open **Settings → Pages**.
6. Under **Build and deployment**, choose **Deploy from a branch**.
7. Select branch `main`, folder `/ (root)`, then press **Save**.
8. Wait for GitHub Pages to publish. Your address will look like `https://YOUR-USERNAME.github.io/chethana-birthday/`.

### Run locally on a computer

From this folder, run:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000` in a browser.

## Secret entry

Password: `ELIKI` (case-insensitive).

**Privacy note:** this is a static website. The password is an entry-screen surprise, not secure authentication; anyone who can inspect the public source can find it. Do not put sensitive information or private photos in a public repository.

## Personalise it

- Edit the birthday letter, balloon messages, gifts, promise, and final message in `script.js`.
- The 3D cake name is drawn onto a canvas texture in `script.js` (search for `CHETHANA`).
- Use **Add photos** in the gallery to choose images from the phone or computer.
- Use **Choose a photo for Gift Two** to place a photo in the second gift.
- Selected photos use browser object URLs only. They are not uploaded to a server and are cleared when the page is closed or refreshed.

## Features and honest limitations

- 17 chapters with previous/next navigation and a progress indicator.
- Responsive layout for mobile and desktop; touch and mouse interactions are supported.
- Three.js 3D cake with drag rotation, five candles, flame extinguishing, smoke effects, and separated wedge geometry for the cake-cut interaction.
- Three.js starfield / moon universe with pointer response.
- Ten interactive balloons, three gifts, ten reveal cards, animated garden, heart interaction, and finale effects.
- Web Audio-generated melody and sound effects; sound starts after a user gesture and can be toggled/adjusted.
- Photo selections stay in the current browser session. They are not stored permanently.
- The cake cut is an animated 3D wedge separation, not a physically simulated knife slicing soft cake.
- Three.js and the Google Fonts are loaded from public CDNs, so an internet connection is needed for those assets.
- Browsers can limit WebGL or audio on older/low-memory phones; the page includes a simple cake fallback if WebGL is unavailable.


## Sharing photos with Chethana

The **Add photos** button is private to the browser/device that selects the photos; it does not upload them to the website. To make photos visible to Chethana too, place the chosen image files in a `photos` folder in the project and reference those files in the gallery code before publishing. Then upload the updated project files and the `photos` folder to the same GitHub repository. Anyone with the public website link may be able to view those photos, so only include pictures you are comfortable sharing.

## Mobile letter layout fix

The letter and envelope are arranged in a centred vertical layout on narrow screens.


## Shared photos included
Three photos supplied by Manoj are included in the project root and are loaded automatically in the gallery. Gift Two starts with the second photo. The photos retain their original proportions in the gallery and lightbox so faces and bodies are not cropped. To replace them, replace `memory-1.jpg`, `memory-2.jpg`, and `memory-3.jpg` in the repository root with your own images using the same filenames, then publish the updated files.
