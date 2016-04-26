## Download

You can download minified files and start using in your project.

- [`bricklayer.min.js`](https://raw.githubusercontent.com/ademilter/bricklayer/master/dist/bricklayer.min.js) (1.6KB)
- [`bricklayer.min.css`](https://raw.githubusercontent.com/ademilter/bricklayer/master/dist/bricklayer.min.css) (0.7KB)

## CDN

Quick way to use Bricklayer is using CDN *(Content Delivery Network)*. You can start adding these lines into your HTML file:

```html
<link rel="stylesheet" href="//cdnjs.cloudflare.com/ajax/libs/bricklayer/<version>/bricklayer.min.css">
<script src="//cdnjs.cloudflare.com/ajax/libs/bricklayer/<version>/bricklayer.min.js"></script>
```
> `<version>` should be latest version of Bricklayer.

## NPM

[![npm version](https://badge.fury.io/js/bricklayer.svg)](https://badge.fury.io/js/bricklayer)

To install Bricklayer from NPM, you should run

```
npm install bricklayer --save
```

After installing npm package, you'll have `Bricklayer` function:

```js
var Bricklayer = require("bricklayer");

var bricklayer = new Bricklayer(document.querySelector('.bricklayer'))
```

## Bower

[![Bower version](https://badge.fury.io/bo/bricklayer.svg)](https://badge.fury.io/bo/bricklayer)

To install Bricklayer from Bower, you should run

```
bower install bricklayer --save
```

After installing bricklayer, source files be downloaded to `bower_components/bricklayer/dist`

Just include them in your HTML file,

```html
<link rel="stylesheet" href="./bower_components/bricklayer/dist/bricklayer.min.css">
<script src="./bower_components/bricklayer/dist/bricklayer.min.js"></script>
```

And now you can start using `Bricklayer` class:

```js
var bricklayer = new Bricklayer(document.querySelector('.bricklayer'))
```