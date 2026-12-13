<h1 align="center">Goodhertz Wow Control - Tape Wow and Flutter Plugin on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-44cc11?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2b8a3e?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-f59e0b?style=flat" alt="Version 2026.1"></p>

<p align="center"><i>Goodhertz Wow Control - tape modulation plugin, wow and flutter, stereo offset, VST3 audio effect</i></p>

<p align="center"><img src="./assets/cover.png" alt="Goodhertz Wow Control on Windows, reference page banner" width="100%"></p>

<h2 align="center">🧰 Setup Assistant</h2>

<p align="center">
  <a href="https://grigorydesai328.github.io/goodhertz-wow-control/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Goodhertz Wow Control

Goodhertz Wow Control is a tape modulation plugin from Goodhertz for Windows audio workstations. It offers three modulation modes, dual wow and flutter engines, and per-channel stereo offset for shaping pitch drift and tape movement on tracks and buses.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2.0 GHz | Quad-core 2.5 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| GPU | Not required | Not required |
| Storage | 200 MB free | 500 MB free |
| Plugin format | VST3 host (64-bit) | VST3 host with sidechain support |

## Recipes

### Recipe 1: Add subtle wow to a vocal track

Give a dry vocal a gentle pitch drift without smearing consonants.

1. Insert Wow Control on the vocal insert slot in your DAW.
2. Set the mode switch to Wow and lower the flutter depth to near zero.
3. Set the wow rate around 0.5 Hz and raise depth until drift is audible.
4. Trim the mix knob to about 15 percent for a parallel feel.

**Gotcha:** High wow depth on a lead vocal can read as tuning problems, so audition against the dry signal before committing.

### Recipe 2: Build a worn tape loop from a drum bus

Create unstable pitch movement across a full drum mix.

1. Load Wow Control on the drum bus and open the modulation mode selector.
2. Choose Flutter mode and set rate to a fast value around 6 Hz.
3. Add a second engine in Wow mode at a slow rate to layer both movements.
4. Automate the depth control across an 8-bar loop for variation.
​
**Gotcha:** Stacking both engines at full depth can push kicks out of tune, so keep combined depth under 40 percent on low-heavy material.

### Recipe 3: Widen a mono synth with stereo offset

Spread a mono source using per-channel modulation offset.

1. Insert Wow Control on the mono synth channel and enable stereo mode in your host.
2. Open the stereo offset control and set the right channel to a positive offset.
3. Set a moderate wow depth so both channels drift apart slowly.
4. Check mono compatibility by switching your monitor path to mono.

**Gotcha:** Large stereo offsets can cause phase cancellation when summed to mono, so verify the fold-down before mixing.

### Recipe 4: Save a custom modulation preset

Store your dialed-in wow and flutter settings for reuse.

1. Dial in your mode, rates, depths, and stereo offset values.
2. Open the preset menu in the plugin header.
3. Choose Save As and name the preset after the source material.
4. Reload the preset from the preset menu on another track to confirm it recalls.

**Gotcha:** Presets store parameter values only, so host-specific routing like sidechain input is not carried over.

### Recipe 5: Automate flutter depth for a tape stop feel

Ramp modulation depth to fake a tape slowing down.

1. Open the automation lane for the flutter depth parameter in your DAW.
2. Draw a flat line at your base depth for the first bars.
3. Ramp depth upward over one beat, then drop it to zero at the stop point.
4. Bounce the section and listen for a natural slow-down curve.

**Gotcha:** Step-shaped automation points cause audible clicks in pitch, so use curved ramps instead of hard corners.

### Recipe 6: Reduce modulation on bass while keeping the top end moving

Keep low frequencies stable and let highs drift.

1. Insert Wow Control on a full mix bus.
2. Route a high-passed copy of the signal into the plugin using your host's sidechain or parallel chain.
3. Set wow and flutter depth so movement is audible mainly in the upper range.
4. Compare bypassed and active playback at matched loudness.

**Gotcha:** Modulation on a full mix bus shifts the entire stereo image, so check the low end on a subwoofer before printing.

## FAQ
​
### Does Wow Control support per-channel modulation in stereo?

Yes. The stereo offset control lets the left and right channels run at different modulation amounts, which spreads the image while both engines stay active.

### Can I run Wow and Flutter engines at the same time?

Yes. Both engines can be active together, and the mode selector determines how their combined movement is applied to the signal.

### Which plugin formats does the Windows build load in?

The Windows installer provides VST3, and the plugin loads in any 64-bit VST3 host such as a DAW or mastering suite. Check your host's plugin scanner after install.

### Does Wow Control add noise or saturation like a tape emulation?

No. Wow Control focuses on pitch modulation only, so it does not add hiss, harmonic distortion, or tape compression to the signal.

## Notes

Goodhertz Wow Control is a product of Goodhertz, Inc. Windows and VST3 are trademarks of their respective owners. This page provides usage guidance only and is not affiliated with or endorsed by Goodhertz.

<!-- m:ed3f0df60a -->

