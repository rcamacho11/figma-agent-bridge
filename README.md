<div align="center">

<img src="assets/logo.svg" alt="Figma Agent Bridge logo: a bridge carrying dots in the Figma colours" width="320">

# Figma Agent Bridge

**Run scripts in the open Figma file from your terminal, or from an AI agent.**<br>
Build UI and UX screens in code and get PNGs back for a design doc.

![Figma plugin](https://img.shields.io/badge/Figma-plugin-F24E1E?logo=figma&logoColor=white)
![Node.js 18+](https://img.shields.io/badge/node-18%2B-5FA04E?logo=nodedotjs&logoColor=white)
![No dependencies](https://img.shields.io/badge/dependencies-none-3A8F36)
![Localhost only](https://img.shields.io/badge/network-localhost%20only-2F6FEB)
![Claude Code](https://img.shields.io/badge/works%20with-Claude%20Code-D97757?logo=anthropic&logoColor=white)
![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue)

[Overview](#overview) · [How it works](#how-it-works) · [Quick start](#quick-start) · [Writing scripts](#writing-scripts) · [resumesx library](#resumesx-design-library) · [Behaviour](#behaviour-and-limits) · [Testing](#testing) · [License](#license)

</div>

---

## Overview

Figma has no API for drawing into a file from outside it. This repo adds one: a small Figma plugin, **Claude Script Runner**, that takes scripts from a local bridge and runs them inside the open file with the full plugin API. An agent such as Claude Code can then build screens, components and click-through prototypes, and read back the PNGs it exported.

| | |
|---|---|
| **What it is** | A Figma development plugin plus a local bridge and command line runner |
| **Used for** | UI and UX work only: screens, mockups, components, click-through flows |
| **Not for** | Diagrams (architecture, sequence, state, ERD, CFG): those are draw.io |
| **Runtime** | Node.js, standard library only. No `npm install`. |
| **Network** | `127.0.0.1:3055` only. The plugin may reach nothing else. |
| **Output** | Figma pages and frames, PNG exports, and whatever the script returns |

## How it works

```mermaid
flowchart LR
    RUN["run.js<br/>terminal or agent"] -- "POST /run<br/>+ token" --> BRIDGE["bridge.js<br/>127.0.0.1:3055"]
    PLUGIN["Claude Script Runner<br/>plugin window in Figma"] -- "GET /next<br/>long-poll" --> BRIDGE
    PLUGIN -- "POST /export<br/>one PNG" --> BRIDGE
    PLUGIN -- "POST /result" --> BRIDGE
    BRIDGE -- PNGs --> OUT[("--out folder")]
    BRIDGE -- "result + log" --> RUN
```

1. **`run.js`** reads the script, starts the bridge in the background if it isn't running, and posts the script to it.
2. **`bridge.js`** queues the script for the right Figma file. Each open plugin window long-polls it for work.
3. **The plugin** (`code.js` + `ui.html`) runs the script inside Figma, sends each PNG as soon as it is exported, then sends the result.
4. **`run.js`** prints the log and the result, and exits.

### Security

`/run` only answers a caller that holds the random token the bridge writes to `.bridge-token` when it starts, and it sends no CORS headers, so a web page open in a browser cannot queue a script. The bridge listens on `127.0.0.1` only, and the plugin manifest allows no network domains outside development.

## Quick start

### Prerequisites

- Figma desktop app
- Node.js 18 or newer

### Set up, once

1. Figma desktop: **Plugins › Development › Import plugin from manifest**, and pick `manifest.json` in this folder.
2. Open the file to draw in, then **Plugins › Development › Claude Script Runner**. Keep its window open.

### Use

```bash
node run.js --status                             # no bridge, no plugin, or connected
node run.js scripts/<screen>.js --out <folder for PNGs>
node run.js -e "return figma.currentPage.name"
```

| Option | Meaning |
|---|---|
| `--out <folder>` | Where exported PNGs are saved. Default: the current folder |
| `--timeout <seconds>` | How long `run.js` waits for the result. Up to 600 |
| `--file "<name>"` | Which Figma file to run in, when more than one is connected. Case does not matter |
| `-e "<code>"` | Run a one line script instead of a file |
| `--status` | Show whether the bridge is up and which files are connected |

Several script files can be given at once; they are joined in order, so a shared library can come first.

## Writing scripts

A script is the body of an async function with four names in scope:

| Name | What it is |
|---|---|
| `figma` | The Figma plugin API |
| `h` | Drawing helpers from the top of `code.js`: `font`, `page`, `board`, `frame`, `text`, `box`, `arrow`, `hex`, `paint` |
| `exportPng(node, 'name.png', scale = 2)` | Saves a PNG into the `--out` folder. Returns `null` if Figma did not render it within 15 seconds |
| `log(...values)` | Prints through `run.js` |

Whatever the script returns is sent back as the result. Re-running a script replaces the board of the same name.

```js
await h.font('Inter');
await h.page('Screens');
const board = h.board({ name: 'Hello', w: 640, h: 360 });
h.text(board, 'Hello from the terminal', { x: 40, y: 40, size: 32, weight: 'Bold' });
await exportPng(board, 'hello.png');
return board.id;
```

> Scripts run in Figma's sandbox: no object spread, no `?.`, no `??`.

## resumesx design library

`scripts/resumesx/` holds the design library for [resumesx](https://github.com/rcamacho11/resumesx). Files are joined in order:

```bash
cd scripts/resumesx
node ../../run.js icons.js lib.js components.js --out <folder>   # page "resumesx / Components"
node ../../run.js icons.js lib.js dashboard.js --out <folder>    # page "resumesx / Screens"
```

| File | Purpose |
|---|---|
| `icons.js` | Material icon paths, generated from the app's `node_modules/@mui/icons-material` |
| `lib.js` | Theme tokens as Figma variables (named as in `theme.ts`), fonts, and builders |
| `components.js` | One Figma component per React component, under the same name. Rebuilds the page, so re-run every screen script after it |
| `interactions.js` | Click behaviour on the components (delete arms, filter chips toggle) |
| `dashboard.js` | `DashboardPage`, made only of instances. Copy it to start a new screen |
| `screens.js` | The pages behind the dashboard, each its own frame: `AccountPage`, `TemplatesPage`, `TemplatesPage / Resume` and `BillingPage` |
| `prototype.js` | Makes the dashboard clickable and links it to the pages. Each open state (menu, dialogs, add form, status list) is a clone of the screen, linked by click |

**Full rebuild order:** `components.js` → `interactions.js` → `dashboard.js` → `screens.js` → `prototype.js`.

## Behaviour and limits

<details>
<summary><b>The bridge</b>: starting, stopping and logs</summary>

<br>

`run.js` starts the bridge in the background when it is not running and leaves it running; what the bridge prints then goes to `.bridge.log`. `node bridge.js` still works when you want it in a terminal. To stop a background bridge, end its process; `http://127.0.0.1:3055/status` shows the process id as `pid`.

The bridge prints one line when a plugin window connects or goes, and one when a script starts, saves a PNG, ends, fails or is turned away.

</details>

<details>
<summary><b>More than one Figma file</b></summary>

<br>

The plugin window can be open in more than one Figma file. `node run.js --status` lists the files, and `--file "<name>"` sends a script to one of them. With two files connected and no `--file`, `run.js` refuses to guess and lists them.

</details>

<details>
<summary><b>Queueing and timeouts</b></summary>

<br>

- With the plugin window closed, a script is turned away within 10 seconds instead of waiting for its `--timeout`. A script may run for up to 600 seconds.
- Scripts run one at a time in each file. A second `run.js` waits until the first script has finished in Figma, even when the first one has passed its `--timeout`: `run.js` then exits with code 2 and says the script is still running, and the next script starts when it really ends.
- Closing and reopening the plugin window drops a script that never ends.
- If the bridge is restarted while a script runs, the plugin window keeps its result and sends it again until the bridge answers.

</details>

<details>
<summary><b>PNG exports</b></summary>

<br>

PNG exports stall while the Figma window is minimised or covered. `exportPng` skips an export after 15 seconds, says so and returns `null`; bring Figma to the front and run again to get the PNG. Each PNG is written to the `--out` folder the moment it is exported, so a script that fails later keeps the ones it had made. One PNG can be up to 96 MB.

</details>

<details>
<summary><b>The plugin window</b></summary>

<br>

The plugin window shows the file it is in, what is running and for how long, and under that how the last script ended; an error stays there in red until another script takes its place.

After changing `code.js` or `ui.html`, close the plugin window and run it again.

</details>

## Testing

The bridge is tested with Node's built-in test runner against a stand-in for the plugin. No Figma is needed:

```bash
node --test
```

The tests cover the bind address, cold start, PNG exports, logging, running with no plugin, one script at a time per file, `run.js` itself, and two plugin windows at once.

## Repository layout

```text
.
├── manifest.json     # Figma plugin manifest (localhost only)
├── code.js           # plugin: runs scripts in Figma, drawing helpers h
├── ui.html           # plugin window: status, long-poll, PNG and result upload
├── bridge.js         # local bridge on 127.0.0.1:3055, no dependencies
├── run.js            # command line runner, starts the bridge when needed
├── scripts/
│   └── resumesx/     # resumesx design library and screens
├── test/             # node --test suites and a plugin stand-in
└── LICENSE           # Apache-2.0
```

## License

[Apache-2.0](LICENSE)
