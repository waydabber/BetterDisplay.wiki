> [!IMPORTANT]
> This **legacy wiki article** is no longer maintained, may contain outdated information and will be phased out.
>
> For current information on integration and command-line access, please see **[Integration overview](https://betterdisplay.pro/guide/integration/)** and **[CLI reference](https://betterdisplay.pro/guide/integration/cli-reference/)** in the **BetterDisplay Guide**.

---

BetterDisplay provides various app integration options.

> [!NOTE] 
> The article reflects app version v5.0.6

> [!WARNING] 
> Some of the features described in this entry require a [[Pro license|Getting a Pro License]].

## Enabling integration features

Integration features may be activated under Settings > Application > Integration (CLI and notification based integration are enabled by default).

<div align="center">
<img width="700" alt="Screenshot 2024-01-08 at 17 35 13" src="https://github.com/waydabber/BetterDisplay/assets/37590873/2d5dd1cc-6c47-4b58-a288-f02afc364fc2">
</div>

## Control integration

As of app version v3.5.3, control integration (scripted or networked control of displays, receivers and other devices) can be configured under specific displays/devices as well. A more detailed documentation for the feature will be provided in the future - meanwhile here are some examples on how to configure networked control of your networked display/receiver:

- [Display (and other device) control integration support](https://github.com/waydabber/BetterDisplay/issues/4147)
- [Add parameters for control integration](https://github.com/waydabber/BetterDisplay/issues/4172)
- [URL (http/s, custom URL scheme) based control integration](https://github.com/waydabber/BetterDisplay/issues/4182)
- [Shell script (zsh) based control integration](https://github.com/waydabber/BetterDisplay/issues/4181)
- [Pulling/getting data for control integration (via http/s get or shell script output)](https://github.com/waydabber/BetterDisplay/issues/4184)

(Note: Distributed Notification Center based control integration is also available.)

<!-- *** ------------------------- START OF GENERATED BETTERDISPLAY CLI HELP TEXT -->




## General overview and syntax

The app supports the following integration methods:

- Command line integration
- Custom URL scheme based integration
- HTTP integration
- Notification based integration - for more details on this, see: https://betterdisplay.pro/integration
- macOS Shortcuts (App Intents)

The various integration methods can be separately enabled and disabled under Settings in the application UI.

An integration command might receive one or more operations and zero or more parameters. A parameter might or might not have a value associated with it.

### Syntax for command line access:

`./BetterDisplay operation [operation] [-parameter[=value]] [-parameter[=value]]`

Notes:

- The app binary `BetterDisplay` is available in the installed macOS app bundle (the full path when installed under `Applications` is `/Applications/BetterDisplay.app/Contents/MacOS/BetterDisplay`).
- You can use both single and double hyphen parameter style.

You can also use `betterdisplaycli` for simpler access. Installation via Homebrew:

`brew install waydabber/betterdisplay/betterdisplaycli`

Examples (both commands set the brightness of a display with the name `MyDisplay` to 80%):

`./BetterDisplay set -name=MyDisplay -brightness=0.8`

`betterdisplaycli set --name=MyDisplay --brightness=80%`

### Syntax for custom URL scheme integration:

`BetterDisplay://operation[/operation (…)][?parameter[=value]][&parameter[=value]]`

Example (raw URL and scripted access using `open` command with proper escaping):

`BetterDisplay://set?name=MyDisplay&brightness=0.8`

`open BetterDisplay://set\?name=MyDisplay\&brightness=0.8`

To safeguard access, a special token can optionally be defined in Settings which must then be present in the URL via a `token=` parameter. The custom URL scheme integration supports x-callback-url to report back success or error and results. More information: https://x-callback-url.com/specification/

### Syntax for HTTP based integration:

`http://<hostname>:55777/command/[command/][?parameter[=value]][&parameter[=value]]`

Example (raw URL and scripted access using `curl` command with proper escaping):

`http://localhost:55777/set?name=MyDisplay&brightness=0.8`

`curl http://localhost:55777/set\?name=MyDisplay\&brightness=0.8`

The listening port can be customized under Settings. Example uses local access via `localhost` - use the appropriate hostname with remote calls. To safeguard access, a special token can optionally be defined in Settings which must then be present in the URL via a `token=` parameter.

With URLs you can use `%20` to substitute for space.


## Operations

Operations define how a command will be interpreted. Some operations can be combined (for example `set` or `toggle` with `get` to both set and get a value.

- `perform` - Perform a command. Used for features that do not expect any value.
- `set` - Sets a value. Can be used for features that excpect a value to set.
- `get` - Gets a value. Useful for features that can report some kind of value (and optionally minimum and maximum values for features where a range makes sense).
- `toggle` - Toggle a bool value. Can be used for on/off (togglable) features.
- `feed` - Updates the value of a custom control without performing a set operation. Can be used to feed/synchronize data to the custom control from an external source.
- `create` - Create a device. You need to specify `type=VirtualScreen`. You can add other `set` operation parameters to configure the virtual screen or alter its identifiers from default. If an identifier is not provided, the app will provide a default or (if it makes sense) random value.
- `discard` - Discard a device. Use various device identifiers using identification parameters to narrow the devices you want to discard. Warning: without identifiers, the app will discard all discardable devices without question and any ability to undo - be careful with this!
- `help` - Provides help about general usage or a specified operation, feature or parameter.
- `exit` - Closes the console window without producing output. Console only.
- `clear` - Clears the console window without producing output. Console only.

## Parameters

Parameters affect how an operation is carried out. Some parameters can be mixed with each other. Parameters may or may not have values. Some parameters require additional parameters to function.

### Device identification and device listing

- `tagID` - Identify a device or group via tagID which is a BetterDisplay provided unique numeric ID specific to this app installation.
- `UUID` - Identify a device via the display's UUID assigned by this macOS installation.
- `displayID` - Identify a device using the displayID issued by macOS. This ID might change from time-to-time.
- `name` - Identify a device or group using its displayed name in BetterDisplay.
- `nameLike` (or `n`) - Identify a device or group using a part of its displayed name in BetterDisplay (case insensitive).
- `originalName` - Identify a device using its name in BetterDisplay.
- `originalNameLike` - Identify a device using a part of its name in BetterDisplay (case insensitive).
- `productName` - Identify a device using its product name (as recorded in the display EDID).
- `productNameLike` - Identify a device using a part of its name (as recorded in the display EDID, case insensitive).
- `vendor` - Identify a device using its vendor code (numeric value).
- `model` - Identify a device using its model number.
- `serial` - Identify a device using its serial number.
- `alphanumericSerial` - Identify a device using its alphanumerical serial identifier.
- `yearOfManufacture` - Identify a device using the year of manufacture.
- `weekOfManufacture` - Identify a device using the week of manufacture.
- `registryLocation` - Identify a device using its I/O registry location string.
- `type` (or `deviceType`) - Identify a device or group based on its type. Can be `Display` or `VirtualScreen or `DisplayGroup``.
- `displayWithMouse` - Identify the display with mouse.
- `displayWithFocus` - Identify the display with the focused window.
- `displayWithMainStatus` - Identify the display set as main.
- `displayWithNonMainStatus` - Identify display(s) set as non-main.

### Setting or getting values

- `value` - Provides value when required for a feature or operation. Depending on the feature, the value may be an integer number, real number, percentage, `on` or `off` (for togglable features) or string. For most parameters you can use a more direct `-<feature_name>=[value]` syntax instead). When used with the `get` operation, provide this if you explicitly want the current value returned alongside minimum `min` or maximum `max` values.
- `offset` - Signifies that any of the specified values are offset values (positive or negative) for features where it makes sense (these usually expect some real number or percentage as value). For example, providing `-10%` as value for a parameter will decrease the value of a feature (let's say `brightness`) by 10%.
- `min` - If added without a value, the `get` operation will return the minimum value if it makes sense for the accessed feature. If added with a value for a set or get operation, it acts as a normalizaton tool to specify the lower bound of the value range on which the provided value must be interpreted or the requested value to be returned.
- `max` - If added without a value, the `get` operation will return the maximum value if it makes sense for the accessed feature. If added with a value for a set or get operation, it acts as a normalizaton tool to specify the upper bound of the value range on which the provided value must be interpreted or the requested value to be returned.

### Parameters invoking an app feature

- `brightness` - Brightness. Selects the most appropriate brightness control method if more than one is available. A contiguous range of values are accepted. Device (display) specific feature.
- `combinedBrightness` - Combined brightness (hardware + software). Should only be used if auto-selection using `brightness` is not adequate. A contiguous range of values are accepted. Device (display) specific feature.
- `hardwareBrightness` - Hardware brightness (DDC or Apple). Should only be used if auto-selection using `brightness` is not adequate. A contiguous range of values are accepted. Device (display) specific feature.
- `softwareBrightness` - Software brightness/dimming. Should only be used if auto-selection using `brightness` is not adequate. A contiguous range of values are accepted. Device (display) specific feature.
- `volume` - Volume. Affects only devices with hardware volume control (DDC volume). A contiguous range of values are accepted. Device (display) specific feature.
- `hardwareContrast` - Hardware contrast. Works on displays with DDC contrast control. A contiguous range of values are accepted. Device (display) specific feature.
- `redHardwareBlackLevel` - Hardware black level for RGB red component. Works on displays with proper DDC control. A contiguous range of values are accepted. Device (display) specific feature.
- `greenHardwareBlackLevel` - Hardware black level for RGB green component. Works on displays with proper DDC control. A contiguous range of values are accepted. Device (display) specific feature.
- `blueHardwareBlackLevel` - Hardware black level for RGB blue component. Works on displays with proper DDC control. A contiguous range of values are accepted. Device (display) specific feature.
- `redHardwareGain` - Hardware video gain for RGB red component. Works on displays with proper DDC control. A contiguous range of values are accepted. Device (display) specific feature.
- `greenHardwareGain` - Hardware video gain for RGB green component. Works on displays with proper DDC control. A contiguous range of values are accepted. Device (display) specific feature.
- `blueHardwareGain` - Hardware video gain for RGB blue component. Works on displays with proper DDC control. A contiguous range of values are accepted. Device (display) specific feature.
- `gain` - Software video gain. Works on displays with color table manipulation support. Pro feature. A contiguous range of values are accepted. Device (display) specific feature.
- `gamma` - Software gamma. Works on displays with color table manipulation support. Pro feature. A contiguous range of values are accepted. Device (display) specific feature.
- `rGamma` - Software gamma for RGB red component. Works on displays with color table manipulation support. Pro feature. A contiguous range of values are accepted. Device (display) specific feature.
- `gGamma` - Software gamma for RGB green component. Works on displays with color table manipulation support. Pro feature. A contiguous range of values are accepted. Device (display) specific feature.
- `bGamma` - Software gamma for RGB blue component. Works on displays with color table manipulation support. Pro feature. A contiguous range of values are accepted. Device (display) specific feature.
- `rGain` - Software gain for RGB red component. Works on displays with color table manipulation support. Pro feature. A contiguous range of values are accepted. Device (display) specific feature.
- `gGain` - Software gain for RGB green component. Works on displays with color table manipulation support. Pro feature. A contiguous range of values are accepted. Device (display) specific feature.
- `bGain` - Software gain for RGB blue component. Works on displays with color table manipulation support. Pro feature. A contiguous range of values are accepted. Device (display) specific feature.
- `temperature` - Software color temperature. Works on displays with color table manipulation support. Pro feature. A contiguous range of values are accepted. Device (display) specific feature.
- `quantization` - Software color quantization. Works on displays with color table manipulation support. Pro feature. A contiguous range of values are accepted. Device (display) specific feature.
- `contrast` - Software contrast. Works on displays with color table manipulation support. A contiguous range of values are accepted. Device (display) specific feature.
- `underscan` - Underscan. Works on displays with backling framebuffers that have underscan control support. A contiguous range of values are accepted. Device (display) specific feature.
- `gaussianBlur` - Software gaussian blur. Works on displays with compositor filter configured. Pro feature. A contiguous range of values are accepted. Device (display) specific feature.
- `saturation` - Software saturation. Works on displays with compositor filter configured. Pro feature. A contiguous range of values are accepted. Device (display) specific feature.
- `hue` - Software color quantization. Works on displays with compositor filter configured. Pro feature. A contiguous range of values are accepted. Device (display) specific feature.
- `filterHighlight` - Software highlight adjustment. Works on displays with compositor filter configured. Pro feature. A contiguous range of values are accepted. Device (display) specific feature.
- `filterShadow` - Software shadow adjustment. Works on displays with compositor filter configured. Pro feature. A contiguous range of values are accepted. Device (display) specific feature.
- `filterVibrance` - Software vibrance adjustment. Works on displays with compositor filter configured. Pro feature. A contiguous range of values are accepted. Device (display) specific feature.
- `filterSepia` - Software sepia filter. Works on displays with compositor filter configured. Pro feature. A contiguous range of values are accepted. Device (display) specific feature.
- `filterVignette` - Software vignette filter. Works on displays with compositor filter configured. Pro feature. A contiguous range of values are accepted. Device (display) specific feature.
- `filterPixellateScale` - Software pixellate filter. Works on displays with compositor filter configured. Pro feature. A contiguous range of values are accepted. Device (display) specific feature.
- `filterCrystallizeRadius` - Software crystallize filter. Works on displays with compositor filter configured. Pro feature. A contiguous range of values are accepted. Device (display) specific feature.
- `filterHexagonalPixellate` - Software hexagonal pixellate filter. Works on displays with compositor filter configured. Pro feature. A contiguous range of values are accepted. Device (display) specific feature.
- `filterPointillize` - Software pointillize filter. Works on displays with compositor filter configured. Pro feature. A contiguous range of values are accepted. Device (display) specific feature.
- `filterEdges` - Software edges filter. Works on displays with compositor filter configured. Pro feature. A contiguous range of values are accepted. Device (display) specific feature.
- `filterEdgeWorkRadius` - Software edge work filter. Works on displays with compositor filter configured. Pro feature. A contiguous range of values are accepted. Device (display) specific feature.
- `filterCMYKHalftone` - Software CMYK halftone filter. Works on displays with compositor filter configured. Pro feature. A contiguous range of values are accepted. Device (display) specific feature.
- `filterDotScreen` - Software dot screen filter. Works on displays with compositor filter configured. Pro feature. A contiguous range of values are accepted. Device (display) specific feature.
- `filterHatchedScreen` - Software hatched screen filter. Works on displays with compositor filter configured. Pro feature. A contiguous range of values are accepted. Device (display) specific feature.
- `filterLineScreen` - Software line screen filter. Works on displays with compositor filter configured. Pro feature. A contiguous range of values are accepted. Device (display) specific feature.
- `filterNoiseReduction` - Software noise reduction filter. Works on displays with compositor filter configured. Pro feature. A contiguous range of values are accepted. Device (display) specific feature.
- `filterMotionBlur` - Software motion blur filter. Works on displays with compositor filter configured. Pro feature. A contiguous range of values are accepted. Device (display) specific feature.
- `filterUnsharpMask` - Software unsharp mask filter. Works on displays with compositor filter configured. Pro feature. A contiguous range of values are accepted. Device (display) specific feature.
- `filterSharpenLuminance` - Software sharpness filter. Works on displays with compositor filter configured. Pro feature. A contiguous range of values are accepted. Device (display) specific feature.
- `filterBloomIntensity` - Software bloom filter. Works on displays with compositor filter configured. Pro feature. A contiguous range of values are accepted. Device (display) specific feature.
- `filterGloomIntensity` - Software gloom filter. Works on displays with compositor filter configured. Pro feature. A contiguous range of values are accepted. Device (display) specific feature.
- `brightnessNits` - Display brightness in nits. A contiguous range of values are accepted. Device (display) specific feature.
- `softwareBrightnessNits` - Current software brightness control level in nits (if hardware brightness is taken as 100%). A contiguous range of values are accepted. Device (display) specific feature. Information retrieval feature.
- `hardwareBrightnessNits` - Current hardware brightness control level in nits according to current hardware and software brightness settings. A contiguous range of values are accepted. Device (display) specific feature. Information retrieval feature.
- `ambientLight` - Returns the current ambient light level for the display when a supported sensor output method is available. Use with get. Pro feature. A contiguous range of values are accepted. Device (display) specific feature.
- `ddc` - Sends a direct DDC command to the display. Requires a natively connected display with DDC enabled. Specify `set` and `get` for DDC write and read. Use the `vcp` parameter to specify the DDC control code. Use `value` to provide value for a `set` operation. Specific values must be provided. Device (display) specific feature.
- `ddcAlt` - Sends a direct DDC command to the display using an alternate addressing (mostly used by some LG displays to control input source). Requires a natively connected display with DDC enabled. Use the `vcp` parameter to specify the DDC control code. Use `value` to provide value for a `set` or `feed` operation. Specific values must be provided. Device (display) specific feature.
- `control` - Invokes a custom (or predefined) control by its CLI designation. Use the `specifier` parameter to specify the (custom) control name. Use `value` to provide value (if relevant) for a `set` operation. A contiguous range of values are accepted. Bool value (`on` or `off`) is accepted. No value must be specified. Device (display) specific feature.
- `virtualScreenName` - Defines the name of the virtual screen Virtual screen management feature.
- `virtualScreenSerial` - Defines the serial number of the virtual screen Virtual screen management feature.
- `virtualScreenVendorNumber` - Defines the vendor number of the virtual screen Virtual screen management feature.
- `virtualScreenModelNumber` - Defines the model number of the virtual screen Virtual screen management feature.
- `aspectWidth` - Aspect width of the virtual screen. Virtual screen management feature. A contiguous range of values are accepted.
- `aspectHeight` - Aspect height of the virtual screen. Virtual screen management feature. A contiguous range of values are accepted.
- `sizeInch` - Diameter of the virtual screen in inch. Virtual screen management feature. A contiguous range of values are accepted.
- `multiplierStep` - Multiplier step of the generated resolutions (multiples of aspect width and height). Virtual screen management feature. A contiguous range of values are accepted.
- `limitMultiplierSize` - Enable/disable multiplier limits. Virtual screen management feature. A contiguous range of values are accepted.
- `multiplierMinWidth` - Multiplier limit - height width. Virtual screen management feature. A contiguous range of values are accepted.
- `multiplierMinHeight` - Multiplier limit - height minimum. Virtual screen management feature. A contiguous range of values are accepted.
- `multiplierMaxWidth` - Multiplier limit - width maximum. Virtual screen management feature. A contiguous range of values are accepted.
- `multiplierMaxHeight` - Multiplier limit - height maximum. Virtual screen management feature. A contiguous range of values are accepted.
- `flipped` - Virtual screen flipping. Virtual screen management feature. Bool value (`on` or `off`) is accepted.
- `virtualScreenHiDPI` - Enable HiDPI resolutions in the resolution list of a virtual screen. Virtual screen management feature. Bool value (`on` or `off`) is accepted.
- `useResolutionList` - Use custom resolution list instead of generated resolutions based on the aspect ratio and multiplier. Virtual screen management feature. Bool value (`on` or `off`) is accepted.
- `resolutionList` - Resolution list in `WIDTHxHEIGHT,[WIDTHxHEIGHT[,…]]` format. Virtual screen management feature.
- `rotation` - Display rotation. Valid values are `0`, `90`, `180`, `270`. Works on display framebuffers with rotation support. Pro feature. Specific values must be provided. Device (display) specific feature.
- `favoriteMode` - Set display mode to the one recorded in the specified favorite slot. Valid values are `1` to `5`. Pro feature. Specific values must be provided. Device (display) specific feature.
- `saveFavoriteMode` - Records current display mode to a specified favorite slot. Valid values are `1` to `5`. Pro feature. Specific values must be provided. Device (display) specific feature.
- `colorProfileURL` - Color profile setting for a display. Specific values must be provided. Device (display) specific feature.
- `xdrPreset` - Apple Display Preset setting for a display. Specific values must be provided. Device (display) specific feature.
- `displayModeNumber` - Display mode number. Specific values must be provided. Device (display) specific feature.
- `connectionMode` - Low level connection mode. For valid mode numbers to specify with `set`, use `connectionModeList`. You can also specify a mode using the format `bpc:[8|10|12|16]+range:[limited|full]+encoding:[rgb|ycbcr]+chroma:[444|422|420]+hdrmode:[sdr|hdr10|dolby]` - if components are missing, current value is assumed, so for example specifying `bpc:8` will simply switch to 8bpc mode. Modeswitch happens only if there is a suitable mode in the compatible connection mode list. Available on Apple silicon Macs for natively connected displays. Please note that changing the connection mode is a risky operation! Specific values must be provided. Device (display) specific feature.
- `resolution` - Display/screen resolution (in WIDTHxHEIGHT) format. Specific values must be provided. Device (display) specific feature.
- `refreshRate` - Refresh rate (in Hz). Can be used in conjunction with traditional display mode selectors, like `resolution`, `hiDPI` as well. Specific values must be provided. Device (display) specific feature.
- `colorDepth` - Color depth (typically: 8 or 10 bits per channel). Specific values must be provided. Device (display) specific feature.
- `placement` - Display placement in the global coordinate space of the display layout (in `XxY` format). Uses logical pixels. Specific values must be provided. Device (display) specific feature.
- `moveTo` - Move display next to another display in the display layout using direction specifiers. A target display (relative to which the display is moved) must be specified. Specific values must be provided. No value must be specified. Device (display) specific feature. Pro feature. Available values: `topLeftCorner`, `topLeft`, `top`, `topRight`, `topRightCorner`, `leftTop`, `left`, `leftBottom`, `rightTop`, `right`, `rightBottom`, `bottomLeftCorner`, `bottomLeft`, `bottom`, `bottomRight`, `bottomRightCorner`.
- `framebufferBoolProperty` - Set a boolean framebuffer property. Use `specifier` to specify the framebuffer property name. Available on Apple silicon Macs only. Bool value (`on` or `off`) is accepted. Device (display) specific feature.
- `framebufferNumericProperty` - Set a numeric framebuffer property. Use `specifier` to specify the framebuffer property name. Available on Apple silicon Macs only. Specific values must be provided. Device (display) specific feature.
- `sendRemoteKey` - Send device remote key event if supported by the device. Use `specifier` to specify the controller if multiple controllers support virtual remotes. Specific values must be provided. Device (display) specific feature. No value must be specified.
- `sendRemoteKeyPress` - Send device remote key press event if supported by the device. Use `specifier` to specify the controller if multiple controllers support virtual remotes. Specific values must be provided. Device (display) specific feature. No value must be specified.
- `sendRemoteKeyRelease` - Send device remote key release event if supported by the device. Use `specifier` to specify the controller if multiple controllers support virtual remotes. Specific values must be provided. Device (display) specific feature. No value must be specified.
- `changeInputSource` - Switch input source on the device. Use `specifier` to specify the controller if multiple controllers support input source change. Specific values must be provided. Device (display) specific feature. No value must be specified.
- `mute` - Display mute. Works on devices with volume control (DDC volume and optionally DDC mute). Bool value (`on` or `off`) is accepted. Device (display) specific feature.
- `hardwareBacklight` - Turns the screen on or off. Works on displays with compatible DDC or smart protocol support. Bool value (`on` or `off`) is accepted. Device (display) specific feature.
- `hiDPI` - Turns HiDPI rendering on or off. Works with resolutions that have both LoDPI and HiDPI alternatives. Bool value (`on` or `off`) is accepted. Device (display) specific feature.
- `hdr` - Turns HDR mode on or off. Requires third party HDR capable display. Pro feature. Bool value (`on` or `off`) is accepted. Device (display) specific feature.
- `brightnessUpscaling` - Turns software brightness upscaling on or off. Requires XDR or HDR display. Pro feature. Bool value (`on` or `off`) is accepted. Device (display) specific feature.
- `directBrightnessUpscaling` - Turns direct brightness upscaling on or off. Requires a built-in XDR display. Pro feature. Bool value (`on` or `off`) is accepted. Device (display) specific feature.
- `connected` - Connects or disconnects a display or virtual screen. For displays, connection management capable connection and Pro is required. Bool value (`on` or `off`) is accepted. Device (display) specific feature.
- `autoBrightness` - Turns auto brightness on or off. Requires an Apple display. Bool value (`on` or `off`) is accepted. Device (display) specific feature.
- `notch` - Turns the Apple Liquid Retina Display "ears" and "notch" area on or off. Requires a compatible display and works with certain resolutions only that have notched and notchless alternatives. Pro feature. Bool value (`on` or `off`) is accepted. Device (display) specific feature.
- `main` - Sets a display as a main display (unsetting is only possible by designating another display as main) or get its main status. Bool value (`on` or `off`) is accepted. Device (display) specific feature.
- `gpuDithering` - GPU dithering. Available on Apple silicon Macs only. Bool value (`on` or `off`) is accepted. Device (display) specific feature.
- `inverted` - Invert colors using the available image adjustment controller. Bool value (`on` or `off`) is accepted. Device (display) specific feature.
- `filterMonochrome` - Software monochrome filter. Works on displays with compositor filter configured. Pro feature. Bool value (`on` or `off`) is accepted. Device (display) specific feature.
- `filterThermal` - Software thermal filter. Works on displays with compositor filter configured. Pro feature. Bool value (`on` or `off`) is accepted. Device (display) specific feature.
- `filterXRay` - Software X-Ray filter. Works on displays with compositor filter configured. Pro feature. Bool value (`on` or `off`) is accepted. Device (display) specific feature.
- `filterMedian` - Software median filter. Works on displays with compositor filter configured. Pro feature. Bool value (`on` or `off`) is accepted. Device (display) specific feature.
- `filterComic` - Software comic effect filter. Works on displays with compositor filter configured. Pro feature. Bool value (`on` or `off`) is accepted. Device (display) specific feature.
- `suspendImageAdjustments` - Suspend various software image adjustments (except for brightness) for the display. Bool value (`on` or `off`) is accepted. Device (display) specific feature.
- `mirror` - Mirror display. One or more target display must be specified. Bool value (`on` or `off`) is accepted. Device (display) specific feature.
- `stream` - Enable/disable streaming for a display or alter stream settings by providing additional parameters. Use `specifier` to specify the appropriate stream (or omit for the default stream `1`). Bool value (`on` or `off`) is accepted. Device (display) specific feature. Pro feature.
- `pip` - Enable/disable picture in picture for a specified display or alter PIP settings by providing additional parameters. Use `specifier` to specify the appropriate PIP window (or omit for the default window `1`). Must also be specified (without value) if a stream specific setting is changed. Bool value (`on` or `off`) is accepted. Device (display) specific feature. Pro feature.
- `videoFilterWindow` - Enable/disable video filter window or alter its settings by providing additional parameters. Use `specifier` to specify the appropriate video filter window (or omit for the default window `1`). Must also be specified (without value) if a stream specific setting is changed. Bool value (`on` or `off`) is accepted. Pro feature.
- `contentStreamWindow` - Enable/disable selected content streaming or alter its settings by providing additional parameters. Use `specifier` to specify the appropriate selected content stream window (or omit for the default window `1`). Source selection and configuration management are available in the app menu. Must also be specified (without value) if a stream specific setting is changed. Bool value (`on` or `off`) is accepted. Pro feature.
- `protectResolution` - Enable/disable resolution protection. Setting it to `on` protects current setting. Bool value (`on` or `off`) is accepted. Device (display) specific feature. Pro feature.
- `protectRefreshRate` - Enable/disable refresh rate protection. Setting it to `on` protects current setting. Bool value (`on` or `off`) is accepted. Device (display) specific feature. Pro feature.
- `protectHDR` - Enable/disable HDR state protection. Setting it to `on` protects current setting. Bool value (`on` or `off`) is accepted. Device (display) specific feature. Pro feature.
- `protectRotation` - Enable/disable rotation protection. Setting it to `on` protects current setting. Bool value (`on` or `off`) is accepted. Device (display) specific feature. Pro feature.
- `protectAsMain` - Enable/disable main status protection. Setting it to `on` works only if the display is main display. Bool value (`on` or `off`) is accepted. Device (display) specific feature. Pro feature.
- `protectSDRProfile` - Enable/disable SDR profile protection. Setting it to `on` protects current setting and works only if the display is in SDR mode. Bool value (`on` or `off`) is accepted. Device (display) specific feature. Pro feature.
- `protectHDRProfile` - Enable/disable HDR profile protection. Setting it to `on` protects current setting and works only if the display is in HDR mode. Bool value (`on` or `off`) is accepted. Device (display) specific feature. Pro feature.
- `protectSDRColorMode` - Enable/disable SDR color mode protection. Setting it to `on` protects current setting and works only if the display is in SDR mode. Requires Apple silicon. Bool value (`on` or `off`) is accepted. Device (display) specific feature. Pro feature.
- `protectHDRColorMode` - Enable/disable HDR color mode protection. Setting it to `on` protects current setting and works only if the display is in HDR mode. Requires Apple silicon. Bool value (`on` or `off`) is accepted. Device (display) specific feature. Pro feature.
- `protectAll` - Enable/disable all protection. Setting it to `on` turns on all protections that can be activated for a display. Bool value (`on` or `off`) is accepted. Device (display) specific feature. Pro feature.
- `hardwarePowerOff` - Turns a display off. Requires a DDC compatible external display that supports this feature. No value must be specified. Device (display) specific feature.
- `hardwareFactoryReset` - Reset factory settings for a display. Requires a DDC compatible external display that supports this feature. No value must be specified. Device (display) specific feature.
- `sendCEC` - Sends an HDMI-CEC command through DisplayPort AUX DPCD CEC tunneling where supported. Use with `perform`, for example `-sendCEC=volumeUp`. The target can be selected with `CECAddress` and defaults to `tv`. Use `volume+X` or `volume-X` to change volume by multiple steps, for example `-sendCEC=volume+5`. Use `-sendCEC=input` or `input:mac` to ask the TV to switch to this Mac's HDMI input, or `input:2` / `input:1.2` / `input:2.0.0.0` to broadcast a specific HDMI-CEC physical address. Available on Apple silicon Macs only. Device (display) specific feature. Available values: `volumeUp`, `volumeDown`, `mute`, `standby`, `wake`, `input`, `select`, `up`, `down`, `left`, `right`, `rootMenu`, `setupMenu`, `contentsMenu`, `exit`.
- `resetColorAdjustments` - Reset software image adjustments. No value must be specified. Device (display) specific feature.
- `reinitialize` - Reinitialize display connection and reload custom configuration. Works with natively connected displays on Apple silicon Macs. No value must be specified. Device (display) specific feature.
- `colorProfileReset` - Reset color profile to factory setting for a display. No value must be specified. Device (display) specific feature.
- `xdrPresetReset` - Reset Apple Display Preset to factory setting for a display. No value must be specified. Device (display) specific feature.
- `standardFramebuffer` - Set framebuffer color mapping to normal. Available on Apple silicon Macs only. No value must be specified. Device (display) specific feature.
- `invertedFramebuffer` - Set framebuffer color mapping to inverted. Available on Apple silicon Macs only. No value must be specified. Device (display) specific feature.
- `grayscaleFramebuffer` - Set framebuffer color mapping to grayscale. Available on Apple silicon Macs only. No value must be specified. Device (display) specific feature.
- `invertedGrayscaleFramebuffer` - Set framebuffer color mapping to inverted grayscale. Available on Apple silicon Macs only. No value must be specified. Device (display) specific feature.
- `customEDID` - Custom EDID binary in Base64 format. Use `set` and `get` to set and retrieve the currently configured data. Volatile custom EDID application is available on Apple silicon Macs only. Specific values must be provided. Device (display) specific feature.
- `applyCustomEDID` - Apply custom EDID. use `customEDID` to set the EDID data to be applied. Works on Apple silicon Macs only. No value must be specified. Device (display) specific feature. Pro feature.
- `applyFactoryEDID` - Restore the factory EDID. Works on Apple silicon Macs only. No value must be specified. Device (display) specific feature. Pro feature.
- `autoApplyCustomEDID` - Configures custom EDID auto-apply. Bool value (`on` or `off`) is accepted. Device (display) specific feature. Pro feature.
- `i2cEDID` - Reads the display's EDID using I2C. Device (display) specific feature.
- `osEDID` - Shows the display EDID recorded by the OS. Device (display) specific feature.
- `EDIDReport` - Gets an Extended Display Identification Data (EDID) report for the display. Use with `get`. Provides decoded display identity, timing, color, CTA extension and raw EDID information. Information retrieval feature. Device (display) specific feature.
- `rawDPCD` - Dumps raw DisplayPort Configuration Data (DPCD) bytes as a 16-byte-per-line hex dump. Use with `get`. Optional value sets the start address and size, for example `-rawDPCD=0x1000+4K`. Full zero lines are omitted unless `+0` is added, for example `-rawDPCD=+4K+0`. Available on Apple silicon Macs only. Information retrieval feature. Device (display) specific feature.
- `DPCDReport` - Gets a DisplayPort Configuration Data (DPCD) report for the display. Use with `get`. Provides decoded DPCD register information, HDMI-CEC tunneling capability information and non-zero raw DPCD blocks. Available on Apple silicon Macs only. Information retrieval feature. Device (display) specific feature.
- `CECReport` - Gets an HDMI-CEC report through DisplayPort AUX DPCD CEC tunneling where supported. Use with `get`. Probes basic device information such as power status, physical address, vendor ID and OSD name. Available on Apple silicon Macs only. Information retrieval feature. Device (display) specific feature.
- `DSCReport` - Gets a Display Stream Compression (DSC) report for the display. Use with `get`. Provides the current DSC PPS payload and decoded DSC stream fields. Available on Apple silicon Macs only. Information retrieval feature. Device (display) specific feature.
- `identifier` - Returns the specified identifier's value. Works with `tagID`, `UUID`, `displayID`, `originalName`, `name`, `productName`, `vendor`, `model`, `serial`, `alphanumericSerial`, `yearOfManufacture`, `weekOfManufacture`, `registryLocation`. Use with the `get` operation. Information retrieval feature. Device (display) specific feature.
- `identifiers` - Lists display, virtual screen and display group identifiers in a JSON structure.  Use with the `get` operation. Information retrieval feature. Device (display) specific feature.
- `xdrPresetList` - List Apple Display Presets suitable for a display. Use with the `get` operation.  Use with the `get` operation. Information retrieval feature. Device (display) specific feature.
- `displayModeList` - Lists available display modes. Use with the `get` operation. Information retrieval feature. Device (display) specific feature.
- `installedColorProfileURLs` - List installed color profiles.  Use with the `get` operation. Information retrieval feature. Not a device (display) specific feature.
- `displayInformation` - Gets the detailed display information report. Use with `get`. Provides the same text output as the Display Information export. Information retrieval feature. Device (display) specific feature.
- `appleBrightnessReport` - Gets an Apple brightness report for Apple displays. Use with `get`. Provides useful Apple display brightness data such as brightness capability, brightness state, color adaptation, HDR/EDR and high-brightness boost state when available. Information retrieval feature. Device (display) specific feature.
- `ddcCapabilities` - Explores DDC capabilities by parsing the DDC capabilities string and attempting to read supported commands. Use with `get`. Provides a brief report. Device (display) specific feature.
- `ddcCapabilitiesString` - Gets the DDC capabilities string from the display. Use with `get`. Provides the unparsed string. Device (display) specific feature.
- `preferredConnectionMode` - Shows preferred connection mode. Available on Apple silicon Macs for natively connected displays. Use with the `get` operation. Information retrieval feature. Device (display) specific feature.
- `connectionModeListAll` - Lists all available connection modes. Available on Apple silicon Macs for natively connected displays. Use with the `get` operation. Information retrieval feature. Device (display) specific feature.
- `connectionModeList` - Lists available connection modes matching current mode (in terms of resolution, refresh rate, HDR state). Available on Apple silicon Macs for natively connected displays. Use with the `get` operation. Information retrieval feature. Device (display) specific feature.
- `refreshRateList` - Lists available refresh rate and VRR state options matching current display mode (in terms of resolution, HDR state), including unexposed (NTSC) timings on Apple silicon. Use with the `get` operation. Information retrieval feature. Device (display) specific feature.
- `remoteKeyList` - List known remote key codes if supported by the device. Use `specifier` to specify the controller if multiple controllers support virtual remotes. Information retrieval feature. Device (display) specific feature.
- `inputSourceList` - List input sources if the device supports input source change. Use `specifier` to specify the controller if multiple controllers support virtual remotes. Use the `changeInputSource` command to switch to an input source. Information retrieval feature. Device (display) specific feature.
- `configuredControllerList` - Lists the configured controllers for a device. Controller names can be used with `specifier` for certain operations to specify the controller when the operation is supported by multiple controllers. Information retrieval feature. Device (display) specific feature.
- `enabled` - Enable or disable a display group. Bool value (`on` or `off`) is accepted. Display group management feature.
- `active` - Get the activation status of a display group. Bool value (`on` or `off`) is accepted. Display group management feature. Information retrieval feature.
- `activationPolicy` - Display group activation policy. Possible values: `always`, `allMembersPresent`, `anyMembersPresent`, `anyTwoMembersPresent`, `anySyncSourceWithTargetMembersPresent`. Specific values must be provided. Display group management feature.
- `synchronization` - Display group synchronization. Bool value (`on` or `off`) is accepted. Display group management feature.
- `layoutProtection` - Display group layout protection. Bool value (`on` or `off`) is accepted. Display group management feature.
- `uiScaleMatching` - Display group UI scale matching. Bool value (`on` or `off`) is accepted. Display group management feature.
- `nightShiftValue` - Specifies Night Shift value. Pro feature. A contiguous range of values are accepted. Not a device (display) specific feature.
- `nightShift` - Turns Night Shift on or off. Pro feature. Bool value (`on` or `off`) is accepted. Not a device (display) specific feature.
- `trueTone` - Turns True Tone on or off. Pro feature. Bool value (`on` or `off`) is accepted. Not a device (display) specific feature.
- `darkMode` - Turns Dark Mode on or off. Pro feature. Bool value (`on` or `off`) is accepted. Not a device (display) specific feature.
- `disableNightShiftInHDR` - Toggles the feature on or off that toggles Night Shift when an external display is put to HDR or SDR mode using the app. Pro feature. Bool value (`on` or `off`) is accepted. Not a device (display) specific feature.
- `proAvailable` - Returns whether Pro features are available or not. Use with `get` operation. Bool value (`on` or `off`) is accepted. Not a device (display) specific feature.
- `osdShowBasic` - Turns showing basic native OSD (brightness, volume) on/off (useful for third party OSD app integration). Bool value (`on` or `off`) is accepted. Not a device (display) specific feature.
- `osdShowCustom` - Turns showing custom OSD on/off (useful for third party OSD app integration). Bool value (`on` or `off`) is accepted. Not a device (display) specific feature.
- `osdIntegrationNotification` - Turns third party OSD integration app notifications on/off. Bool value (`on` or `off`) is accepted. Not a device (display) specific feature.
- `appMenu` - Show app menu. Bool value (`on` or `off`) is accepted. Not a device (display) specific feature.
- `settingsWindow` - Show Settings. Bool value (`on` or `off`) is accepted. Not a device (display) specific feature.
- `consoleLog` - Show app logs in the console. Bool value (`on` or `off`) is accepted. Not a device (display) specific feature.
- `reconfigure` - Redetect/reconfigure displays. No value must be specified. Not a device (display) specific feature.
- `disconnectAllButMain` - Disconnects all displays except the current main display. Pro feature. No value must be specified. Not a device (display) specific feature.
- `connectAllDisplays` - Connects all displays (even unlisted ones). Pro feature. No value must be specified. Not a device (display) specific feature.
- `swapIdenticalDisplays` - Swap identical displays. Pro feature. No value must be specified. Not a device (display) specific feature.
- `resetVMM7100` - Reset VMM7100 HDMI adapter if present. Available on Apple silicon Macs only. No value must be specified. Not a device (display) specific feature.
- `restartApp` - Restart app. No value must be specified. Not a device (display) specific feature.
- `sidecarList` - List Sidecar display names and UUIDs. Information retrieval feature. Not a device (display) specific feature.
- `sidecarConnected` - Connect a Sidecar display specify Sidecar display's name or UUID using `specifier` Bool value (`on` or `off`) is accepted. Not a device (display) specific feature.
- `quitApp` - Quit app. No value must be specified. Not a device (display) specific feature.
- `appMenuIcon` - Configure app menu icon by providing an SF Symbol name like `face.smiling`. Provide no value to reset default. Specific values must be provided. Not a device (display) specific feature.

### Parameters specific for various features

- `addConfiguration` - Add an additional configuration. Configuration ID needs to be specified, otherwise the first available slot will be used as ID. Used by the following: `stream`, `pip`, `videoFilterWindow`. No value must be specified. Pro feature.
- `removeConfiguration` - Remove a configuration. Configuration ID needs to be specified. Used by the following: `stream`, `pip`, `videoFilterWindow`. No value must be specified. Pro feature.
- `freeAspect` - Free aspect ratio. Used by the following: `stream`, `pip`, `contentStreamWindow`. Bool value (`on` or `off`) is accepted. Pro feature.
- `integerScaling` - Integer scaling. Used by the following: `stream`, `pip`, `contentStreamWindow`. Bool value (`on` or `off`) is accepted. Pro feature.
- `directPixelMapping` - Direct (1:1) pixel mapping. Used by the following: `stream`. Bool value (`on` or `off`) is accepted. Pro feature.
- `rotateBy` - Rotate image. Valid values are `0`, `90`, `180`, `270`. Used by the following: `stream`, `pip`, `contentStreamWindow`. Specific values must be provided. Pro feature.
- `flipHorizontal` - Flip horizontally. Used by the following: `stream`, `pip`, `contentStreamWindow`. Bool value (`on` or `off`) is accepted. Pro feature.
- `flipVertical` - Flip vertically. Used by the following: `stream`, `pip`, `contentStreamWindow`. Bool value (`on` or `off`) is accepted. Pro feature.
- `horizontalLocation` - Horizontal alignment. Used by the following: `stream`, `contentStreamWindow`. Specific values must be provided. Pro feature. Available values: `left`, `center`, `right`.
- `verticalLocation` - Vertical alignment. Used by the following: `stream`, `contentStreamWindow`. Specific values must be provided. Pro feature. Available values: `top`, `center`, `bottom`.
- `cursorShown` - Show mouse cursor. Used by the following: `stream`, `pip`, `contentStreamWindow`. Bool value (`on` or `off`) is accepted. Pro feature.
- `streamUnderscan` - Stream underscan. Used by the following: `stream`. A contiguous range of values are accepted. Pro feature.
- `zoom` - Zoom level. Used by the following: `stream`, `contentStreamWindow`. A contiguous range of values are accepted. Pro feature.
- `videoFilters` - Enable/disable built-in video filter processing. Use `videoFilter` to adjust an individual filter. Used by the following: `stream`, `pip`, `contentStreamWindow`. Bool value (`on` or `off`) is accepted. Pro feature.
- `videoFilter` - Select video adjustments using stable, case-insensitive names. Specify exactly one output type and use `specifier` for its configuration ID (default `1`). Use `set` with `value` (or a value on the output parameter, such as `-pip=0.2`) to adjust, `get` to read, or `toggle` for boolean filters. For a batch, use `-videoFilter="brightness=0.2,invert=on"`, `-videoFilter -value="brightness=0.2,invert=on"`, or `-pip="brightness=0.2,invert=on" -videoFilter`. Inline assignments cannot accompany a separate main value. Every set entry requires a value; get and toggle accept comma-separated names and return query results in that order. Duplicate filters are rejected and the entire batch is validated before applying. Numeric values use the app slider ranges (hue in radians, temperature in kelvin); `min` and `max` query or rescale these ranges and `offset` applies relative numeric changes to a numeric-only batch. Percentages are divided by 100 (`20%` equals `0.2`); a sign alone does not imply an offset. Use `custom:<name>` to enable, disable, or query an existing custom filter. `photoEffect` accepts none, noir, chrome, instant, fade, transfer, process; `blendMode` accepts none, multiply, screen, overlay, softLight, hardLight, difference, exclusion, color, hue, saturation, luminosity. Their enable switches are `photoEffectEnabled` and `blendModeEnabled`. Other output settings can be changed in the same command; built-in adjustments do not enable `videoFilters` or start/stop the output. Existing `filter...` controller commands are unaffected. Example: `set -pip -specifier=2 -videoFilter=brightness -value=0.2`. Used by the following: `stream`, `pip`, `videoFilterWindow`, `contentStreamWindow`. Specific values must be provided. Pro feature. Available values: `blendMode`, `blendModeEnabled`, `blendStrength`, `bloomIntensity`, `brightness`, `cmykHalftone`, `colorPosterize`, `comic`, `contrast`, `crystallizeRadius`, `dotScreen`, `edgeWorkRadius`, `edges`, `exposure`, `gamma`, `gaussianBlur`, `gloomIntensity`, `hatchedScreen`, `hexagonalPixellate`, `highlight`, `hue`, `invert`, `lineScreen`, `median`, `monochrome`, `motionBlur`, `noiseReduction`, `photoEffect`, `photoEffectEnabled`, `pixellateScale`, `pointillize`, `saturation`, `sepia`, `shadow`, `sharpenLuminance`, `temperature`, `thermal`, `unsharpMask`, `vibrance`, `vignette`, `xRay`, `custom:<name>`.
- `renderHDR` - HDR rendering for video filters. Used by the following: `stream`, `pip`, `contentStreamWindow`. Bool value (`on` or `off`) is accepted. Pro feature.
- `alpha` - Stream window alpha (transparency, percentage value expected). Used by the following: `stream`, `pip`, `videoFilterWindow`, `contentStreamWindow`. A contiguous range of values are accepted. Pro feature.
- `fpsTarget` - Target frame rate for stream capture. Use `0` for unlimited or an integer value from `1` to `200` frames per second. Used by the following: `stream`, `pip`, `videoFilterWindow`, `contentStreamWindow`. A contiguous range of values are accepted. Pro feature.
- `partial` - Crop image. Used by the following: `stream`, `pip`. Bool value (`on` or `off`) is accepted. Pro feature.
- `partialOriginX` - Crop window origin X (percentage value, relative to the display size). Used by the following: `stream`, `pip`. A contiguous range of values are accepted. Pro feature.
- `partialOriginY` - Crop window origin Y (percentage value, relative to the display size). Used by the following: `stream`, `pip`. A contiguous range of values are accepted. Pro feature.
- `partialWidth` - Crop window width (percentage value, relative to the display size). Used by the following: `stream`, `pip`. A contiguous range of values are accepted. Pro feature.
- `partialHeight` - Crop window height (percentage value, relative to the display size). Used by the following: `stream`, `pip`. A contiguous range of values are accepted. Pro feature.
- `resume` - Resume stream on connect. Used by the following: `stream`. Bool value (`on` or `off`) is accepted. Pro feature.
- `priority` - Window priority. Used by the following: `pip`, `videoFilterWindow`, `contentStreamWindow`. Specific values must be provided. Pro feature. Available values: `normal`, `topmost`, `absolute`, `absoluteLockScreen`.
- `unmovable` - Lock window position. Used by the following: `pip`, `videoFilterWindow`, `contentStreamWindow`. Bool value (`on` or `off`) is accepted. Pro feature.
- `clickthrough` - Mouse click-through window. Used by the following: `pip`, `videoFilterWindow`, `contentStreamWindow`. Bool value (`on` or `off`) is accepted. Pro feature.
- `showTitlebar` - Show window titlebar. Used by the following: `pip`, `videoFilterWindow`, `contentStreamWindow`. Bool value (`on` or `off`) is accepted. Pro feature.
- `showShadow` - Show window shadow. Used by the following: `pip`, `videoFilterWindow`, `contentStreamWindow`. Bool value (`on` or `off`) is accepted. Pro feature.
- `excludePipWindow` - Exclude PIP window. Used by the following: `pip`. Bool value (`on` or `off`) is accepted. Pro feature.
- `magnification` - Magnification. Used by the following: `pip`, `contentStreamWindow`. A contiguous range of values are accepted. Pro feature.
- `autoStart` - Start automatically. Used by the following: `pip`, `videoFilterWindow`, `contentStreamWindow`. Bool value (`on` or `off`) is accepted. Pro feature.
- `originX` - Window origin X (percentage value, relative to the target display size). Used by the following: `pip`, `videoFilterWindow`. A contiguous range of values are accepted. Pro feature.
- `originY` - Window origin Y (percentage value, relative to the target display size, zero is the bottom of the screen). Used by the following: `pip`, `videoFilterWindow`. A contiguous range of values are accepted. Pro feature.
- `width` - Window width (percentage value, relative to the target display size). Used by the following: `pip`, `videoFilterWindow`. A contiguous range of values are accepted. Pro feature.
- `height` - Window height (percentage value, relative to the target display size). Used by the following: `pip`, `videoFilterWindow`. A contiguous range of values are accepted. Pro feature.
- `vcp` - Specifies the DDC coontrol code (VCP - Virtual Control Panel) that is being accessed when sending a DDC command. Use VCP name, decimal or a hexadecimal number (supplied with `0x` prefix). Used by the following: `ddc`, `ddcAlt`. Specific values must be provided. Available values: `unknown`, `horizontalFrequency`, `verticalFrequency`, `sourceColorCoding`, `displayUsageTime`, `displayControllerId`, `displayFirmwareLevel`, `osdLanguage`, `powerMode`, `imageMode`, `vcpVersion`, `horizontalPosition`, `horizontalSize`, `horizontalPincushion`, `horizontalPincushionBalance`, `horizontalConvergenceRB`, `horizontalConvergenceMG`, `horizontalLinearity`, `horizontalLinearityBalance`, `verticalPosition`, `verticalSize`, `verticalPincushion`, `verticalPincushionBalance`, `verticalConvergenceRB`, `verticalConvergenceMG`, `verticalLinearity`, `verticalLinearityBalance`, `horizontalParallelogram`, `verticalParallelogram`, `horizontalKeystone`, `verticalKeystone`, `rotation`, `topCornerFlare`, `topCornerHook`, `bottomCornerFlare`, `bottomCornerHook`, `horizontalMirror`, `verticalMirror`, `displayScaling`, `windowPositionTopLeftX`, `windowPositionTopLeftY`, `windowPositionBottomRightX`, `windowPositionBottomRightY`, `scanMode`, `degauss`, `newControlValue`, `softControls`, `activeControl`, `performancePreservation`, `inputSelect`, `inputSelectAlt`, `ambientLightSensor`, `remoteProcedureCall`, `displayIdentificationOnDataOperation`, `tvChannelUpDown`, `flatPanelSubPixelLayout`, `displayTechnologyType`, `displayDescriptorLength`, `transmitDisplayDescriptor`, `enableDisplayOfDisplayDescriptor`, `applicationEnableKey`, `displayEnableKey`, `statusIndicator`, `auxiliaryDisplaySize`, `auxiliaryDisplayData`, `outputSelect`, `assetTag`, `auxiliaryPowerOutput`, `scratchPad`, `audioSpeakerVolume`, `speakerSelect`, `audioMicrophoneVolume`, `audioJackConnectionStatus`, `audioMuteScreenBlank`, `audioTreble`, `audioBass`, `audioBalanceLR`, `audioProcessorMode`, `osd`, `sixAxisHueControlBlue`, `sixAxisHueControlCyan`, `sixAxisHueControlGreen`, `sixAxisHueControlMagenta`, `sixAxisHueControlRed`, `sixAxisHueControlYellow`, `sixAxisSaturationControlBlue`, `sixAxisSaturationControlCyan`, `sixAxisSaturationControlGreen`, `sixAxisSaturationControlMagenta`, `sixAxisSaturationControlRed`, `sixAxisSaturationControlYellow`, `adjustZoom`, `autoColorSetup`, `autoSetup`, `autoSetupOnOff`, `backlightControlLegacy`, `backlightLevelWhite`, `backlightLevelRed`, `backlightLevelGreen`, `backlightLevelBlue`, `blockLutOperation`, `clock`, `clockPhase`, `colorSaturation`, `colorTemperatureIncrement`, `colorTemperatureRequest`, `contrast`, `displayApplication`, `fleshToneEnhancement`, `focus`, `gamma`, `grayScaleExpansion`, `horizontalMoire`, `hue`, `luminance`, `lutSize`, `screenOrientation`, `selectColorPreset`, `sharpness`, `singlePointLutOperation`, `stereoVideoMode`, `tvBlackLevel`, `tvContrast`, `tvSharpness`, `userColorVisionCompensation`, `velocityScanModulation`, `verticalMoire`, `videoBlackLevelBlue`, `videoBlackLevelGreen`, `videoBlackLevelRed`, `videoGainBlue`, `videoGainGreen`, `videoGainRed`, `windowBackground`, `windowControlOnOff`, `windowSelect`, `windowSize`, `windowTransparency`, `restoreFactoryDefaults`, `restoreFactoryLuminanceContrastDefaults`, `restoreFactoryGeometryDefaults`, `restoreFactoryColorDefaults`, `restoreFactoryTvDefaults`, `settings`, `blackStabilizer`, `colorPresetC`, `powerControl`, `topLeftScreenPurity`, `topRightScreenPurity`, `bottomLeftScreenPurity`, `bottomRightScreenPurity`.
- `CECAddress` - Specifies the HDMI-CEC logical destination address for `sendCEC`. Use a number from 0 to 15 or a descriptive name. Defaults to `tv`. Used by the following: `sendCEC`. Specific values must be provided. Available values: `tv (0)`, `recording1 (1)`, `recording2 (2)`, `tuner1 (3)`, `playback1 (4)`, `audioSystem (5)`, `tuner2 (6)`, `tuner3 (7)`, `playback2 (8)`, `recording3 (9)`, `tuner4 (10)`, `playback3 (11)`, `reserved1 (12)`, `reserved2 (13)`, `freeUse (14)`, `broadcast (15)`.
- `specifier` - Specifies additional information for a feature. Used by the following: `framebufferBoolProperty`, `framebufferNumericProperty`, `sidecarConnected`. Specific values must be provided.
- `targetTagID` - Identify a target device via the display's tagID which is a BetterDisplay provided unique numeric ID specific to this app installation. Used by the following: `moveTo`, `mirror`, `stream`, `pip`, `videoFilterWindow`.
- `targetUUID` - Identify a target device via the display's UUID assigned by this macOS installation. Used by the following: `moveTo`, `mirror`, `stream`, `pip`, `videoFilterWindow`.
- `targetDisplayID` - Identify a target device using the displayID issued by macOS. This ID might change from time-to-time. Used by the following: `moveTo`, `mirror`, `stream`, `pip`, `videoFilterWindow`.
- `targetName` (or `targetN`) - Identify a target device using its displayed name in BetterDisplay. Used by the following: `moveTo`, `mirror`, `stream`, `pip`, `videoFilterWindow`.
- `targetNameLike` - Identify a target  using a part of its displayed name in BetterDisplay (case insensitive). Used by the following: `moveTo`, `mirror`, `stream`, `pip`, `videoFilterWindow`.
- `targetOriginalName` - Identify a target device using its name in BetterDisplay. Used by the following: `moveTo`, `mirror`, `stream`, `pip`, `videoFilterWindow`.
- `targetOriginalNameLike` - Identify a target device using a part of its name in BetterDisplay (case insensitive). Used by the following: `moveTo`, `mirror`, `stream`, `pip`, `videoFilterWindow`.
- `targetSelf` - Can be used to initiate the self-stream with video filters feature for streams. Used by the following: `stream`.













<!-- *** ------------------------- END OF GENERATED BETTERDISPLAY CLI HELP TEXT -->

## Direct DDC access via CLI (and comparison with m1ddc)

This can serve as an alternative for [m1ddc](https://github.com/waydabber/m1ddc) (with support for all connections, even ones that are not supported by m1ddc). Unlike m1ddc, DDC CLI access requires a running BetterDisplay process. Various examples:

Setting brightness directly:

`curl http://localhost:55777/set\?namelike=gp27\&feature=ddc\&vcp=luminance\&value=50`

The same with different style (using CLI style and hexadecimal numbers for VCP code and value)

`./BetterDisplay set -namelike=gp27 -feature=ddc -vcp=0x10 -value=0x32`

Set a brightness value and then get the current, min (always 0) and max values:

`curl http://localhost:55777/set/get\?namelike=16p-l\&feature=ddc\&vcp=luminance\&value=30\&min\&max`

Get the current value and max values for brightness:

`./BetterDisplay get -namelike=gp27 -feature=ddc -vcp=luminance -value -max`

## CLI examples

Interacting with custom controls (`set`, `get`, `feed`, `toggle`, `perform`):

- https://github.com/waydabber/BetterDisplay/issues/4136#issuecomment-2727561119

Here are some discussions and comments that contain examples on how to use various CLI commands:

- https://github.com/waydabber/BetterDisplay/issues/2420#issuecomment-1905697289
- https://github.com/waydabber/BetterDisplay/discussions/2570?converting=1#discussioncomment-8256300

Changing display modes:

- https://github.com/waydabber/BetterDisplay/issues/2646#issuecomment-1946631590

Color profiles and XDR presets:

- https://github.com/waydabber/BetterDisplay/issues/2633#issuecomment-1939349170
- https://github.com/waydabber/BetterDisplay/issues/2634#issuecomment-1939526260

Managing virtual screens:

- https://github.com/waydabber/BetterDisplay/issues/2521#issuecomment-1928114756

Moving a display relative to an other display using `-moveTo` (note you can use `-placement` for coordinates) and configure mirroring:

- https://github.com/waydabber/BetterDisplay/issues/2669#issuecomment-1953082107
- https://github.com/waydabber/BetterDisplay/issues/2666#issuecomment-1953187609

Configuring display protection settings:

- https://github.com/waydabber/BetterDisplay/issues/2670#issuecomment-1954846564

Configuring PIP and streaming:

- https://github.com/waydabber/BetterDisplay/issues/2668#issuecomment-1961223199
- https://github.com/waydabber/BetterDisplay/issues/2667#issuecomment-1962436317
- https://github.com/waydabber/BetterDisplay/issues/4055#issuecomment-2662942505

Configuring streaming video filters:

- https://github.com/waydabber/BetterDisplay/issues/5820

EDID operations:

- https://github.com/waydabber/BetterDisplay/issues/3107#issuecomment-2185116769

Configuring connection color modes (on Apple Silicon):

- https://github.com/waydabber/BetterDisplay/issues/3229#issuecomment-2254253307

Managing display groups:

- https://github.com/waydabber/BetterDisplay/issues/4383#issuecomment-2913084514

Managing Sidecar:

- https://github.com/waydabber/BetterDisplay/issues/2784#issuecomment-2013682755

## CLI access by installing `betterdisplaycli`

Traditional CLI operations can be accessed by using the app binary embedded in the Application Bundle. If the app is installed under `/Applications`, you can an absolute path whenever you are using CLI commands. For example this will print the help:

`/Applications/BetterDisplay.app/Contents/MacOS/BetterDisplay help`

To simplify CLI access, you can install `betterdisplaycli`. With this installed, you can simplify CLI access:

`betterdisplaycli help`

The tool can be installed in the following ways:

- Automatically using Homebrew: `brew install waydabber/betterdisplay/betterdisplaycli`
- Manually from this repo: https://github.com/waydabber/betterdisplaycli

## DistributedNotificationCenter based integration with third party apps

BetterDisplay can be integrated to third party apps using macOS notification dispatch system.

### Sending requests to BetterDisplay

The following Swift struct defines the JSON data structure that a notification sent to BetterDisplay must conform:

```swift
  struct IntegrationNotificationRequestData: Codable {
    var uuid: String?
    var commands: [String] = []
    var parameters: [String: String?] = [:]
  }
```

#### Fields

- `uuid` - a string (recommended: `UUID().uuidString` but can be anything or empty) - serves to match the returning response notification to the request notification.
- `commands` - list of commands (see CLI help for available commands)
- `parameters` - list of parameters and their (optional) values (see CLI help for available parameters)

The notification about the request must be sent with the following notification name:

`pro.betterdisplay.BetterDisplay.request`

#### Example code

The following example code demonstrates how to ask BetterDisplay to set the brightness of all connected displays to 80% (0.8):

```swift
let integrationNotificationRequestData = IntegrationNotificationRequestData(uuid: UUID().uuidString, commands: ["set"], parameters: ["brightness": "0.8"])
do {
 let encodedIntegrationNotificationRequestData = try JSONEncoder().encode(integrationNotificationRequestData)
 if let encodedIntegrationNotificationRequestDataString = String(data: encodedIntegrationNotificationRequestData, encoding: .utf8) {
  DistributedNotificationCenter.default().postNotificationName("pro.betterdisplay.BetterDisplay.request", object: encodedIntegrationNotificationRequestDataString, userInfo: nil, deliverImmediately: true)
 }
} catch {}
```

### Receiving responses from BetterDisplay

The following Swift struct defines the JSON data structure that BetterDisplay will return as a response:

```swift
  struct IntegrationNotificationResponseData: Codable {
    var uuid: String?
    var result: Bool?
    var payload: String?
  }
```

#### Fields

- `uuid` - request identifier.
- `result` - true or false depending on whether the operation was successful or not.
- `payload` - returned results (if makes sense for the operation and in a format that makes sense for the operation).

All fields are optional.

BetterDisplay sends the response with the following notification name:

`pro.betterdisplay.BetterDisplay.response`

### Legacy DNC prefix compatibility

Please note that app versions prior to v4.2.1 used `com.betterdisplay.BetterDisplay` as DNC prefix. Versions after v4.2.2 prefer `pro.betterdisplay.BetterDisplay` but can still receive commands using the old prefix and send OSD notifications using the old prefix.

### App launch and shutdown DNC notifications

Starting from app version v4.2.1, the app sends the following DNC notifications on startup and quit:

- on startup: `pro.betterdisplay.BetterDisplay.launched`
- on (orderly) quit: `pro.betterdisplay.BetterDisplay.terminated`

No notification is be sent in case of an unexpected quit. The contents of the notifications are irrelevant and not-defined. Launch notification is only sent if integration is enabled (this is the default). The launch notification is sent only after completing the app completes initial self- and device configuration and the app is ready for normal operation.

(note: there are no legacy prefix `com.betterdisplay…` equivalents for these notifications).

### Example `betterdisplaycli` code

Check out `betterdisplaycli` which serves as a simple CLI tool for BetterDisplay and its code also demonstrates how to integrate your app using notification dispatch:

https://github.com/waydabber/betterdisplaycli

## OSD notification dispatch integration using DNC

BetterDisplay can send notifications to third party applications that can then use this information to present an alternate OSD GUI for the app. Such a feature is implemented in [MediaMate](https://wouter01.github.io/MediaMate/), [DynamicLakePro](https://www.dynamiclake.com) from version 3.0 and newer.

The feature must be enabled under Settings > Application > Integration to work:

<div align="center">
<img width="700" alt="Screenshot 2024-01-08 at 17 12 23" src="https://github.com/waydabber/BetterDisplay/assets/37590873/8c71a57b-932b-4b44-b8da-514e03b62687">
</div>

### Information for developers

The notification contains a json text data which can be decoded to this:

```swift
  struct OsdNotification: Codable {
    var displayID: Int? = nil // Which display should show the OSD
    var systemIconID: Int? = nil // 1 - brightness, 3 - volume, 4 - mute, 0 - no icon
    var customSymbol: String? = nil // SF Symbol name if a custom icon is used
    var text: String? = nil // Text if additional text is displayed in the OSD HUD by the app
    var lock: Bool? = nil // Shows lock icon as well
    var controlTarget: String? = nil // Further description of the type of control the OSD is displayed for
    var value: Double? = nil // OSD value (scale: 0-max value)
    var maxValue: Double? = nil // max value
    var symbolFadeAfter: Int? = nil // If the symbol is a secondary symbol, it should be faded after this time elapsed - in milliseconds
    var symbolSizeMultiplier: Double? = nil // Symbol size adjustment (compared to normal size)
    var textFadeAfter: Int? = nil // Text should be faded after this time elapsed - in milliseconds
  }
```

All values are optional. If both system Icon and customSymbol are added, then the custom Symbol is a secondary symbol.

If the receiving app does not handle all aspects of the data (FadeAfter, text value etc), that's still fine.

ControlTarget can have the following values as of now. This info helps the presentation app to further customize the appearance of the OSD on the screen.

```swift
    case combinedBrightness
    case hardwareBrightness
    case softwareBrightness

    case volume
    case mute

    case hardwareContrast
    case redHardwareBlackLevel
    case greenHardwareBlackLevel
    case blueHardwareBlackLevel
    case redHardwareGain
    case greenHardwareGain
    case blueHardwareGain

    case gain
    case gamma
    case rGamma
    case gGamma
    case bGamma
    case temperature
    case contrast

    case blueLight
    case underscan
```

Getting the notification is simple. Just add somewhere an observer:

```swift
  DistributedNotificationCenter.default.addObserver(self, selector: #selector(osdNotificationBetterDisplay), name: .init("pro.betterdisplay.BetterDisplay.osd"), object: nil)

  @objc func integrationOsdNotification(notification: NSNotification) {
    guard let notificationString = notification.object as? String else {
      return
    }
    do {
      let osdNotification = try JSONDecoder().decode(OsdNotification.self, from: Data(notificationString.utf8))
      // Do something with the osdNotification
    } catch {}
  }
```

Some additional considerations: https://github.com/waydabber/BetterDisplay/issues/2532#issuecomment-1921127320

## App Intents support (macOS Shortcuts)

The app supports the macOS Shortcuts apps via the App Intents framework as well. Please note that not all operations are available as App Intents - for advanced users it is recommended to use CLI from the Shortcuts app.

## Some additional unexposed app settings reachable via terminal commands

`defaults write pro.betterdisplay.BetterDisplay pipShowResizePercent NO`

Hide PIP window resize percentage information - https://github.com/waydabber/BetterDisplay/issues/3870

`defaults write pro.betterdisplay.BetterDisplay pipAutoWarp YES`

Let the app activate with all valid licenses

`defaults write pro.betterdisplay.BetterDisplay disallowActivationWithOutdatedLicense NO`

Enable PIP mouse cursor auto-warp - https://github.com/waydabber/BetterDisplay/issues/3569

`defaults write pro.betterdisplay.BetterDisplay screenStreamAutoWarp YES`

Enable screen stream mouse cursor auto-warp - https://github.com/waydabber/BetterDisplay/issues/3569

`defaults write pro.betterdisplay.BetterDisplay screenStreamMouseHalo NO`

Disable the mouse halo (dashed circle) on screen stream targets - https://github.com/waydabber/BetterDisplay/issues/3912

`defaults write pro.betterdisplay.BetterDisplay sliderRevealAnimation YES`

Animate app menu sliders when they appear - https://github.com/waydabber/BetterDisplay/issues/4761

`defaults write pro.betterdisplay.BetterDisplay disablePreventSystemSleep YES`

Disable system sleep prevention on EDID operations.