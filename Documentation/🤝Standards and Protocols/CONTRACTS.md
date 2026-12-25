# DATATYPE.CableLabels contracts

## CAD bridge (`cad.like.audio/host@1`, through `APKSoftapp.connectHost`)

| Item | Value | Kept at |
|---|---|---|
| Editor name | `Cable Label Wizard` | `js/cableHost.js:7` |
| Block type | `cable_labels` | `js/cableHost.js:8` |
| Block shape | `{type, stockId, config, runs}` | `js/cableHost.js:28` `toBlock` |
| Accepted on load | `runs[]`, `cables[]`, a bare list, `stockId`, `config` | `js/cableHost.js:37` `fromBlock` |
| Save meta | title, filename `cable_labels` | `js/cableHost.js` `blockMeta` |

## Run record

`id, wireNumber, source, sourceConnector, destination, destConnector, wireType, sourceRoom, destinationRoom, sourceRoomPath, destinationRoomPath, color, sourceDeviceId` (`js/cableIfc.js:29`). Aliases on input: `number/label`, `fromDevice/from`, `fromPort`, `toDevice/to`, `toPort`, `type` (`js/cableHost.js:11`). A run from a discovered device is keyed by MAC, serial or agent, never by IP (`js/cableHost.js:49`).

## Config and tokens

`config = {rows[3], forceAllCaps, bothEnds, endMarker: none|ab|srcdest|swap, startOffset}` (`js/cableWizardApp.js` constructor). Tokens: `wireNumber, source, destination, sourceConnector, destConnector, wireType, sourceRoom, destinationRoom, sourceRoomPath, destinationRoomPath, color, code` (`js/labelFields.js:25`). Scan code text: `APK:CBL:<run id>`, only for a numbered run (`js/labelFields.js:19`).

## Label stock (millimetres)

| Id | Sheet | Grid | Print area | Kept at |
|---|---|---|---|---|
| `mr610` (default) | 215.9 x 279.4 | 8 x 4 | 25.4 x 19.1 | `js/labelStock.js:22` |
| `mr610-tall-flag` | same | 8 x 4 | 25.4 x 25.1 | `js/labelStock.js:37` |
| `mr610-a4` | 210 x 297 | 8 x 4 | 25.4 x 19.1 | `js/labelStock.js:46` |

## Files

- **CSV**: header row, one run per line; export columns `wireNumber, source, sourceConnector, destination, destConnector, wireType, sourceRoom, destinationRoom, color` (`js/cableWizardApp.js:14`, `:418`). The reader splits on commas.
- **IFC4X3_ADD2** (`js/cableIfc.js:26`, `:53` `cablesToIfc`, `:179` `cablesFromIfc`): one `IfcCableSegment` per run, Name and Tag = cable number, typed by cable type; property sets `APK_Connection.CableColour` and `APK_CableLabel`. The stamp is fixed (`:27`), so the same runs write the same bytes. Check with `python3 -I scripts/validate-ifc.py file.ifc`.
- **Vendored codec**: `vendor/apk-contracts/apk-ifc.js`, made from `contracts/src/ifc` by `scripts/vendor-ifc.mjs` (`--check` fails on drift).

## Bus and configuration

The **Discovered** panel reads `Device/<kind>/<id>` through `/FrontEnd/shared/apk-bus.js`. `config/discovered.json` holds `kinds`; an empty list means everything.

## App description and problem codes

`js/cableWizardApp.js:62`; codes `bad_json`, `bad_input`, `file_unreadable`, `config_invalid`, `save_failed`.

## Tests

`npm test` (`node --test tests/*.test.mjs`).
