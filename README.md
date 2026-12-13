# Loupe

Loupe is a little visualisation to help you understand how JavaScript's call stack, event loop, callback queue, and Web APIs interact with each other.

**Try it live:** [latentflip.com/loupe](http://latentflip.com/loupe)

**Watch the talk:** [What the heck is the event loop anyway?](https://www.youtube.com/watch?v=8aGhZQkoFbQ) (JSConf EU 2014)

## Why?

When you're learning JavaScript—or trying to explain why `setTimeout(fn, 0)` doesn't run immediately—things like the call stack, Web APIs, and the event loop can feel pretty abstract.

Loupe lets you write real JavaScript, slow it down, and watch what happens at runtime as functions get pushed onto the call stack, timers get handed off to Web APIs, and callbacks wait their turn in the queue.

## Usage

- Write some code in the editor on the left and hit **Save + Run**.
- Watch the call stack, Web APIs, and callback queue animate as your code runs.
- Use **Pause**, **Resume**, **Rerun**, or **Edit** to step through or tweak what's running.

### Listening for DOM events

You can add HTML elements in the gray sandbox box at the bottom-left by clicking **Edit**, then listen for events on them using Loupe's `$.on` helper:

```javascript
$.on("button", "click", function () {
    console.log("hello");
});
```

`"document"` works as a selector too if you want to test things like scroll handlers:

```javascript
$.on("document", "scroll", function () {
    console.log("scrolling!");
});
```

### Settings & sharing

* Click the **tool icon** at the top-left to adjust the **Delay** (`0–2000ms`) or toggle **Simulate Renders** to see how blocking the stack stops the browser from repainting.
* Your code and HTML are saved in the URL (`?code=...`), so you can copy the link to share an example.

## How does this work?

Loupe runs entirely in your browser:

1. It takes your code and parses it with **Esprima** (via **Falafel**).
2. It instruments the AST so Loupe knows where function calls, binary expressions, timeouts, and DOM events happen.
3. It injects `while` loops to slow the code down so you can actually see what's going on.
4. It turns that modified AST back into JavaScript and ships it off to a **Web Worker** (via **Weevil**) to run.
5. As it runs, the instrumentation posts messages back to the UI so React/Ampersand can animate the stack, Web APIs, and queues at the right time.

### Good to know

* Loupe uses Esprima 1.2, so stick to **ES5** syntax (`var`, `function`, etc.).
* `setTimeout` and DOM events via `$.on(selector, event, callback)` are shimmed to show up in the visualisation. Other async APIs like `XMLHttpRequest`, `fetch`, or Promises aren't shimmed.
* The render queue is a simulation—it queues render ticks periodically to show how synchronous code blocks repaints until the call stack clears.

## Running locally

```bash
git clone https://github.com/latentflip/loupe.git
cd loupe
npm install
npm run build
npm start
```

Then open [http://localhost:3051](http://localhost:3051).

* `npm run build` runs `make build` (Browserify + `reactify` for `loupe.bundle.js`, and `autoprefixer` for `loupe.bundle.css`).
* `npm start` serves the app on port `3051` (serve over HTTP rather than `file://` so Web Workers work properly).

## Credits

Built by [Philip Roberts](https://github.com/latentflip) from [&yet](http://andyet.com). Questions? Ping [@philip_roberts](https://twitter.com/philip_roberts) on Twitter.
