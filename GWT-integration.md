In your root ``build.gradle``, make the following additions:

```groovy
allprojects {

    ext {
        ...
        shapedrawerVersion = '2.1.0'  // add this line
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