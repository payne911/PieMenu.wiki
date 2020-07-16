This page talks about the two different approaches: the [integrated](#integrated) way, or the [custom](#custom) way.

In any case, if you change the values of [the style](https://github.com/payne911/PieMenu/wiki/Customizing-the-widget#style), **do not forget to call ``myWidget.setStyle(myWidget.getStyle())`` after your modifications.** This will verify that the entered values are correct and will properly redraw the Widget.

### Quick-links
* [Custom](#custom)
* [Integrated](#integrated)
  * [Animating your menus](#animating-your-menus)
  * [Warning](#warning)
    * [setVisible](#setVisible)
    * [Drawable background](#drawable-background)

---

# Custom
You can let your creativity run loose with the way the widgets have been made.

![custom_animation](https://github.com/payne911/PieMenu/blob/master/media/custom_animation.gif?raw=true)

[This example](https://github.com/payne911/PieMenu/blob/master/src/test/java/com/payne/games/piemenu/codeExamples/CustomAnimation.java) (shown animated right above) is a good demonstration of how you can modify in real-time the values of your Widget.


# Integrated
A very basic "folding/unfolding" animation comes with the library: it was introduced via new classes because it wraps new functionalities around the non-animated implementations.

As it is, it is probable that future versions will change the way they are implemented, hence them being marked as `@Deprecated`. They have been released this early in the production process just so that people have easy access to a simple working-out-of-the-box animation to spicy things up quickly.

[This example](https://github.com/payne911/PieMenu/wiki/Examples#button-toggle) (with code) is a good demonstration of what the animation looks like and how it can be used.

![button_toggle](https://raw.githubusercontent.com/payne911/PieMenu/master/media/button_toggle.gif)

## Animating your menus
Any `RadialGroup`, `PieWidget` or `PieMenu` can be quickly changed into its Animated version: just change the declaration line such as `PieMenu myMenu = new PieMenu(...);` to `AnimatedPieMenu myMenu = new AnimatedPieMenu(...);`.

You can then call methods such as `transitionToOpening(float)` or `animateOpening(float)` to obtain an unfolding animation. The same goes for `transitionToClosing(float)` and `animateClosing(float)`. The input `float` is the amount of seconds the animation should take to finish.

The `toggleVisibility(float)` method is also there to automatically transition from an opening to a closing animation and vice-versa.

## Warning
### setVisible
`setVisible()` becomes a bit less intuitive with the current implementation. Because the animation classes use an internal value to keep track of how much of the total amount of degrees should be displayed, it is possible that if you call `setVisible(true)` you will not see the widget because its internal `currentAngle` variable's value will be `0`.

You can easily get around that through calling `myMenu.setCurrentAngle(myMenu.getStyle().totalDegreesDrawn);`.

### Drawable background
As it is, the current implementation does not animate the background if it is a Drawable. However, that is the only variable of [the style](https://github.com/payne911/PieMenu/wiki/Customizing-the-widget#style) that isn't supported by the animation.