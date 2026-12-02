# Visio Viewer

A lightweight browser-based viewer for Microsoft Visio `.vsdx` files.

## Run

1. Download or clone this repository.
2. Open `index.html` in Chrome or Edge.
3. Select a `.vsdx` file.

The file is processed locally in your browser and is not uploaded. JSZip is loaded from a CDN (with a fallback CDN), so an internet connection is required to load the ZIP library.

## Current scope

- Reads the VSDX ZIP package and page relationships.
- Lists and switches between pages.
- Displays basic shapes, text, fills, outlines, and simple geometry.
- Traverses shapes nested inside Visio groups.
- Renders basic 1-D connectors using their begin/end coordinates.
- Zoom, fit-to-page, and 100% controls.

## Known limitations

This is not a full Microsoft Visio rendering engine. Master-shape inheritance, theme resolution, advanced geometry, group coordinate transforms, connector arrowheads/routing, and exact Visio typography are not fully implemented. Complex diagrams may therefore differ from Microsoft Visio.
