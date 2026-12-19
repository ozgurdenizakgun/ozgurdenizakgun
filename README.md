# Özgür Deniz Akgün

I build audio software in C++ and simulation tools that pair physics with machine learning. Every project ships with its measurements, tests and known limits.

**Now:** [Anode](https://github.com/ozgurdenizakgun/anode), a wavetable synthesizer for macOS and Windows.

## Audio software

### [Anode](https://github.com/ozgurdenizakgun/anode)

A hybrid wavetable synthesizer with two morphing oscillators, a zero-delay-feedback filter, a live modulation matrix and 57 factory presets. Its analog character stage is built on Thermion: a 12AX7 triode solved in the time domain, followed by tape hysteresis.

`C++17` `JUCE 8` `AU / VST3 / Standalone` · **[Download for macOS and Windows](https://github.com/ozgurdenizakgun/anode/releases/latest)** · [Listen to the demos](https://github.com/ozgurdenizakgun/anode#listen)

[![Anode synthesizer interface](https://raw.githubusercontent.com/ozgurdenizakgun/anode/main/docs/screenshot.png)](https://github.com/ozgurdenizakgun/anode)

### [Thermion](https://github.com/ozgurdenizakgun/thermion-dsp)

A tube and tape saturation plug-in that solves the circuit and magnetic hysteresis equations in real time. The DSP core is header-only C++17 with no dependencies.

`C++17` `JUCE 8` `VST3 / AU` · [Download for macOS and Windows](https://github.com/ozgurdenizakgun/thermion-dsp/releases/latest)

## Physics, simulation and machine learning

| [Real-time room acoustics](https://github.com/ozgurdenizakgun/fno-room-acoustics) | [Neural radiation shielding](https://github.com/ozgurdenizakgun/neural-radiation-shielding) |
| :---: | :---: |
| [![Double slit in the live room acoustics demo](https://raw.githubusercontent.com/ozgurdenizakgun/fno-room-acoustics/main/docs/figures/demo.jpg)](https://ozgurdenizakgun.github.io/fno-room-acoustics/) | [![Interactive 3D view of a simulated radiation shield](https://raw.githubusercontent.com/ozgurdenizakgun/neural-radiation-shielding/main/docs/figures/scene.jpg)](https://ozgurdenizakgun.github.io/neural-radiation-shielding/) |
| **[Live demo](https://ozgurdenizakgun.github.io/fno-room-acoustics/)** (WebGPU) | **[Interactive 3D scene](https://ozgurdenizakgun.github.io/neural-radiation-shielding/)** |

**[Real-time room acoustics](https://github.com/ozgurdenizakgun/fno-room-acoustics).** A Fourier neural operator learns the 2D wave equation in rooms of any shape and runs at 60 frames per second in the browser. On 100 unseen rooms its median error after 66 ms is 6.5%, against 49% for a standard FNO of the same size. `Python` `PyTorch` `WebGPU`

**[Neural radiation shielding](https://github.com/ozgurdenizakgun/neural-radiation-shielding).** A 3D U-Net trained on Geant4 Monte Carlo simulations predicts the dose behind layered shields, with uncertainty and an inverse design tool. On 60 unseen shields, 93.7% (photons) and 96.2% (neutrons) of phantom voxels pass a 3% / 5 mm gamma test. `Python` `C++` `Geant4`

**[Adversarial Foundry](https://github.com/ozgurdenizakgun/adversarial-foundry).** Does training against a worst-case adversary make a photonic wavelength splitter more robust to fabrication errors? In this 2D study, at equal compute, randomly drawn errors gave a higher yield (91.8%) than the adversary (81.4%). The Maxwell solver and its adjoint are written from scratch. `Python` `NumPy` `SciPy`

**[Thermal diode panel](https://github.com/ozgurdenizakgun/termal-diyot).** A panel that passes heat much more easily in one direction: a melting wax closes an air gap and raises the simulated forward/reverse ratio to about 12. Python and 3D ANSYS models agree; nothing was built or measured. Documentation in Turkish. `Python` `ANSYS`

## Apps

**[BIO-HUD](https://github.com/ozgurdenizakgun/bio-hud).** A macOS heads-up display that reads heart rate and heart rate variability from an ordinary webcam and also tracks posture and eye fatigue. Data stays in a local database. Not a medical device. `Python` `PyQt6` `MediaPipe`

**[E-Kampüs](https://github.com/ozgurdenizakgun/e-kampus).** An Android and iOS app that tracks class schedules, absences and grade averages, with an offline catalogue of 10,642 course records. Interface in Turkish. `Flutter` `Dart` · [Download the Android build](https://github.com/ozgurdenizakgun/e-kampus/releases/latest)
