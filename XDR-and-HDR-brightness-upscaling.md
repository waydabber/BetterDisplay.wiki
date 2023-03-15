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

## Troubleshooting

If the feature is not working as expected, there are some things to check.

### What to check if XDR/HDR upscaling does not work

- XDR/HDR upscaling requires Pro. If Pro is not activated and the trial period is over, upscaling will stop working.
- The feature is compatible with Apple Silicon Macs only so it won't work on Intel.
- Not all Apple made displays support upscaling - you need an Apple XDR display (built-in or external). Studio Display is not compatible.
- Third party HDR displays must be in HDR mode for the feature to work.

### Settings that must be enabled for the feature to be accessible

The following settings need to be enabled for the feature to work and be easily accessible:

- The feature must be enabled (this is the default setting) for it to work.
- For the feature to be easily accessible, `Combined brightness` must be enabled under the display in `Settings` > `Displays` (this is the default setting).
- For the feature to work, `software-based video adjustments` must be enabled, as well as `color table manipulation` (these are all enabled by default).

<div align="center">
<img width="600" alt="Screenshot 2023-03-15 at 13 16 55" src="https://user-images.githubusercontent.com/37590873/225306661-2b624b2b-13e3-4827-9951-26ae117335da.png">
</div>

### HDR upscaling calibration

For third party display the app tries to automatically calibrate HDR upscaling to match the peak HDR brightness levels reported by the display. However this might not be accurate at all times. If you feel the app is not utilizing all the brightness headroom available with your display, you can manually calibrate the upscaling levels under `Settings` > `Displays` > `Calibrate HDR upscaling`.

<div align="center">
<img width="600" alt="Screenshot 2023-03-15 at 13 25 36" src="https://user-images.githubusercontent.com/37590873/225308430-19dfa89d-194a-4c8c-9131-113fc5f7ee3f.png">
</div>

During calibration a slider and a control image appears which will help you in the calibration process - the goal of calibration is to maximize brightness while avoiding white saturation crush.

<div align="center">
<img width="600" alt="Screenshot 2023-03-15 at 13 26 33" src="https://user-images.githubusercontent.com/37590873/225309271-b958ca5c-d1bd-419e-a769-69855273ab30.png">
</div>

For added accuracy, you can check your white saturation levels using relevant [display test patterns](http://www.lagom.nl/lcd-test/white.php).

## The ambient light sensor and XDR upscaling

The app automatically disables the built-in ambient light sensor while XDR upscaling is actively used to prevent brightness to return to non-upscaled levels and re-enables it when the brightness is at or below 100% and the sensor was originally enabled.

Despite the above, it is best to generally disable the ambient light sensor when XDR upscaling is used for Apple screens to avoid sudden CPU usage bumps on various unrelated applications every time the ambient light sensor changes brightness (it may do so constantly due to changing environmental factors, like moving clouds etc).

Technical details: when XDR upscaling is enabled, the app puts the display into [Enhanced Dynamic Range - EDR - mode](https://developer.apple.com/documentation/metal/hdr_content/determining_support_for_edr_values?language=objc). This is normal and it happens every time a HDR content is rendered on an Apple display. However macOS has a unique feature - in EDR mode the OS sends notifications to all running applications that can potentially present HDR content on screen (Safari, etc) every time the XDR display's brightness level changes. The goal of the notification is to ask every app to update the tone-mapping of all on-screen content (a brightness level change modifies the current maximum SDR luminance, thus changing the amount of extra brightness headroom available for any HDR content to present beyond the maximum SDR brightness - the headroom is the luminance range between the current maximum SDR brightness - determined by the display brightness setting, usually 500 nits max - and the peak brightness of the display - typically 1600 nits max for the Liquid Retina XDR display). This however is a resource-intensive process, so these notifications tend to cause CPU spikes for all affected apps. This is why it is generally best to disable the ambient light sensor (which generates a lot of these notifications by frequently tinkering brightness just a little bit) when consuming HDR content or when XDR upscaling is enabled.

### Continuous XDR upscaling readiness

BetterDisplay allows you to disable EDR mode even when XDR upscaling is enabled. For this you need to uncheck `Enable Continuous XDR upscaling readiness` under `Settings` > `Advanced`. This will however make transition to upscaled brightness somewhat slow and choppy as the display needs to be put to EDR mode all the time and the brightness headroom must ramp-up properly for the upscaling feature to work with its full potential.

<div align="center">
<img width="600" alt="Screenshot 2023-03-15 at 13 44 58" src="https://user-images.githubusercontent.com/37590873/225313202-61f4a7f6-da86-4982-be7b-c495e9255d31.png">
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

## Software/hardware safety considerations

The XDR/HDR upscaling feature does not use any special hacks or undocumented APIs and does not circumvent any protection (software or hardware) put into place by Apple to protect the display against any kind of damage (head, overvoltage etc). In XDR upscale mode, the app simply presents the screen as a bright HDR image which in compliance with how the display was made to work. Apple's displays have built-in heat sensors and protections and they are designed to withstand even direct exposure to sunlight. You can use the feature with a complete peace of mind.

### Battery impact

The XDR upscaling feature has an impact on battery life - for a small amount of perceived brightness increase more and more extra juice is needed as brightness goes up. This is not an issue when the system is connected to a power source, however when on Battery, please keep in mind that using the feature will draw more power than usual, so use the feature accordingly. This is (most probably) the sole reason why Apple does not allow the XDR screen's brightness to set beyond 500 nits as a standard macOS feature.
