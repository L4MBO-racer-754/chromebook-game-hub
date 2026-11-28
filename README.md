# Simba UI — your personal desktop

Simba UI is a playful browser-based desktop environment for local games and everyday tools. It combines a glassy desktop, rounded app icons, a glanceable lock screen, swipe-accessible quick settings, animated app windows, and a first-run welcome setup.

## Run it

Open `index.html` in a modern browser, or serve this folder from a local/static web server. No build step is required. Some browser APIs (notably battery and geolocation) may require a secure context such as HTTPS or localhost and are not available in every browser.

## Included

- Desktop, draggable app windows, animated open/close, dock, app library, compact mode, custom shortcuts
- Swipe down from the top of the screen to open quick settings; swipe up to dismiss
- First-run setup flow for welcome, display name, and starting wallpaper theme
- Files app: import files or folders, drag and drop, download, preview images/audio/PDF/text/HTML, and unpack ZIP archives (JSZip is loaded on demand from a CDN)
- Sandboxed previews for local HTML games and an address-bar browser
- Notes saved in local storage, calculator, calendar, gallery, music player, game hub, clock/focus timer, weather location permission flow, and system monitor
- Lock screen with live time/date and battery state where supported
- Quick settings for simulated Wi-Fi/Bluetooth/airplane/focus toggles, brightness, and device readouts
- Custom wallpaper picker

## Privacy and browser limitations

Files selected or dropped into Simba UI are held in memory for the current page session; they are not uploaded. Notes and compact-mode preference are saved in browser local storage. Browser security does not permit a website to browse the device's entire filesystem or reliably report exact free disk space, battery, charging state, or network radio controls. These indicators use browser APIs only when available, and quick-setting switches are visual UI controls rather than changes to operating-system settings. HTML previews run in a sandboxed iframe and may not support features that require a full local server. ZIP extraction needs a network connection the first time to load JSZip.

Simba UI is a website running inside your browser, not a replacement for or controller of your device's operating system.

## License

No license has been specified yet.
