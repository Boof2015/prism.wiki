# Audio Sources and Capture

Prism analyzes a system output, an input device, or a selected DAW track/bus through Prism Bridge. It never inserts itself into the system's playback path, so changing a scope or display setting cannot change what you hear. **Trim** changes the level sent into Prism's analyzers and rolling recorder only.

Open **Settings** and find **Audio > Source** to choose a source and read its status.

## Output and input sources

The source menu is divided into three groups:

| Group | What Prism analyzes | Typical uses |
| --- | --- | --- |
| **Output Devices** | The mix being sent to a system output | Music, videos, games, streams, mix references |
| **Input Devices** | A microphone, interface input, or line input | Live instruments, microphones, hardware returns, room measurements |
| **DAW Bridges** | One selected mono/stereo DAW track or bus | A desktop rack following an insert, with host timing and rolling capture |

**Default Input** follows the operating system's current default input. A named input remains selected until it disappears or you choose another source.

Prism starts capture automatically when the app opens and remembers the selected capture mode and device. Changing the operating-system default output may update the **Default** entry while a specifically selected output remains selected.

If native system-output capture is unavailable or cannot start, Prism automatically falls back to **Default Input** and shows an informational notice explaining why. Check the selected source before analyzing or enabling rolling capture: on a computer with a built-in microphone, the fallback can be live room audio rather than system playback. **Dismiss** clears the notice but keeps the fallback source; reselect an output and use **Retry** after correcting the original problem.

For DAW audio, insert [Prism Bridge](Prism-Bridge) in the host and select it under **DAW Bridges**. If that instance disconnects, Prism waits for it; the system-to-input fallback described above does not apply to Bridge.

## Reading capture status

| Status | Meaning |
| --- | --- |
| **Connecting** | Prism is opening the selected source or changing devices. |
| **Waiting** | The selected Bridge is not currently available. Restore it or choose a different source. |
| **Capturing** | Audio frames are reaching Prism. Silence can still produce a flat display. |
| **Idle** | Capture is stopped. It can be started again from the tray menu. |
| **Error** | The source could not be opened or stopped producing valid data. Read the message shown below the source. |

When a message appears:

- **Retry** attempts the same source again.
- **Use Default** switches away from a non-default source and retries the platform default.
- **Dismiss** clears an informational notice; it does not change the selected device.

The tray menu also shows the active source and can switch sources or start and stop capture without opening the main window.

## Channel Routing

The **Channel Routing** matrix appears in **Settings > Audio** for supported system-output and input-device sources on Windows, macOS, and Linux. It lists the channels exposed by the selected device's operating-system configuration.

Each row selects one source channel:

- **L** chooses what feeds Prism's left analysis channel.
- **R** chooses what feeds its right analysis channel.
- Selecting the same source in both rows lets you inspect one channel on both sides.

For example, to inspect interface inputs 3 and 4, select `3` in L and `4` in R. This chooses a pair for Prism; it does not mix every interface channel together or analyze all channels independently. The selected stream feeds the scopes and rolling recorder.

Cells fill according to incoming signal strength on every exposed channel, even those you have not selected. This activity is measured before routing and input trim. If the cells move but the scopes do not, check the selected L/R cells and Trim. Hover a cell to see its source label.

Routes can change during capture without reopening the device. Prism remembers routes separately for each output and input source, outside desktop profiles. Defaults are channels 1 and 2 for a multichannel source, or channel 1 for both sides of a mono source. If a changed device layout invalidates a saved route, Prism returns to the default pair.

The matrix cannot reveal channels that the OS or driver does not expose. On Windows it uses the shared WASAPI device format; on Linux it uses PulseAudio or PipeWire's PulseAudio compatibility service. Configure the interface in the OS first if channels are missing. Bridge remains a mono/stereo DAW source and does not use this matrix.

## Input trim

**Trim** ranges from `-12.0 dB` to `+12.0 dB` in `0.5 dB` steps. Double-click the slider to return to `0.0 dB`.

- Raise Trim when a quiet input barely moves the scopes.
- Lower Trim when a hot input fills the scopes or clips Prism's meters.
- Trim affects every analyzer and any WAV made by [Rolling Audio Capture](Rolling-Audio-Capture).
- Trim does not change system volume, the selected output device, or audio heard from other applications.

Positive trim can push the analyzed signal above full scale. The float buffer retains those values, but a 16-bit PCM export clips them to the format's limit. A 32-bit float export preserves them for later attenuation; it cannot repair clipping that already occurred in the original source. Use the meters to check headroom.

## Platform capture paths

### macOS

System-output capture uses CoreAudio and requires macOS 14.2 or newer. macOS may ask for permission to record system audio. Native input-device capture also exposes available channels and may ask for microphone access.

If permission was denied, open **System Settings > Privacy & Security**, allow Prism in the relevant audio or microphone category, then quit and reopen Prism. A custom or locally built app can appear under a different signing identity from an installed release.

### Windows

System-output capture uses WASAPI loopback on the selected output device. Native output and input capture use WASAPI shared mode. Prism follows the device's shared format; it does not take exclusive control of the device or offer an ASIO source selector.

If an output disappears after sleep, a driver update, or an interface sample-rate change, choose **Use Default** and then reselect the device after Windows reports it again.

### Linux

System-output capture uses PulseAudio monitor sources. PipeWire systems need the PulseAudio compatibility service. A normal output must expose a corresponding monitor source for Prism to capture it. Native input capture lists the server's non-monitor input sources.

If outputs are absent, confirm that PulseAudio/PipeWire is running in the same desktop session as Prism. Sandbox policies in some community packages can also prevent access to the session audio server.

## Device changes and saved choices

Prism stores the last system-output ID and input-device ID separately. Switching from output to input does not forget the previous output selection, and switching back restores it when the device still exists.

Device IDs are local to a computer. They are not part of shareable `.prsm` profile files. Importing a profile changes the rack, not the recipient's audio-device choice or per-source routing. Prism reopens an active device when a detected sample-rate or channel-layout change requires it. An input ID saved by an older browser-based capture path may no longer match; Prism selects Default Input with a notice so you can choose the intended native input.

## Capture and performance

Hidden or removed scopes stop requesting their analyzer stream. Popped-out scopes continue receiving the stream they need. The **Performance** frame target changes how often scopes draw, not the audio capture rate or the audio content being analyzed.

If the display stutters while capture remains healthy, lower the frame target or reduce expensive FFT/clarity settings. See [Understanding the Scopes](Understanding-the-Scopes).

## Troubleshooting a silent rack

1. Confirm that **Audio Source** says **Capturing**.
2. Verify the selected output is playing audio, the input has signal, or the intended Bridge is available.
3. For a device source, check the activity fills and selected L/R routes.
4. Return **Trim** to `0.0 dB`.
5. For a device source, try **Use Default**, then reselect the intended device. For Bridge, restore or reselect the DAW instance.
6. Check platform permissions or the Linux session audio service.
7. Keep the exact error text if the problem continues and use [Troubleshooting](Troubleshooting).
