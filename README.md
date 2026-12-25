# FoxPlay OS — Browser Preview

A Chrome-testable front-end concept for FoxPlay OS, Generation 1.

## Run it
1. Open the repository's `index.html` in Google Chrome, or enable GitHub Pages for the `main` branch and root folder.
2. Select **Power on FoxPlay** and let the startup sequence finish.
3. Choose a local profile.
4. Open **Game Library** and select **＋ Install .lng game** to import a trusted package.

## Startup experience
- Futuristic cyan light and ring animation.
- Soft synthesized electronic startup chime.
- Startup sequence cannot be skipped.
- Profile selection appears after startup.

## .lng package installer
The preview expects a ZIP-based `.lng` package containing:
- `manifest.json`
- `main.foxs`

It validates the package structure and manifest, then stores the original package in the browser's IndexedDB. Imported packages are listed in the library but their FoxScript code is **not executed**. The preview has a 100 MB file-size limit.

## Prototype limitations
This is a browser UI concept, not a bootable operating system, console emulator, or complete FoxPlay implementation. Online services, cloud saves, controller hardware, disc playback, downloads, and real system settings are not connected. Installed packages are stored locally in the browser that imported them. Browser audio starts only after the user presses the Power On button because of autoplay restrictions.
