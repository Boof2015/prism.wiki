# DAW Plugins

Prism includes one analyzer plugin for each of its eight audio scopes, plus Prism Bridge for sending a selected track or bus to the desktop rack. Insert one on a DAW track, bus, or master channel to inspect that signal with the same visual language as the desktop rack.

The plugins pass audio through untouched. Analyzer plugins display their own scope; Bridge supplies the desktop app so you can use a complete rack. See [Prism Bridge](Prism-Bridge) for that workflow.

## Included plugins

- **Prism Spectrum**
- **Prism Oscilloscope**
- **Prism Vectorscope**
- **Prism Waterfall**
- **Prism Spectrogram**
- **Prism VU Meter**
- **Prism Loudness Meter**
- **Prism Waveform**

The additional **Prism Bridge** plugin brings the total to nine products per supported format. VST3 and CLAP are available on Windows, macOS, and Linux. Audio Unit (AU) is available on macOS.

Existing VST3/AU versions have been tested with Ableton Live, FL Studio, and Reaper. CLAP requires a host that supports CLAP; these host names are not a claim that every format and new feature has been tested in each one.

For each analyzer's controls and interpretation, see [Spectrum and Spectrogram](Spectrum-and-Spectrogram), [Oscilloscope and Waveform](Oscilloscope-and-Waveform), [Vectorscope](Vectorscope), [Waterfall](Waterfall), and [Level and Loudness Meters](Level-and-Loudness-Meters).

## Installing

The full Prism installer packages install the plugins alongside the desktop application.

### macOS

The PKG installs VST3, AU, and CLAP into their standard system plugin folders. Close and reopen the DAW, then rescan if needed.

Typical locations are:

```text
/Library/Audio/Plug-Ins/Components
/Library/Audio/Plug-Ins/VST3
/Library/Audio/Plug-Ins/CLAP
```

For a ZIP installation, copy the complete plugin bundles from `Prism.app/Contents/Resources/plugins/{VST3,AU,CLAP}` to the corresponding VST3, Components, or CLAP folder. User-local installations can use the matching folders in `~/Library/Audio/Plug-Ins`. Close the DAW before replacing installed plugins.

### Windows

The normal installer offers separate VST3 and CLAP checkboxes, both selected by default. Leave the formats supported by your DAW selected. The usual system locations are:

```text
C:\Program Files\Common Files\VST3
C:\Program Files\Common Files\CLAP
```

A portable Prism executable does not provide the installer's plugin placement. If manually installing a build, many hosts also accept:

```text
%LOCALAPPDATA%\Programs\Common\VST3
%LOCALAPPDATA%\Programs\Common\CLAP
```

For an extracted archive that contains plugins, use its `resources/plugins/VST3` and `resources/plugins/CLAP` contents. A standalone portable executable is not a substitute for the installer's format installation choices.

### Linux

DEB and RPM packages install all nine products in each format under:

```text
/usr/lib/vst3
/usr/lib/clap
```

The `tar.gz` release includes two installation helpers. From the extracted package, run the helper for each format you need:

```sh
sh resources/plugins/install-vst3.sh
sh resources/plugins/install-clap.sh
```

They install to `$HOME/.vst3` and `$HOME/.clap` by default. Add `--system` for `/usr/lib/vst3` and `/usr/lib/clap`, or `--dest PATH` for a custom destination. AppImage is desktop-only and does not contain installable plugins.

Add the chosen format directory to the DAW's scan paths if it is not scanned automatically. Copy complete VST3 bundles; Linux CLAP products are individual `.clap` files.

## Using a plugin

1. Insert the relevant `Prism …` plugin on the track or bus you want to inspect.
2. Start DAW playback or input monitoring.
3. Resize the plugin window to give the scope an appropriate shape.
4. Select the gear button to reveal settings.
5. Configure the scope using the matching desktop controls.

Opening settings adds room for the controls without shrinking the existing analyzer viewport. Close the settings area when a compact meter is preferable.

Spectrum's settings have **General** and **Reference** tabs. Use [Spectrum Reference Tracks](Spectrum-Reference-Tracks) to load a comparison and save its analyzed curve with the plugin instance.

## Settings and theme precedence

Each analyzer plugin instance stores its settings in the DAW project. Bridge's separate naming and selection behavior is described in [Prism Bridge](Prism-Bridge#trim-capture-and-saved-settings).

When an instance has a saved per-instance value, that value wins. Otherwise it begins with the corresponding setting from the active Prism desktop profile, then falls back to the built-in default when no usable profile value exists.

```text
per-instance override → active desktop profile → built-in default
```

The theme is different: plugin windows always follow the theme currently selected in the Prism desktop app. Theme selection is not frozen into individual instances.

This means reopening an old project restores its analyzer configuration while allowing the whole Prism interface to adopt a newer theme.

## Desktop capture versus plugin audio

The desktop application analyzes its selected output, input device, or Bridge. An individual analyzer plugin analyzes only the signal routed through its DAW insert.

- Changing desktop **Audio Source** does not change plugin input.
- Desktop **Input Trim** does not change plugin input.
- Rolling Capture records the desktop source. To record a DAW track through it, insert **Prism Bridge** and select that instance in the desktop app; an individual analyzer plugin does not send its audio to the desktop.
- Bypassing, muting, freezing, or changing routing in the DAW can change whether the plugin receives frames according to host behavior.

## Rescanning and missing plugins

If a DAW cannot find the plugins:

1. Confirm the package type installed plugins; AppImage and portable packages may not.
2. Confirm the expected analyzer and Bridge products exist in a path the DAW scans.
3. Add that path in the DAW's plugin preferences if necessary.
4. Run a full rescan and restart the host.
5. Confirm the DAW supports and scans the installed format: VST3 or CLAP, or AU on macOS.
6. Close the DAW before replacing plugins, and ensure the package matches the host platform and architecture.

Copy complete `.vst3`, `.component`, and macOS `.clap` bundles, not individual files from inside them. Windows and Linux CLAP products are individual `.clap` files.

## Blank or unavailable interface

On Windows, analyzer plugin interfaces require the Microsoft Edge WebView2 Runtime. Modern Windows 10 and 11 installations usually already have it. If Prism displays a WebView2-specific fallback message, install or repair the Evergreen WebView2 Runtime, then restart the DAW.

On Linux, analyzer editors need WebKitGTK 4.1, or a compatible 4.0 fallback, in the environment running the DAW. For a Flatpak DAW this dependency must be inside its runtime; installing it only on the host does not satisfy that requirement. Successful scanning does not prove the editor can open. A blank editor can also involve the display session or graphics environment.

Bridge uses a native nameplate and does not require WebView2 or WebKitGTK. If Bridge is available but waiting for Prism, use its [connection checks](Prism-Bridge#if-bridge-is-missing-or-silent) rather than reinstalling a browser runtime.

## Performance

Large FFTs, high-detail Spectrogram modes, and many open plugin editors increase analysis and drawing work. Closing a plugin editor can reduce graphical work while leaving the inserted pass-through analyzer instance in the project.

If playback is stable but plugin animation is slow, reduce expensive display settings or close unused editors. If playback itself becomes unstable, check the DAW's buffer, project load, and routing before assuming the visual frame rate is the cause.
