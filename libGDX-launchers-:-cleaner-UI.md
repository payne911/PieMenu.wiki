Pixels being pixels, it's hard to draw clean curves. Here are a few tweaks (essentially activating antialiasing) you can do to the libGDX launchers in order to obtain something which looks "cleaner":

![antialiasing_gwt](https://raw.githubusercontent.com/payne911/PieMenu/master/media/antialiasing_gwt.png)


## GwtLauncher
```java
public class GwtLauncher extends GwtApplication {
	@Override
	public GwtApplicationConfiguration getConfig () {
		GwtApplicationConfiguration config = new GwtApplicationConfiguration(/*whatever*/);
		config.antialiasing = true;  // "smoother" rendering (through a "blur" of edges)
		// your other configs
		return config;
	}
}
```


## DesktopLauncher
```java
public class DesktopLauncher {
	public static void main(String[] arg) {
		LwjglApplicationConfiguration config = new LwjglApplicationConfiguration();
		config.samples = 4;  // "smoother" rendering (through a "blur" of edges)
		// your other configs
		new LwjglApplication(/* your core ApplicationListener should already be in here */, config);
	}
}
```
