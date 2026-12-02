# Visio Viewer

A lightweight browser-based viewer for Microsoft Visio `.vsdx` files.

## Run

1. Download or clone this repository.
2. Open `index.html` in Chrome or Edge.
3. Select a `.vsdx` file.

The file is processed locally in your browser and is not uploaded. JSZip is loaded from a CDN, so an internet connection is required to load the ZIP library.

## Current scope

- Reads the VSDX ZIP package and page relationships.
- Lists and switches between pages.
- Displays basic shapes, text, fills, outlines, and some simple geometry.
- Zoom, fit-to-page, and 100% controls.

This is an early viewer, not a full Visio rendering engine. Complex connectors, themes, master shapes, advanced geometry, grouped shapes, and exact Visio typography may not render identically to Microsoft Visio.
