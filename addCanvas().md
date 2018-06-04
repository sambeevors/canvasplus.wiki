Syntax
===
```javascript
EZCanvas.addCanvas({
    el: '#canvas',
    size: [300, 150]
})
```

Parameters
===
Parameters are passed as an object.

Quick Find
---
* [el](#el)
* [size](#size)

el
---
* **Type**: String
* **Description**: Target a specific cavas element via query selector
* **Default**: `'canvas'`
* **Example**: `{ el: '#canvas' }`

size
---
* **Type**: Array
* **Description**: The width and height of the canvas
* **Default**: `[window.innerWidth, window.innerHeight]`
* **Example**: `{ size: [300, 150] }`