# Silksong Visuals BgBlurUpdated

A fork of **Background Blur Improved** (originally by alexkiri) for Hollow Knight: Silksong that improves the quality of the blurred background, adds custom temporal/upscaling/effects refinements, and allows customizations.

## Features

The game natively renders the background at a fixed 360p resolution. While this isn't very obvious because of the blur effect applied on top, it is noticeable and distracting when in motion, it appears flickery, as can be seen below:

### Old Showcase Still W.I.P

- Before:

https://github.com/user-attachments/assets/83eef05f-16b2-497f-8402-fe771f915fc8

- After:

https://github.com/user-attachments/assets/aebc2904-8367-448e-a53f-d6d412184327

- Image comparison:

https://compare.promptingpixels.com/a/k6FwSSq

This mod allows adjusting the blur effect and visuals by:

- Increasing the blur resolution and using upscaling & temporal cleanup
- You can also just use temporal cleanup with either 360p or 480p so flicker is cleaned up without a big cost
- Increasing/Decreasing the blur strength & presets
- Changing the blur method or disabling the blur effect (not recommended to disable see below)
- Tweaking extra effects like bloom, hero light, vignette, bloom/blur upscaling and image upscaling

## Installation

### The Simple Way

Use r2modman or Gale. This will properly take care of dependencies.

### Manual

