In this page, we will be looking at how you can customize the look of your Widget.


## RadialGroup
The `RadialGroupStyle` contains most of the visual characteristics of the Widgets this library enables you to create.

For now, I'll just lazily copy-paste the JavaDoc from the code. This will, of course, eventually provide you with pictures and a more reader-friendly format text.

>
         /**
         * <i>Recommended. Optional.</i><br>
         * A background that will be drawn behind everything else within the Widget.<br>
         * Be mindful of the fact that this is unaffected by any of the other
         * variables: it will be resized to fit in the whole region that
         * represents the position, width and height of the widget.
         */
        public Drawable background;

        /**
         * <i>Optional.</i><br>
         * A background color that, if provided, will be drawn over the
         * background image and below everything else.<br>
         * It mostly acts as a quick set up option if you do not have an image
         * for you background.
         */
        public Color backgroundColor;

        /**
         * <i>Recommended. Optional.</i><br>
         * The color used by the separating lines between each item.<br>
         * If you do not define a {@link #separatorWidth} along with this value,
         * no lines will be visible.
         */
        public Color separatorColor;

        /**
         * <i>Recommended. Optional.</i><br>
         * The color used to fill the "pie sectors" of each item.<br>
         * Consider using a fairly high alpha value if you are providing a
         * {@link #background} drawable.
         */
        public Color childRegionColor;

        /**
         * <i>Optional.</i><br>
         * If this color is set, the "pie sectors" will alternate between the
         * {@link #childRegionColor} and this one so that their defining region
         * is more easily distinguished.
         */
        public Color alternateChildRegionColor;

        /**
         * <i>Optional.</i><br>
         * The color used for the line that defines the circumference of the
         * Widget. If the Widget is not a complete a circle, this will only be
         * applied along the partial circumference.<br>
         * If you do not define a {@link #circumferenceWidth} along with this
         * value, no circumference will be visible.
         */
        public Color circumferenceColor;

        /**
         * <i>Required.</i><br>
         * The radius that defines how big the Widget will be.<br>
         * It must be bigger than {@value #BG_BUFFER}.
         */
        public float radius;

        /**
         * <i>Optional.</i><br>
         * If provided, the {@link #childRegionColor} will only fill the region
         * defined between the {@link #radius} and this value. A hole will be
         * left into the middle of the Widget, like a doughnut, and if a
         * {@link #background} or a {@link #backgroundColor} was provided, it
         * will be visible in the middle.<br>
         * Actors inserted into the Widget are placed in the middle between the
         * innerRadius and the {@link #radius}.
         */
        public float innerRadius;

        /**
         * <i>Optional.</i><br>
         * Considers that angles start at 0 along the x-axis and increment up
         * to 360 in a counter-clockwise fashion.<br>
         * Defines how far from that origin the {@link #totalDegreesDrawn} will
         * be drawn.<br>
         * For example, if {@code startDegreesOffset = 90} and
         * {@code totalDegreesDrawn = 180}, you would obtain the left half of a
         * circle. All the children would be spread within that half-circle evenly.
         */
        public float startDegreesOffset;

        /**
         * <i>Required.</i><br>
         * If not defined, will be initialized to 360 by default.<br>
         * Determines the total amount of degrees into which the contained
         * Actors will be spread.<br>
         * For example, if {@code startDegreesOffset = 0} and
         * {@code totalDegreesDrawn = 180}, you would obtain the top half of a
         * circle.
         */
        public float totalDegreesDrawn;

        /**
         * <i>Recommended. Optional.</i><br>
         * Determines how wide the lines that separate each region will be.<br>
         * If no {@link #separatorColor} was provided along with this value,
         * no lines will be drawn.
         */
        public float separatorWidth;

        /**
         * <i>Optional.</i><br>
         * Determines how wide the circumference line will be.<br>
         * If no {@link #circumferenceColor} was provided along with this value,
         * no circumference will be drawn.
         */
        public float circumferenceWidth;


## PieMenu
The `PieMenuStyle` extends the `RadialGroupStyle`: this means that everything that was described in the RadialGroup section also applies here.

>
        /**
         * <i>Recommended. Optional.</i><br>
         * Defines the color of the region which is currently selected.
         */
        public Color selectedChildRegionColor;

        public Color hoveredColor; // todo: this one is not integrated yet
        public float selectedRadius; // todo: this one is not integrated yet