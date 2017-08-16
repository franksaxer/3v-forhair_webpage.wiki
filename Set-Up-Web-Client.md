# Client web-platform
To install global tools for command line: `npm i -g vue-cli`

### Nodemon
To automatically restart the server install nodemon:
`npm i -g nodemon`

### Setup using webpack
To setup the vue-js client with webpack we used a [template](https://github.com/vuejs-templates/webpack)
Here is an excerpt from their README.md:

``` bash
# install dependencies
npm install

# serve with hot reload at localhost:8080
npm run dev

# build for production with minification
npm run build

# build for production and view the bundle analyzer report
npm run build --report

# run unit tests
npm run unit

# run e2e tests
npm run e2e

# run all tests
npm test
```

For detailed explanation on how things work, checkout the [guide](http://vuejs-templates.github.io/webpack/) and [docs for vue-loader](http://vuejs.github.io/vue-loader).


# Source Structure
Note that most of the styles and html are contained in the corresponding `.vue` file with the javascript logic itself. The vue.js has its own syntax, but once the attributes are named descriptive, additional documentation is redundant and only bloats files.
