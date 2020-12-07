This page explains how to obtain Spreadsheet Viewer application and how to distribute it with your project.

As an early adopter you get access to the TypeScript source code and **will be responsible for building it yourself**, having the ability to customize the presentation layer if needed.

We've ensured that the installation process is as easy as possible, whilst also providing you with a great amount of flexibility.

## Framework support

Spreadsheet Viewer is framework-agnostic. Quick start examples are available for:

<img src="https://raw.githubusercontent.com/wiki/handsontable/spreadsheet-viewer/img/frameworks.png" width="500">

# Structure

The project consists of two main components:
- `src/client-library` - a convenient `Promise`-based API that creates and `<iframe>` and communicates with it using the internal, `postMessage` based protocol
- `src/sv` (Spreadsheet Viewer) - the source files for the `.html`, `.css`, `.js` that are loaded inside of an `<iframe>` with the help of the Client Library

# Installation

The quickest way to install Spreadsheet Viewer into your project is to clone it from GitHub. You can check out a  versioned release (recommended; see [Releases](https://github.com/handsontable/spreadsheet-viewer-dev/releases) for release notes) or use the `develop` branch.

Follow the steps:

```bash
# 1. Clone the source repository
$ git clone https://github.com/handsontable/spreadsheet-viewer-dev
$ cd spreadsheet-viewer-dev

# 2a. Check out a specific release... 
$ git checkout 0.1.0-alpha.13
# 2b. ...or use the tip of the current develop branch
$ git checkout develop

# 2. Build Spreadsheet Viewer's distribution files
$ yarn
$ yarn build

# 3. Copy the output from `dist/sv/` into the *static* assets of your project exposed on a web server
$ cp -r dist/sv <your-project>/spreadsheet-viewer-assets

# 4. Copy the client library into your JavaScript source code
$ cp dist/client-library/clientLibrary.js <your-project>
# (optionally, also copy clientLibrary.d.ts to obtain the TypeScript typings)
```


# Usage

There is currently one way to use the `clientLibrary` in your project, by importing it as an ES module.

The client library creates an `<iframe>` as a child of the provided `container` element. The iframe loads the assets located at the provided `assetsUrl`:
```js
import { SpreadsheetViewer } from './clientLibrary';

SpreadsheetViewer({ 
  container: document.querySelector('div#spreadsheet-viewer'), 
  assetsUrl: '/spreadsheet-viewer-assets/index.html'
})
  .then(instance => {
    instance.configure({
      licenseKey: 'evaluation' // contact us to order a license key for commercial use beyond evaluation
    })
    instance.loadWorkbook('/example.xlsx', 0);
  })
  .catch(error => {
    console.error(error.message);
  });
```

Please refer to [[Guide and API: Client Library]] for more detailed usage instructions.

## Sample projects

The repository https://github.com/handsontable/spreadsheet-viewer-quickstart holds working code created by following the above installation steps. Due to the lack of a bundler or polyfills in thie quick start sample, it only works in modern browsers such as Chrome, Firefox, Safari and Edge.

Another repository https://github.com/handsontable/spreadsheet-viewer-samples presents Spreadsheet Viewer with deeper integration with the host app, including a drag and drop user interface. This sample is configured to use a bundler and polyfills that make the sample work in IE11, in addition to the browsers listed above.

## Importing the polyfills

If you wish to support IE11, it is recommended to run the code above through a bundler like Webpack or Parcel. The bundler will replace the ES module import with a method that works in your setup. Your project should be configured to include two polyfills for IE11: `Promise` and `Object.assign`. The [sample project](https://github.com/handsontable/spreadsheet-viewer-samples) works in IE11.

# Customization

Since you have access to all source code, you will be able to fully customize the presentation layer.

To customize Spreadsheet Viewer, simply edit the source code located in the `src` directory of the cloned repo, make desired changes, then call `yarn build` again.

It is suggested that you use a private fork of the repository to maintain parity with our changes upstream.

# Deployment

Spreadsheet Viewer assets can be deployed onto any static file web server, by copying the `dist` folder as explained in the Installation instructions provided above.

## List of assets 

The following build files are considered assets needed by the Spreadsheet Viewer frame:

```
dist/sv/*.css
dist/sv/*.js
dist/sv/*.woff
dist/sv/*.woff2
dist/sv/index.html
```

## Caching headers

All file names, except `dist/sv/index.html`, are content-hashed. This means that the file names contain hashes derived from the file content and it is encouraged to use aggressive HTTP caching headers with the `css`, `js`, `woff`, `woff2` files. For example:

```
Cache-Control: max-age=31536000
```