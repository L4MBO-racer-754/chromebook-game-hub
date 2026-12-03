# Simba UI

Simba UI is a playful, browser-based desktop environment for local files, games, and everyday tools. It combines a customizable desktop and dock with rounded app icons, desktop windows, mobile gestures, and an animated lock screen.

## Run or host it

Open `index.html` in a modern browser, or publish the repository root with GitHub Pages. No build step or server-side runtime is required.

To publish on GitHub Pages, open **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/(root)`, then save. Once the deployment finishes, GitHub will show the site URL in the Pages settings.

## Included

- Four-step animated first-run setup with name and wallpaper mood selections
- Desktop, draggable app windows, close/minimize/maximize animations, dock and searchable app library
- Swipe down from the top edge of a touch screen to open Quick Settings; swipe up to dismiss. The clock and dock also provide click/tap access
- Animated lock screen with live time/date and battery state when browser support allows
- Custom app shortcuts with your own uploaded image icons
- Files app: drag-and-drop, folder/file import, download, preview images/audio/PDF/text/HTML, and unpack ZIP archives (JSZip loads on demand from a CDN)
- Sandboxed previews for local HTML files, plus a browser window for normal HTTP(S) navigation
- `scramjet.html`: Chromebook-inspired web launcher that sends searches to Google and opens entered addresses in regular browser tabs
- Notes saved locally, calculator, calendar, Gallery, Music, Game Hub, focus timer, weather location permission flow, device info, and compact mode

## Implementation

This is a static web app made with HTML, CSS, and vanilla JavaScript. There is no Java backend or build tooling. Java is a separate language from JavaScript; a Java backend would require a server/runtime and is unnecessary for this browser-only experience.

## Browser limits and privacy

Files you select or drop stay in page memory and are not uploaded. Notes and setup preferences are saved in local storage. Browser security does not allow a website to browse the full device filesystem or reliably read exact storage, charging, or battery status; those readouts depend on browser support and may be approximate. Quick Settings toggles are interface controls, not changes to operating-system radios. HTML previews use a sandboxed iframe and may not support features that require a local server. Some websites block iframe embedding; use the browser window's open-in-new-tab button. ZIP extraction needs a network connection the first time to load JSZip.

The web launcher opens sites directly and does not proxy traffic or bypass school, workplace, or network filters. A static webpage cannot enforce a reliable adult-content blocklist; use parental controls or a DNS/router filtering service for home protection. Use web access in accordance with your network's rules.
