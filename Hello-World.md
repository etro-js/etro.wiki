## Introduction

This tutorial will cover the basics of using Vidar.js. We will import a video into a new movie and play it.

## Including Vidar.js

```html
 <script src="path/to/vidar.js"></script>
```
This will declare a global variable `mv`, from which we can access all of Vidar.js's components.

## The Video and Canvas

```js
window.addEventListener('load', () => {
  // Every movie requires a canvas to render on.
  const canvas = document.createElement("canvas");
  document.body.appendChild(canvas);

  // Load video and wait for it to load.
  const video = document.createElement('video');
  video.src = "media/sample.ogv";
  video.onloadeddata = () => {
    // Fit canvas (movie) to video
    canvas.width = video.videoWidth;  // you could also set movie.width, which is the same thing
    canvas.height = video.videoHeight;
    ...
  };
});
```

## The Movie

```js
video.onloadeddata = () => {
  ...
  const movie = new vd.Movie(canvas); // render to |canvas|
  movie
    // add a video layer at 0s in the timeline
    .addLayer(new vd.VideoLayer(0, video))
    .play();
};
```

## Full Source

The full source code for this tutorial can be found [here](https://github.com/clabe45/vidar.js/blob/master/examples/hello-world2.html).
