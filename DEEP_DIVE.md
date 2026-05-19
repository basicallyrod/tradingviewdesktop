# TradingviewDesktop — Repository Deep Dive

A feature-by-feature walkthrough of every meaningful piece of code in this
repository. The project is intentionally tiny: it is an Electron shell that
loads the public `tradingview.com/chart/` URL inside a frameless desktop
window and injects a small bit of JavaScript/CSS to provide native-feeling
window chrome (drag region, minimize/maximize/close buttons).

---

## 1. Project Shape

```
.
├── .gitignore        # excludes dist/, node_modules/, yarn.lock
├── README.md         # install + build instructions
├── main.js           # Electron main process entry point
├── package.json      # npm metadata, scripts, devDependencies
├── package-lock.json # locked dependency tree
├── preload.js        # Renderer-side preload that decorates TradingView's DOM
└── preview.PNG       # screenshot used by the README
```

There is no `src/`, no bundler config, no test suite, no CI. The "app" is
literally `main.js` + `preload.js`. Total lines of hand-written code: ~165.

### 1.1 `package.json`

```json
{
  "name": "TradingviewDesktop",
  "version": "1.0.0",
  "main": "main.js",
  "scripts": {
    "start": "electron .",
    "build": "npx electron-builder build"
  },
  "devDependencies": { "electron": "^7.1.2" }
}
```

Key things to note:

- **Electron 7.1.2** is the only dependency. That is a very old version
  (released late 2019); it ships with Chromium 78 and Node 12. It still
  exposes the legacy `electron.remote` module from the renderer, which the
  preload script relies on. Modern Electron (≥14) would require
  `@electron/remote` or `contextBridge`/IPC, so any upgrade would require
  rewriting `preload.js`.
- **`start` script** runs the app locally via `electron .`. Electron sees
  `"main": "main.js"` in `package.json` and boots that file in the main
  process.
- **`build` script** delegates to `electron-builder`, but
  `electron-builder` is *not* listed as a devDependency. It is invoked via
  `npx`, so on first run npm will download it on demand. There is no
  `build` config block in `package.json` either, so `electron-builder` will
  produce a default installer for the current host platform with no icon,
  no app id, and no code-signing — fine for tinkering, not fit for
  distribution as-is.

### 1.2 `.gitignore`

Ignores `dist/` (electron-builder output), `node_modules/`, and
`yarn.lock`. Note that `package-lock.json` is committed, so npm is the
canonical lock format.

---

## 2. Main Process — `main.js`

The main process is the Node.js side of Electron. It owns the application
lifecycle and creates `BrowserWindow` instances. This file does three
things:

### 2.1 Create the window (`main.js:7-22`)

```js
mainWindow = new BrowserWindow({
  width: 1000,
  height: 900,
  frame: false,
  webPreferences: { preload: path.join(__dirname, 'preload.js') }
})
mainWindow.loadURL('https://www.tradingview.com/chart/');
```

Key features encoded here:

- **`frame: false`** — removes the OS-provided title bar and window
  controls. This is what makes the app *look* native/custom; it is also
  why `preload.js` has to re-implement minimize/maximize/close itself.
- **`preload`** points at `preload.js`. Electron loads that script into
  the renderer *before* the remote page's own scripts run, but in a
  context that has Node.js access (in Electron 7, by default). That
  privileged context is what lets the preload script call
  `remote.getCurrentWindow()` and drive the BrowserWindow.
- **`loadURL('https://www.tradingview.com/chart/')`** — there is no
  local HTML. The renderer is *literally* tradingview.com loaded over
  HTTPS. All charting, auth, watchlists, drawing tools, etc. come from
  TradingView's site verbatim. The desktop app is a thin Chromium shell
  with custom chrome bolted on.
- No `webPreferences.nodeIntegration` or `contextIsolation` is set, so
  the Electron 7 defaults apply: `nodeIntegration: false`,
  `contextIsolation: false`. That means the remote tradingview.com page
  cannot `require()`, but the preload script shares a JS context with
  it, which is why the buttons it injects can call back into Electron.

### 2.2 Window lifecycle (`main.js:19-22`)

