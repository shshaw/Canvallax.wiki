Options are set from an object provided when the Canvallax instance is created. These options are applied as properties to the Canvallax instance and can be changed later on directly, e.g. `myCanvallax.x = 200;`.

All options are shown below with the default values.

```javascript
  Canvallax({
    
    scroll: true,
    // (Boolean||`'invert'`||`'invertx'`||`'inverty'`)
    // If true, the X and Y of the scene are tied to document's scroll for a typical parallax experience.
    // If 'invert'||'invertx'||'inverty', the appropriate axes will be reversed on scroll.
    // Set to false if you want to control the scene's X and Y manually, perfect for animating with GSAP.

    x: 0,
    // (Number)
    // Starting horizontal position.
    // If tied to scroll, this will be overridden on render.

    y: 0, 
    // (Number)
    // Starting vertical position.
    // If tied to scroll, this will be overridden on render.

    damping: 1,
    // (Number)
    // The easing of the `x` & `y` position when updated. `1` equals no easing, higher values ease for longer.
    // If you're syncing parallax items to regular items in the scroll, then you'll probably want a low damping.

    canvas: undefined,
    // (Node)
    // Use Canvallax on an existing canvas node, otherwise one is created.

    parent: document.body,
    // (Node)
    // Canvas is prepended to `document.body` by default.
    // Override with your own node if you want it within a certain container.

    elements: undefined,
    // (Array)
    // Collection of elements to render on the Canvallax instance.

    animating: true,
    // (Boolean)
    // Update canvas every requestAnimationFrame call.

    fullscreen: true,
    // (Boolean)
    // Set the canvas width and height to the size of the window, and update on window resize. 
    // Otherwise, the provided with and height will be used.

    preRender: noop,
    // (Function)
    // Arguments: (C.context,C) where C is the Canvallax instance.
    // Callback function before elements are rendered.

    postRender: noop
    // (Function)
    // Arguments: (C.context,C) where C is the Canvallax instance.
    // Callback function after elements are rendered. 
    
  });
```