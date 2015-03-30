+ `app/` -- main source code folder, served via `grunt serve`
  + `scripts/`
    + `controllers/`
      + `main.js` -- main controller
    + `directives/`
      + `filleditor.js` -- directive for controlling the fill of an element
      + `fixedscroll.js` -- directive for enabling fixed scroll on the Snap.svg element
      + `fontfamilyeditor.js` -- directive for controlling the font family of an element
      + `fontsizeeditor.js` -- directive for controlling the font size of an element
      + `imageeditor.js` -- directive for controlling the image source of an element through a dropzone style image uploader
      + `opacityeditor.js` -- directive for controlling the opacity of an element
      + `sizeeditor.js` -- directive for controlling the size (height & width) of an element
      + `snapsvg.js` -- directive for creating and drawing the Snap.svg element, handles all element changes
      + `textanchoreditor.js` -- directive for controlling the text anchor (e.g. alignment) of an element
      + `texteditor.js` -- directive for controlling the text value of an element
    + `services/`
      + `savesvgaspng.js` -- wraps the saveSvgAsPng library that converts our SVGs into a PNG for downloading
      + `snapsvg.js` -- wraps the Snap.svg library for creating the SVG
      + `themeconfigprovider.js` -- provider for the theme config from `/themes.config.json` (if file exists)
    + `app.js` -- main module declaration; dependencies
  + `styles/` -- contains all Sass files with all UI styling, broken out into component files
  + `views/`
    + `main.html` -- main UI view, uses directives to build custom UI based on config
  + `index.html` -- wrapper page; loads dependencies
+ `dist/` -- built versions of code via `grunt build`
+ `test/` -- @TODO: automated testing specs and configuration; follows structure of `app/scripts/`