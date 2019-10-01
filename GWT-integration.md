Add the following line in your `html` module's ``GdxDefinition.gwt.xml``:

```xml
<inherits name="PieMenu"/>
```

And ``api "com.github.payne911:PieMenu:$pieMenuVersion:sources"`` in your root `build.gradle`, as demonstrated below:

```groovy
project(":html") {
    apply plugin: "java-library"
    apply plugin: "gwt"
    apply plugin: "war"


    dependencies {
        ...
        api "com.github.payne911:PieMenu:$pieMenuVersion:sources"
    }
}
```