# Prism Bridge

Prism Bridge sends the mono or stereo audio from a DAW track or bus to the standalone Prism rack on the same computer. Use it when you want several desktop scopes, detached windows, or rolling capture to follow one DAW source.

An individual analyzer plugin, such as **Prism Spectrum**, draws its own scope inside the DAW. **Prism Bridge** instead supplies audio to the desktop app. Both pass the DAW's audio through unchanged.

## Install and connect

Bridge is included with Prism's VST3 and CLAP plugins on Windows, macOS, and Linux, and with its AU plugins on macOS. Your DAW must support the installed format. See [DAW Plugins](DAW-Plugins#installing) for package choices and scan locations.

1. Open the standalone Prism application on the same computer as the DAW.
2. Insert **Prism Bridge** on the track, bus, or master channel you want to inspect.
3. Start playback or input monitoring so the DAW sends audio through the insert.
4. In Prism, open **Settings > Audio > Source** and select the instance under **DAW Bridges**.
5. Enable the desktop modules you need under **Modules**, or load a rack profile.

You can insert Bridge on several tracks and switch between them from Prism. Only the selected instance sends audio; the desktop rack analyzes one Bridge source at a time. Bridge continues working with its small plugin window closed.

## Names and status

Bridge uses the DAW track name when the host supplies one. To give an instance a custom name, open its plugin window and click the name:

- Press Enter or click away to save.
- Press Escape to cancel the edit.
- Clear the custom name to restore automatic naming.

Custom names are saved in the DAW project. Prism includes the host in source labels and adds a short instance tag when needed to distinguish duplicate names. That live tag can change after reopening a project; it is not the saved track name.

| Bridge status dot | Meaning |
| --- | --- |
| Gray | Waiting for the Prism desktop app |
| Blue | Available for selection in Prism |
| Green | Selected as Prism's source |

Hover over the dot for its status text. Opening or renaming Bridge does not select it as Prism's source; select it in the desktop audio menu.

## Switching, disconnecting, and reopening projects

Prism remembers its selected Bridge source, and Bridge saves its identity with the DAW project. When an unambiguous matching instance returns, Prism can reconnect to it. If a DAW duplicates an instance's saved identity, select the intended live instance explicitly rather than relying on automatic recall.

If the selected instance disappears, Prism stays in DAW mode and shows **Waiting**. It does not silently switch to system output, a microphone, or another track. Reopen the project or restore the insert, or choose a different source yourself.

Bridge reconnects automatically when the desktop app becomes available. Reconnecting with the same sample rate and channel layout preserves scope history; a format change begins a new analysis session. Silence while the DAW is stopped or the track is not being processed is different from a disconnected Bridge.

## Bars, beats, and seconds

Waveform and Spectrogram each have a **Timeline** control in their scope settings:

| Choice | Result |
| --- | --- |
| **Off** | Hides the host timeline ruler |
| **Bars + Beats** | Uses the DAW's musical position, tempo, and time signature; the default |
| **Seconds** | Uses the DAW's time position |

These rulers appear for Bridge input only. Ordinary system/input capture does not contain the DAW timing information, and inserting an individual analyzer plugin is not the same as using Bridge in the desktop rack.

When the host does not supply enough musical timing information, **Bars + Beats** shows a labeled seconds fallback. Dashed **Loop**, **Jump**, and **Gap** markers distinguish a loop boundary, a transport seek, and missing audio instead of making separated events look continuous. The ruler provides context; it is not a DAW transport control.

## Trim, capture, and saved settings

Desktop **Trim** changes the level sent to Prism's analyzers and rolling buffer, without changing audio heard from the DAW. [Rolling Audio Capture](Rolling-Audio-Capture) can export the selected Bridge signal as a WAV. The desktop channel-routing matrix applies to system and device sources; select the mono/stereo track or bus layout in the DAW for Bridge.

Desktop profiles save the rack and scope settings, including timeline preferences. The desktop's selected audio source stays outside the profile. Bridge's custom name belongs to the DAW project. Individual analyzer plugins retain their own project-saved settings.

## Local connection

Bridge sends audio and host timing to Prism through a connection restricted to the same computer. There is no account setup, remote streaming destination, or virtual audio cable to configure. Keep the desktop app and DAW running locally; Bridge does not connect two computers.

## If Bridge is missing or silent

1. If the DAW cannot find **Prism Bridge**, check the installed plugin format and run a rescan using [DAW Plugins](DAW-Plugins#rescanning-and-missing-plugins).
2. If Prism shows **No bridges connected**, open the desktop app, check that the insert is loaded, and read the Bridge status dot.
3. If Prism is **Waiting**, restore the selected instance or explicitly choose another live Bridge.
4. If the source is connected but silent, check playback/input monitoring, the insert position, and the host's mute, bypass, and track-processing behavior.
5. If a musical ruler is missing, check **Timeline** and confirm the desktop source is a Bridge. A host without beat metadata uses seconds instead.

If the desktop reports a listener error, keep its exact text. In a sandboxed DAW, local communication must be available to the plugin. Bridge uses a small native nameplate; the browser-runtime requirements of analyzer plugin editors do not apply to it.

See [Audio Sources and Capture](Audio-Sources-and-Capture), [Profiles](Profiles), and [Troubleshooting](Troubleshooting) for the surrounding desktop workflow.
