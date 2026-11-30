---
name: notebook-kit
description: Set up, write and preview Observable Notebook Kit notebooks (`@observablehq/notebook-kit`, the `notebooks` CLI, `<notebook>` HTML files). Use when starting a notebook project, writing notebook cells, or when `notebooks preview`/`build` fails.
---

# Observable Notebook Kit

A notebook is an HTML file of `<script>` cells inside `<notebook>`. The package ships no docs, so
read `node_modules/@observablehq/notebook-kit/dist` when something here doesn't cover it (online:
observablehq.com/notebook-kit/kit).

## Project setup (pnpm)

```json
{
  "private": true,
  "type": "module",
  "scripts": {
    "dev": "notebooks preview",
    "build": "notebooks build -- index.html"
  },
  "devDependencies": { "@observablehq/notebook-kit": "^2" }
}
```

- `pnpm-workspace.yaml` needs the fonts hoisted. The default template does
  `@import url("@fontsource-variable/inter/wght.css")` from the project root, and without this
  preview and build fail with `ENOENT … @fontsource-variable/inter/wght.css`. Restart the preview
  server after installing; Vite caches the failed resolve.

  ```yaml
  publicHoistPattern:
    - "@fontsource-variable/*"
  ```

- `.gitignore`: `node_modules/` and `.observable/` (build output goes to `.observable/dist`).
- `build` takes the notebook files as positionals after `--`.
- `preview` has no `--port`. It's Vite on 5173 and moves to the next free port when that's taken.

## File format

```html
<!doctype html>
<notebook theme="air">
  <title>Title</title>
  <script id="1" type="text/markdown">
    # Title
  </script>
  <script id="2" type="module">
    const x = 1;
  </script>
  <script id="3" type="text/html">
    <style>…</style>
  </script>
</notebook>
```

- Every cell needs a unique `id`. `type` picks the language: `module` (JS), `text/x-typescript`,
  `text/markdown`, `text/html`, `application/sql`, `application/vnd.observable.javascript` (OJS),
  `text/x-python`, `text/vnd.graphviz`, `application/x-tex`.
- Cell attributes: `pinned` shows the source, `hidden` hides the output, `output="name"` names an
  expression cell's value.
- Themes are the `theme-*.css` files in `dist/src/styles`: air (default), coffee, cotton,
  deep-space, glacier, ink, midnight, near-midnight, ocean-floor, parchment, slate, stark,
  sun-faded.
- Page CSS goes in a `text/html` cell's `<style>`.

## Cells

- JS cells are reactive like Observable Framework: top-level declarations are visible to every
  cell, and a cell reruns when what it references changes.
- A cell that's a bare expression displays itself. Anything else calls `display(value)`, including
  output inside an `if`.
- `view(element)` displays an input and returns its value, which updates on the element's `input`
  event (`click` for buttons). A custom element works if it has a `value` getter and dispatches
  `new Event("input")`.
- Built in, no import: `width` (reactive), `dark`, `now`, `Mutable`, `Generators`,
  `FileAttachment`, `Inputs`, and lazily loaded from esm.sh: `d3`, `Plot`, `html`, `svg`, `htl`,
  `md`, `tex`, `_`, `aq`, `duckdb`, `echarts`, `vl`, `topojson`, `React`, `ReactDOM`.
- Other packages: `import X from "npm:pkg"` or `"jsr:@scope/pkg"`, both resolved to esm.sh.
- A button that snapshots state, not a live view:
  `const scored = view(Inputs.button([["Score", () => el.value]], {value: null}))`.

## Verifying

Run `pnpm dev` through the preview tools and read the console. To test state without dragging or
typing, change the DOM from `javascript_tool`, then click the notebook's own controls so the
`input` events fire.
