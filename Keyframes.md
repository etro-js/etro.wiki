## Overview

Keyframes are a powerful feature that allows for a property to have multiple values over time. Those values can then be interpolated using any method.

## Basic Examples

```javascript
// Properties with keyframes are objects, with each key being an instant on the timeline (in seconds):
options.x = {0: 400, 4: 200};  // at 0s x will be 400, and at 4s x will be 200
```

So, keyframe sets take the form of `{time1: value1, time2: value2}`. Here's another example:

```javascript
let layer = new vd.layer.Base(0, 4, {
    height: {0: 0, 4: movie.height} // vertically expand to fill the entire screen
});
```

## Supported Types

| Type | How it's interpolated |
| --- | --- |
| `number` | Smooth interpolation |
| `object` | Each property is interpolated separately |
| all other types | Flat interpolation |

To interpolate *colors* and *fonts*, they must be passed as `Color` or `Font` instances, respectively. Vidar.js comes with built-in `vd.parseColor` and `vd.parseFont` that take strings as input and return respective instances. *The reason that `Color` and `Font` must be used is that they implement `toString()`, so when instances are assigned to a canvas context style, they are passed in a valid format.* Here's an example:

```javascript
let layer = new vd.layer.Base(0, 4, {
    color: {0: vd.parseColor('blue'), 7: vd.parseColor('red')}
});
```

## Numeric Interpolation

By default, numbers are interpolated linearly, but you can change that by setting the `interpolate` property of a keyframe set, like this:

```javascript
{
    0: -1, 5: +1, interpolate: (y1, y2, t, objectKeys) => {
        // return |y1| and|y2| interpolated by progress |t|
    }
}
```

Here, `y1` is the first value, `y2` is the second value, `t` is the progress (between `0` and `1`), and `objectKeys` is an array of keys to interpolate if the values are objects.

Vidar.js comes with a couple built-in interpolation methods: `vd.linearInterp` and `vd.cosineInterp`.

## Conclusion

Keyframes are a powerful feature that allow for dynamic properties.
