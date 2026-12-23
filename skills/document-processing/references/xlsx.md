# Spreadsheets

## Choose the Library

| Task                                    | Library                                                                       |
| --------------------------------------- | ----------------------------------------------------------------------------- |
| Edit an existing workbook or template   | openpyxl. It keeps styles, formats, validation, defined names, and charts.    |
| Write a large new workbook from scratch | xlsxwriter. It is faster, but it cannot open an existing file.                |
| Read values                             | `docproc.py extract`, or openpyxl with `data_only=True`.                      |
| Read or write csv and tsv               | The `csv` module. Build an xlsx with openpyxl when the user wants a workbook. |

## Design a Workbook

- Separate inputs, calculations, and outputs. Use an inputs sheet or block, calculation sheets, and a summary sheet.
- Use a formula for every derived number. The workbook must update when an input changes. A pasted result breaks that.
- Put each assumption in its own labelled cell, with units. Reference the cell or a defined name. `=B5*1.18` hides the 1.18.
- Keep one formula pattern down a column. A row that breaks the pattern is where errors hide.
- Name sheets for what they hold. Delete empty default sheets.
- Freeze the header row, set column widths, and right-align numbers.
- Record the source and date of hardcoded data in a note cell or a Notes sheet.

### Number Formats

| Data                 | Format                                                                                         |
| -------------------- | ---------------------------------------------------------------------------------------------- |
| Currency             | `"$"#,##0.00`, or `"$"#,##0` for large figures                                                 |
| Percentages          | `0.0%`                                                                                         |
| Negatives in finance | `#,##0;(#,##0)`                                                                                |
| Years                | `0`, never `#,##0`, so 2026 does not read 2,026                                                |
| Dates                | Write `datetime` objects and set `number_format = "yyyy-mm-dd"`. Never write dates as strings. |

### Colors in Financial Models

Use this convention unless the template has its own:

| Color                | Meaning                               |
| -------------------- | ------------------------------------- |
| Blue font `0000FF`   | Hardcoded input the user changes      |
| Black font           | Formula                               |
| Green font `008000`  | Link to another sheet in the workbook |
| Red font `FF0000`    | Link to another file                  |
| Yellow fill `FFFF00` | Assumption that needs review          |

## Formulas and Recalculation

openpyxl writes formulas without results. xlsxwriter writes 0 as the result of every formula. Both mark the workbook for a full recalculation, so Excel calculates the formulas on open. Previews such as Quick Look, mail clients, and web viewers show empty cells or zeros. `inspect` reports `needs_recalc` for these files.

