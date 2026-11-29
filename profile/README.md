<p align="center">
  <a href="https://codelightjs.github.io/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/codelightjs/.github/main/profile/logo-dark.svg">
      <img src="https://raw.githubusercontent.com/codelightjs/.github/main/profile/logo.svg" alt="codelight.js" width="330">
    </picture>
  </a>
</p>

<p align="center"><b>Syntax highlighting for code that streams in.</b><br>AI chat replies arrive a few characters at a time. codelight.js highlights each line once, when it's finished, and only redraws the line still being written. No flicker, no slowdown, no dependencies.</p>

<p align="center">
  <a href="https://codelightjs.github.io/"><b>Live demo</b></a> ·
  <a href="https://github.com/codelightjs/codelight.js">GitHub</a> ·
  <a href="https://www.npmjs.com/package/codelight.js">npm</a> ·
  <a href="https://github.com/codelightjs/codelight.js/blob/main/docs/README.md">Docs</a>
</p>

<p align="center">
  <a href="https://codelightjs.github.io/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/codelightjs/codelight.js/main/assets/streaming-dark.png">
      <img src="https://raw.githubusercontent.com/codelightjs/codelight.js/main/assets/streaming.png" alt="An AI chat reply streaming in, with a TypeScript code block highlighted line by line as it arrives" width="100%">
    </picture>
  </a>
</p>

## Try it

**On any page**, no build step:

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/codelight.js/build/styles/default.min.css">
<script src="https://cdn.jsdelivr.net/npm/codelight.js/build/codelight.min.js"></script>
<script>codelight.highlightAll();</script>
```

**For a streaming reply**, write each chunk as it arrives:

```js
const view = codelight.mount(codeElement, { lang: "python" });
view.write(chunk);
```

**In React**: `npm install codelight.js`, then `<CodeLight code={reply} lang="ts" />`.

## Why codelight.js

| | |
|---|---|
| ⚡ **Built for streaming** | Each token costs one short line of work, however long the code already is. |
| 🧩 **Half-finished Markdown** | Finds code blocks in a reply that's cut off mid-stream, including unclosed fences. |
| 📦 **8.4 KB, no dependencies** | All 19 languages in one file. |
| 🌗 **Light and dark themes** | Every colour is a CSS variable and meets WCAG AA contrast. |
| 🔌 **Works anywhere** | A script tag, any bundler, or React with server rendering. |

## Repositories

| Repo | What it is |
|---|---|
| [codelight.js](https://github.com/codelightjs/codelight.js) | The library: source, docs, tests and releases |
| [codelightjs.github.io](https://github.com/codelightjs/codelightjs.github.io) | The website and live demo |

<sub>MIT licensed. Built by <a href="https://github.com/ckgiri">CK Giri</a>.</sub>
