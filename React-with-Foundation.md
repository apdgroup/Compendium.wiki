# Work in progress

## Versions used:

This document was tested using the following versions

* Node.js ???
* Foundation for Sites 6.2.3 (with SASS)
* React.js ???

## Environment setup

node

## Foundation setup

For full details please see [Foundation 6 docs](http://foundation.zurb.com/sites/docs/installation.html)

### 1. Install Foundation CLI

First install the Foundation CLI: 

```npm install --global foundation-cli```

### 2. Install Foundation for Sites

Then install a new instance of Foundation for Sites: 

```foundation new```

## React setup

### 1. Create JSX folder

Create a new folder called `jsx` in `/src/assets/`. 
All your React JSX files should be placed inside this folder.

### 2. Add JSX script

Copy the demo React.JS script into this new folder ***DOTO: add file***

### 3. Create container for React in the DOM

React need to be pointed to a HTML tag which it will use to render the script.  For this example we will just create a new `<div>` tag inside the `index.html` content.

```html
<div class="row">
  <div class="large-12 columns">
    <div id="react-demo"><!-- react code rendered here --></div>
  </div>
</div> 
```

The demo script will be looking for a element with the ID `react-demo` like in the above.

