# Architecture of EDITORS.Crosspoint

Plain ES modules and one HTML page. No build step. No server of its own.

## Flow

```text
index.html
  vendor scripts: APKContracts, APKBus (from the portal), APKSoftapp, APKTable
  js/crosspointApp.js  (the page)
    -> js/crosspointModel.js  (model)
    -> js/crosspointIfc.js  (IFC twin)
  parent window (CAD)  <-- cad.like.audio/host@1: crosspoint_matrix -->  this page
```

## Modules

| File | Lines | First line of its own description |
|---|---:|---|
| `js/crosspointApp.js` | 189 | crosspointApp.js — the Crosspoint editor. The block goes in and out over |
| `js/crosspointIfc.js` | 174 | crosspointIfc.js — THE MATRIX BLOCK'S .IFC TWIN (ROAD-3583). Save Model writes the native matrix block |
| `js/crosspointModel.js` | 73 | Connect 1:1 diagonal by default |

## State and tests

The page holds the model in memory. It writes nothing to `localStorage`. Tests run under Node with `npm test`; they drive the model, the IFC writer and the host link without a browser.
