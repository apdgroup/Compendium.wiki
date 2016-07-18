# Work in progress

## Versions used:

This document was tested using the following versions

* Node.js 4.4.3
* Foundation for Sites 6.2.3
* React.js 15.2.1

## Environment setup

Download and install Node.js from the [Node.js website](https://nodejs.org/en/) (Windows and Mac ).

## Foundation setup

For full details please see [Foundation 6 docs](http://foundation.zurb.com/sites/docs/installation.html)

### 1. Install Foundation CLI

First install the Foundation CLI:

```npm install --global foundation-cli```

### 2. Install Foundation for Sites

Then install a new instance of Foundation for Sites:

```foundation new```

Use the following settings:

* A website
* ZURB Template


## React setup

### 1. Create JSX folder

Create a new folder called `jsx` in `/src/assets/`.
All your React JSX files should be placed inside this folder.

### 2. Add JSX script

Create a new file in the `jsx` folder called `helloworld.jsx`.  Added the following code to the file:

```js
ReactDOM.render(
  <h1>Hello, world!</h1>,
  document.getElementById('hello-world')
);
```

### 3. Create container for React in the DOM

React needs to be pointed to a HTML tag which it will use to render the script.  For this example we will just create a new `<div>` tag inside `/src/pages/index.html`.

```html
<div class="row">
  <div class="large-12 columns">
    <div id="hello-world"><!-- react code rendered here --></div>
  </div>
</div>
```

The demo script will be looking for a element with the ID `hello-world` like in the above.

### 4. Install React

In you current project folder run the following NPM commands:

```
npm install react --save-dev
npm install react-dom --save-dev
npm install babel-preset-react --save-dev
```

Don't worry if you get warnings about fsevents while installing.

### 5. Add react vendor code to Foundation config

Open the `config.yml` file in your Foundation root folder and under the `javascript` section add the following lines:

```yml
    # React vendor code
    - "node_modules/react/dist/react.js"
    - "node_modules/react-dom/dist/react-dom.js"
```

### 6. Add React to Babel config

In the Foundation root folder open the `.babelrc` file and change this:

```json
{
	"presets": ["es2015"],
  "compact": false
}
```

Into this:

```json
{
	"presets": ["es2015", "react"],
  "compact": false
}
```

### 7. Import babel in gulp

Open `gulpfile.babel.js` in your Foundation root folder.  The the line `import babel from 'gulp-babel';` into the list of imports at the top of the file.  For example:

```js
import plugins  from 'gulp-load-plugins';
import yargs    from 'yargs';
import browser  from 'browser-sync';
import gulp     from 'gulp';
import panini   from 'panini';
import rimraf   from 'rimraf';
import sherpa   from 'style-sherpa';
import yaml     from 'js-yaml';
import fs       from 'fs';
import babel    from 'gulp-babel';
```

### 8. Add babel JSX render in Gulp's javascript function

Still in the `gulpfile.babel.js` file find the function name `javascript` and edit the Babel line to include our new JSX folder.

For example, change this:

```js
.pipe($.babel())
```

Into this:

```js
.pipe($.babel({
  only: [
    './src/assets/jsx'
  ]
}))
```

### 9. Add JSX to Gulp's watch list

Near the bottom of the `gulpfile.babel.js` find the `watch` function and add a line for watching the JSX folder: 

```js
gulp.watch('src/assets/jsx/**/*.jsx').on('change', gulp.series(javascript, browser.reload));
```
