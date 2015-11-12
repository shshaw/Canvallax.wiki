Canvallax is a small *(5.4kb minified, 2kb gzipped)* Javascript library with no dependencies for managing elements on `<canvas>`, with built in support for:

- Parallax Scrolling, with optional damping to smooth motions
- Images on Canvas, from URLs or nodes (`<img />`, `<canvas />`, etc) with `Canvallax.Image`
- Element stacking with zIndex
- Fixed position Elements
- Distance/scaling
- Element cloning

Canvallax is primarily meant to help with unifying positioning, scale and scroll effects for elements drawn on canvas, and some canvas knowledge will be needed for more advanced implementations like custom elements and animation.

## Examples

- [Basic Example](http://codepen.io/shshaw/pen/EVdzLV)
- [With Content](http://codepen.io/shshaw/pen/ojQvyB)
- [Header Image Slice](http://codepen.io/shshaw/pen/bVQROG)
- [Parallax Sky Background](http://codepen.io/shshaw/pen/ZbExyV)
- [Falling Hexagon Mask](http://codepen.io/shshaw/pen/dYdvww)


## Basic Usage

Create a new Canvallax instance either by calling `new Canvallax` or `Canvallax`, either will work. First variable is an optional object containing options, the default values are shown below.

```javascript

  var myCanvallax = Canvallax(),
      img = Canvallax.Image('image.jpg'),
      circle = Canvallax.Circle(),
      triangle = Canvallax.Polygon({
        sides: 3
      }),
      square = Canvallax.Rectangle({
        width: 100,
        height: 100
      });
  
  myCanvallax.add(img,circle,triangle,square);
  
```

[Available options](https://github.com/shshaw/Canvallax.js/wiki/Canvallax-Options) for customizing your Canvallax instance.

## Methods

Each Canvallax instance has the following methods:

- `add(element,...)`: Add an element or array of elements to the Canvallax instance
- `remove(element)`: Remove an element from the Canvallax instance
- `render()`: Clears canvas and renders all elements. This is called every `requestAnimationFrame` when the Canvallax instance is animating.
- `resize(width,height)`: Set canvas width and height
- `resizeFullscreen()`: Set canvas to full window width & height, perfect for backgrounds.
- `play()`: Render Canvallax elements every `requestAnimationFrame`
- `pause()`: Stop Canvallax rendering


## Utilities

- `Canvallax.extend(object,object,...)`: Merge properties of objects onto the first object. If only one object provided, the properties will be applied to `Canvallax`, much like `jQuery.extend`.
- `[Canvallax.createElement(properties)](https://github.com/shshaw/Canvallax.js/wiki/Canvallax.createElement())`: Create an element type that can be added to Canvallax. The object provided will be added to that element's prototype and inherited by each element of that type. Each element type created should have a `render` property with a function that will actually draw that element on the canvas.

## [Elements](https://github.com/shshaw/Canvallax.js/wiki/Canvallax-Elements)
- [Canvallax.Image](https://github.com/shshaw/Canvallax.js/wiki/Canvallax.Image())
- [Canvallax.Circle](https://github.com/shshaw/Canvallax.js/wiki/Canvallax.Circle())
- [Canvallax.Rectangle](https://github.com/shshaw/Canvallax.js/wiki/Canvallax.Rectangle())
- [Canvallax.Polygon](https://github.com/shshaw/Canvallax.js/wiki/Canvallax.Polygon()) 
