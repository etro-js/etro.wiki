## The Movie

You can think of the movie as the video "project", since it contains and handles all data having to do with it. Notably, the movie has a timeline and playback position, and it handles master or global functionality. On its own, however, the movie does not contain any content. The movie is composed of *layers*, which are what we see and hear.

## Layers

A layer is a piece of content with a lifespan. That content could be anything--an image, an audio clip, just a blank rectangle, or even content with a custom type. A layer is only active when the movie's playback position is between the time when the layer starts and the time it ends. Here are some properties that every layer has:

| Type | Property | Description |
| --- | --- | --- |
| `number` | `startTime` | when the layer becomes active on the timeline |
| `number` | `duration` | how long the layer stays active on the timeline |
| `boolean` | `active` | whether or not the layer is currently active (readonly) |

Every layer has a list of image effects, which can alter the way the layer is rendered on the canvas.

## Effects

### Image Effects

Visual effects (or just *effects*), can take a layer's image data at a current frame and manipulate it in any way. Examples of Vidar.js's built in effects are Gaussian blur, channels, chroma key and transform. Of course, like layers, you can create your own effects too.

Since a layer can have multiple effects, the order of which matters. Every effect only has access to its place in the effect pipeline. That is, each effect only receives the output of the previous effect and passes the result on to the next one.

### Audio Effects

*Not yet implemented.*

## Note about Image vs. Audio

Pretty much every component in Vidar.js can have an image aspect and an audio aspect. Image rendering is performed each frame, while audio rendering is only turned on and off at certain points in the timeline. Since JavaScript handles the heavy lifting with audio, (currently) the image aspect is more involved.

## The Canvas Render Pipeline

Here is the order of drawing in Vidar.js:

1. Movie background and border (if present)
2. Movie layers
    1. Layer background and border (if present)
    2. Layer content
    3. Layer effects
3. Movie effects

## Conclusion

A movie holds information for and acts on the video project as a whole, while its list of layers define its content. Each layer has a list of effects, which can alter how it's rendered on the movie's canvas.
