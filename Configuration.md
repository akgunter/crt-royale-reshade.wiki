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
_Digital, Linear, Gaussian, Multi-Source Gaussian_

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