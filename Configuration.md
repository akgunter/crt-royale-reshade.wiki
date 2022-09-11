## Phosphor Mask
### Mask Type
_Grille, Slot, or Shadow_

Chooses the type of phosphor mask. Important for simulating specific aesthetics or monitors.

### Mask Size Param
_Triad Width or Num Triads Across_

Chooses the parameter that determines the size of the phosphors in the mask. If you're looking for a particular aesthetic, Triad Width is easier to use. If you're simulating a specific model of CRT, it's easier to use Num Triads Across.

### Mask Triad Width
_Float between 0.1 and 60.0_

Defines the width of each phosphor triad in terms of pixels. Depending on your viewport's width, some values will cause visual artifacts. This setting only has an effect when Mask Size Param is set to Triad Width.

### Mask Num Triads Across
_Integer greater than 0_

Defines the number of triads that span the width of the viewport. Depending on your viewport's width, some values will cause visual artifacts. This setting only has an effect when Mask Size Param is set to Num Triads Across.

### Triad Aspect Ratio
_Float greater than 0_

Scales the aspect ratio of the triads without affecting their width. Basically has the effect of stretching or compressing the triads vertically. Note that it also affects the gaps between phosphors.

### Phosphor Thickness
_Float2 between 0 and 1_

Increasing this increases the apparent thickness of the phosphors along each axis.

### Phosphor Sharpness
_Float2 greater than 0_

Increasing this makes the phosphors appear sharper with more well-defined gaps. Low values can actually blur the gaps away altogether. This is more noticeable with very wide triads than with narrow ones.

### Phosphor Update Interval
_Every Frame or Every 60 Frames_

Toggles how frequently this shader recomputes the phosphor mask. The math to generate it is relatively expensive, and it only changes when you're making adjustments. Setting this to Every 60 Frames can recover a few hundred microseconds on your GPU without affecting the shader's appearance.


## Interlacing and Scanlines
### Enable Interlacing
_Boolean_

Toggles interlacing and deinterlacing. Note that this is highly sensitive to VSync and framerate quirks. This depends entirely on the application, and ReShade can't 

### Deinterlacing Mode
_None, Weaving, Blended Weaving, or Static_

Selects the logic used to deinterlace when interlacing is enabled. Useful for simulating certain monitors, mitigating artifacts from framerate quirks, or for mitigating image retention on some monitors.

Note that None can exhibit combing artifacts on some displays at certain framerates. Weaving and Blended Weaving create combing artifacts in all cases, but they're more consistent and are less stressful on some displays.

### Scanline Blend Gamma
_Float betweeen 0.1 and 5.0_

Tunes the gamma encoding for the deinterlacing pass. This lets you adjust for any color distortions introduced by deinterlacing.

### Draw Back Field First
_Boolean_

Ordinarily, the even scanlines are draw during even-valued frames. This flips to drawing odd scanlines during even-valued frames. Usually this doesn't do much of anything, but occasionally it does. Toggle it to your liking.

## Electron Beam
### Beam Shape Mode
_Digital, Linear, Gaussian, or Multi-Source Gaussian_

Alters the shape of the electron beam.

Digital produces perfectly rectangular beams. Linear produces beams whose brightness decreases linearly with distance from the center. Gaussian beams have a realistic shape whose width varies with pixel brightness. Multi-Source Gaussian works better for wide and diffuse beams that overlap.

### Beam Gap Width
_Float between 0.1 and 5.0_

Scales the width of the gaps between electron beams. Good for fine-tuning the 

### Beam Min Sigma
_Float greater than 0.0_

Gaussian scanlines have a sigma parameter that varies with pixel brightness. This sets the minimum value for sigma, which affects the apparent brightness of the beam. This interacts with Beam Max Sigma to alter the contrast of the image.

### Beam Max Sigma
_Float greater than 0.0 and greater than Beam Min Sigma_

Gaussian scanlines have a sigma parameter that varies with pixel brightness. This sets the maximum value for sigma, which affects the apparent brightness of the beam. This interacts with Beam Min Sigma to alter the contrast of the image.

This should be greater than Beam Min Sigma, but breaking this rule shouldn't break anything.

### Beam Spot Power
_Float greater than 0.0_

Gaussian scanlines have a sigma parameter that varies with pixel brightness. Beam Spot Power controls how skewed this scaling is. Increasing the value skews towards larger values of sigma, which increases the typical beam intensity.

