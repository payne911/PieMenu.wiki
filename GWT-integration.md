In your root ``build.gradle``, make the following additions:

```groovy
allprojects {

    ext {
        ...
        shapedrawerVersion = '2.0.1' // add this line
    }
```

```groovy
project(":html") {
    apply plugin: "java-library"
    apply plugin: "gwt"
    apply plugin: "war"


    dependencies {
        ...
        implementation "space.earlygrey:shapedrawer:$shapedrawerVersion:sources" // add this line
        api "com.github.payne911:PieMenu:$pieMenuVersion:sources" // add this line
    }
}
```

Then add the following line in your `html` module's ``GdxDefinition.gwt.xml``:

```xml
<inherits name="space.earlygrey.shapedrawer"/>
<inherits name="PieMenu"/>
```