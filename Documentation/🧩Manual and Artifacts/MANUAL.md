# Cable and Panel Label Wizard manual

## Purpose

The wizard makes printable wrap-around labels for cables. Each cable run has a number, a source, a destination and a type.

## Before you start

- You need a web browser.
- You need one of the label sheets: MR610, MR610 tall flag, or the A4 wrap-around sheet.
- To run the tests, you need Node.js.

## Install and start

1. Open **Pipeline**, then **Translators & Formats** in the APK.audio operating system.
2. Alternatively, serve the folder over HTTP and open `index.html`.

The app starts with six example runs. Replace them with your data.

## Operate

To add your cables:

1. Make a CSV file. The first row names the columns: `wireNumber, source, sourceConnector, destination, destConnector, wireType, sourceRoom, destinationRoom, color`.
2. Click **Import CSV** and select the file.

CAUTION: The import replaces all the runs. Do not use a comma inside a value.

3. Click **Export CSV** to write the runs to a file.

To set the labels:

1. On tab **1. Stock**, choose the label stock. Set the start cell for a part-used sheet.
2. On tab **2. Templates**, set the three label rows. Click a token to insert it.
3. On tab **3. Format**, choose both ends, the end marker and capital letters.
4. Click **Print 1:1 Scale**.

CAUTION: Print at 100 percent. Measure the 100 mm line on the sheet before you use the labels.

To save:

1. Click **Save & Return**. Inside the CAD, the block goes back to the drawing.
2. Outside the CAD, you get a `.json` file and an `.ifc` file.

Click **Open** to load a `.json` or `.ifc` file again.

## Screen

The left side has the three tabs. The middle shows the sheet. The bottom holds the cable data grid.

![Cable Label Wizard with a sheet of example labels](../📸Shots/wizard.png)

In this version, the grid and the Discovered list do not show. A shared style rule hides them. Use CSV import and export to change the runs.

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| The grid is empty | The `.apk-table-host` style rule hides it. | Use **Export CSV** and **Import CSV**. |
| The stock list shows "undefined" | The list reads fields that the raw stock does not have. | Read the sheet name before the brackets. |
| "names none of the label fields" | The header row is wrong. | Use the column names above. |
| "no IfcCableSegment" | The `.ifc` file has no cables. | Open a file from this wizard or the Wirelist. |
| "NOT SAVED: SHARED CODE MISSING" | The shared client did not load. | Reload the page from a server. |
| A run has no scan code | The cable number is a placeholder such as `TBD`. | Give a real number. |

## Limits

- The page has three built-in label stocks. You cannot add a stock in the page.
- The rows are three.
- The scan code is text only. The page draws no symbol.
