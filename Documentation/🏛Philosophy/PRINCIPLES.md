# DATATYPE.CableLabels principles

| Principle | Kept by |
|---|---|
| **The sheet is stated once, in millimetres.** Preview and arithmetic read one `LabelStock`. | `js/labelStock.js` |
| **Print area is not label area.** A wrap-around label has a flag to print and a clear tail; text below the print area would be hidden on the cable. | `js/labelStock.js` header, `cellPrintRect` |
| **The cables are the model; the sheet is a view.** Only cables go to IFC; stock and rows stay in the `.json`. | `js/cableIfc.js:1-10` |
| **Same runs, same bytes.** A fixed time stamp and derived ids. | `js/cableIfc.js:27` |
| **Name a device by identity, not address.** | `js/cableHost.js:49` `runFromThing` |
| **Text must fit.** Fit at 7, 6 or 5 pt, then wrap, then shrink to 3 pt. | `js/labelLayout.js:27` `fitRow` |
| **Unnumbered cables get no code.** | `js/labelFields.js:8-19` |
| **A bad file is said, not swallowed.** | `js/cableWizardApp.js` `blockFault`, `importCsv` |
