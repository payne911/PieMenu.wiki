This page aims at helping users find out about the different ways they can affect the `PieMenu`'s behavior.

### Quick-links
* [Flags](#flags)
  * **[Default behavior](#default-behavior)**
  * [Infinite selection range](#infinite-selection-range)
  * [Default index](#default-index)
  * [Selection button](#selection-button)
* [Listeners](#listeners)
  * [Suggested Click Listener](#suggested-click-listener) (for mouse movement)
  * [Change Listener](#change-listener) (for selection callback)
  * [Highlight Change Listener](#highlight-change-listener) (for highlight callback)

---

## Flags
Flags influence the behavior of the Widget. Use the provided setters to play with them.

If you decide not to use [the ``SuggestedClickListener``](#suggested-click-listener), some of those behaviors will not work as intended.


### Default behavior
| Flag                         | Default value      | Setter                          |
| ---------------------------- | ------------------ | ------------------------------- |
| Infinite selection range     | false              | ``setInfiniteSelectionRange``   |
| Default index                | -1                 | ``setDefaultIndex``             |
| Selection button             | Input.Buttons.LEFT | ``setSelectionButton``          |

The PieMenu's default values make it so that the user will only be able to interact with it using a left-click button of the mouse within the boundaries of the sectors defined by the radii.


### Infinite selection range
Determines whether or not selection should only happen if the mouse is within the radius of the widget.

When set to ``false``, the selection of an item will happen only when the user clicks and releases within the boundaries fixed via the style's ``radius`` and ``innerRadius`` variables.


## Default index
The index that is used as a fallback value whenever a processed user-input does not map to a valid child index value.

This value can be negative, if you want nothing to be the default.


### Selection button
Determines which button must be used to interact with the Widget. It is the mouse button required to be used to begin and end the interaction (from ``touchDown`` to ``touchUp``).

It's recommended to use libGDX's ``Input.Buttons`` class to obtain the proper integer. Nonetheless, for your convenience, here is a table of the mapping:

| Mouse button | Integer |
| ------------ |:-------:|
| LEFT         | 0       |
| RIGHT        | 1       |
| MIDDLE       | 2       |
| BACK         | 3       |
| FORWARD      | 4       |


## Listeners

### Suggested Click Listener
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


### Change Listener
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


### Highlight Change Listener
If [the ``ChangeListener``](#change-listener) wasn't enough, you can add this listener to be able to execute code every time the currently highlighted item changes.

Here is how you can implement one:

```java
        myPieMenu.setHighlightChangeListener(new PieMenu.HighlightChangeListener() {
            @Override
            public void onHighlightChange(int highlightedIndex) {
                System.out.println("ChangeListener - newly highlighted index: " + highlightedIndex);
            }
        });
```