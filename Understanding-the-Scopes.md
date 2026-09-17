# Understanding the Scopes

Prism's eight audio scopes answer different questions about the same captured signal. Their settings affect analysis or presentation inside Prism; they do not process the audio heard from the system or passed through a DAW plugin.

## Choosing a scope

| Scope | What it shows | Useful when you want to inspect |
| --- | --- | --- |
| **Spectrum** | Level across frequency at the current moment | Tonal balance, resonances, bass energy, harmonics, dominant notes |
| **Waterfall** | Layered spectrum curves over recent history | Resonances, decays, and changing tonal balance |
| **Spectrogram** | Frequency across a scrolling time history | Attacks, decays, moving tones, noise, repeating events |
| **Oscilloscope** | A short, fast waveform window | Wave shape, transients, periodic signals, clipping |
| **Waveform** | A longer scrolling amplitude history | Density, dynamics, left/right activity, changes over time |
| **Vectorscope** | The relationship between left and right channels | Width, balance, polarity, phase risk, frequency-dependent stereo structure |
| **VU Meter** | Slower program level plus peak/correlation context | Musical movement, calibration, headroom, sustained channel relationship |
| **Loudness Meter** | Perceived loudness over standard time windows | Momentary, short-term, and integrated LUFS comparisons |

The **Now Playing** module shares the rack but is not an audio analyzer. It displays provider metadata and controls.

## Analysis settings versus visual settings

Some controls change what Prism calculates:

- FFT size and spectrogram clarity;
- pitch lock;
- stereo projection mode;
- loudness readout window;
- VU reference calibration;
- frequency scale and range.

Others only change how existing information is drawn:

- fill, heat color, grids, line width, and persistence;
- rotation and mirroring;
- bar versus needle presentation;
- scroll speed and visual contrast;
- module width and window background.

**Trim** is different: it changes the signal level before every analyzer and rolling WAV recorder, but still does not change system playback.

## Frequency scale and range

Spectrum, Spectrogram, and Waterfall offer three frequency mappings:

| Scale | Practical effect |
| --- | --- |
| **Log** | Gives similar visual space to musical octaves. This is the familiar choice for most music work. |
| **Mel** | Uses perceptual spacing that becomes increasingly compressed at high frequencies. |
| **Linear** | Gives equal screen space to equal hertz ranges. Bass is compressed and high frequencies occupy much more room. |

**Extended** requests 10 Hz through 24 kHz. **Audible** requests 20 Hz through 20 kHz. The actual upper edge cannot exceed half the capture sample rate, so a 44.1 kHz source stops at about 22.05 kHz even in Extended mode.

## FFT size

FFT size controls the tradeoff between frequency separation, time response, and processing cost.

- Smaller values react quickly and cost less CPU but combine nearby frequencies.
- Larger values separate nearby tones more clearly but need a longer sample window and more work.
- Spectrum and Waterfall default to `2048`; Spectrogram defaults to `4096`.

Use a moderate value first. Increase it when frequency detail matters more than immediate movement, and reduce it when many scopes or plugin instances make the interface heavy.

## Smoothing, persistence, and history

These controls all retain information, but in different ways:

- Spectrum **Smoothing** steadies the live curve.
- Waterfall **Smoothing** steadies the curve before it enters history; **History** sets how many seconds are retained, independently of ridge density.
- Spectrum **Heat Smoothing** controls how the heat layer responds.
- Vectorscope **Persistence** keeps older points visible briefly.
- Spectrogram and Waveform **Speed** determine how much time fits in their scrolling history.

Higher retention is not more accurate by itself. It can make patterns easier to recognize while hiding fast changes.

## Display tilt

Many audio spectra naturally fall toward high frequencies. A positive dB-per-octave tilt raises the high-frequency display progressively so broad tonal differences are easier to compare.

Tilt does not apply EQ. Spectrum has separate live-curve and heatmap tilt controls; Spectrogram has one display tilt for its intensity map, and Waterfall has one for its spectrum ridges.

## Rotation, mirroring, and orientation

Spectrum, Spectrogram, Oscilloscope, and Waveform can rotate and mirror their complete canvas. VU bar orientation and Spectrogram history direction in the TUI are separate, mode-specific choices.

Transforms are saved in profiles and apply to desktop popouts and matching DAW plugin settings when stored as per-instance overrides.

## Measurement overlays

Press and drag on Spectrum, Spectrogram, Oscilloscope, or Waveform to inspect the point under the cursor. The crosshair follows the pointer and the readout stays inside the scope bounds. Release the pointer to return to normal interaction.

Spectrum can also show its strongest stable peak continuously:

- **Off** hides it;
- **On** keeps the readout in a corner;
- **Following** positions it near the detected peak while keeping it on-screen.

## Linked Analysis

Enable **Settings > Modules > Linked Analysis** to share compatible guides while pressing and dragging on a supported scope. It is Off by default and is saved with the desktop profile.

| Measurement | Compatible displays |
| --- | --- |
| Frequency | Spectrum and Spectrogram |
| Time ago within scrolling history | Spectrogram and Waveform |
| Signed amplitude | Oscilloscope and Waveform |

Guides work between the rack and detached scopes, including rotated or mirrored canvases. They disappear when the measured value is outside the target display's visible range. The short time window of Oscilloscope is not treated as the same timeline as scrolling history.

Linked Analysis shares guides; it does not synchronize DAW transports or change capture routing. Waterfall, Vectorscope, and the level meters do not participate. In Spectrum's reference Difference view, frequency remains linkable, while a relative dB difference is not sent as an absolute level.

For other ways to compare frequency content, see [Spectrum Reference Tracks](Spectrum-Reference-Tracks) and [Waterfall](Waterfall).

## Performance controls

Under **Settings > Performance**, choose `10`, `30`, `60`, `120`, `144`, or **Sync**. The adjacent pill shows measured docked render FPS.

- **Sync** follows the display's update rhythm and is the normal choice.
- A fixed cap can reduce CPU/GPU work or make capture software behavior more predictable.
- High targets help fast scopes feel immediate only when the display and computer can sustain them.

Lowering render FPS does not reduce capture fidelity or change the data recorded by rolling capture.

### What the latency measurement means

The documented default four-scope rack measured approximately **7 ms median capture-to-render latency** on an M5 Pro at an observed 120 FPS. This measures receipt in Prism's capture callback through completion of canvas drawing commands. It excludes earlier audio buffering, GPU/compositor work, and the physical display, and does not establish when a particular sound change becomes visible.

This is a result for that tested setup, not a guarantee for every platform, source, or layout. See the [measurement conditions and methodology](https://github.com/Boof2015/prism/blob/main/docs/latency.md) for the limits of the result.

## Interpreting levels safely

No single scope proves that a mix is good or bad. A wide vectorscope pattern can be intentional; a VU reading above 0 VU is not necessarily digital clipping; and a bright spectrum does not automatically mean excessive treble.

Use several views together:

- Spectrum/Spectrogram for frequency content;
- Vectorscope plus correlation for stereo compatibility;
- peak indicators for headroom;
- LUFS windows for perceived loudness over time.

The detailed pages explain each display's reference lines and tradeoffs.
