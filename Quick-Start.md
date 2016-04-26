## Install Bricklayer

```html
<link rel="stylesheet" href="//cdnjs.cloudflare.com/ajax/libs/bricklayer/<version>/bricklayer.min.css">
<script src="//cdnjs.cloudflare.com/ajax/libs/bricklayer/<version>/bricklayer.min.js"></script>
```
> `<version>` should be latest version of Bricklayer.

Please see [NPM](NPM%20Instructions) and [Bower](Bower%20Instructions) instructions if you do not prefer using CDN.

## Create a Simple List

Bricklayer needs a list with `bricklayer` class name. First level elements are the bricks.

```html
<div class="bricklayer">
  <div>Your item</div>
  <div>Your another item</div>
  <div>Your another but long item</div>
  <div>Your another but very short item</div>
  <div>Your one more item</div>
  <div>Your smallest item</div>
</div>
```

## Define **Bricklayer Column Size**

`.bricklayer-column-sizer` is a virtual element that you don't see in the screen. It's being used to decide column size using media queries.

```css
@media screen and (min-width: 1200px) {
  .bricklayer-column-sizer {
    /* divide by 3. */
    width: 33.3%;
  }
}

@media screen and (min-width: 768px) {
  .bricklayer-column-sizer {
    /* divide by 2. */
    width: 50%;
  }
}
```

## Make Them Bricks Using `Bricklayer` Class

You should build `Bricklayer` with a container element.

```js
var bricklayer = new Bricklayer(document.querySelector('.bricklayer'))
```