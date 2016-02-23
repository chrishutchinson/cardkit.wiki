_CardKit_ relies on [Node.js](https://nodejs.org/), [Grunt](http://gruntjs.com/getting-started), [Bower](http://bower.io/#install-bower) and [Compass](https://github.com/Compass/compass). You can install Node and add it to your path, then execute:
- `npm install -g bower compass grunt grunt-cli`

Once those core requirements are ready, run:

- `$ git clone https://github.com/times/cardkit`
- `$ cd cardkit`
- `$ npm install && bower install`

This will allow you to serve the app locally and build a distributable version.

## Common tasks

+ Run local development server on port 9000
  + `$ grunt serve`
+ Build optimised version into `dist`
  + `$ grunt build`

For more information, please see [[Application structure]].