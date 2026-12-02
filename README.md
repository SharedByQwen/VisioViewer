# Visio Viewer

A browser-based, local Microsoft Visio `.vsdx` viewer.

## Fastest way to use (no installation)

1. Open [VisioViewer-Standalone.html](VisioViewer-Standalone.html).
2. Click **Download raw file** in GitHub.
3. Open the downloaded HTML file in Chrome or Edge.
4. Choose a `.vsdx` file.

The standalone HTML embeds the converter and all dependencies. It works offline after download; no Visio, Office, Python, Node.js, server, extension, or CDN is needed. The VSDX is parsed locally and is not uploaded.

## Project files

- `index.html` — regular viewer using local companion assets.
- `VisioViewer-Standalone.html` — single-file offline version.
- `libvisio.js` — full-featured VSDX-to-SVG converter.
- `jszip.min.js` — bundled ZIP reader.
- `viewer.js`, `viewer.css` — viewer interface and styling.

The converter is derived from [yeager/visio-viewer-extension](https://github.com/yeager/visio-viewer-extension). See [third-party notices](THIRD_PARTY_NOTICES.md) for licenses.
