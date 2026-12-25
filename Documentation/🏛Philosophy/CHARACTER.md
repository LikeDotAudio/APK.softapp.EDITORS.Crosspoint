# Character of EDITORS.Crosspoint

The quotes are lines from this repository.

## Voice

### It states its limit first

> S.describe({ name: 'Crosspoint Matrix', does: 'A router crosspoint grid: which source feeds which destination, as a matrix block for the CAD. It never routes a real router.', inputs: [ { name: 'Matrix block', from: 'the CAD (when opened from a drawing), or via Open: the .json or its .ifc twin (APKSoftapp.openModel)', kind: 'file' }, { name: 'Discovered routers', from: 'the bus: things scanners and agents found (kinds in config/discovery.json), shown read-only', kind: 'bus' },
>
> `js/crosspointApp.js:19`

### The reasoning is in the file header

> (a cable, a patch). A crosspoint is a state inside the one switcher, which a router changes many times a
>
> `js/crosspointIfc.js:20`

### Errors are sentences

> if (!router) throw new TypeError('no crosspoint matrix in this IFC: it has no IfcAudioVisualAppliance SWITCHER');
>
> `js/crosspointIfc.js:151`

### A default that shows the grid works

> Connect 1:1 diagonal by default for (let i = 0; i < Math.min(srcCount, dstCount); i++) { this.matrix[i][i] = true;
>
> `js/crosspointModel.js:12`

## Odd choices and why

- This is the smallest of the matrix tools: one model file, one IFC file and one app file.
- A source port has flow SINK, because the signal goes into the router.

## Scars shared with the family

- The editor uses the one softapp client. It replaced a private block bridge in each editor (see the header of `vendor/apk-softapp/apk-softapp.js`).
- The client shows a problem as a card with a code, a cause, steps and Retry (`showProblem`).
