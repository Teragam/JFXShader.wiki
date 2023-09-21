# Demonstration
On this page are some examples to show what kind of effects are possible using this library.

## Complex effect chaining
The following shader is used in a private project and consist of multiple shaders chained together for a single effect class.

https://github.com/Teragam/JFXShader/assets/67922585/b0ab2a66-785c-44e6-96d7-daf2afb330d4

The original image was made by [Tiago Sousa](https://www.artstation.com/tiago-sousa).

### Effect breakdown
<details>
  <summary>Expand to view the effect breakdown</summary>

The effect can be divided into three components:
* The original image as the background (partially edited)
* The rippling interactive water effect
* Other screen effects (glow, lensflare, vignette, rain)

https://github.com/Teragam/JFXShader/assets/67922585/f8dac884-5875-41b2-ac8a-4d9f5ca55a1a

### Interactive water effect
This effect consists of two parts, the ripple simulation and applying the result to the image.

#### RippleEffectPeer
The ripple simulation is a modified version of [this](https://www.shadertoy.com/view/3sB3WW) shader by Nikos Papadopoulos.
![RippleEffectPeer](https://github.com/Teragam/JFXShader/assets/67922585/04fe01eb-486c-4101-a2f3-36da60d34fd6)

The resulting image contains the pixel offsets of the ripples used by the next shader to calculate the water reflection.
The shader code is managed by a single ShaderEffectPeer with a custom EffectRenderer.
```java
@EffectPeer(value = "Forest-RippleEffect", targetFormat = PixelFormat.FLOAT_XYZW, targetPoolPolicy = ImagePoolPolicy.EXACT)
public class RippleEffectPeer extends ShaderEffectPeer<BackgroundForestShader> {

    ...

    protected static class RippleEffectRenderer implements IEffectRenderer {

        ...

    }
}
```
Note, that the target format is `FLOAT_XYZW` and the image pool policy is `EXACT` resulting in an 32-bit output texture with the exact requested dimensions.
The renderer invokes the effect peer and uses the previously rendered output as the input texture for the shader to use.
A concrete example on how to achieve this will be added in the future.
The resulting texture is used by the next shader for adding the water reflection.

#### WaterEffectPeer
The shader of this effect peer takes four textures:
* The original image (lantern particles are done traditionally with a canvas)
* An outpainted reflection texture of the original image for the water
* A mask to separate the trees from the water surface
* The ripple texture rendered from the previous ripple shader

The shader performs the following steps:
1. The ripple texture gets transformed to match the perspective of the water surface
2. The reflection coordinates are calculated using the transformed ripple texture
3. The coordinates are used to look up the reflection in the reflection texture
4. The mask is applied to hide the ripples behind the trees

### Other screen effects
The remaining effects (glow, lensflare, vignette, rain) are done using a separate shader taking in the result of the previous water shader.
The screen effect peer for this shader is straightforward and is used by the effect renderer of the final shader effect.
```java
@EffectDependencies({RippleEffectPeer.class, WaterEffectPeer.class, ScreenEffectPeer.class, RainEffectPeer.class})
@EffectRenderer(BackgroundForestShader.EffectRenderer.class)
public class BackgroundForestShader extends OneSamplerEffect {

    ...

    protected static class EffectRenderer implements IEffectRenderer {

        private final RippleEffectPeer.RippleEffectRenderer rippleRenderer;

        public EffectRenderer() {
            this.rippleRenderer = new RippleEffectPeer.RippleEffectRenderer();
        }

        @Override
        public ImageData render(InternalEffect effect, FilterContext fctx, BaseTransform transform, Rectangle outputClip, RenderState rstate, ImageData... inputs) {
            if (!(effect.getEffect() instanceof BackgroundForestShader forestShader)) {
                throw new IllegalArgumentException("Effect must be of type BackgroundForestShader");
            }
            final ImageData rippleResult = this.rippleRenderer.render(effect, fctx, transform, outputClip, rstate, inputs);
            final ImageData waterResult = ShaderController.renderPeer("Forest-WaterEffect", effect, fctx, transform, outputClip, rstate, inputs[0], rippleResult, forestShader.getWaterReflectionImage(), forestShader.getWaterReflectionMask());
            rippleResult.unref(); // Reference count must be managed to prevent resource leaks.
            final ImageData screenResult = ShaderController.renderPeer("Forest-ScreenEffect", effect, fctx, transform, outputClip, rstate, waterResult);
            waterResult.unref();
            final ImageData result = ShaderController.renderPeer("Forest-RainEffect", effect, fctx, transform, outputClip, rstate, screenResult);
            screenResult.unref();
            return result;
        }
    }
```
Custom IEffectRenderer expose the internal rendering backend of JavaFX and are currently only supported with **non-modular** JavaFX applications.
Unfortunately, the usage is not straightforward and the handling of texture resources can be troublesome.
However, a better interface to ease the development of a custom shader pipeline is planned in a future version of JFXShader.
</details>