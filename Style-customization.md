In this page, we will be looking at how you can customize the look of your Widget. The different attributes will be presented via their variable's name within the class the implements them (aka "the Style).

### Quick-links
* [Infographic](#infographic)
* [RadialGroup](#radialgroup)
* [PieMenu](#piemenu)

---

## Infographic
An (ugly) image that can be used as a reference for understanding more quickly what some variables relate to on a Widget.

![style_infographic](https://raw.githubusercontent.com/payne911/PieMenu/master/media/style_infographic.png)

## RadialGroup
The `RadialGroupStyle` contains most of the visual characteristics of the Widgets this library enables you to create.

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

| Variable's name | Type | Comment | Description |
| --------------- | ---- | ------- | ----------- |
| **radius** | float | **Required.** | The radius that defines how big the Widget will be. It must be bigger than 1. |
| innerRadius | float | Optional. | If provided, the `childRegionColor` will only fill the region defined between the `radius` and this value. A hole will be left into the middle of the Widget, like a doughnut, and if a `background` or a `backgroundColor` was provided, it will be visible in the middle. Actors inserted into the Widget are placed in the middle between the `innerRadius` and the `radius`. |
| startDegreesOffset | float | Optional. | Considers that angles start at 0 along the x-axis and increment up to 360 in a counter-clockwise fashion. Defines how far from that origin the `totalDegreesDrawn` will be drawn. For example, if `startDegreesOffset = 90` and `totalDegreesDrawn = 180`, you would obtain the left half of a circle. All the children would be spread within that half-circle evenly. |
| **totalDegreesDrawn** | float | **Required.** | If not defined, will be initialized to 360 by default. Determines the total amount of degrees into which the contained Actors will be spread. For example, if `startDegreesOffset = 0` and `totalDegreesDrawn = 180`, you would obtain the top half of a circle. |
| hoveredRadius | float | WIP (not yet implemented) | The radius of the element that is currently hovered. (Making that item slightly longer can be a nice effect.) |
| highlightedRadius | float | WIP (not yet implemented) | The radius of the element that is currently highlighted. (Making that item slightly longer can be a nice effect.) |

## PieMenu
The `PieMenuStyle` extends the `RadialGroupStyle`: this means that everything that was described in the RadialGroup section also applies here.

| Variable's name | Type | Comment | Description |
| --------------- | ---- | ------- | ----------- |
| selectedChildRegionColor | Color | Recommended. Optional. | Defines the color of the region which is currently selected. |
| highlightedChildRegionColor | Color | Recommended. Optional. | Defines the color of the region which is currently highlighted. Highlights come from dragging the mouse over the PieMenu while pressing down a mouse-button. The mobile-equivalent is of having your finger pressing down on the PieMenu and dragging it around without releasing. |
| hoveredChildRegionColor | Color | Recommended. Optional. | Defines the color of the region which is currently hovered by the mouse. Only works for the desktops. |
| hoveredAndSelectedChildRegionColor | Color | Recommended. Optional. | Defines the color of the region which is currently hovered by the mouse when this region was also a highlighted region. Both `hoveredChildRegionColor` and `selectedChildRegionColor` must be defined for this attribute to be allowed to be set. |