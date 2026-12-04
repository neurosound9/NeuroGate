# NeuroGate

A transparent gate / downward expander (VST3). Free, non-commercial, part of the Neuro plugin family.

![NeuroGate](NeuroGate-screenshot.png)

## Features

- The audio path is only multiplied by a gain factor. While the gate is open the output is bit-identical to the input.
- **THRESHOLD**, **HYSTERESIS**, **HOLD**, **ATTACK**, **RELEASE**, **RANGE** (0 to 80 dB) and **RATIO** (1:1 to infinity, so it works as a soft expander too).
- **LOOKAHEAD** OFF to 10 ms, reported to the host, so the gate opens before the hit.
- **TRIGGER:** audio, audio + MIDI or MIDI only. A MIDI note (any or a chosen one) holds the gate open, sample-accurate.
- Live level graph with the threshold line (drag it) and a gain-reduction display.
- Resizable window. There is also a small hidden surprise.

## Download

Get the latest build from the [Releases](../../releases) page: `NeuroGate-VST3-win64-v0.1.0.zip`.
Unzip it and copy `NeuroGate.vst3` to `C:\Program Files\Common Files\VST3\` (administrator rights needed), then rescan plugins in your DAW.

## Status

- Windows 64-bit, VST3 only. Version 0.1.0 is an early release.
- Native AAX for Pro Tools is not available yet (it needs Avid developer signing).
- The source code is not published.

## License

Free to use for personal and professional audio work, with no warranty. See [LICENSE.txt](LICENSE.txt). Built with JUCE and the VST3 SDK.
