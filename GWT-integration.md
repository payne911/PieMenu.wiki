In your root ``build.gradle``, make the following additions:

```groovy
allprojects {

    ext {
        ...
        shapedrawerVersion = '2.3.0'  // add this line
    }
    ...
}
```

```groovy
project(":html") {
    apply plugin: "java-library"
    apply plugin: "gwt"
    apply plugin: "war"


    dependencies {
        ...
        implementation "space.earlygrey:shapedrawer:$shapedrawerVersion:sources"  // add this line
        api "com.github.payne911:PieMenu:$pieMenuVersion:sources"  // add this line
    }
}
```

Then add the following line in your `html` module's ``GdxDefinition.gwt.xml``:

```xml
<module rename-to="html">
    <inherits name="PieMenu"/>  <!-- add this line -->
</module>
```

### GwtLauncher
Enabling ``antialiasing`` might be a good idea:

```java
public class GwtLauncher extends GwtApplication {
	@Override
	public GwtApplicationConfiguration getConfig () {
		GwtApplicationConfiguration config = new GwtApplicationConfiguration(/*whatever*/);
		config.antialiasing = true; // "sharper" rendering (through a "blurr" of edges)
		return config;
	}
```

Here is an image for comparison (assuming you hadn't enabled antialiasing in the first place):

![antialiasing_gwt](https://raw.githubusercontent.com/payne911/PieMenu/master/media/antialiasing_gwt.png)

It's possible the lines look thicker on the left because those two images were potentially not taken with the same values for the ``width`` of the outlines, but it doesn't really change what the image is trying to demonstrate. 