This document is a reference to how many rows and columns are displayed. This reference is mostly aligned with how Gmail displays XLSX attachments.

### Content area

For each rendered spreadsheet, we calculate the *content area* of rows and columns using the following rules:

1. The last rendered row is the last row that has at least one of the following:
   - a value
   - the bottom edge of a floating object (chart, image, etc)
   - a cell border or fill (see clarification)
   - a row border or fill (see clarification)
   - the bottom edge of a merged cell range (see clarification)
2. The last rendered column is the last column that has at least one of the following:
   - a value
   - the right edge of a floating object (chart, image, etc)
   - a cell border or fill (see clarification)
   - a column border or fill (see clarification)
   - the right edge of a merged cell range  (see clarification)

### Grid limits

Lower grid limit: We never display less than 20 rows and less than 6 columns.

> The reason for that is user experience. Spreadsheets smaller than 20x6 do not look like spreadsheets. If the *content area* is smaller than the *lower grid limit*, we add as many empty cells as needed to reach the *lower grid limit*.

Upper grid limit: We never display more than 10000 rows and more than 256 columns.

> The reason for this is memory allocation. We don't want SV to become unresponsive by parsing, interpreting and presenting cells beyond a reasonable scope. If this limit is hit, we should display a warning to the user and only display up to 10000 rows and 256 columns. The 256-column limit was added as a direct response to the problem: https://github.com/handsontable/spreadsheet-viewer-dev/issues/21#issuecomment-616426625

### Clarifications for row-level and column-level configurations

If an entire row is merged or has a border or a fill, we treat it as a range that starts at the column 0 and ends at the content area column limit. 

If an entire column is merged or has a border or a fill, we treat it as a range that starts at the row 0 and ends at the content area row limit. 