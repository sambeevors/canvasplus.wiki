Syntax
===
```javascript
EZCanvas.addAnimation({
    duration: 900,
    easing: Ease.outQuad,
    loop: true
})
```

Parameters
===
Parameters are passed as an object.

Quick Find
---
* [duration](#duration)
* [easing](#easing)
* [loop](#loop)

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