### Beam Horiz Filter
_None, Quilez, Gaussian, or Lanczos_

In real CRT's, the electron beam is a 2D spot that traverses the phosphor mask. This setting controls the horizontal shape of the electron beam, which produces a small-scale blurring effect.

None disables this effect and treats the electron beam as infinitely narrow. Quilez is a fast approximation of this blurring effect that blends pairs of neighboring pixels. Gaussian is a more accurate and tunable algorithm that blends four neighboring pixels. Lanczos uses a Lanczos filter to combine four neighboring pixels, which should tend to have a sharpening effect instead of a blurring.

Disclaimer: I can't for the life of me see a meaningful difference in these settings. It's possible that this needs to scale with Scanline Width.

### Beam Horiz Sigma
_Float between 0.01 and 0.67_

For Gaussian Horiz Filter, increasing this makes the filter blend more strongly.

### Beam Horiz Linear RGB Weight
_Float between 0.0 and 1.0_

This doesn't currently have any effect. The latest preprocessor settings for crt-royale, which I largely left alone, make this a no-op.

The Gaussian Horiz Filter calculates a blend between the linear RGB values and the gamma-corrected RGB values. In theory, increasing this makes brighter colors dominate dimmer ones. In practice, the gamma value used for this part of the pipeline is set to 1.0; so the "gamma-corrected" RGB values are the same as the linear RGB values.

### Convergence Offset X RGB
_Float between -10.0 and 10.0_

Simulates horizontal misalignment of each of the RGB channels. Note that this does not alter the colors rendered, only their alignment.

### Convergence Offset Y RGB
_Float between -10.0 and 10.0_

Simulates vertical misalignment of each of the RGB channels.

## Colors and Effects
### CRT Gamma
_Float between 1.0 and 5.0_

The gamma value of the CRT you're simulating with this shader. Increasing this decreases the brightness of the output.

### LCD Gamma
_Float between 1.0 and 5.0_

The gamma value of your display. Increasing this increases the brightness of the output.

### Levels Contrast
_Float between 0.0 and 4.0_

Scale the contrast of the simulated CRT. Increasing this increases the brightness of the output.

### Halation
_Float between 0.0 and 1.0_

Scale the intensity of the halation effect. Halation is caused by photons bouncing under the glass and exciting neighboring phosphors. This blurs and desaturates the image.

### Diffusion
_Float between 0.0 and 1.0_

Scale the intensity of the diffusion effect. Diffusion is caused by the glass refracting photons as they pass through. Moderate values make bright spots appear to glow, and strong values blur the image.

### Bloom Underestimation
_Float greater than 0.0_

Scale the intensity of the bloom effect. Causes the image to appear significantly brighter and more saturated by filling in shadows left by the phosphor mask and interlacing.

### Bloom Excess
_Float between 0.0 and 1.0_

Applies additional smoothing to the bloom effect. Similar to Diffusion, except it doesn't produce a glow.

## Screen Geometry
### Geom Mode
_Flat, Spherical, Spherical (Alt), and Cylindrical_

Controls the shape of the glass for the simulated CRT by projecting the content onto a surface.

Flat applies no distortion as in a flatscreen CRT. Spherical simulates a spherical screen with a square border. Spherical (Alt) simulates a spherical screen and also distorts the border. Cylindrical simulates a Trinitron-style screen.

Note that the distortions tend to interact with the phosphor mask's pattern to produce banding artifacts. These can be mitigated with the anti-aliasing settings in the Preprocessor Definitions.

### Geom Radius
_Float between 0.16 and 1024.0_

Sets the radius of the sphere or cylinder used for the projection. Decreasing this increases the curvature of the simulated screen.

### Geom View Distance
_Float between 0.5 and 1024.0_

Sets the user's simulated viewing distance from the CRT. Decreasing this tends to amplify the effects of the other geometry settings.

### Geom Tilt Angle XY
_Float between 0.0 and 3.14_

Simulates the viewing angle between the user and the CRT. Useful for simulating arcade machines.

### Geom Aspect Ratio XY
_Float greater than 1.0_

Theoretically alters the aspect ratio of the CRT. Doesn't appear to have any effect, though.

### Geom Overscan XY
_Float greater than 1.0_

