## IllegalAccessError when using components of the library
Example exception:
```
Caused by: java.lang.IllegalAccessError: superinterface check failed: class de.teragam.jfxshader.JFXShader (in module de.teragam.jfxshader) cannot access class com.sun.prism.ps.Shader (in module javafx.graphics) because module javafx.graphics does not export com.sun.prism.ps to module de.teragam.jfxshader
```
This exception occurs when the Java Module System is being used.
JFXShader works with internal JavaFX components that are not externally available by default when using Java modules.
To fix this issue, it is necessary to open up the required modules to the JFXShader library.

For convenience, the library provides the method `JFXShaderModule.setup()` which must be called **before using any of the libraries classes**.
This will open the JavaFX graphics module up to the library. This is only necessary when using Java modules.

## Internal JavaFX NullPointerException when using ShaderMaterials
Example Exception:
```
java.lang.NullPointerException
    at javafx.graphics@19/com.sun.prism.d3d.D3DPhongMaterial.lockTextureMaps(D3DPhongMaterial.java:91)
    at javafx.graphics@19/com.sun.prism.d3d.D3DMeshView.render(D3DMeshView.java:97)
    at javafx.graphics@19/com.sun.javafx.sg.prism.NGShape3D.renderMeshView(NGShape3D.java:236)
    ...
```
This exception occurs when rendering a custom ShaderMaterial that is created after the Shape3D (Box, Sphere, Cylinder, MeshView) already rendered with the default PhongMaterial.
The JFXShader library replaces internal JavaFX components when creating a custom ShaderMaterial. However, rendering custom ShaderMaterials does not work for Shape3D objects that are created before the replacement.
The solution is to manually invoke the replacement once with `MaterialController.setup3D()` before using any Shape3D objects.
