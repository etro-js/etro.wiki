## Introduction

Vidar.js comes with a set of predefined visual effects (or just *effects*), but you can also define your own. You'll soon see that the predefined effects aren't special, and they're really no difference between them and custom effects.

## Hello Effect

```js
/** Draws  a red rectangle filling the entire layer */
class HelloEffect extends vd.effect.Base {
    apply(target) {
        target.cctx.fillStyle = 'red';
        target.cctx.fillRect(0, 0, target.canvas.width, target.canvas.height);
    }
}
```

You can then add this to a layer or movie like any other effect:
```js
layer.effects.push(new HelloEffect());    // or layer.addEffect(new HelloEffect());
```

Now let's walk through what this code is doing. On the first line, we declare the class `HelloEffect` to extend `vd.effect.Base`, which is an abstract base class for all visual effects.
The `apply` method is called every frame by the movie in to "use" an effect on a layer. The `target` argument is any Vidar.js component with a canvas. For now, that's either a [[visual layer|Layer#Visual]] or the [[movie|Movie]] as a whole. `target.canvas` is the canvas and `target.cctx` is the **c**anvas **c**on**t**ext. Since all this effect does is rendering a red rectangle over the layer, we call the `fillRect` method on `target.cctx`.

## A More Complex Example

Here's a simplified implementation of the built-in `EllipticalMask` effect:
```js
/** Preserves an ellipse of the layer and clears the rest */
export class EllipticalMask extends Base {
    constructor(x, y, radiusX, radiusY) {
        super();
        this.x = x;
        this.y = y;
        this.radiusX = radiusX;
        this.radiusY = radiusY;
        // for saving image data before clearing
        this._tmpCanvas = document.createElement("canvas");
        this._tmpCtx = this._tmpCanvas.getContext("2d");
    }

    apply(target) {
        const ctx = target.cctx, canvas = target.canvas;
        this._tmpCanvas.width = target.canvas.width;
        this._tmpCanvas.height = target.canvas.height;
        this._tmpCtx.drawImage(canvas, 0, 0);

        ctx.clearRect(0, 0, canvas.width, canvas.height);
        ctx.save();
        // create elliptical path and clip
        ctx.beginPath();
        ctx.ellipse(
            this.x, this.y, this.radiusX, this.radiusY,
            this.rotation, this.startAngle, this.endAngle, this.anticlockwise
        );
        ctx.closePath();
        ctx.clip();
        // render image with clipping state
        ctx.drawImage(this._tmpCanvas, 0, 0);
        ctx.restore();
    }
}
```

![Before effect](images/Creating-Canvas-Effects.0.jpg) &rarr; ![After effect](images/Creating-Canvas-Effects.1.png)

This effect clears the canvas outside of a given ellipse. In the constructor, we set some per-instance properties and create a temporary canvas (which we'll use in a moment). In `apply`, we save the canvas to the temporary context, then clear the entire canvas, then clip the canvas to an ellipse, and finally draw the temporary canvas onto the context.

## Conclusion

Visual effects can be easily created and used on a layer or movie. As you can see, there are very few limits to altering the way Vidar.js components are rendered to the screen.
