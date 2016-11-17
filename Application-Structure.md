+ `src/` -- All core, unbuilt files
  + `cardkit.js` -- The core CardKit library
  + `demo-dom.js` -- A demonstration file used when `$ npm start` is run in a local environment
  + `helpers.js` -- A helpers file that contains methods used across the app
  + `index.html` -- A simple HTML file that is used when `$ npm start` is run in a local environment
  + `renderers/` -- Contains all the renderers
    + `dom/` -- All code for CardKitDOM
      + `ui/` -- The React-based UI for CardKitDOM
      + `dom.js` -- The base library for CardKitDOM
      + `svgToImage.js` -- A helper library used for converting an SVG to an image in the browser
    + `server/` -- All code for CardKitServer
      + `server.js` -- The base library for CardKitServer
    + `shared/` -- Code that is shared between the two bundled renderers
      + `base.js` -- A file that provides base logic for all renderers. Can be use to create custom renderers
      + `Card.js` -- A React component that renders the Card. Used for output in CardKitDOM, and for rendering to string in CardKitServer
