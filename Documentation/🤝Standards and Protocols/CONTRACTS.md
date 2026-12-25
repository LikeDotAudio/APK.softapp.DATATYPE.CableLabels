# DATATYPE.CableLabels contracts

## CAD bridge (`cad.like.audio/host@1`, through `APKSoftapp.connectHost`)

| Item | Value | Kept at |
|---|---|---|
| Editor name | `Cable Label Wizard` | `js/cableHost.js:7` |
| Block type | `cable_labels` | `js/cableHost.js:8` |
| Block shape | `{type, stockId, config, runs}` | `js/cableHost.js:28-30` `toBlock` |
| Accepted on load | `runs[]` (used as given), `cables[]` or a bare list (normalised), `stockId`, `config` (merged over the current one) | `js/cableHost.js:37-46` `fromBlock`, `js/cableWizardApp.js:327-343` |
| Messages | page sends `editorReady {editor, blockType}` and `blockSave {block, meta}`; receives `load {block, meta:{blockName,title}}` and `request` | `js/cableHost.js:70-81`, `tests/host.test.mjs:25-37` |
| Save meta | `title` = `Cable Labels (N runs)`, `filename` = `cable_labels` | `js/cableHost.js:32-34` |

A block that sets nothing, or names an unknown `stockId`, raises a `bad_input` card (`js/cableWizardApp.js:24-33`); an unknown stock falls back to `mr610` (`js/labelStock.js:63-66`).

## Run record

`id, wireNumber, source, sourceConnector, destination, destConnector, wireType, sourceRoom, destinationRoom, sourceRoomPath, destinationRoomPath, color, sourceDeviceId` (`js/cableIfc.js:29-30`). Aliases, only for `cables[]` and bare lists: `number/label`, `fromDevice/from`, `fromPort`, `toDevice/to`, `toPort`, `type`; defaults `cbl_<n>`, `CBL-<n>`, `SRC`, `DEST`, `SIGNAL` (`js/cableHost.js:11-25`). A run from a discovered device is keyed by MAC, serial or agent, never by IP (`js/cableHost.js:49-64`).

## Config and tokens

`config = {rows[3], forceAllCaps, bothEnds, endMarker: none|ab|srcdest|swap, startOffset}`; defaults true, true, `ab`, 0 (`js/cableWizardApp.js:38-44`). `ab` adds `(A)`/`(B)`, `srcdest` adds `[SRC]`/`[DEST]`, `swap` swaps rows 2 and 3 on end B (`js/labelLayout.js:71-94`). Tokens `{wireNumber} {source} {destination} {sourceConnector} {destConnector} {wireType} {sourceRoom} {destinationRoom} {sourceRoomPath} {destinationRoomPath} {color} {code}` (`js/labelFields.js:25-38`); default rows at `:58-62`. An unknown token stays as typed (`js/labelLayout.js:13-17`). Scan code text: `APK:CBL:<run id>`, only for a numbered run; `N/A`, `TBD`, `?`, four or more zeros, `NONE`, `UNASSIGNED`, `--` count as unnumbered (`js/labelFields.js:8-20`). Printed text is reduced to Latin-1 and WinAnsi extras, with ASCII substitutes for arrows and comparisons (`js/labelPrintableText.js:7-22`). Font steps 7, 6, 5 pt, wrapping down to 3 pt; text is never cut (`js/labelLayout.js:22-57`).

## Label stock (millimetres)

| Id | Sheet | Grid (across x down) | Print area | Kept at |
|---|---|---|---|---|
| `mr610` (default) | 215.9 x 279.4 | 8 x 4 | 25.4 x 19.1 | `js/labelStock.js:22-34` |
| `mr610-tall-flag` | same | 8 x 4 | 25.4 x 25.1 | `js/labelStock.js:37-43` |
| `mr610-a4` | 210 x 297 | 8 x 4 | 25.4 x 19.1 | `js/labelStock.js:46-58` |

Label 25.4 x 57.2; pitch 25.4 x 67.2. The preview draws a 100 mm scale check line (`js/labelSheetSvg.js:66-74`).

## Files

