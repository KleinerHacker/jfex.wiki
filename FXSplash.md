The <code>FXSpalsh</code> can be used as splash screen implementation for JavaFX. It creates a undecorated window, based on swing, that can opened after main method start and can closed if all action before starting the JavaFX application are done, in regular the start of the application. To control the sceen you get a <code>SplashHolder</code> object.

## Examples

```java
public class App extends Application {
    private static SplashHolder splashHolder;

    public static void main(String[] args) {
        splashHolder = FXSplash.show(...);
        ...

        launch(args);
    }

    protected void start(Stage stage) {
        splashHolder.dismiss();
        ...
    }
}
```