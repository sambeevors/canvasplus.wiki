Syntax
===
```javascript
EZCanvas.addCanvas({
  size: [300, 150]
  duration: 900
})
```

Parameters
===
Parameters are passed as an object.

Quick Find
---
* [el](#el)
* [size](#size)
* [duration](#duration)
* [easing](#easing)
* [loop](#loop)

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
* **Default**: `'[window.innerWidth, window.innerHeight]`
* **Example**: `{ size: [300, 150] }`

duration
---
* **Type**: Integer
* **Description**: The duration (in ms) of the animation
* **Default**: `1000`
* **Example**: `{ duration: 900 }`

easing
---
* **Type**: Function
* **Description**: The function to be used to handle easing
* **Default**: `t => { return t }`
* **Example**: `{ easing: Ease.inOutQuad }`

loop
---
* **Type**: Boolean
* **Description**: Wether or not the animation should loop
* **Default**: `false`
* **Example**: `{ loop: false }`
