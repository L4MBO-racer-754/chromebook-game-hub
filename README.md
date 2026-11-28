# Orbit — your personal desktop

Orbit is a playful, browser-based desktop environment for local games and everyday tools. It brings together a glassy desktop, rounded app icons, a glanceable lock screen, and a quick-settings panel in one static web app.

## Run it

Open `index.html` in a modern browser, or serve this folder from a local/static web server. No build step is required. Some browser APIs (notably battery and geolocation) may require a secure context such as HTTPS or localhost and are not available in every browser.

## Included

- Desktop, draggable app windows, dock, app library, compact mode, and custom shortcuts
- Files app: import files or folders, drag and drop, download, preview images/audio/PDF/text/HTML, and unpack ZIP archives (JSZip is loaded on demand from a CDN)
- Sandboxed previews for local HTML games and an address-bar browser
- Notes saved in local storage, calculator, calendar, gallery, music player, game hub, clock/focus timer, weather location permission flow, and system monitor
- Lock screen with live time/date and battery state where supported
- Quick settings for simulated Wi-Fi/Bluetooth/airplane/focus toggles, brightness, and device readouts
- Custom wallpaper picker

## Privacy and browser limitations

Files selected or dropped into Orbit are held in memory for the current page session; they are not uploaded. Notes and compact-mode preference are saved in the browser's local storage. Browser security does not permit a website to browse the device's entire filesystem or reliably report exact free disk space, battery, charging state, or network radio controls. These indicators use browser APIs only when available, and quick-setting switches are visual UI controls rather than changes to operating-system settings. HTML previews run in a sandboxed iframe and may not support features that require a full local server. ZIP extraction needs a network connection the first time to load JSZip.

## License

No license has been specified yet.
