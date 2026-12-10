# SliceScrambler (Windows x64 VST3 / Standalone)

A sample-slicing synthesizer plugin built with JUCE (CMake).

## Features
- **Sample Slicing**: Equal (`2–16` slices) or RMS Transient onset slicing with sensitivity control, plus drag-and-drop sample loading (`WAV`, `AIFF`, `FLAC`, `MP3`, `OGG`).
- **Sample Scramble**: One-click permutation of slice order (`Scramble!` / `Reset`) plus a real-time **Scramble Prob %** parameter.
- **Arpeggiator**: `Up`, `Down`, `Up/Down`, `Random All`, and `Random Held` slice playback synced to DAW tempo (`1/4` to `1/32` + triplets) with Gate control.
- **Per-Slice Processing**: Independent ADSR, Multimode Filter (Bypass/LP/HP/BP + Cutoff/Resonance), Pitch (`-24` to `+24` st), Drive, Bit/Rate Crush, Pan, and Level for each of the 16 slices.
- **Global Effects**: Stereo Delay, Global Reverb, Master Low-Pass Filter, and Master Gain with soft clipping.

## GitHub Actions Auto-Build
Every push builds `SliceScrambler.vst3` and `SliceScrambler.exe` automatically. Download the build from the **Actions** tab -> **Artifacts** -> `SliceScrambler-Windows-x64`.

## Local Build (Windows x64)
```powershell
cmake -B build -A x64
cmake --build build --config Release --parallel