Scales the width and height of the area covered by the electron beam. Has the effect of either squishing or stretching the image without altering the simulated screen.

## Screen Border
### Border Size
_Float between 0.0 and 0.5_

Sets the width of the vignette effect applied to the edges of the screen.

### Border Darkness
_Float greater than 0.0_

Shifts the outer border of the vignette. Larger values make the edges of the screen much darker.

### Border Compress
_Float greater than 0.0_

Shifts the inner border of the vignette. Smaller values make the interior of the screen somewhat darker.

## Preprocessor Definitions
### CONTENT_BOX_VISIBLE
_Integer 0 or 1_

Setting this to 1 disables the bulk of the shader and instead draws a colored box around the screen. This box denotes the portion of the screen that the shader will affect. In more technical terms, it denotes the boundaries of the viewport. The shader will crop out the viewport, apply its effects, and then uncrop.

If your game has letter-boxing, you should use this tool to ensure the phosphor mask and scanline effects are scaled correctly. The shader will still look okay if you skip this step, but it won't be "correct."

### CONTENT_BOX_INSCRIBED
_Integer 0 or 1_

Setting this to 1 draws the content box on the inside of the viewport, and setting it to 0 draws it on the outside of the viewport.

You can toggle this back and forth to get the box pixel-perfect. When inscribed, there shouldn't be any pixels from your game on the outside of the box. When circumscribed, there shouldn't be any black pixels (letter-boxing) on the inside of the box. Decreasing CONTENT_BOX_COLOR_A can help make this process easier.


### CONTENT_BOX_COLOR_A, CONTENT_BOX_COLOR_B, CONTENT_BOX_G, CONTENT_BOX_R
_Floats between 0.0 and 1.0_

Collectively set the color and transparency of the content box when CONTENT_BOX_VISIBLE is set to 1. Modify these if the content box is hard to see, or if you want the box to be slightly transparent.

### CONTENT_BOX_THICKNESS
_Integer greater than 0_

Sets the thickness of the content box in pixels. Use this if the content box is hard to see.

### CONTENT_CENTER_X, CONTENT_CENTER_Y
_Integer expression greater than 0_

Adjusts the center of the content box in pixels. 0 corresponds to the center of the game's window. Use this if your game doesn't render in the center of the screen.

These can either be integers or mathematical expressions that output integers.

### CONTENT_WIDTH, CONTENT_HEIGHT
_Integer expression greater than 0_

Adjusts the width and height of the content box without changing its center.

These can either be integers or mathematical expressions that output integers. For example, you can set CONTENT_HEIGHT to `BUFFER_HEIGHT` and CONTENT_WIDTH to `CONTENT_HEIGHT * 4.0 / 30`. Then the content box will span the entire height of the screen, and the viewport will have a 4:3 aspect ratio; and you'll be able to resize the game's window without adjusting these settings.

If you write a more complex expression, I recommend you use parentheses aggressively to avoid silly math errors that'll take an embarrassingly long time to figure out.

### USE_PHOSPHOR_TEXTURES
_DEPRECATED_

_Integer 0 or 1_

Setting this to 1 switches over to the deprecated, slower phosphor mask algorithms. These worked by downsampling and tiling textures across the screen. The algorithm is prone to rounding errors and ringing artifacts, but I've left it in for now.

Will be removed in version 2.0.

### USE_LARGE_PHOSPHOR_MASK
_DEPRECATED_

_Integer 0 or 1_

The phosphor mask can either be generated from a 128x128 texture or 524x524 texture.

Will be removed in version 2.0.


### antialias_filter
_Integer from 0 to 9_

Sets the antialiasing algorithm, which subtly alters the effect.
0: Box (separable)
1: Box (cylindrical)
2: Tent (separable)
3: Tent (cylindrical)
4: Gaussian (separable)
5: Gaussian (cylindrical)
6: Cubic (separable)
7: Cubic (cylindrical)
8: Lanczos Sinc (separable)
9: Lanczos Sinc (cylindrical)

### antialias_level
_Integer greater than 0_

Sets the strength of the anti-aliasing effect. Any non-negative integer is valid, but only the following actually correspond to a change in intensity: 0, 1, 5, 6, 7, 8, 12, 16, 20, 24.

### antialias_temporal
_Boolean_

Mirrors the anti-aliasing sampling pattern on odd/even frames.