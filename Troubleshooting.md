## Using the Library with the Java Platform Module System

JFXShader works with internal JavaFX components that are not externally available by default when using Java modules.
For the library to work, the required modules need to be opened up to the JFXShader library at runtime.

For convenience, the library provides `JFXShaderModule.setup()` which must be called **before using any of the libraries classes**.
This will open the JavaFX graphics module up to the library.
This convenience function makes use of `sun.misc.Unsafe` memory-access methods which will be removed in future Java versions, as the module system will be more strict about dynamic module modifications.

As of version `1.4.0`, the library can be used as a javaagent which opens up the required modules to itself.
It can be used by starting the JVM with the following argument:
```txt
-javaagent:path/to/jfxshader-1.4.0.jar
```
This unfortunately requires the library to be present in a known absolute or relative location which might affect your existing packaging solution.

Some plugins like the maven surefire plugin can use the javaagent by declaring the JVM argument in the properties.
```xml
<properties>
    <JFXShader_version>1.4.0</JFXShader_version>
    <argLine>-javaagent:${settings.localRepository}/de/teragam/jfxshader/${JFXShader_version}/jfxshader-${JFXShader_version}.jar</argLine>
</properties>
```

## IllegalAccessError when using components of the library
Example exception:
```
Caused by: java.lang.IllegalAccessError: superinterface check failed: class de.teragam.jfxshader.JFXShader (in module de.teragam.jfxshader) cannot access class com.sun.prism.ps.Shader (in module javafx.graphics) because module javafx.graphics does not export com.sun.prism.ps to module de.teragam.jfxshader
```
This exception occurs when the Java Platform Module System is being used. See [this section](Troubleshooting#using-the-library-with-the-java-platform-module-system) on how to use the library with the JPMS.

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
