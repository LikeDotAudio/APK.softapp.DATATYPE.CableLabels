# DATATYPE.CableLabels architecture

A static page with ES modules; no build step.

| File | Role |
|---|---|
| `index.html` | shell: three setting tabs, preview, run grid, Discovered panel |
| `js/cableWizardApp.js` | the app: state, events, CSV, Open and Save |
| `js/cableHost.js` | CAD block in and out (`cad.like.audio/host@1`) |
| `js/cableTable.js` | the run grid as `APKTable` `cable-labels-runs` |
| `js/labelStock.js` | sheet geometry |
| `js/labelFields.js` | token vocabulary and presets |
| `js/labelLayout.js` | rows, fit, pagination |
| `js/labelSheetSvg.js` | SVG sheet with the 100 mm scale line |
| `js/wrapText.js`, `js/labelPrintableText.js` | wrapping and printable characters |
| `js/cableIfc.js` | IFC4X3 twin, write and read |
| `js/labels.js` | earlier HTML sheet helper |
| `config/discovered.json` | kind filter for the Discovered panel |
| `scripts/` | IFC codec vendoring and IfcOpenShell check |
| `vendor/` | contracts, SDK and table bundles |

Flow: runs (sample, CSV, `.json`, `.ifc`, CAD block or bus) go to `layoutSheets`, then to an SVG page, then to the browser print dialog. Printing uses the `@media print` rules in `index.html`.
