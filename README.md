# Özgür Deniz Akgün

I build scientific, audio and mobile software: physics simulation with machine learning, real-time signal processing in C++, and cross-platform apps in Flutter.

## Selected work

### [Anode](https://github.com/ozgurdenizakgun/anode)

A hybrid wavetable synthesizer with two morphing oscillators, a zero-delay-feedback filter, a live modulation matrix and 57 factory presets. Its analog character stage is built on Thermion: a 12AX7 triode solved in the time domain, followed by tape hysteresis.

`C++17` `JUCE 8` `AU / VST3 / Standalone` · **[Download for macOS and Windows](https://github.com/ozgurdenizakgun/anode/releases/latest)** · [Listen to the demos](https://github.com/ozgurdenizakgun/anode#listen)

[![Anode synthesizer interface](https://raw.githubusercontent.com/ozgurdenizakgun/anode/main/docs/screenshot.png)](https://github.com/ozgurdenizakgun/anode)

### [Neural Radiation Shielding](https://github.com/ozgurdenizakgun/neural-radiation-shielding)

A 3D U-Net trained on Geant4 Monte Carlo simulations to predict radiation dose behind layered shields, with uncertainty estimates and an inverse design tool.

On 60 unseen test shields, 93.7% (photons) and 96.2% (neutrons) of phantom voxels pass a 3% / 5 mm gamma test against Geant4.

`Python` `C++` `Geant4` · **[Open the interactive 3D scene](https://ozgurdenizakgun.github.io/neural-radiation-shielding/)**

[![Interactive 3D view of a simulated radiation shield](https://raw.githubusercontent.com/ozgurdenizakgun/neural-radiation-shielding/main/docs/figures/scene.jpg)](https://ozgurdenizakgun.github.io/neural-radiation-shielding/)

### [Thermion](https://github.com/ozgurdenizakgun/thermion-dsp)

A tube and tape saturation plug-in that solves the circuit and magnetic hysteresis equations in real time. The DSP core is header-only C++17 with no dependencies.

`C++17` `JUCE 8` `VST3 / AU` · [Download for macOS and Windows](https://github.com/ozgurdenizakgun/thermion-dsp/releases/latest)

### [E-Kampüs](https://github.com/ozgurdenizakgun/e-kampus)

A student app for Android and iOS that tracks class schedules, absences and grade averages. It includes an offline catalogue of 10,642 course records, and the interface is in Turkish.

`Flutter` `Dart` · [Download the Android build](https://github.com/ozgurdenizakgun/e-kampus/releases/latest)
