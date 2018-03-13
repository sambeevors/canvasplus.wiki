
Syntax
===
```javascript
EZCanvas.addImage({
  src: 'example.jpg',
  w: 50,
  h: 75,
  position: {
    start: [150, 150]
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

canvas
---
* **Type**: Integer
* **Description**: Which canvas to add image to
* **Default**: `0`
* **Example**: `{ canvas: 2 }`

src
---
* **Type**: String
* **Description**: Path to the image (see file type support [here](https://en.wikipedia.org/wiki/Comparison_of_web_browsers#Image_format_support))
* **Default**: N/A
* **Example**: `{ src: 'example.jpg' }`

position
---
* **Type**: Object
* **Description**: A start and end position for the image
* **Default**: N/A
* **Example**: `position: { start: [0, 0], end: [300, 150] }`

rotation
---
* **Type**: Object
* **Description**: A start and end rotation for the image
* **Default**:  `{ start: 0, end: 0 }`
* **Example**: `rotation: { start: -270, end: 90 }`

scale
---
* **Type**: Object
* **Description**: A start and end scale for the image
* **Default**:  N/A
* **Example**: `scale: { start: 1, end: 2 }`

opacity
---
* **Type**: Object
* **Description**: A start and end opacity for the image
* **Default**:  `{ start: 1, end: 1 }`
* **Example**: `opacity: { start: 0, end: 1 }`

w
---
* **Type**: Number
* **Description**: *FOR RECTANGLES ONLY* - The width of the image
* **Default**:  `75`
* **Example**: `w: 100`

h
---
* **Type**: Number
* **Description**: *FOR RECTANGLES ONLY* - The height of the image
* **Default**:  `75`
* **Example**: `h: 100`