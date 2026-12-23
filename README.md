# SQ-5 + AR2412 Cutover Guide

Interactive booth changeover webpage for migrating from the Soundcraft Si Impact to the Allen & Heath SQ-5 + AR2412 (Option B: `Ch # = Jack #`, stereo `Ch 45/46` Ambient L/R, 6 Aux + 6 Group, Aviom-style ME-500 patch, and an Aux vs. Groups quick explainer).

## Features
- Zero external CDN dependencies (works offline in the booth)
- Automatic light/dark mode with manual toggle
- Checkboxes persist in browser `localStorage`
- Mobile/tablet friendly responsive layout

## Deployment (Dockhand / Harbor VM)
- Default port: `8095` (`PORT` env override supported)
- Built from `Dockerfile` (`nginx:alpine`) serving `index.html`
