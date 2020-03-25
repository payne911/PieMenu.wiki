If you are looking forward to helping this library grow, here is a list of Pull Requests you could send our way. Please issue the request to be merged with the `pull_request` branch of the project.

### Animations *(a PR is currently under review)*
The current implementation is sloppy and involves a lot of duplicated code. Ideally, we would offer something similar to how [libGDX's `Dialog`](https://github.com/libgdx/libgdx/blob/master/gdx/src/com/badlogic/gdx/scenes/scene2d/ui/Dialog.java) works, that is: animations done with [`Actions`](https://github.com/libgdx/libgdx/wiki/Actions).

### Drawables
[The Style](https://github.com/payne911/PieMenu/wiki/Customizing-the-widget#style) should probably also support using scene2d `Drawable`s (instead of only `Color`s) for the different states (selected, hovered, and highlighted). Here is an image to better illustrate the functionalities such a feature would support:

![example image](https://raw.githubusercontent.com/payne911/PieMenu/master/media/PieMenu_Drawable_Example.png)

### Relevancy-sort
A flag should be available to sort elements as presented in the image below. First element should be at 12 o'clock, and the rest of the elements would alternatively be inserted on each side.

### Multi-level menu
There should be an easy integration for supporting multiple levels of menu.

![another example image](https://raw.githubusercontent.com/payne911/PieMenu/master/media/levels_sort.png)

### Poolable HighlightChangeEvent *(a PR is currently under review)*
The `HighlightChangeListener` has the potential of instantiating a lot of `HighlightChangeEvent` : it is possible that the library would be more efficient if a Pool was used instead.

### EllipticalGroup
Anyone trying to mess with, say, `setWidth()` without accordingly using `setHeight()`, will have problems because the widget assumes a round shape.

### Scaling: `setScale()`
The operation should possibly be overriden so as to be able to properly apply it to the widget. As it is, only the contained Actors are being scaled.

### `ShapeDrawer` independent
`ShapeDrawer` is being used to reduce the amount of flushes and thus improve performance. Nonetheless, it would be great if a version that simply uses libGDX's `ShapeRender` would be out there for the people that do not want to rely on too many libraries.

### Stand-alone library
It is possible to even abstract this library from libGDX's `scene2d` itself. As long as people don't add Actors or a Drawable background, everything can be done with only a `ShapeRenderer`: maybe some people don't want to have to bother with the libGDX's `Stage`.

# Where to start
It's always overwhelming to start on a new code-base. I thought it might be useful for the potential helpers to have a list of some of the methods that are the most at the core of the library:

* `hit` : affects the dispatching of the events related to the mouse (on the scene2d side of things).
* `layout` : affects the layout of the children of all the widgets (on the scene2d side of things).
* `findChildIndexAtStage` : used by the library to find which slice a position within the Stage might map to.