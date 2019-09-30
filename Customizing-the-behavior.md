This page aims at helping users find out about the different ways they can affect the `PieMenu`'s behavior.

For now I'll just lazily copy-paste the JavaDoc of the relevant part. However, among the things I would like to explain is the difference between having a set up a `highlightChangeListener` and having set `highlightIsSelection = true`. I'll also talk about the default behavior.

>
    /**
     * Set to {@code true} if you want the
     * {@link ChangeListener#changed(ChangeListener.ChangeEvent, Actor)}
     * to be called every time the currently highlighted value changes. This
     * will also cause the automatic selection of the item that was highlighted.<br>
     * {@link HighlightChangeListener#onHighlightChange()} is also provided as
     * a "convenience interface" if you would prefer to keep selection separated
     * from highlights in the callbacks.
     */
    private boolean highlightIsSelection = false;

    /**
     * Set to {@code true} if you want the Widget to stop controlling its visibility.
     * You will be in charge of calling {@link #setVisible(boolean)} whenever
     * you want to influence its visibility.
     */
    private boolean manualControlOfVisibility = false;

    /**
     * Should selection only happen if mouse is within the radius of the widget?
     */
    private boolean infiniteSelectionRange = true;

    /**
     * If the "ChangeListener" wasn't enough, you can add a "HighlightChangeListener"
     * to be able to execute code every time the "currently highlighted" value
     * changes.
     */
    private HighlightChangeListener highlightChangeListener;

    /**
     * Determines which button must be used to interact with the Widget.
     */
    private int selectionButton = Input.Buttons.LEFT;

    /**
     * The suggested ClickListener that comes with the PieMenu. You are not
     * obligated to use it, but this one has been designed to work as in, for
     * the most part.
     */
    private SuggestedClickListener suggestedClickListener;