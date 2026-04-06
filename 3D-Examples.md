# Creating a simple ShaderMaterial.

*It is recommended to read the [[2D Examples|Examples]] first.*

This example requires a JavaFX project and may have the following entry point:
```java
public final class EntryPoint {

    public static void main(String[] args) {
        // Only for modular JavaFX applications, ignore otherwise. (See the troubleshooting section for more details)
        JFXShaderModule.setup();
        Application.launch(CustomShaderUsageExample.class, args);
    }
}
```
The following code will be used to start a simple JavaFX application with a simple sphere on a black background.
```java
public class CustomShaderMaterialExample extends Application {

    @Override
    public void start(Stage primaryStage) {
        MaterialController.setup3D();
        final Sphere sphere = new Sphere(100);
        final FresnelMaterial fresnelMaterial = new FresnelMaterial();
        sphere.setMaterial(fresnelMaterial.getFXMaterial());

        final StackPane root = new StackPane(sphere);
        root.setBackground(new Background(new BackgroundFill(Color.BLACK, null, null)));
        primaryStage.setScene(new Scene(root, 800, 600, true, SceneAntialiasing.BALANCED));
        primaryStage.show();
    }
}
```
It is advised to invoke `MaterialController.setup3D()` when using custom ShaderMaterials. More information can be found [here](https://github.com/Teragam/JFXShader/wiki/Troubleshooting#internal-javafx-nullpointerexception-when-using-shadermaterials).

To define a custom Material for 3D shapes, the new class must inherit from [ShaderMaterial](../blob/main/src/main/java/de/teragam/jfxshader/material/ShaderMaterial.java). For this example, we will implement the [FresnelMaterial](../blob/main/src/main/java/de/teragam/jfxshader/samples/materials/FresnelMaterial.java) of the sample effects.
Every ShaderMaterial must be annotated with `@MaterialDependency` where the used [ShaderMaterialPeer](../blob/main/src/main/java/de/teragam/jfxshader/material/ShaderMaterialPeer.java) is defined. ShaderMaterialPeers are used to update the shader object for every instance of the ShaderMaterial.

This material has three custom parameters that will be used later in the OpenGL and DirectX shader files.
```java
@MaterialDependency(FresnelMaterialPeer.class)
public class FresnelMaterial extends ShaderMaterial {

    private final DoubleProperty power;
    private final ObjectProperty<Color> glowColor;
    private final ObjectProperty<Image> diffuseImage;

    public FresnelMaterial() {
        this(2.0);
    }

    public FresnelMaterial(double power) {
        this.power = super.createMaterialDoubleProperty(power, "power");
        this.glowColor = super.createMaterialObjectProperty(Color.WHITE, "diffuseColor");
        this.diffuseImage = super.createMaterialImageProperty(null, "diffuseImage");
    }

    public double getPower() {
        return this.powerProperty().get();
    }

    public DoubleProperty powerProperty() {
        return this.power;
    }

    public void setPower(double power) {
        this.powerProperty().set(power);
    }

    public Image getDiffuseImage() {
        return this.diffuseImageProperty().get();
    }

    public ObjectProperty<Image> diffuseImageProperty() {
        return this.diffuseImage;
    }

    public void setDiffuseImage(Image diffuseImage) {
        this.diffuseImageProperty().set(diffuseImage);
    }

    public Color getGlowColor() {
        return this.glowColorProperty().get();
    }

    public ObjectProperty<Color> glowColorProperty() {
        return this.glowColor;
    }

    public void setGlowColor(Color glowColor) {
        this.glowColorProperty().set(glowColor);
    }

}
```

The ShaderMaterialPeer provides the shader sources and updates the shader constants according to the ShaderMaterial.

```java
public class FresnelMaterialPeer extends ShaderMaterialPeer<FresnelMaterial> {

    @Override
    public ShaderDeclaration createPixelShaderDeclaration() {
        final Map<String, Integer> samplers = new HashMap<>();
        samplers.put("diffuseImage", 0);
        final Map<String, Integer> params = new HashMap<>();
        params.put("color", 0);
        params.put("strength", 1);
        return new ShaderDeclaration(samplers, params, FresnelMaterialPeer.class.getResourceAsStream("/fresnel.frag"), // OpenGL fragment shader
                FresnelMaterialPeer.class.getResourceAsStream("/fresnel.ps.obj")); // Compiled DirectX 9 pixel shader
    }

    @Override
    public ShaderDeclaration createVertexShaderDeclaration() {
        final Map<String, Integer> params = new HashMap<>();
        params.put("viewProjectionMatrix", 0);
        params.put("camPos", 4);
        params.put("worldMatrix", 35);
        return new ShaderDeclaration(null, params, FresnelMaterialPeer.class.getResourceAsStream("/fresnel.vert"), // OpenGL vertex shader
                FresnelMaterialPeer.class.getResourceAsStream("/fresnel.vs.obj")); // Compiled DirectX 9 vertex shader
    }

    @Override
    public void updateShader(JFXShader vertexShader, JFXShader pixelShader, FresnelMaterial material) {
        // The ShaderMaterialPeer class has multiple helper functions to retrieve the current camera, lights and matrices.
        final Vec3d camPos = this.getCamera().getPositionInWorld(null);
        vertexShader.setConstant("camPos", (float) camPos.x, (float) camPos.y, (float) camPos.z);
        vertexShader.setMatrix("viewProjectionMatrix", this.getViewProjectionMatrix(), 4);
        vertexShader.setMatrix("worldMatrix", this.getWorldMatrix(), 4);

        this.setSamplerImage(material.getDiffuseImage(), 0);

        pixelShader.setConstant("strength", (float) material.getPower());
        pixelShader.setConstant("color", (float) material.getGlowColor().getRed(), (float) material.getGlowColor().getGreen(),
                (float) material.getGlowColor().getBlue(), (float) material.getGlowColor().getOpacity());
    }

}
```
The shader source files and compiled DirectX shader files can be found in the [FresnelMaterial](../blob/main/src/main/resources/de/teragam/jfxshader/samples/materials/fresnel) resource folder.
JavaFX requires DirectX shaders to be compiled with the [FXC](https://learn.microsoft.com/en-us/windows/win32/direct3dtools/fxc) compiler.
The following command can be used to compile pixel shaders into an .obj file:
```
fxc.exe /nologo /T ps_3_0 /Fo CustomShader.obj CustomShader.ps.hlsl
```
For vertex shaders, use `vs_3_0` instead of `ps_3_0`:
```
fxc.exe /nologo /T vs_3_0 /Fo CustomShader.obj CustomShader.vs.hlsl
```
The resulting ShaderMaterial looks like this on the simple sphere:

![ShaderMaterialExample](https://github.com/Teragam/JFXShader/assets/67922585/043bfc0b-e9d4-499c-a21f-8493013adbde)