1. Download [BepInExPack Silksong](https://thunderstore.io/c/hollow-knight-silksong/p/BepInEx/BepInExPack_Silksong/) and extract it to the game folder, next to the game executable
2. Download [BepinExConfigurationManager](https://thunderstore.io/c/hollow-knight-silksong/p/jakobhellermann/BepinExConfigurationManager/)
3. Download [ModMenu](https://thunderstore.io/c/hollow-knight-silksong/p/silksong_modding/ModMenu/) and its dependencies
4. Download is Not available yet
   - (Windows) Run the game normally
   - (Linux/MacOS) Run `run_bepinex.sh`

## Configuration

Any of these methods work:
- Use `ModMenu` and access in-game Options -> Mods
- Use `BepinExConfigurationManager` and open with F1 by default
- Manually edit the `io.github.ashensolyt.silksong-visuals-bgblurupdated.cfg` file inside `<game folder>/BepInEx/config`

Using a combination of these parameters can make the game look the same, but completely remove the distracting flickering.
- Side note all of the extra options added like upscaling and any temporal solutions are curated for Silksong specifically 

### 1. Effects

- `HeroLight` (Default `50%`): Hero light strength. `50%` = as the game, `0%` = off, `100%` = double.
- `UltraWideOverride` (Default `true`): For the Silksong Ultra-Wide mod. (On = this mod's `HeroLight` wins; Off = Ultra-Wide's setting are used instead).
- `BloomResolution` (Default `Medium`): Size of the bloom texture: `VeryLow` (12%), `Low` (25%), `Medium` (33%), `High` (50%". Lower/Smaller is faster and blockier.
- `BloomBlurIterations` (Default `1`, 1–16): Bloom blur iterations. More = wider glow.
- `BloomStrength` (Default `50%`): Bloom strength `50%` = as the game, `100%` = double, `0%` = off.
- `BloomThreshold` (Default `50%`): Bloom threshold `50%` = as the game, lower = more glow, `100%` = no bloom.

### 2. Background Blur

- `BlurTextureHeight` (Default `Low480`): Blur render target height `Verylow240` up to `Ultrahigh2160`. Higher = better quality, slower.
- `BlurStrength` (Default `1`, 0–16): Blur intensity across methods `1` = Vanilla's Low Blur Quality, `0` = no blur but temporal cleanup still runs.
- `BlurMethod` (Default `DualKawase`): `Vanilla`, `Gaussian` Like vanilla but cleaner & no offset, `DualKawase` fast, or `IgnVogel` fast, grainy (requires .bundle if not vanilla).
- `KawaseSize` (default `75%`): `DualKawase` step size (`50%`, `66%`, `75%`, `100%`). Lower = faster, blockier (requires .bundle).
- `VogelSamples` (Default `8`, 1–32): `IgnVogel` sample count. More = less grain, slower (requires .bundle).
- `ApplyBlurPreset` (Default `Low`): Applies `Vanilla`, `Low`, `Medium`, `High`, `VeryHigh` presets.
- `VanillaMaxPassGroups` (Advanced, Default `12`, 2–16): Max pass groups for `Vanilla` blur. Lower = faster, but looks low res if using low pass groups.

### 3. Temporal (requires .bundle)

- `TemporalCleanup` (Default `false`): Blends each frame with the prior result to reduce blockiness, shimmer, and grain.
- `TemporalBlurReproject` (Default `true`): Shifts stored history with camera movement (will be removed because it cleans up the background further w/o ghosting or perf cost).
- `TemporalBlurGhostReduction` (Default `80%`, 0–100%): Color-box clamping for `IgnVogel`, `DualKawase`&`Gaussian` use color-difference rejection (`0` = off).
- `TemporalRejectDeadZone` (Advanced, Default `2`, 0–20): Percent color difference before `DualKawase`& `Gaussian` history starts fading out (will be removed).
- `TemporalRejectRange` (Advanced, Default `8`, 0.5–40): Additional percent color difference over which history fades out completely after the dead zone (will be removed).
- `TemporalBlurMotionTightening` (Default `10%`, 0–100%): Drops older frames when the camera moves.
- `TemporalHalfPrecision` (Default `true`): Runs temporal resolve math in half precision.

### 4. Upscaling (requires .bundle)

- `UpscaleMode` (Default `Off`): `Off`, `Spatial`, or `ExperimentalTemporal` for background blur upscaling.
- `SharpenStrength` (Default `50%`, 0–100%): Sharpening for blur upscaling. `0` = off.
- `BloomSharpenStrength` (Default `50%`, 0–100%): Sharpening for `UpscaleBloom` (`0` = off) (might remove since it costs nothing to use)..
- `UpscalePreset` (Default `Quality`): Downscale factor scales on BlurTextureHeight `UltraQuality` 77%, `Quality` 66%, `Balanced` 59%, `Performance` 50%.
- `UpscaleTaps` (Default `Taps5`): Filter tap mode `Taps3`, `Taps4`, `Taps5` for upscaling when sharpening is above `0`.
- `UpscaleDownscale` (Default `Filtered`): Blur source downscaling `Filtered` or `Bilinear` (will remove since filtered costs nothing).
- `UpscaleBloom` (Default `false`): Upscales bloom at `UpscalePreset` resolution with `UpscaleTaps` and `BloomSharpenStrength`.
- `TemporalBloomCleanup` (Advanced, Temporary, Default `false`): Temporal cleanup on bloom textures when rendered by the plugin.
- `UpscaleTimingLog` (Default `false`): Logs blur CPU, frame, and GPU timing every 300 frames for debugging.

### 5. Image Upscaling (beta) (requires .bundle)

- `FinalUpscaleMode` (Default `OFF`): `Off` `Bilinear`, `Spatial`, `TemporalLight`, or `Temporal`.
- `FinalUpscalePreset` (Default `Quality`): Scaling preset scales on display resolution `UltraQuality` 77%, `Quality` 66%, `Balanced` 59%, `Performance` 50%.
- `FinalUpscaleTaps` (Default `Taps5`): Tap mode (`Taps3`, `Taps4`, `Taps5`) for Upscaling.
- `FinalSharpenStrength` (Default `30%`, 0–100%): Unsharp mask strength for final image upscaling.
### 6. Extra Image Upscaling settings that will be removed to make it not bloated
- `FinalJitterAmplitude` (Advanced, Default `70`, 0–100): Sub-pixel camera jitter amplitude for `Temporal`.
- `FinalJitterCycle` (Advanced, Default `8`, 2–32): Number of jitter steps in a cycle for `Temporal`.
- `FinalJitterOnlyWhenStill` (Advanced, Default `false`): Applies camera jitter only when stationary.
- `FinalTemporalNewFrameWeight` (Advanced, Default `10`, 0–100): New-frame blend weight percentage while stationary in `Temporal`.
- `FinalGhostReduction` (Advanced, Default `100`, 0–100): History clamping strength in `Temporal`.
- `FinalMotionTightening` (Advanced, Default `50`, 0–100): Camera-motion history drop rate for `Temporal` and `TemporalLight`.
- `FinalHistoryFadeFrames` (Advanced, Default `12`, 1–60): Frames to fade history back in after soft camera events.
- `FinalCutThreshold` (Advanced, Default `50`, 0–100): Camera jump threshold (percent of screen height) that drops history.
- `FinalLightNewFrameWeight` (Advanced, Default `40`, 0–100): New-frame blend weight percentage while stationary in `TemporalLight`.
- `FinalLightRejectDeadZone` (Advanced, Default `2`, 0–100): Color-change dead zone percentage in `TemporalLight`.
- `FinalLightRejectRange` (Advanced, Default `8`, 0–100): Color-change fade-out range percentage in `TemporalLight`.
- `FinalImageTarget` (Default `GameCamera`): Target camera `GameCamera` or `MainTagged`.
- `LogCamerasAndCanvases` (Button `Dump now`): Dumps camera and canvas details to the BepInEx log.

The main menu "Blur Quality" setting is removed from the main menu, as it no longer has any effect with this mod enabled which i might change.

## Old notes when using original blur method

Using a big `BlurStrength` causes an issue where the shader slightly offsets the background, the more passes you use. The only fix is to use [renodx](https://github.com/clshortfuse/renodx/wiki/Mods) (follow the installation, and look for Silksong). This mod also greatly improves the look of the game by adding HDR, 16bit rendering, without compromising the artistic intent. Highly recommended.

## TODO
- [x] Update the Sliders to use the [WiderSliderElement](https://github.com/kaycodes13/Silksong.EdgeDetection/blob/main/Menu/WiderSliderElement.cs), it looks much better with the ModMenu
- [ ] Add translations using [Silksong.I18N](https://github.com/silksong-modding/Silksong.I18N)
- [ ] Update the background drawing logic to allow multiple background layers blurred at different intensities
