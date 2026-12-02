# Visio Viewer

A browser-based, local Microsoft Visio `.vsdx` viewer.

## Run

- **GitHub Pages:** open the repository's published Pages site, if enabled.
- **Offline/local:** download the repository (or at least `index.html`, `viewer.css`, `viewer.js`, `libvisio.js`, and `jszip.min.js`) into the same folder, then open `index.html` in Chrome or Edge.

Choose a `.vsdx` file using the file button or drag it into the page. No Visio, Office, Python, Node.js, server, or external CDN is required. The document is parsed locally in the browser and is not uploaded.

## Rendering

The viewer now uses a full-featured JavaScript VSDX-to-SVG converter derived from [yeager/visio-viewer-extension](https://github.com/yeager/visio-viewer-extension), rather than the earlier hand-written basic shape renderer.

Supports multi-page documents, grouped shapes, masters, connectors and arrows, geometry, themes, fills, line styles, shadows, embedded images, and formatted text.

See [third-party notices](THIRD_PARTY_NOTICES.md) for bundled library licenses.
