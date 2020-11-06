![](https://user-images.githubusercontent.com/566463/78113434-09b68500-7400-11ea-9632-dddcc8cc8cb4.png)

## Layer 0: `Controller`

Entry point (controller) that controls the passing of data between layers. There is no React on this level, only:
   - pass request messages to other layers
   - pass the result of the parser to the interpreter
   - pass the result of the interpreter to the presentation (React)

## Layer 1: `Parser`

Reading supported file format's binary and converting it into a JSON representation.

Implemented using a fork of SheetJS with our modifications (https://github.com/handsontable/js-xlsx).

We have a separate parser for every format. Considerations:
   - parsers (XLSX, XLS, CSV, Numbers) are in separate files, so that only one parser is loaded on demand
   - parser runs in a Web Worker. Web Worker does not hang the browser's main thread, which allows drawing UI while parsing 
   - the in-browser parser can be replaced by a data model obtained from the server
   - all parsers will need to return a compatible data model, so that there are no parser-specific hacks in the interpreter.

This layer runs on the client or the server, depending on the chosen architecture. Therefore, it needs a public API.

Current technology stack: Vanilla JS, Framework agnostic, rendering agnostic.

Key objectives:

- no polyfills are required to run the parser in all supported browsers (IE11+)
- no DOM operations (works in NodeJS or in a Web Worker)

## Layer 2: `Interpreter` layer

Interprets the spreadsheet data and turns it into a Handsontable settings object for each worksheet, including configuration for chart renderers.

This layer runs on the client. It is an implementation detail so it does not need a public API.

Technology: React, Handsontable, BizCharts.

## Layer 3: `Presentation` layer

The user experience of what's inside our `iframe`.

This layer runs on the client. There are three APIs to communicate with the Presentation layer on different levels:
- [[Guide and API: Client Library]]
- [[Guide and API: Web Messaging]]
- [[Guide and API: REST]]

In the future: There might be a helper function that finds links to supported document formats and creates opens Spreadsheet Viewer for them. (https://github.com/handsontable/spreadsheet-viewer-dev/issues/477)

Technology: React (integrates with any client-side framework, because it's in an iframe)

## 🏗️ Desired architecture diagram

### Basic: client-side only

![img](./img/arch_client.png)

### Advanced: client-side with server acceleration

![img](./img/arch_client_server.png)

### APIs

It is the most maintainable (in terms of cost as well as clarity of our docs) to have only one official API. However, Spreadsheet Viewer exposes three kinds of APIs:

1. [[Guide and API: Web Messaging]] - low-level API (`postMessage`, officially called [HTML5 Web Messaging](https://www.w3.org/TR/webmessaging/) API). Who else is using this as the only API:
   - Plotly: https://github.com/plotly/postMessage-API/blob/master/README.md
   - Zoho Writer (but not Zoho Sheets): https://www.zoho.com/officeplatform/integrator/api/v1/postmessage-api.html, postMessage API was introduced in 2019
   - SAP Analytics Designer Web Widget: [PDF docs](https://www.sapanalytics.cloud/postmessage-api-analytics-designer/), [blog](https://www.sapanalytics.cloud/postmessage-api-analytics-designer/) 
   - Microsoft WOPI: https://wopi.readthedocs.io/en/latest/hostpage.html, https://wopi.readthedocs.io/en/latest/scenarios/postmessage.html
   - perhaps for performance, `postMessage` can be replaced with direct JS function call if the `iframe` is on the same hostname
2. [[Guide and API: Client Library]] - high-level SDK to be used in a host app (client library #290). It will send request messages, receive callback messages. It is JS code that runs in the host app as an abstraction layer over `postMessage` calls that are considered private. Who else is using this as the only API:
   - PDFTron: https://www.pdftron.com/documentation/web/
   - PSPDFKit: https://pspdfkit.com/guides/web/current/pspdfkit-for-web/getting-started/
3. [[Guide and API: REST]] - high-level API (query string parameters). It is relevant when you want to prepare a configuration in a way that can be bookmarked, opened in a new window, passed when `postMessage` is not available, etc.
   - Zoho Sheets Preview has such API: https://www.zoho.com/officeplatform/integrator/api/v1/zoho-sheet-preview-spreadsheet.html
