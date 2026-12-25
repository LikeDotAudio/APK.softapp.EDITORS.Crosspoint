# Crosspoint Matrix Routing Editor: user manual

This manual uses ASD-STE100 Simplified Technical English.

## Purpose

This editor plans the routes of an audio or video router as a grid. It saves a plan. It never sends a command to a router.

## Before you start

- A web browser.
- The repository served over HTTP. The page uses ES modules, so a `file://` address does not work.

## Start the editor

1. In the APK.audio OS, open **Design → Routing & Matrix → Crosspoint Matrix Routing Editor**.
2. On the portal, open `http://<host>:8080/Softapps/EDITORS/EDITORS.Crosspoint/`.
3. Alone, serve this folder over HTTP and open `index.html`.

The portal serves the copy that is in its image. Rebuild `WEB.Frontend-Assets` after you change this repository.

Without the portal, the page has no bus. File functions still work.

## Screen

![Crosspoint Matrix Routing Editor](../%F0%9F%93%B8Shots/crosspoint.png)

*Standalone page with the default 8 by 8 matrix and its diagonal routes.*

- Rows are sources. Columns are destinations.
- A filled orange cell is a route.
- The header shows the number of active routes.
- **Discovered** lists routers that the bus knows. You cannot edit the list.
- The **?** button at the bottom left (or F1) lists inputs, outputs and controls.

## Operate

### Set the size

1. Select **Matrix Grid**.
2. A new size starts a new grid.

### Make routes

1. Click a cell to connect that source to that destination.
2. Click the cell again to break the route.
3. Press **1:1 Diagonal Salvo** to connect source n to destination n.
4. Press **Clear All Routes** to remove all routes.

### Name and save

1. Edit source names in the SRC column.
2. Edit destination names in the Destination table.
3. Press **Save & Return**.
4. Outside the CAD, it writes `matrix.json` and `matrix.ifc`.

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| **Discovered** shows nothing | No bus, or no router matches `config/discovery.json` | Open in the OS; check the `kinds` list |
| Open shows a problem card | The file has no sources and destinations, or no SWITCHER | Open a file that this editor saved |
| My names are gone | You changed the grid size | Save before you change the size |

## Limits

- The editor never routes a real router.
- The `.ifc` file records a planned salvo, not the live state.
