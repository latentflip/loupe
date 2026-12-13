# Loupe

**A visualiser for JavaScript's call stack, Web APIs, callback/task queue, event loop, and rendering behavior.**

- **Live demo:** http://latentflip.com/loupe
- **Reference talk:** [What the heck is the event loop anyway?](https://www.youtube.com/watch?v=8aGhZQkoFbQ) - Philip Roberts, JSConf EU 2014
- **GitHub:** https://github.com/latentflip/loupe

Loupe is a small browser application built in 2014 by [Philip Roberts](https://github.com/latentflip) from &yet. It turns JavaScript source into an animated, step-by-step execution so that users can see how synchronous calls, timers, DOM events, callbacks, and the event loop interact.

The bundled project is **not an editor or debugger for arbitrary modern JavaScript**. It is an educational, deliberately slowed-down simulation with explicit support for a few browser APIs.

## How Loupe relates to the event loop

Loupe is designed around the model demonstrated in the reference lecture:

1. JavaScript executes synchronously in a single call stack.
2. Browser Web APIs handle work outside the JavaScript call stack, including timers and DOM event listeners.
3. When an asynchronous operation finishes, its callback is placed in a task/callback queue.
4. The event loop moves a queued callback onto the call stack only when the stack becomes empty.
5. Rendering is a separate browser concern. Loupe can optionally display a simulated render queue to illustrate that synchronous work can prevent rendering until the stack clears.

Synchronous work is slowed by injected busy-wait loops, which makes each instrumented operation visible. The simulated delay is configurable from 0 to 2000 ms in the settings panel.

## Using the application

### Code editor

1. Open the application.
2. Write JavaScript in the Ace editor on the left.
3. Click **Save + Run**.
4. Loupe highlights the instrumented source nodes as they execute and animates the call stack, Web APIs, and callback queue.

While stopped, the editor switches to an annotated view with **Edit**, **Rerun**, **Pause**, and **Resume** actions.

### HTML sandbox

The gray panel at the bottom-left is a custom HTML sandbox.

1. Click **Edit** in the bottom-left panel.
2. Enter HTML in the Ace editor.
3. Click **Save** to place the HTML in the sandbox.
4. Use element selectors from JavaScript with Loupe's DOM event helper.

For example:

```js
$.on("button", "click", function () {
    console.log("hello");
});
```

The helper listens for DOM events and sends the callback through Loupe's Web API and callback queue simulation. The special selector `"document"` is also supported and registers the listener on `document`.

### Settings

Click the tool icon at the top-left to open the settings panel:

- **Delay** controls the amount of simulated slowdown for instrumented execution.
- **Simulate Renders** enables the optional render-queue panel.

The current code and HTML are encoded into the URL query parameter, allowing a Loupe example to be shared as a link.

## How it works

Loupe runs entirely in the browser and does not execute user code on a server.

### 1. Parse and instrument

[`lib/instrument-code.js`](lib/instrument-code.js) uses **Falafel** and **Esprima** to parse the source and walk AST nodes. It adds instrumentation around:

- `CallExpression`
- `BinaryExpression`
- `ExpressionStatement`

The instrumentation sends `node:before` and `node:after` messages and inserts Loupe's delay function between events. It also rewrites `console.log(...)` calls to the Loupe console bridge so output can be reported from the worker.

[`lib/wrap-insertion-points.js`](lib/wrap-insertion-points.js) and [`lib/text-cursor.js`](lib/text-cursor.js) attach span elements to source ranges. These spans are then highlighted in the annotated editor as corresponding nodes execute.

### 2. Build worker code

[`models/code.js`](models/code.js) is the execution coordinator. Its `makeWorkerCode()` pipeline:

1. Prepends the console plugin.
2. Prepends the DOM event-query plugin.
3. Adds Loupe's delay machinery and a shimmed `setTimeout`.
4. Creates a worker with **Weevil**.

The injected delay implementation uses short busy-wait slices and sends delay messages back to the UI. The configurable `Delay` setting changes that simulated duration.

The shimmed `setTimeout` records timer creation, start, and completion events. It sends these events to the UI, pauses timers for the simulation, and places callbacks on the simulated callback queue.

### 3. Observe execution

[`loupe.js`](loupe.js) owns the application store and connects worker events to Ampersand collections:

- Call stack frames
- Web API registrations
- Callback/task queue entries
- Optional render queue entries

The React components in [`components/`](components/) render those collections.

### 4. Handle DOM events

[`lib/plugins/query.js`](lib/plugins/query.js) provides the worker-side `$` object and the browser-side listener bridge:

- `$.on(selector, event, callback)` is installed in worker code.
- The browser side uses `document.querySelectorAll(...)` or `document` to add real DOM listeners.
- An event moves a callback into the task queue and sends a callback completion event when the callback finishes.

### 5. Share and resume

[`router.js`](router.js) loads an example by default and decodes code/HTML from the `code` URL parameter. [`models/code.js`](models/code.js) stores pause state, including timer remaining time and DOM event history, so execution can resume.

## Local development

Loupe is a legacy 2014 JavaScript project. It uses `make`, Browserify 5, React 0.12, Ampersand, and an old static server package.

### Prerequisites

- A recent Node.js/npm may install and run some parts, but old native/module behavior can differ.
- The build Makefile is written for `/bin/bash` and Unix-style tools.
- The original environment in `npm-debug.log` used **Node.js 0.10.33** and **npm 1.4.28**.
- GNU Make, plus npm's local `.bin` directory, must be available.

On Windows, the Makefile's `/bin/bash` and Unix build assumptions may require Git Bash/MSYS or WSL and an appropriate old Node toolchain.

### Install dependencies

From the repository root:

```sh
npm install
```

There is no lockfile in this repository, so dependency resolution can vary on modern npm.

### Build

```sh
npm run build
```

This executes `make build`:

- Browserify bundles `loupe.js` and JSX components with `reactify` into `loupe.bundle.js`.
- Autoprefixer processes `loupe.css` into `loupe.bundle.css`.

The checked-in [`loupe.bundle.js`](loupe.bundle.js) and [`loupe.bundle.css`](loupe.bundle.css) are already build artifacts and can be served directly.

### Run locally

```sh
npm start
```

The `start` script runs `building-static-server -p 3051`. After startup, open:

```text
http://localhost:3051/
```

You can also serve the repository root with any compatible static HTTP server. Use HTTP rather than opening `index.html` with a `file://` URL, because the app creates workers and uses pushState routing.

### Tests

The package has no `test` script. A Tape test exists at [`tests/text-cursor-test.js`](tests/text-cursor-test.js), but it currently references `../text-cursor` rather than [`lib/text-cursor.js`](lib/text-cursor.js), and no test runner is configured in `package.json`.

## Project structure

```text
loupe/
├── index.html                 Browser entry; loads loupe.bundle.css and loupe.bundle.js
├── loupe.js                   Application entry and store/event wiring
├── loupe.jsx                  Duplicate of loupe.js kept in the repository
├── loupe.css                  Main application styles
├── loupe.bundle.js            Checked-in Browserify bundle
├── loupe.bundle.css           Checked-in prefixed stylesheet
├── Makefile                   Browserify and CSS build rules
├── package.json               Dependencies and npm scripts
├── router.js                  Ampersand routes and default/share-code loading
├── components/                React UI components
│   ├── app.jsx                Main layout and help modal
│   ├── ace-editor.jsx         Brace/Ace editor wrapper
│   ├── editor.jsx             JavaScript editor and run controls
│   ├── html-editor.jsx        HTML sandbox editor
│   ├── call-stack.jsx         Call stack visualization
│   ├── web-apis.jsx           Web API list
│   ├── callback-queue.jsx     Callback/task queue
│   ├── render-queue.jsx       Optional render queue
│   ├── settings-panel.jsx     Delay and render settings
│   └── event-loop-spinner.jsx Event-loop animation
├── lib/
│   ├── instrument-code.js     Falafel/Esprima AST instrumentation
│   ├── wrap-insertion-points.js
│   │                           Source-to-HTML span wrapping
│   ├── text-cursor.js         Source cursor used by wrapping
│   ├── delay.js               Busy-wait slowdown implementation
│   ├── tag.js                 Small HTML tag helpers
│   └── plugins/
│       ├── console.js         Worker-to-console bridge
│       └── query.js           $.on DOM event bridge
├── models/
│   ├── code.js                Instrumentation, worker, pause/resume logic
│   ├── callstack.js           Call stack collection
│   ├── apis.js                Timer and DOM event Web API models
│   ├── callback-queue.js      Callback/task queue collection
│   ├── render-queue.js        Simulated render queue
│   └── ...                    Related Ampersand model/collection helpers
├── tests/
│   └── text-cursor-test.js    Tape unit test for TextCursor
├── demo.html                  Small standalone stack/event-loop demo
├── templates.js               Legacy template/model prototypes
└── app.css                    Legacy prototype stylesheet
```

## Known limitations

- Loupe targets JavaScript syntax supported by the 2012-era Esprima 1.2.x and Falafel 0.3.x toolchain. Modern ES6+ syntax such as `const`, `let`, arrow functions, classes, `async`/`await`, and Promises is not a supported execution target.
- Instrumentation is intentionally limited to `CallExpression`, `BinaryExpression`, and `ExpressionStatement` AST nodes. It does not provide complete tracing for every JavaScript construct.
- `setTimeout` is explicitly shimmed inside the worker and shown in the Web APIs panel.
- DOM events are supported through Loupe's helper: `$.on(selector, event, callback)`. Normal direct calls to DOM APIs are not fully simulated through Loupe's own callback pipeline.
- XHR/AJAX, `fetch`, `requestAnimationFrame`, Promise jobs/microtasks, and Node-style APIs are not implemented shims in Loupe's code. They will not appear in the visualisation in the same way that timers and `$.on` callbacks do.
- The delay is implemented with busy-wait loops, so execution may consume CPU and timing may vary by browser and machine.
- Pause/resume preserves timer and DOM-event simulation state but is not a general-purpose debugger or an exact replay of browser scheduling.
- The render panel is a **simulation**: Loupe creates render entries on a timer and shifts them when the stack clears. It does not measure or control the host browser's actual rendering pipeline.
- The UI uses React 0.12-era APIs and old Ampersand/browser libraries. It is expected to be best suited to study and demonstration rather than modern production use.
- This repository contains legacy bundles and prototype files (`loupe.jsx`, `templates.js`, `app.css`, `demo.html`) in addition to the active entry point and build. Only `loupe.js`, `loupe.css`, the current components, models, and libraries are used to build the active application.

## Credits

Created by [Philip Roberts](https://github.com/latentflip) of &yet, with inspiration from:

- [What the heck is the event loop anyway? | JSConf EU 2014](https://www.youtube.com/watch?v=8aGhZQkoFbQ)
- [Live Loupe demo](http://latentflip.com/loupe)
