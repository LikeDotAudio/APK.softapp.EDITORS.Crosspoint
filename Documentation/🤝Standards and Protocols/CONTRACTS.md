# Contracts kept by EDITORS.Crosspoint

Line numbers are from the tree at the time of writing.

## The CAD block bridge: `cad.like.audio/host@1`

The schema is in EDITORS.CAD.Like.audio `contract/host@1/`. The client is the vendored `vendor/apk-softapp/apk-softapp.js`. It posts to `location.origin` only, and takes messages from `window.parent` only.

| Item | Value | Kept at |
|---|---|---|
| Block type | `crosspoint_matrix` | `js/crosspointModel.js:4` |
| Host link | `connectHost` | `js/crosspointApp.js:41` |
| Block fields | block type `crosspoint_matrix` with `sources[]`, `destinations[]` and the route grid | `js/crosspointModel.js` |
| Editor sends | `editorReady`, `blockChanged`, `blockSave`, `editorClose` | `vendor/apk-softapp/apk-softapp.js:277` |
| Editor receives | `load`, `request` | `vendor/apk-softapp/apk-softapp.js:257` |

## App declaration (`describe`)

Declared with `APKSoftapp.describe()` at `js/crosspointApp.js:19`. The `?` button (F1) shows these lists in the page.

### Inputs

| Name | From | Line |
|---|---|---|
| Matrix block | the CAD (when opened from a drawing), or via Open: the .json or its .ifc twin (APKSoftapp.openModel) | 23 |
| Discovered routers | the bus: things scanners and agents found (kinds in config/discovery.json), shown read-only | 24 |

### Outputs

| Name | To | Line |
|---|---|---|
| Matrix block | the CAD on Save & Return and on every edit; standalone, Save Model writes matrix.json beside its .ifc twin | 27 |
| IFC twin | matrix.ifc (IFC4X3_ADD2) with the .json when standalone: the router an IfcAudioVisualAppliance SWITCHER, sources SINK ports, destinations SOURCE ports, the saved routes APK_CrosspointRoute (js/crosspointIfc.js) | 28 |

### Controls

| Name | How | Line |
|---|---|---|
| Crosspoint buttons | click a cell to make or break that source to destination route | 31 |
| Size | pick the matrix dimension (starts a new empty grid) | 32 |
| 1:1 Diagonal Salvo / Clear All Routes | route source n to destination n, or clear every route | 33 |
| Source / destination names | edit the SRC column and the Destination table in place | 34 |
| Discovered / Open / Save & Return / Close | header buttons | 35 |

Problem codes from `contracts/problems/problems.json`: `bad_json`, `bad_input`, `file_unreadable`, `not_in_cad`, `bus_missing`, `save_failed`.

## Files

- `matrix.json`: the block (sources, destinations, routes).
- `matrix.ifc`: `IfcAudioVisualAppliance` SWITCHER, SINK ports for sources, SOURCE ports for destinations, routes in `APK_CrosspointRoute`.

The IFC code is `js/crosspointIfc.js`. It follows ISO 16739-1:2024 (IFC4X3_ADD2) as ISO 10303-21 text.

## Bus

`APKSoftapp.discoveredPanel` with `kinds` = nmos, ember, router, matrix.

## Configuration files

| File | Keys |
|---|---|
| `config/discovery.json` | `kinds` |

## Shared web files (vendored)

| File | What it gives |
|---|---|
| `vendor/apk-contracts/` | `window.APKContracts`: topic builders, presence rule, problem catalogue, design tokens |
| `vendor/apk-softapp/apk-softapp.js` | `window.APKSoftapp`: host bridge, `describe`, problem cards, `saveModel`, `openModel`, `discovered` |
| `vendor/apk-table/` | `window.APKTable`: every table on the page |
| `/FrontEnd/shared/apk-bus.js` | `window.APKBus`, from the portal, not vendored |

The copies are generated. Do not edit them here. The source is `shared/` in the APK.audio monorepo.

## Exported functions and classes

| Name | Kind | Kept at | What the source says |
|---|---|---|---|
| `CrosspointApp` | class | `js/crosspointApp.js:13` |  |
| `CROSSPOINT_IFC_SCHEMA` | const | `js/crosspointIfc.js:29` |  |
| `crosspointToIfc(block, { name } = {})` | function | `js/crosspointIfc.js:49` | The matrix block (toBlock) as IFC4X3_ADD2 STEP text. |
| `crosspointFromIfc(text)` | function | `js/crosspointIfc.js:146` | An IFC model → the matrix block. |
| `CROSSPOINT_BLOCK_TYPE` | const | `js/crosspointModel.js:4` |  |
| `CrosspointMatrixModel` | class | `js/crosspointModel.js:6` |  |

## Launcher entry and tests

`display.json` names the launcher entry. `npm test` runs `node --test` (`package.json`).

## Audit additions

| Item | Content | Kept at |
|---|---|---|
| Block keys | `type`, `sources[]` (strings), `destinations[]` (strings), `matrix[source][destination]` (boolean) | `js/crosspointModel.js:56` |
| Load rule | a block without both lists is refused; missing cells are off | `js/crosspointModel.js:65` |
| New grid | 8×8 with a 1:1 diagonal; a new size starts again with the diagonal | `js/crosspointModel.js:7`, `js/crosspointApp.js:83` |
| Save meta | `{title: Matrix S×D, filename: matrix}` | `js/crosspointApp.js:107` |
| IFC spine | site, building, storey "Routing"; millimetre | `js/crosspointIfc.js:75` |
| GlobalIds | `ifcGuid('crosspoint', <file stem>, …)`; the type uses `ifcGuid('crosspoint-type', 'S×D')` | `js/crosspointIfc.js:59`, `js/crosspointIfc.js:93` |
| Ports | source `SINK`, `APK_Terminal {TerminalId I<n>, Side input, Group sources}`; destination `SOURCE`, `O<n>`, `output`, `destinations`; both `CABLE`/`AUDIOVISUAL` with `PortNumber` | `js/crosspointIfc.js:103` |
| Routes | `APK_CrosspointRoute.RoutedFrom` on each destination port: the source TerminalIds. Not an `IfcRelConnectsPorts` | `js/crosspointIfc.js:121` |
| Read rule | the first `IfcAudioVisualAppliance` SWITCHER with ports; ports sorted by `PortNumber` | `js/crosspointIfc.js:146` |
| Table ids | `crosspoint-matrix`, `crosspoint-destinations`, `crosspoint-discovered` | `js/crosspointApp.js:138`, `js/crosspointApp.js:149`, `js/crosspointApp.js:50` |
| Global | `window.crosspointApp` | `js/crosspointApp.js:187` |
| `config/discovery.json` | `kinds`: `nmos`, `ember`, `router`, `matrix` | `config/discovery.json:3` |

## Audit coverage

Read in full: `js/crosspointModel.js`, `js/crosspointApp.js`, `js/crosspointIfc.js`, `config/discovery.json`, `display.json`.
Read in part: `index.html` (ids and script tags).
Not read: `css/theme.css`, `package.json`, `README.md`, `scripts/vendor-ifc.mjs` (same bytes, read in EDITORS.AdapterBuddy), `tests/`, `vendor/`.
