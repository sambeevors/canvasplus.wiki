
Syntax
===
```javascript
EZCanvas.addShape({
  shape: 'rect',
  w: 100,
  h: 100,
  position: {
    start: [0, 0],
    end: [300, 150]
  }
})
```

Parameters
===
Parameters are passed as an object.

Quick Find
---
* [canvas](#canvas)
* [shape](#shape)
* [position](#position)
* [rotation](#rotation)
 * [scale](#scale)
* [opacity](#opacity)
* [w](#w)
* [h](#h)
* [r](#r)
* [fill](#fill)
* [GCO](#GCO)

canvas
---
* **Type**: Integer
* **Description**: Which canvas to add shape to
* **Default**: `0`
* **Example**: `{ canvas: 2 }`

shape
---
* **Type**: String
* **Description**: Which type of shape to add (currently supports `'rect'` and `'circ'`)
* **Default**: N/A
* **Example**: `{ shape: 'rect' }`

position
---
* **Type**: Object
* **Description**: A start and end position for the shape
* **Default**: N/A
* **Example**: `position: { start: [0, 0], end: [300, 150] }`

rotation
---
* **Type**: Object
* **Description**: A start and end rotation for the shape
* **Default**:  `{ start: 0, end: 0 }`
* **Example**: `rotation: { start: -270, end: 90 }`

scale
---
* **Type**: Object
* **Description**: A start and end scale for the shape
* **Default**:  `{ start: 1, end: 1 }`
* **Example**: `rotation: { start: 1, end: 2 }`

opacity
---
* **Type**: Object
* **Description**: A start and end opacity for the shape
* **Default**:  `{ start: 1, end: 1 }`
* **Example**: `rotation: { start: 0, end: 1 }`

w
---
* **Type**: Number
* **Description**: *FOR RECTANGLES ONLY* - The width of the shape
* **Default**:  `75`
* **Example**: `w: 100`

h
---
* **Type**: Number
* **Description**: *FOR RECTANGLES ONLY* - The height of the shape
* **Default**:  `75`
* **Example**: `h: 100`

r
---
* **Type**: Number
* **Description**: *FOR CIRCLES ONLY* - The radius of the shape
* **Default**:  `75`
* **Example**: `r: 100`

fill
---
* **Type**: String
* **Description**: The fill colour of the shape (supports keywords, rgb, hex, hsl)
* **Default**:  `'#000000'`
* **Example**: `fill: 'green'`

GCO
---
* **Type**: String
* **Description**: Set the composite operation for the shape ([example](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API/Tutorial/Compositing/Example))
* **Default**:  `'source-over'`
* **Example**: `GCO: 'source-atop'`