```js
mainWindow.on('closed', function () { mainWindow = null })
```

Standard Electron pattern. When the OS window is destroyed, drop the JS
reference so it can be GC'd.

### 2.3 App lifecycle (`main.js:24-33`)

```js
app.on('ready', createWindow)
app.on('window-all-closed', function () {
  if (process.platform !== 'darwin') app.quit()
})
app.on('activate', function () {
  if (mainWindow === null) createWindow()
});
```

This is the canonical Electron quickstart boilerplate:

- Create the window once Electron is ready.
- On Windows/Linux, quit when the last window closes.
- On macOS, keep the app alive (per macOS conventions) and recreate the
  window if the dock icon is clicked while no windows exist.

That is the entire main process. No menus, no IPC handlers, no
auto-updater, no tray icon, no deep-link handling.

---

## 3. Preload Script — `preload.js`

This is where all the actual "desktop-ification" happens. Because the
page being rendered is TradingView's own website, the preload script
runs *inside* that page and mutates its DOM to add a custom title bar.

### 3.1 Entry point and remote access (`preload.js:1-6`)

```js
const remote = require('electron').remote;
window.addEventListener('DOMContentLoaded', () => { ... });
```

- Pulls in `electron.remote`, the legacy bridge that lets renderer-side
  code call into the main process synchronously. This is how the
  injected window buttons later call `window.close()` /
  `window.minimize()` / `window.maximize()` on the actual
  `BrowserWindow` instance.
- All DOM work is deferred until `DOMContentLoaded` so the TradingView
  markup exists before the script tries to query it.

### 3.2 The injected title bar (`preload.js:8-25`)

```js
const header = () => {
  let cont = document.createElement('div');
  cont.classList.add('header-controls');
  cont.innerHTML = `<div class='drag-region'></div><div id='controls-electron'></div>`;
  let parent = document.querySelector('.chart-page.unselectable');
  parent.prepend(cont);

  let style = document.createElement('style');
  style.innerHTML = `.js-rootresizer__contents {height: 95%} ...`;
  document.head.append(style);
}
```

Two distinct features bundled into one function:

1. **Custom drag region.** A 40px tall `<div class="drag-region">` is
   prepended to TradingView's `.chart-page.unselectable` container. The
   injected stylesheet gives that div `-webkit-app-region: drag;`,
   which is the Chromium/Electron magic that turns an HTML region into
   the OS title bar — clicking and dragging it moves the window.
2. **Right-aligned control well.** A sibling `<div id="controls-electron">`
   is created next to the drag region. `display:flex` on the parent
   plus `margin-left:auto` on the controls container pushes the
   minimize/maximize/close cluster to the right edge, like a native
   title bar.

Side effects worth calling out:

- It shrinks `.js-rootresizer__contents` to `height: 95%` to make room
  for the new 40px header. This is the only piece of TradingView's
  own layout it touches, and it is brittle — if TradingView renames
  that class, the chart will overflow under the custom header.
- The hover state `.electron-control:hover { background-color: rgba(0,0,0,0.2); }`
  gives the buttons the familiar darken-on-hover feel.

### 3.3 Window-control buttons (`preload.js:28-96`)

Three near-identical factory functions — `closeButton`, `minimizeButton`,
`maximizeButton` — each return a `<div>` whose innerHTML is an inline
SVG icon (an "X", a horizontal line, and a square outline respectively).
The SVGs are hand-authored 300×300 paths with `fill='currentcolor'`,
so they inherit the text color from TradingView's theme (which is what
makes them automatically look correct on both light and dark themes).

There is some intentional and some accidental commonality:

- All three wrap the icon in a `<div data-role="button" data-name="...">`
  with the same `electron-control` CSS class on the SVG.
- The `minimize` and `maximize` buttons both have `data-name="minimize"`
  in the markup — almost certainly a copy/paste bug in
  `preload.js:80`. It's cosmetic only; the click handlers are bound by
  reference, not by the attribute, so the wrong-named maximize button
  still maximizes.

### 3.4 Click wiring (`preload.js:100-120`)

