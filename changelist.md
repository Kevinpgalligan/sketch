This file documents changes between Kevin's fork & the main repository.

New features (should be covered in the README):

* defsketch now generates a function `(run-sketchname &rest args)` for running sketches. You can also do `(run-sketch 'sketchname)`.
* `:line-join` added as a pen property; `:miter`, `:bevel`, `:dynamic` and `:none` are all options.
* Mixin classes for sharing behaviour between sketches.
* Lots of enhancements for the `canvas` data structure.
    * `(canvas-paint-gray255 canvas x y amount)` and `(canvas-paint-rgba255 canvas x y r g b a)` for more efficient painting.
    * `(canvas-get-pixel canvas x y)` gives you `(values r g b a)`.
    * `(with-drawing-to-canvas (canvas) &body body)` allows you to draw directly on a canvas, rather than just painting individual pixels. So the canvas can basically be thought of as a layer in image-editing software.
    * `(make-canvas-from-image path &key x y w h)` loads a canvas based on an image; all the keyword parameters must be supplied if you want to load a cropped part of the image.
* Record a video of a sketch using `(record-sketch name output-path &key args frames seconds close-on-finish (fps 60) &allow-other-keys)`, requires ffmpeg. Most params are self-explanatory: `name` is the name of your sketch, as a symbol; `args` is a list of extra input arguments to `(run-sketch ...)`; `frames` and `seconds` determine how long to record for before saving the video; `close-on-finish` determines whether to close the window after the video has been saved.
* Improved interactive development. Adding the binding `(reset-on-change t)` to your sketch definition now means that the state of the sketch won't be reset when you recompile the defsketch form. If you still want to tweak a particular parameter, then add the `:tweakable t` flag to it. Also, the config parameter `(reset-on :key-here)` lets you set a key binding to manually reset the sketch state; by default, it's set to F1. For example, the example sketch below shows a circle moving across the screen. You can change the `colour` and `radius` parameters, recompile the defsketch, and the colour/radius of the circle will change without its position being reset. You can press the spacebar to manually trigger a reset.

```lisp
(defsketch tweak
    ((x (truncate width 2))
        (y (truncate height 2))
        (colour +red+ :tweakable t)
        (radius 10 :tweakable t)
        (reset-on-change nil)
        (reset-on :space))
  (with-pen (make-pen :fill colour)
    (circle x y radius))
  (incf x (random 5))
  (incf y (random 5)))
```

Bugfixes:

* Various fixes for `polyline` to prevent janky output (https://github.com/vydd/sketch/issues/53).
* Vertices are batched when drawing large shapes - before, the buffer would fill up and cause an error (https://github.com/vydd/sketch/issues/160).
* Use FBO for drawing with copy-pixels, prevents flickering on some systems. This change was mostly developed by Gleefre. (It leads to visual artifacts on other systems, like the boundaries of triangles not being drawn correctly, so we probably need a flag to let the user pick how to handle drawing for copy-pixels). (https://github.com/vydd/sketch/issues/75).
* Multiline text in wrong order when y-axis is flipped (https://github.com/vydd/sketch/commit/f1b2c03a16d86f59ad8e7cdac64cc876365e2b5e)
* Memory leak in canvas data structure.

Other:

* "Supersketches" that aim to test all the features of Sketch (in the `t/` directory).
