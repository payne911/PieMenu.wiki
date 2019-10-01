This page aims at helping users find out about the different ways they can affect the `PieMenu`'s behavior.

### Quick-links
* [Flags](#flags)
  * **[Default behavior](#default-behavior)**
  * [Highlight is selection](#highlight-is-selection)
  * [Manual control of visibility](#manual-control-of-visibility)
  * [Infinite selection range](#infinite-selection-range)
  * [Selection button](#selection-button)
* [Listeners](#listeners)
  * [Suggested Click Listener](#suggested-click-listener) (for mouse movement)
  * [Change Listener](#change-listener) (for selection callback)
  * [Highlight Change Listener](#highlight-change-listener) (for highlight callback)

---

## Flags
Flags influence the behavior of the Widget. Use the provided setters to play with them.

If you decide not to use [the ``SuggestedClickListener``](#suggested-click-listener), some of those behaviors will not work as intended.


### Default behavior and setters
| Flag                         | Default value      | Setter                          |
| ---------------------------- |:------------------:| -------------------------------:|
| Highlight is selection       | false              | ``setHighlightIsSelection``     |
| Manual control of visibility | false              | ``setManualControlOfVisibility``|
| Infinite selection range     | true               | ``setInfiniteSelectionRange``   |
| Selection button             | Input.Buttons.LEFT | ``setSelectionButton``          |


### Highlight is selection
Set to ``true`` if you want [the ``ChangeListener.changed()``](#change-listener) method to be called every time the currently highlighted value changes. This will also cause the automatic selection of the item that was highlighted.

[``HighlightChangeListener.onHighlightChange()``](#highlight-change-listener) is also provided as a "convenience interface" if you would prefer to keep selection separated from highlights in the callbacks.


### Manual control of visibility
Set to ``true`` if you want the Widget to stop controlling its visibility. You will be in charge of calling ``setVisible(boolean)`` whenever you want to influence its visibility.


### Infinite selection range
Determines whether or not selection should only happen if the mouse is within the radius of the widget.

Set to ``false`` only if you want the selection to happen when the user clicks and releases within the boundaries fixed via the style's ``radius`` and ``innerRadius`` variables.


### Selection button
Determines which button must be used to interact with the Widget. It is the mouse button required to be used to begin and end the interaction (from ``touchDown`` to ``touchUp``).

It's recommended to use LibGDX's ``Input.Buttons`` class to obtain the proper integer. Nonetheless, for your convenience, here is a table of the mapping:

| Mouse button | Integer |
| ------------ |:-------:|
| LEFT         | 0       |
| RIGHT        | 1       |
| MIDDLE       | 2       |
| BACK         | 3       |
| FORWARD      | 4       |


## Listeners

### Suggested Click Listener
The suggested ``ClickListener`` that comes with the ``PieMenu`` implementation of this library. You are not obligated to use it, but this one has been designed to work as is, for the most part.

It will generally be "attached" to an ``Actor`` on which a click would trigger the appearance of the Widget. It would be done this way: ``someActorInstance.addListener(myPieMenu.getSuggestedClickListener());``.

However, if the behavior of the Widget isn't related to another ``Actor`` and behaves on its own accord, then you probably want to "attach" the listener on the Widget itself. It would be done this way: ``myPieMenu.addListener(myPieMenu.getSuggestedClickListener());``.

In any case, here is the ``SuggestedClickListener`` in all of its glory:

```java
    public class SuggestedClickListener extends ClickListener {

        /**
         * The suggested ClickListener that comes with the PieMenu. You are not
         * obligated to use it, but this one has been designed to work as is, for
         * the most part.
         */
        public SuggestedClickListener() {
            setTapSquareSize(Integer.MAX_VALUE);
        }

        /**
         * @param x x-coordinate in pixels, relative to the bottom left of the attached actor
         * @param y y-coordinate in pixels, relative to the bottom left of the attached actor
         */
        @Override
        public boolean touchDown(InputEvent event, float x, float y, int pointer, int button) {
            if(button != selectionButton)
                return false;
            if(!manualControlOfVisibility)
                setVisible(true);
            return true;
        }

        @Override
        public void touchUp(InputEvent event, float x, float y, int pointer, int button) {
            if(button != selectionButton)
                return;
            selectChildRegionAtStage(event.getStageX(), event.getStageY());
            if(!manualControlOfVisibility)
                setVisible(false);
            super.touchUp(event, x, y, pointer, button);
        }

        @Override
        public void touchDragged(InputEvent event, float x, float y, int pointer) {
            highlightChildRegionAtStage(event.getStageX(), event.getStageY());
            super.touchDragged(event, x, y, pointer);
        }
    }
```


### Change Listener
This listener is called whenever a new child is selected by the user.

It is also triggered when using the ``selectIndex(int)`` method.

Here is one to implement it:

```java
        myPieMenu.addListener(new ChangeListener() {
            @Override
            public void changed(ChangeEvent event, Actor actor) {
                System.out.println("ChangeListener - newly selected index: " + myPieMenu.getSelectedIndex());
            }
        });
```

If [the ``Highlight is selection`` flag](#highlight-is-selection) is set to ``true``, then this listener is also called whenever the highlighted item is changed.


### Highlight Change Listener
If [the ``ChangeListener``](#change-listener) wasn't enough, you can add this listener to be able to execute code every time the currently highlighted item changes.

Here is how you can implement one:

```java
        myPieMenu.setHighlightChangeListener(new PieMenu.HighlightChangeListener() {
            @Override
            public void onHighlightChange() {
                System.out.println("ChangeListener - newly highlighted index: " + myPieMenu.getHighlightedIndex());
            }
        });
```