```js
let close = closeButton();
let minimize = minimizeButton();
let maximize = maximizeButton();

close.addEventListener('click', () => { remote.getCurrentWindow().close(); });
minimize.addEventListener('click', () => { remote.getCurrentWindow().minimize(); });
maximize.addEventListener('click', () => {
  var window = remote.getCurrentWindow();
  if (window.isMaximized()) window.unmaximize();
  else window.maximize();
});
```

This is the only place the preload talks back to Electron. Each click
calls `remote.getCurrentWindow()` to get a proxy to the `BrowserWindow`
from `main.js` and invokes the corresponding lifecycle method.

The maximize button is actually a *toggle*: if the window is already
maximized it unmaximizes, otherwise it maximizes. So unlike a strict
Windows-style maximize button, this one doubles as the restore button.

### 3.5 Mounting the buttons (`preload.js:123-128`)

```js
header();
document.querySelector('#controls-electron').append(minimize);
document.querySelector('#controls-electron').append(maximize);
document.querySelector('#controls-electron').append(close);
```

Order matters: minimize → maximize → close, left to right, matching
Windows convention. (macOS would expect close-min-max on the left, but
the project is clearly Windows-targeted: the README has a `# To build`
fenced block tagged ```` ```batch ````.)

---

## 4. Build and Run

- **Develop:** `npm install` then `npm start` (which runs `electron .`).
  Electron points at `main.js`, opens the frameless window, loads
  tradingview.com, and the preload script decorates the page.
- **Package:** `npm run build` shells out to `npx electron-builder build`.
  With no `build` config in `package.json`, it produces a default
  installer for the host OS in `dist/` (which is gitignored). To target
  multiple OSes, sign binaries, or set an app icon you would need to
  add a `build` block.

---

## 5. Feature Summary

| Feature | Where | What it does |
|---|---|---|
| Frameless window | `main.js:11` (`frame: false`) | Removes OS chrome so a custom title bar can replace it |
| Remote page hosting | `main.js:17` | Loads `tradingview.com/chart/` — the entire app UI is the live website |
| Preload bridge | `main.js:13` + `preload.js:3` | Lets injected DOM call back into Electron via `electron.remote` |
| Custom drag region | `preload.js:13-22` | 40px `-webkit-app-region: drag;` strip across the top |
| Custom min/max/close buttons | `preload.js:28-128` | Inline-SVG buttons wired to `BrowserWindow.minimize/maximize/close` |
| Theme-aware icons | SVG `fill='currentcolor'` in each button | Icons inherit TradingView's text color, so they adapt to its dark/light themes |
| Maximize-restore toggle | `preload.js:114-120` | Single button maximizes or unmaximizes depending on current state |
| macOS-aware quit logic | `main.js:27-29` | Stays running on macOS when all windows close |
| Build pipeline | `package.json` `scripts.build` | One-shot `electron-builder` invocation for default-config installer |

---

## 6. Notable Risks / Caveats (not changed — observational only)

1. **Electron 7.1.2 is unmaintained** and ships with Chromium 78 (2019).
   Any security advisories since then are unpatched. Because the
   renderer loads a live third-party site over the network, this is the
   single biggest concern in the codebase.
2. **`electron.remote` is removed in Electron 14+.** Upgrading requires
   rewriting `preload.js` to use `contextBridge` + `ipcRenderer.invoke`
   with handlers on the main side.
3. **DOM selectors are brittle.** `.chart-page.unselectable` and
   `.js-rootresizer__contents` are TradingView's internal class names;
   if either is renamed by TradingView the header injection will throw
   and the chart layout will break.
4. **Duplicate `data-name="minimize"`** on the maximize button
   (`preload.js:80`) — cosmetic typo, not a functional bug.
5. **`electron-builder` invoked via `npx`** but not declared as a
   devDependency, so the first `npm run build` will pull it from the
   registry. No `build` config means the output is unsigned, unbranded,
   and host-OS-only.
6. **No CSP / no `contextIsolation`.** Anything the loaded
   tradingview.com page (or anything it embeds) executes can reach the
   preload's globals and, transitively, Electron. The trust model is
   "TradingView is trustworthy."
