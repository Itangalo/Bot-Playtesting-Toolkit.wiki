The Bot Playtesting Toolkit contains some functions that helps reading data from spreadsheets. They are primarily used when building the game state seed in `buildInitialData()`, but could be used elsewhere too. Reading data from the spreadsheet is a pretty slow process, though, so doing it inside game iterations could slow the simulations considerably.

## buildObjectArrayFromRows(sheetName, range, columnMapping = false)

Example use: `buildObjectArrayFromRows('mySheet', 'A1:D29')`

This function turns a selected range in a spreadsheet into an array of objects, one object per line in the range. By default the first row is used as a header, becoming property names in the objects. If the first column is _not_ headers, or if only some columns should be used as properties in the objects, `columnMapping` can be used. It should be an object containing property names and column numbers on the form `{propOne: 6, propTwo: 1, ...}`. Note that the column mapping is _one-indexed_, so the first column has number 1 (not 0).

## buildObjectArrayFromColumns(sheetName, range, rowMapping = false)

This function works just like `buildObjectArrayFromRows()`, but creates one object per column instead of per row.

(...)