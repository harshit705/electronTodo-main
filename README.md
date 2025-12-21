# TodoApp (Electron)

> Simple Electron-based Todo list (progressive-web-app style frontend).

## Overview

This repository contains a small Todo application built with plain HTML/CSS/JS and packaged with Electron. The UI lives in `index.html` and `app.js`; `main.js` is the Electron entry that creates the BrowserWindow.

## Prerequisites

- Node.js (v14+ recommended)
- npm (comes with Node.js)

## Install

1. Open a terminal in the project root.
2. Install dependencies:

```bash
npm install
```

## Run (development)

Start the app locally with Electron:

```bash
npm start
```

This runs the `electron .` script and opens the app window.

## Build / Package

This project includes `electron-builder` in `devDependencies`. A typical way to build platform installers is:

```bash
npx electron-builder
```

Or use platform-specific options, for example to build for Windows:

```bash
npx electron-builder --win
```

Note: `package.json` already contains the `build` configuration.

## Project Structure

- `src/main.js` — Electron main process code (window creation).
- `src/renderer/index.html` — App UI and entry page.
- `src/renderer/app.js` — Frontend logic (add/remove todos, localStorage persistence).
- `src/renderer/style.css` — Simple styles.
- `src/` — Source files for the app.
- `dist/` — Build output (installers and packaged app). This folder should not be committed to source control.

## Notes & Recommendations

- I found large build artifacts inside `dist/` (installers and unpacked binaries). Those files are sizable and should be removed from the repository and added to `.gitignore` to avoid bloating the repo history.
- Use `localStorage` for persistence; if you need cross-device sync, consider adding a backend or using a cloud sync provider.

## License

MIT-style — adjust as needed.