- **Block `.json`**: the block above. Open also accepts `{cables:[…]}` or a list (`js/cableWizardApp.js:486-522`).
- **CSV in**: header row with at least one of the CSV fields, then one run per line (`js/cableWizardApp.js:433-469`). The reader splits on every comma, so a quoted value with a comma does not survive. Unknown columns are kept in the run; ids are `cbl_imp_<line>`.
- **CSV out**: `wireNumber, source, sourceConnector, destination, destConnector, wireType, sourceRoom, destinationRoom, color`, values quoted, file `cable_labels_<YYYY-MM-DD>.csv` (`js/cableWizardApp.js:418-431`).
- **IFC4X3_ADD2** (`js/cableIfc.js:26`, `:53` `cablesToIfc`, `:179` `cablesFromIfc`): length unit mm; Project, Site, Building, Storey `Cable labels`; one `IfcCableSegment` per run (Name = Tag = cable number), typed by `IfcCableSegmentType` per cable type; ports `A` (SINK) and `B` (SOURCE); devices are `IfcDistributionElement` with `IfcDistributionPort` per connector; links are `IfcRelConnectsPorts` (`:111-155`). `APK_Connection.CableColour`; `APK_CableLabel` with `RunId, SourceRoom, DestinationRoom, SourceRoomPath, DestinationRoomPath, SourceDeviceId, Extra` (JSON of unknown columns) (`:145-154`). A second cable at one connector gets its own port `"<connector> / <cable>"` with `APK_Terminal.FansOutOf = port:<connector>` (`:100-109`, `:204-205`). The time stamp is fixed (`:27`), so the same runs write the same bytes. Any `IfcCableSegment` model opens (`:179-182`).
- **Save Model** (standalone): `cable_labels.ifc` then `cable_labels.json` (`js/cableWizardApp.js:347-371`, `tests/cableIfc.test.mjs:91`).

## Bus and configuration

The **Discovered** panel reads `Device/<kind>/<id>` (leaves such as `device_class`, `ips`) through `APKSoftapp.discoveredPanel` and `/FrontEnd/shared/apk-bus.js` (`index.html:378`, `js/cableWizardApp.js:284-303`). `config/discovered.json` holds `kinds` (words, case-insensitive); an empty list means everything. The `discovered` test also accepts `config/discovery.json` and a `collections` key.

## Script order and globals

`index.html:377-380` loads `apk-contracts.global.js`, `/FrontEnd/shared/apk-bus.js`, `apk-softapp.js`, then the module; `apk-table.js` loads in the head. The app sets `window.cableWizard` (`js/cableWizardApp.js:528`). Table ids `cable-labels-runs` (`js/cableTable.js:29`) and `cable-labels-discovered` (`js/cableWizardApp.js:295`). Module exports: `cableHost.js` (`EDITOR, BLOCK_TYPE, normalizeRuns, toBlock, blockMeta, fromBlock, runFromThing, connectCableHost`), `labelLayout.js`, `labelSheetSvg.js`, `labelStock.js`, `labelFields.js`, `wrapText.js`, `cableIfc.js`. `js/labels.js` (`generateCableLabel`, `formatAverySheetHtml`) is used only by `tests/labels.test.mjs`, not by the page.

## App description, problem codes and manifest

`APKSoftapp.describe` at `js/cableWizardApp.js:62-86`; codes `bad_json, bad_input, file_unreadable, config_invalid, save_failed`. `display.json` has `name, icon, group, subGroup, stage "07c", description, app` (no `id`, no `topic`). `package.json` 2.0.0.

## Command line

| Command | Result |
|---|---|
| `npm test` | `node --test tests/*.test.mjs` |
| `node scripts/vendor-ifc.mjs [--check]` | writes `vendor/apk-contracts/apk-ifc.js` from `contracts/src/ifc`; `--check` exits 1 on drift; skips without the contracts checkout (`scripts/vendor-ifc.mjs:56-71`) |
| `python3 -I scripts/validate-ifc.py file.ifc …` | one JSON line per file (`file, schema, statements, first, pset_problems, structural, counts, oracle`); exit 1 on a fault; needs IfcOpenShell (`scripts/validate-ifc.py:38-55`) |

Test environment: `APK_IFC_PYTHON`, `IFC_OUT` (`tests/cableIfc.test.mjs:40-42`, `:101`).

## Audit coverage

Read line by line: `config/discovered.json`, `display.json`, `index.html`, `package.json`, every file in `js/`, `scripts/validate-ifc.py`, `scripts/vendor-ifc.mjs`, `tests/host-world.cjs`, `host.test.mjs`, `cableIfc.test.mjs`, `discovered.test.mjs`, `cableLabels.test.mjs`, `labels.test.mjs`, `table.test.mjs`; `css/theme.css` (skimmed as one joined block, first 4600 characters only).

Not read: the rest of `css/theme.css`, `tests/apk-table-shim.cjs` (test DOM stub), `vendor/`, `README.md` and other documentation pages.
