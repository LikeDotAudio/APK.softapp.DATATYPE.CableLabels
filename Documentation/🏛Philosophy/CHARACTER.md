# DATATYPE.CableLabels character

A label maker that thinks about the finished cable, not only the sheet.

## What it cares about

- **The wrap.** "Text drawn below `printArea.height` ends up on the tail, which reads as a sheet of blank cables once wrapped around the wire." (`js/labelStock.js`).
- **Determinism.** "fixed: the file is a function of the runs, never of the clock" (`js/cableIfc.js:27`).
- **Standards over private formats.** "Everything is ISO 16739 or an APK_ set" (`js/cableIfc.js`).
- **Fixes a person can follow.** An empty import says what the header row needs.

## Voice

Dense header comments that draw the object tree of the model, and short emoji-free code. It credits its origin: "Ported from OneThing gui-shell/labels and 190_panels" (`js/labels.js:2`).

## Odd choices

- `IfcOpenShell` checks the export only in a test script, because it is LGPL and "never vendored, never loaded by the page" (`scripts/validate-ifc.py`).
- A port ends one connection in IFC, so a second run on one connector gets a fanned port that the reader folds back.

## Scars

The old `js/labels.js` still draws an HTML sheet from a different field set (`srcDevice`, `dstPort`). The new layout code does not use it.
