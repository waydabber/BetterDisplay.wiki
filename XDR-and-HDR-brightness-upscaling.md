The XDR/HDR upscaling feature lets you to increase your display's brightness beyond the standard 100% limit (which corresponds to the maximum SDR - Standard Dynamic Range - brightness of your display).

> 💰 This feature requires a [[Pro license|Getting a Pro License]].
> 
> ❓ The article reflects app version v1.4.6
>
> 🚧 This Guide entry is under construction

## Compatibility

The feature is compatible with the following Macs:

- Requires an Apple Silicon Macs (Intel is currently not supported)
- Any internal or external Apple XDR display (Pro Display XDR, built-in Retina XDR Display of new generation MacBook Pros)
- Any HDR capable third party display in HDR mode

In case of third party HDR displays, at least a VESA DisplayHDR 600 or equivalent is recommended for meaningful results (works best on newer display techs - mini-LED etc).

<div align="center">
<img width="600" alt="screenshot" src="https://user-images.githubusercontent.com/37590873/196447617-eb386296-9937-4762-b6b4-513ad0e06b66.png">
</div>

## How to use XDR/HDR upscaling?

You can simply adjust the display brightness as usual - when the feature is available, the brightness range should extend to the upscaled maximum brightness.

The brightness can be adjusted using the following methods:

- Application brightness slider
- Native Apple Keyboard brightness keys
- Custom keyboard shortcuts

Important: to use the native Apple Keyboard brightness screens, you need to set up Accessibility permissions to the app under System Settings.

More information about brightness control: [[Brightness Control]]

## How to enable XDR/HDR upscaling?

If you are using an XDR or a third party HDR display in HDR mode, the feature is enabled by default. If your third party HDR display is not in HDR mode, you need to enable HDR by clicking the `Enable HDR`:

<div align="center">
<img width="297" alt="Screenshot 2023-03-13 at 12 14 49" src="https://user-images.githubusercontent.com/37590873/224686446-e3a45529-f74a-479f-a677-a16cb625a6f5.png">
</div>

If the feature is properly accessible, you can simply use the keyboard brightness controls and the slider as usual - the brightness range is automatically extended. You can confirm this by looking at the brightness percentage shown in the slider which should reach beyond 100%:

<div align="center">
<img width="297" alt="Screenshot 2023-03-13 at 12 18 14" src="https://user-images.githubusercontent.com/37590873/224687139-5494ee79-5f0e-42b8-a076-57885d9a22c7.png">
</div>

### Manually enable/disable the feature

You can manually enable/disable the feature (if available) under :gear (`Settings`) > `Displays`:

<div align="center">
<img width="400" alt="Screenshot 2023-03-13 at 14 17 46" src="https://user-images.githubusercontent.com/37590873/224713311-2aaedc2d-fd78-480a-a855-e0c9644f2778.png">
<img width="400" alt="Screenshot 2023-03-13 at 14 17 50" src="https://user-images.githubusercontent.com/37590873/224713322-d0feb744-45fb-463b-b1e7-a3c49e325532.png">
</div>

Note: the setting is worded slightly differently for XDR and third party HDR displays.

### What to check if XDR/HDR upscaling does not work

- XDR/HDR upscaling requires Pro. If Pro is not activated and the trial period is over, upscaling will stop working.
- The feature is compatible with Apple Silicon Macs only so it won't work on Intel.
- Not all Apple made displays support upscaling - you need an Apple XDR display (built-in or external). Studio Display is not compatible.
- Third party HDR displays must be in HDR mode for the feature to work.

The following settings need to be enabled for the feature to work and be easily accessible:

- The feature must be enabled (this is the default setting) for it to work.
- For the feature to be easily accessible, `Combined brightness` must be enabled under the display in `Settings` > `Displays` (this is the default setting).
- For the feature to work, `software-based video adjustments` must be enabled, as well as `color table manipulation` (these are all enabled by default).

<div align="center">
<img width="600" alt="Screenshot 2023-03-15 at 13 16 55" src="https://user-images.githubusercontent.com/37590873/225306661-2b624b2b-13e3-4827-9951-26ae117335da.png">
</div>

<!--
## Customize XDR/HDR upscale calibration (advanced)

The app can read the display's maximum luminance and automatically calibrate XDR/HDR upscaling feature accordingly to achieve maximum brightness. You can also customize the upscaling level on third party HDR displays.

### Dynamic calibration of upscaling levels for Apple XDR displays

_TODO_

### Calibrating upscaling for third party HDR displays automatically and manually

_TODO_

## Upscaling and on-screen HDR content (advanced)

_TODO_

### Making sure display shows unclipped HDR content when using keyboard control

_TODO_

## Additional settings that influence the availability and reachability of the XDR/HDR upscale feature  (advanced)

_TODO_

### Continuous XDR upscaling readiness

_TODO_

### DDC and upscaling

_TODO_

### Hardware brightness control and upscaling

_TODO_

## Effect of various brightness slider settings to upscaling

_TODO_

### Show subsliders for combined brightness control

_TODO_

-->

## Hardware safety considerations, battery impact

_TODO_
