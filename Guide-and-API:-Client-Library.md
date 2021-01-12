Spreadsheet Viewer comes with an official Client Library, which is a JavaScript module that wraps around our [[low-level Web Messaging API|Guide and API: Web Messaging]].

The Client Library is very easy to use. As a developer, integrating Spreadsheet Viewer into your app, you need to prepare a DOM node that is a container the viewer and pass a reference to that node to the function `SpreadsheetViewer`. When the promise returned by `SpreadsheetViewer` is resolved, you can use helper methods to pass a spreadsheet file to the viewer and observe interaction events.

Client Library has a convenient API that uses ES6 [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise). `Promise` is available in any modern JavaScript engine. However, it is not available natively in IE11. If your app supports IE11, your code must load a polyfill that includes `Promise`. In our demo, we are using CoreJS 2 polyfill for that ([example](https://github.com/handsontable/spreadsheet-viewer-dev/blob/d102c49a0f8415bf2b6f0f5a36f2cfeddcc01c8d/src/drag-drop-demo/utils/polyfills.ts#L4)), but other polyfills are equally good.

Usage of the Client Library is presented in the Quick Start examples included in the Spreadsheet Viewer [[ZIP package|Installation]].

---------

# Client Library API Reference

## SpreadsheetViewer(configuration)

`function SpreadsheetViewer(configuration): Promise<SpreadsheetViewerInstance>`

The basis of the Client Library is the `SpreadsheetViewer` function that takes a `configuration` object as the parameter and returns a promise of a `SpreadsheetViewerInstance` object.

The `configuration` object describes the environment in which the Spreadsheet Viewer iframe will be installed. It contains the following properties:

- `container` - Required. A DOM element (preferably an empty div), where the Spreadsheet Viewer iframe will be injected. This DOM element can be styled upon your liking. It will be fully filled with a borderless iframe.
- `assetsUrl` - Required. The URL to the `index.html` file of the Spreadsheet Viewer frame. The URL should end with `index.html` (and, optionally, with a URL query string for the [[REST API|Guide and API: REST]] parameters)). The URL can either be absolute or relative to the web address that is visible in the browser's address bar of your app. If the assets are served from a different origin (for strict security), make sure that the server includes proper CORS headers.

The return value is a promise that resolves with a `SpreadsheetViewerInstance` object, when the iframe's static application assets (internal CSS, JS files) are fully loaded and available for use.

Before the promise is resolved, the iframe displays a static loading screen and rejects any communication from the host app.

_Note about cold vs hot start._ We call it a "hot start" if you keep the iframe hidden until the promise is resolved, or a "cold start" if you display the iframe before the promise is resolved. All our code samples demonstrate a "hot start" because the user experience is superior.

Example:

```js
import { SpreadsheetViewer } from `./clientLibrary`;

const sv = SpreadsheetViewer({ container: document.querySelector('#spreadsheet-viewer') });
sv.then(function(spreadsheetViewerInstance) {
  spreadsheetViewerInstance.loadWorkbook(workbookUrl, 0, 'the-file.xlsx');
});
```

## SpreadsheetViewerInstance

The `SpreadsheetViewerInstance` extends the Window interface of the Spreadsheet Viewer iframe with additional methods and events. The methods are used to trigger request messages to the iframe and the events are used to catch callback messages from the iframe.

### Methods

You can call these methods directly on the `SpreadsheetViewerInstance` object.

#### configure({ themeStylesheet, licenseKey })

Request message that reconfigures up the internal state of the Spreadsheet Viewer iframe in the runtime.

The only argument is an object with the following properties:

- `themeStylesheet`: Optional. A string representing the name of the built-in theme (color scheme) which can be either `light` or `dark`. Default value: `dark`
- `licenseKey`: Optional. A string representing Spreadsheet Viewer license key. Default value: empty string (meaning: unlicensed)

#### loadWorkbook(workbook, sheet, fileName)

Request message to Spreadsheet Viewer to render a file. Provided a URL, Spreadsheet Viewer will download and render the file. Provided a [Data URL](https://developer.mozilla.org/en-US/docs/Web/HTTP/Basics_of_HTTP/Data_URIs) or an `ArrayBuffer`, Spreadsheet Viewer will render the file contents without additional downloading.

While loading and parsing the workbook file, Spreadsheet Viewer displays an animated loading screen.

Arguments:

- `workbook`: Required. A URL to a workbook file, or a base64-encoded string (Data URL) representing the file contents or an ArrayBuffer with the file contents.
- `sheet`: Required. A number, starting from 0, representing the index of the sheet within the document that will be open after the file loads.
- `fileName`: Required if `workbook` is an `ArrayBuffer`, otherwise optional. A string representing a file name of the current workbook. If the file name is not provided and `workbook` is an HTTP(S) URL, the app considers the last segment of the URL as the file name (after the last `/`). Otherwise, if the file name cannot be determined, the app will show "Unnamed file" as the file name.

#### selectCells(range)

Selects the given cells in the current workbook.

Arguments:

- `range` - Required. `[number, number, number, number]` - `[startRow, startCol, endRow, endCol]`. Specifies a range of the cells to be selected.

### SV Events

You can catch the events listed below using [EventTarget](https://developer.mozilla.org/en-US/docs/Web/API/EventTarget) interface on the `SpreadsheetViewerInstance` object.

#### activeSheetChanged

Event emitted when a sheet is changed by the end-user. 

The event has a `detail` property, which is an object with the following property:

- `sheet` - a `number`, starting from 0, representing the index of the sheet within the document

#### selectionDetails

Emitted when a selection is made in the data grid.

Properties:
- `name` - `"cellSelectionChanged"`
- `range` - `[number, number, number, number]` - coordinates of the selection

### Re-exported events

These are not triggered in Spreadsheet Viewer's logic and include things like key pressed, that can be used for integration with your app.

#### keydown

When a key is pressed down.

Properties:
- `name` - `"keydown"`
- `key` - [`KeyboardEvent.key`](https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent/key)

#### keyup

When a key is released.

Properties:
- `name` - `"keyup"`
- `key` - [`KeyboardEvent.key`](https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent/key)

#### drop

When a file (or files) are dropped on the Spreadsheet Viewer window.

Properties:
- `name` - `"drop"`
- `files` - [`FileList`](https://developer.mozilla.org/en-US/docs/Web/API/FileList)

#### dragover

When something (for example, a file) is dragged over the Spreadsheet Viewer window.

Properties:
- `name` - `"dragover"`

#### dragleave

When something (for example, a file) stops being dragged over the Spreadsheet Viewer window (usually used together with the `dragover` event)

Properties:
- `name` - `"dragleave"`