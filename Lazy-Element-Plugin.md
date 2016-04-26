## Installation

```html
<link rel="stylesheet" href="//cdnjs.cloudflare.com/ajax/libs/bricklayer/<version>/bricklayer.min.css">
<script src="//cdnjs.cloudflare.com/ajax/libs/bricklayer/<version>/bricklayer.min.js"></script>

<!-- You should also add bricklayer.lazyElement.js -->
<script src="//cdnjs.cloudflare.com/ajax/libs/bricklayer/<version>/plugins/lazyElement/bricklayer.lazyElement.min.js"></script>
```

For advanced installation options plase see [installations page](Installation).

> Note: Lazy Element Plugin doesn't have NPM or Bower installations yet.

## Usage

Lazy Element Load is used to add elements lazily.

```js
// Element will append 1s later.
bricklayer.appendLazyElement(function (done) {
  setTimeout(function () {
    done(element)
  }, 1000)
})
```

```js
// Image will wait source to be loaded to append.
bricklayer.appendLazyElement(function (done) {
  var image = new Image()
  image.src = "demo.jpg"
  image.onload = function () {
    done(image)
  }
})
```
