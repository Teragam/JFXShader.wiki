Here are some basic examples on how to use your own EffectShader.

The following JavaFX entrypoint will be used to start a simple application with a circle at the center.
Note that we apply our custom effect to the *root* StackPane (The effect can be applied to any node).
```java
public final class CustomShaderUsageExample extends Application {

    public static void main(String[] args) {
        Application.launch(args);
    }

    @Override
    public void start(Stage primaryStage) throws Exception {
        final StackPane root = new StackPane();
        root.getChildren().add(new Circle(100, 100, 100, Color.ORANGE));

        root.setEffect(new CustomShaderEffect(1)); // Here we apply our own effect that we will define later

        primaryStage.setScene(new Scene(root, 800, 600));
        primaryStage.show();
    }
}
```
To define a custom Effect, the new class must inherit from [ShaderEffect](src/main/java/de/teragam/jfxshader/ShaderEffect.java).
For this example, we will inherit the class [OneSamplerEffect](src/main/java/de/teragam/jfxshader/OneSamplerEffect.java) as it already provides us the `setInput` functionality to chain multiple effects. This is the case for almost every built-in JavaFX effect.
The effect has a custom parameter *strength* that can be used in the OpenGL and DirectX shader files.
Every effect must be annotated with `@EffectDependencies`.
Effect peers in JavaFX are used to update the shader object for every instance of the effect.
Therefor, the JFXShader library needs to know which peers to use for the effect.
```java
...
import de.teragam.jfxshader.EffectDependencies;
import de.teragam.jfxshader.OneSamplerEffect;

@EffectDependencies(CustomShaderEffectPeer.class)
public final class CustomShaderEffect extends OneSamplerEffect {

    private final DoubleProperty strength;

    public CustomShaderEffect(double strength) {
        this.strength = this.createEffectDoubleProperty(strength, "strength");
    }

    public double getStrength() {
        return this.strength.get();
    }

    public DoubleProperty strengthProperty() {
        return this.strength;
    }

    public void setStrength(double strength) {
        this.strength.set(strength);
    }
}
```
Every effect peer must be annotated with `@EffectPeer` and must have a unique id.
```java
...
import com.sun.prism.ps.Shader;

import de.teragam.jfxshader.EffectPeer;
import de.teragam.jfxshader.ShaderDeclaration;
import de.teragam.jfxshader.ShaderEffectPeer;
import de.teragam.jfxshader.internal.ShaderEffectPeerConfig;

@EffectPeer("UniquePeerName")
public final class CustomShaderEffectPeer extends ShaderEffectPeer<CustomShaderEffect> {

    public CustomShaderEffectPeer(ShaderEffectPeerConfig config) {
        super(config);
    }

    @Override
    protected ShaderDeclaration createShaderDeclaration() {
        final Map<String, Integer> samplers = new HashMap<>();
        samplers.put("baseImg", 0);
        final Map<String, Integer> params = new HashMap<>();
        params.put("strength", 0);
        return new ShaderDeclaration(samplers, params, CustomShaderEffectPeer.class.getResourceAsStream("/CustomShader.frag"),
                CustomShaderEffectPeer.class.getResourceAsStream("/CustomShader.obj"));
    }

    @Override
    protected void updateShader(Shader shader, CustomShaderEffect effect) {
        shader.setConstant("strength", (float) effect.getStrength());
    }
}
```

The shader files for this example will be added in the near future.