- Run `docproc.py recalc FILE --out PATH`. It writes LibreOffice's formula results into a copy of FILE. It marks the copy for a full recalculation in Excel, and changes nothing else.
- Fix the cells listed under `errors` and `unbalanced_brackets`. Run `recalc` again until both lists are empty, apart from the LibreOffice gaps listed under [Functions](#functions).
- Deliver the `recalc` output. Its cached results show in every viewer.

`recalc` also lists these cells:

| Key                   | Meaning                                                                                                                   |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| `unbalanced_brackets` | Formulas with a missing bracket. LibreOffice fixes them without a warning. Excel offers to repair the file                |
| `empty_results`       | Formulas that got no result. The cell keeps its old cached value                                                          |
| `stored_errors`       | Cells that hold an error value without a formula. When FILE came from a template, check whether the template has them too |

An empty error list does not prove the formulas are right. A range off by one row still calculates without errors. Before you fill a grid, write two or three formulas and check their values.

Inside an array formula range, only the first cell gets a new result.

### Functions

Functions added after Excel 2010 need the `_xlfn.` prefix when written through openpyxl. Without it, both Excel and LibreOffice show `#NAME?`.

| Write                                 | Not                         |
| ------------------------------------- | --------------------------- |
| `=_xlfn.XLOOKUP("b",A2:A9,B2:B9)`     | `=XLOOKUP("b",A2:A9,B2:B9)` |
| `=_xlfn.IFS(B2>1,"big",TRUE,"small")` | `=IFS(...)`                 |
| `=_xlfn.CONCAT(A2,A3)`                | `=CONCAT(...)`              |

Older functions such as `SUM`, `SUMIFS`, `INDEX`, and `MATCH` need no prefix. LibreOffice rewrites some formula text when it saves. `FALSE` becomes `FALSE()`, which Excel also reads.

LibreOffice lacks some newer Excel functions, such as `IMAGE` and `PERCENTOF`. `recalc` can report a formula that uses one of them as `#NAME?` under `errors`. When Excel supports the function, leave the formula as it is.

## `openpyxl` Behavior

- Loading with `data_only=True` and then saving replaces every formula with its last value. Load the file twice when you need both: once to edit formulas, once to read values.
- `read_only=True` reads large files quickly, but the workbook cannot be saved.
- An xlsm keeps its macros only when loaded with `keep_vba=True` and saved with the `.xlsm` extension.
- In a merged range, only the top-left cell holds a value.
- Column widths are in characters, not pixels.
- Loading a workbook keeps charts and images, and drops shapes and text boxes. To keep text boxes, see Restore Text Boxes After a Save.
- Loading without `rich_text=True` and then saving removes partial bold and italic from cell text.
- A formula cell does not take the number format of its inputs. Set `number_format` on each new formula cell. A date without one shows as a number such as 46027.
- `openpyxl.chart` creates native charts, such as `BarChart`, `LineChart`, and `PieChart`, bound to cell ranges.
- openpyxl writes charts without the corner and axis settings, so Excel draws rounded corners and hides the axes. Set `chart.roundedCorners = False`. On a chart with axes, also set `chart.x_axis.delete = False` and `chart.y_axis.delete = False`.

```python
from openpyxl import Workbook
from openpyxl.chart import BarChart, Reference
from openpyxl.styles import Font

workbook = Workbook()
sheet = workbook.active
sheet.title = "Inputs"
sheet.append(["Item", "Value"])
sheet.append(["Price", 12.5])
sheet.append(["Units", 300])
sheet.append(["Revenue", "=B2*B3"])
sheet["B2"].number_format = '"$"#,##0.00'
sheet["B2"].font = Font(color="0000FF")
sheet.freeze_panes = "A2"
chart = BarChart()
chart.add_data(Reference(sheet, min_col=2, min_row=1, max_row=3), titles_from_data=True)
chart.roundedCorners = False
chart.x_axis.delete = False
chart.y_axis.delete = False
sheet.add_chart(chart, "D2")
workbook.save("model.xlsx")
```

## Restore Text Boxes After a Save

Edit the saved file as a zip archive.

1. Copy each `xl/drawings/drawingN.xml` from the template, with its relationships file. Keep only the images the output still uses, and copy their media files.
2. Add an `Override` for each drawing part to `[Content_Types].xml`.
3. Link each drawing to its sheet. A sheet holds one drawing, so merge into any drawing openpyxl already wrote.
4. Place `<drawing r:id="…"/>` before `legacyDrawing`, `tableParts` and `extLst`.
5. Write the text into the `<a:t>` runs of each `<xdr:sp>`.
6. Set each box's height through the `<xdr:row>` of `<xdr:from>` and `<xdr:to>`. Rows count from 0.

## Check What Excel Would Repair

LibreOffice and `recalc` accept some workbooks that Excel repairs on open. For a workbook, `inspect` lists the tables, pivots and text boxes of each sheet, and reports these problems in `structure_issues`. `extract` prints the full text of each text box.

| Problem                                                                    | Effect                                                               |
| -------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| A pivot field flagged as a data field with no value column, or the reverse | Excel offers to repair the pivot table                               |
| A table column name that differs from its header cell                      | Excel repairs the table, and can open the file with editing disabled |
| A `<drawing>` element after `legacyDrawing`, `tableParts` or `extLst`      | The sheet breaks the worksheet schema order                          |

When you change a header cell inside a table, change the table's column name too, or remove the table.
