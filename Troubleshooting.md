## IllegalAccessError when using components of the library
Example exception:
`Caused by: java.lang.IllegalAccessError: superinterface check failed: class de.teragam.jfxshader.JFXShader (in module de.teragam.jfxshader) cannot access class com.sun.prism.ps.Shader (in module javafx.graphics) because module javafx.graphics does not export com.sun.prism.ps to module de.teragam.jfxshader`

This exception occurs when the Java Module System is being used.
JFXShader works with internal JavaFX components that are not externally available by default when using Java modules.
To fix this issue, it is necessary to open up the required modules to the JFXShader library.

For convenience, the library provides the method `JFXShaderModule.setup();` which must be called **before using any of the libraries classes**.
This will open the JavaFX graphics module up to the library. This is only necessary when using Java modules.
