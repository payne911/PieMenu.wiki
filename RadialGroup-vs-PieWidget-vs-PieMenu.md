There are three different main classes provided by the library, and choosing which one to use might be confusing to you at first. This page aims at clarifying when to use each one.

# Pie Menu
WIP

# Pie Widget
Coming soon, in ``v4``.

# Radial Group
This library comes with a generic `RadialGroup` class ([source code](https://github.com/payne911/PieMenu/blob/master/src/main/java/com/payne/games/piemenu/RadialGroup.java)) which `extends WidgetGroup` ([the libGDX class](https://github.com/libgdx/libgdx/wiki/Scene2d.ui#widget-and-widgetgroup)).

It is meant to provide the most basic form of a **container** which would lay out its children Actors in a circular fashion, and nothing else.

The `PieMenu` implementation ([source code](https://github.com/payne911/PieMenu/blob/master/src/main/java/com/payne/games/piemenu/PieMenu.java)) is a wrapper around that (i.e. `extends RadialGroup`) and aims at providing functionalities such as selection of the children. This means that possible with a `RadialGroup` can be transferred onto a `PieMenu`.

What you must understand is that you can let your imagination run loose with the `RadialGroup`: you can extend it to try to make whatever other Widget which requires things to be laid out in a radial fashion. For example, it would be nice if someone, some day, decided to make an `EllipticalGroup` which would `extends RadialGroup`.