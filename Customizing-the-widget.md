This page presents the core of this library in terms of how to customize your widget.

Please take note that a `RadialGroup` widget would only be concerned by the things discussed in [the appearance section](#appearance): everything else exclusively relates to a `PieMenu` widget.

### Quick-links
* **[Infographic](#infographic)**
* [Appearance](#appearance)
  * **[Main attributes](#main-attributes)**
  * [Style](#style)
    * [Radial Group Style](#radial-group-style)
    * [Pie Menu Style](#pie-menu-style)
* [Pie Menu Behavior](#pie-menu-behavior)
  * [Flags](#flags)
    * **[Default behavior](#default-behavior)**
    * [Infinite selection range](#infinite-selection-range)
    * [Default index](#default-index)
    * [Selection button](#selection-button)
  * **[Listeners](#listeners)**
    * [Default Click Listener](#default-click-listener) (for mouse interaction)
    * [Change Listener](#change-listener) (for selection callback)
    * [Additional Change Listener](#additional-change-listener)
      * [Highlight Change Listener](#highlight-change-listener)
      * [Hover Change Listener](#hover-change-listener)
  * [Indices](#indices)
    * [Selected Index](#selected-index)
    * [Highlighted Index](#highlighted-index)
    * [Hovered Index](#hovered-index)

---

## Infographic
An (ugly) image that can be used as a reference for understanding more quickly what some variables relate to on a Widget.

![style_infographic](https://raw.githubusercontent.com/payne911/PieMenu/master/media/style_infographic.png)


## Appearance
Anything that changes the way the Widget is visually represented to the user appears in this section.

### Main attributes
The main attributes are set within the constructors of your Widget. Setters are also available so that you can modify those values whenever you want. They are attributes of the ``RadialGroup`` class and determine the spatial properties of the widget such as how big it is and many degrees it spans.

The order of the variables in the following table is the order used by the constructors of this library.

| Variable's name | Type | Comment | Description |
| --------------- | ---- | ------- | ----------- |
| **radius** | float | **Required.** | The radius that defines how big the Widget will be. It must be bigger than 1. |
| innerRadius | float | Optional. | If provided, the `childRegionColor` will only fill the region defined between the `radius` and this value. A hole will be left into the middle of the Widget, like a doughnut, and if a `background` or a `backgroundColor` was provided, it will be visible in the middle. Actors inserted into the Widget are placed in the middle between the `innerRadius` and the `radius`. |
| startDegreesOffset | float | Optional. | Considers that angles start at 0 along the x-axis and increment up to 360 in a counter-clockwise fashion. Defines how far from that origin the `totalDegreesDrawn` will be drawn. For example, if `startDegreesOffset = 90` and `totalDegreesDrawn = 180`, you would obtain the left half of a circle. All the children would be spread within that half-circle evenly. |
| **totalDegreesDrawn** | float | **Required.** | If not defined, will be initialized to 360 by default. Determines the total amount of degrees into which the contained Actors will be spread. For example, if `startDegreesOffset = 0` and `totalDegreesDrawn = 180`, you would obtain the top half of a circle. |

Thus, the widget presented in [the infographic section](#infographic) would be instantiated with the following constructor: 

```java
PieMenu myPieMenu = new PieMenu(myShapeDrawer, myPieMenuStyle, 130, 50, 180, 320); 
```

### Style
The ``Style`` is used to set up a "Skin" or "Theme" for your widget. The different attributes will be presented via their variable's name within the class that implements them.

If you ever want to change those variables after have instantiated your widget, make sure to apply the changes this way by calling `myWidget.setStyle()`. Here is an example:

```java
myWidget.getStyle().radius = 100;
myWidget.setStyle(myWidget.getStyle());
```

#### Radial Group Style
The `RadialGroupStyle` contains most of the visual characteristics of the Widgets this library enables you to manipulate.

| Variable's name | Type | Comment | Description |
| --------------- | ---- | ------- | ----------- |
| background | Drawable | Recommended. Optional. | A background that will be drawn behind everything else within the Widget. Be mindful of the fact that this is unaffected by any of the other variables: it will be resized to fit in the whole region that represents the position, width and height of the widget. |
| backgroundColor | Color | Optional. | A background color that, if provided, will be drawn over the background image and below everything else. It mostly acts as a quick set up option if you do not have an image for you background. |
| separatorColor | Color | Recommended. Optional. | The color used by the separating lines between each item. It is recommended mostly for the case where you are not defining an `alternateChildRegionColor`. If you do not define a `separatorWidth` along with this value, no lines will be visible. |
| childRegionColor | Color | Recommended. Optional. | The color used to fill the "pie sectors" of each item. Consider using a fairly low alpha value if you are providing a `background` Drawable. |
| alternateChildRegionColor | Color | Optional. | If this color is set, the "pie sectors" will alternate between the `childRegionColor` and this one so that their defining region is more easily distinguished. |
| circumferenceColor | Color | Optional. | The color used for the line that defines the circumference of the Widget. If the Widget is not a complete a circle, this will only be applied along the partial circumference. If you have set a non-zero `innerRadius` value, this will also apply to the "inner radius" of your Widget. If you do not define a `circumferenceWidth` along with this value, no circumference will be visible. |
| separatorWidth | float | Recommended. Optional. | Determines how wide the lines that separate each region will be. If no `separatorColor` was provided along with this value, no lines will be drawn. |
| circumferenceWidth | float | Optional. | Determines how wide the circumference line will be. If no `circumferenceColor` was provided along with this value, no circumference will be drawn. |

#### Pie Menu Style
The `PieMenuStyle` extends the `RadialGroupStyle`: this means that everything that was described in [the Radial Group Style section](#radial-group-style) also applies here.

| Variable's name | Type | Comment | Description |
| --------------- | ---- | ------- | ----------- |
| selectedChildRegionColor | Color | Recommended. Optional. | Defines the color of the region which is currently selected. |
| highlightedChildRegionColor | Color | Recommended. Optional. | Defines the color of the region which is currently highlighted. Highlights come from dragging the mouse over the PieMenu while pressing down a mouse-button. The mobile-equivalent is of having your finger pressing down on the PieMenu and dragging it around without releasing. |
| hoveredChildRegionColor | Color | Recommended. Optional. | Defines the color of the region which is currently hovered by the mouse. Only works for the desktops. |
| hoveredAndSelectedChildRegionColor | Color | Recommended. Optional. | Defines the color of the region which is currently hovered by the mouse when this region was also a highlighted region. Both `hoveredChildRegionColor` and `selectedChildRegionColor` must be defined for this attribute to be allowed to be set. |

Please note that, by default, if the `highlightedIndex` and the `selectedIndex` are the same, then the `selectedChildRegionColor` is applied. If you don't know what those indices are, check out [the indices section](#indices).


## Pie Menu Behavior
The `PieMenu` is a wonderful beast which acts as a wrapper around the `RadialGroup`'s basic functionalities: it provides the programmer with an easy way to interact with the widget. This section will talk about how you can customize the behavior of your `PieMenu`.

### Flags
Flags influence the behavior of the Widget. Use the provided setters to play with them.

If you decide not to use [the ``SuggestedClickListener``](#suggested-click-listener), some of those behaviors will not work as intended.


#### Default behavior
| Flag                         | Default value      | Setter                          |
| ---------------------------- | ------------------ | ------------------------------- |
| Infinite selection range     | false              | ``setInfiniteSelectionRange``   |
| Default index                | -1                 | ``setDefaultIndex``             |
| Selection button             | Input.Buttons.LEFT | ``setSelectionButton``          |

The PieMenu's default values make it so that the user will only be able to interact with it using a left-click button of the mouse within the boundaries of the sectors defined by the radii.


#### Infinite selection range
Determines whether or not selection should only happen if the mouse is within the radius of the widget.

When set to ``false``, the selection of an item will happen only when the user clicks and releases within the boundaries fixed via the style's ``radius`` and ``innerRadius`` variables.


#### Default index
The index that is used as a fallback value whenever a processed user-input does not map to a valid child index value.

This value can be negative, if you want nothing to be the default.


#### Selection button
Determines which button must be used to interact with the Widget. It is the mouse button required to be used to begin and end the interaction (from ``touchDown`` to ``touchUp``).

It's recommended to use libGDX's ``Input.Buttons`` class to obtain the proper integer. Nonetheless, for your convenience, here is a table of the mapping:

| Mouse button | Integer |
| ------------ |:-------:|
| LEFT         | 0       |
| RIGHT        | 1       |
| MIDDLE       | 2       |
| BACK         | 3       |
| FORWARD      | 4       |


### Listeners

#### Suggested Click Listener
The suggested ``ClickListener`` that comes with the ``PieMenu`` implementation of this library. You are not obligated to use it, but this one has been designed to work as is, for the most part. It is usually attached to the ``PieMenu``: ``myPieMenu.addListener(new PieMenuSuggestedClickListener());``.

In any case, here is the ``PieMenuSuggestedClickListener `` in all of its glory:

```java
public class PieMenuSuggestedClickListener extends ClickListener {

    /**
     * The suggested {@link ClickListener} that comes with the {@link PieMenu}.
     * You are not obligated to use it, but this one has been designed to work
     * as is, for the most part.
     */
    public PieMenuSuggestedClickListener() {
        setTapSquareSize(Integer.MAX_VALUE);
    }

    /**
     * @param x x-coordinate in pixels, relative to the bottom left of the attached actor
     * @param y y-coordinate in pixels, relative to the bottom left of the attached actor
     */
    @Override
    public boolean touchDown(InputEvent event, float x, float y, int pointer, int button) {
        if(!(event.getListenerActor() instanceof PieMenu))
            return false;
        PieMenu pie = (PieMenu)event.getListenerActor();

        return button == pie.getSelectionButton();
    }

    @Override
    public void touchUp(InputEvent event, float x, float y, int pointer, int button) {
        if(!(event.getListenerActor() instanceof PieMenu))
            return;
        PieMenu pie = (PieMenu)event.getListenerActor();

        if(button != pie.getSelectionButton())
            return;
        pie.selectChildRegionAtStage(event.getStageX(), event.getStageY()); // todo: just use highlighted instead of finding index again?
        super.touchUp(event, x, y, pointer, button);
    }

    @Override
    public void touchDragged(InputEvent event, float x, float y, int pointer) {
        if(!(event.getListenerActor() instanceof PieMenu))
            return;
        PieMenu pie = (PieMenu)event.getListenerActor();

        pie.highlightChildRegionAtStage(event.getStageX(), event.getStageY());
        super.touchDragged(event, x, y, pointer);
    }
}
```


#### Change Listener
This listener is called whenever a new child is selected by the user, or when the ``selectIndex(int)`` method is used.

Here is how to implement it:

```java
myPieMenu.addListener(new ChangeListener() {
    @Override
    public void changed(ChangeEvent event, Actor actor) {
        System.out.println("ChangeListener - newly selected index: " + myPieMenu.getSelectedIndex());
    }
});
```


#### Highlight Change Listener
If [the ``ChangeListener``](#change-listener) wasn't enough, you can add this listener to be able to execute code every time the currently highlighted item changes.

Here is how you can implement one:

```java
myPieMenu.addListener(new PieMenu.HighlightChangeListener() {
    @Override
    public void onHighlightChange(int highlightedIndex) {
        System.out.println("ChangeListener - newly highlighted index: " + highlightedIndex);
    }
});
```