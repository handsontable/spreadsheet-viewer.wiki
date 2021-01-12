## Features

Below is a list of existing features.

### File formats

- Current Microsoft: XLSX, XLTX

### Developer experience

- Two built-in color themes (dark, light) with configuration
- Support for IE 11, EdgeHTML and modern browsers
- Quick Start for Angular, React, Vue, and plain JavaScript
- JavaScript API
- Parsing in Web Worker
- Support for mobile and tablet

### UX

- Toolbar with basic buttons
- Worksheet tab navigation
- Copy to clipboard
- Compatible fallback fonts included
- Frozen panes
- Merged cells
- Render result of formulas

### Formatting

- Cell formats
- Number and date formats
- Built-in table styles
- Cell borders: Solid lines
- Cell background color: Solid fill

### Cell text alignment

- Horizontal alignment
- Vertical alignment
- Word wrap

### Objects

- Embedded basic image formats

### Experimental features, available behind a flag

- Legacy Microsoft file formats: XLS, XLST
- Charts: Line, Area, Bar, Pie

## Known limitations

As with any Web-based product, Handsontable Spreadsheet Viewer’s performance is limited by the network, the client’s hardware and the Web browser engine. It is possible that some client configuration combinations will result in poor performance or inability to render the file. In that case, Handsontable Spreadsheet Viewer will do its best to fall back gracefully and present the user with an option to download the file.

Our team is dedicated to investigate any failures and improve the product in the subsequent releases.

Below is a list of known limitations that are not considered bugs. To browse our plans for fixing known bugs, see https://github.com/handsontable/spreadsheet-viewer-dev/issues

### Globalization

The numbers and dates are displayed using English (United States) locale.

User interface is in English.

### Formulas

Spreadsheet Viewer does not recalculate the formulas used in a workbook file. Rather, it displays the formula results that were stored in the file at the time of saving. This is significant for formulas related to date and time. For example, the presented result of a formula `=TODAY()` is the date when the file was last saved by a spreadsheet app that recalculated the formula.

### Zoom

Currently, Spreadsheet Viewer does not have a UI control for zoom. However, browser-controlled page zoom works, as presented on the screenshot below. Customers must keep in mind that page zoom is applied to the top application frame. To allow page zoom, the top application RWD configuration (`<meta viewport="...">` tag) must be undefined or defined in a way that allows user scalable pages. Specifically, avoid `user-scalable="no"`, keep `maximum-scale` value 2 or higher, and `minimum-scale` at 0.5 or less. This is in line with [WCAG 2.0 success criterion 1.4.4](https://www.w3.org/TR/UNDERSTANDING-WCAG20/visual-audio-contrast-scale.html).

Screenshot: Spreadsheet Viewer at page zoom level 300%.

![](https://user-images.githubusercontent.com/566463/97979915-400e1580-1dd0-11eb-9cec-de18808f4979.png)

### Password protection

Password protected workbooks are not supported. An attempt to preview a password-protected workbook shows a crash screen.

### Number of columns and rows

Spreadsheet Viewer renders at least 20 rows and at most 10000 rows. This is configurable using the properties: `LOWER_GRID_LIMIT_ROWS`, `UPPER_GRID_LIMIT_ROWS`.

We render at least 6 columns and at most 256 columns. This is configurable using the properties: `LOWER_GRID_LIMIT_COLUMNS`, `UPPER_GRID_LIMIT_COLUMNS`. Be careful when increasing the upper limitation, because there is a bug related to it: https://github.com/handsontable/spreadsheet-viewer-dev/issues/508

Explanation of how did we come up with these limits: [[Displayed cell range]]

### Download

The download button is not provided in:

- Internet Explorer
- some browsers other than Safari in iOS 14 (for example Chrome)
- iOS 12 and earlier

### Sheets

Spreadsheet Viewer is configured to display the crash screen if the workbook contains more than 100 sheets.

### Hidden rows and columns

Hidden rows and columns are displayed as regular rows and columns.

### Fonts

If the user's system does not have a font installed, some fonts are substituted with their metric-compatible open source  font equivalents, loaded as Web fonts:

- Arial → Liberation Sans
- Times New Roman → Liberation Serif
- Courier New → Liberation Mono
- Calibri → Carlito
- Cambria → Caladea

Other fonts fall back to Arial/Liberation Sans font in they are not present in the user's system.

### Frozen panes

The line at the edge of a frozen pane is not rendered correctly if the pane ends with a merged cell (https://github.com/handsontable/handsontable/issues/6957).

To increase the available screen area, the frozen panes feature is disabled on mobile devices.

### Embedded objects

There is a limit in Spreadsheet Viewer of the embedded objects (charts, images) as 150 per workbook. If the workbook contains more than 150 objects, the objects above the limit will not be rendered. 

### Experimental charts support

Charts support is considered experimental and is disabled by default. To enable it, add a feature flag to the URI: `index.html?flags=charts`

#### Markers
Some markers cannot be currently easily presented with bizCharts library. Because of that they are simplified in the spreadviewer

1. short and long bar markers are presented with single line and ignore marker background settings (https://github.com/handsontable/spreadsheet-viewer-dev/blob/bb2078e9b27d1e524348cc5cc8431db7e66d7cee/client/Components/Charts/chartUtils.ts#L120)
1. asterisk marker would require two glyphs for front (cross and line). It is being presented with a hexagon instead

#### 3D charts
bizCharts doesn't support 3D charts. All 3D variants ([bar3d, area3d, line3d, pie3d](https://github.com/handsontable/spreadsheet-viewer-dev/blob/bb2078e9b27d1e524348cc5cc8431db7e66d7cee/client/Components/Charts/chartUtils.ts#L176)) are being presented with their 2D variants

#### Unsupported chart types
Following chart types are not supported as they require custom, currently unknown methodology to parse. [More information](https://github.com/handsontable/spreadsheet-viewer-dev/issues/65#issuecomment-538435852) [issue](https://github.com/handsontable/spreadsheet-viewer-dev/issues/131)
* Treemap
* Sunburst
* Histogram
* Pareto
* Box and Whisker
* Waterfall funnel
* Map

#### Data labels
Example:
![](https://user-images.githubusercontent.com/6944137/67757480-2b1fd900-fa3c-11e9-830e-c4e380fa554c.png)

Data labels are not currently supported and are being ignored. Part of data labels specification are big transparent markers making space for markers, which are being displayed, leaving blank space [issue](https://github.com/handsontable/spreadsheet-viewer-dev/issues/124)