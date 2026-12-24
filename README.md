<a href="https://github.com/ozgurdenizakgun/anode"><img src="assets/banner.svg" alt="Özgür Deniz Akgün: audio software, physics and machine learning" width="100%"></a>

<p align="center">
  <a href="https://ozgurdenizakgun.github.io/anode-studio/"><img src="https://img.shields.io/badge/Open_Anode_Studio-f0844a?style=for-the-badge&logoColor=white" alt="Open Anode Studio"></a>
  <a href="https://ozgurdenizakgun.github.io/anode/"><img src="https://img.shields.io/badge/Play_Anode_in_the_browser-5bbcf5?style=for-the-badge" alt="Play Anode in the browser"></a>
  <a href="https://github.com/ozgurdenizakgun/anode/releases/latest"><img src="https://img.shields.io/badge/Download_the_plug--in-1d2532?style=for-the-badge" alt="Download the Anode plug-in"></a>
</p>

I build audio software in C++ and simulation tools that pair physics with machine learning. Every project comes with its measurements, its tests and its known limits.

*Türkçe: C++ ile synth ve ses eklentileri, fizik ile makine öğrenmesini birleştiren simülasyon araçları yapıyorum. Anode ve Anode Studio tarayıcıda, kurulum gerektirmeden Türkçe olarak da açılır.*

## Anode

[![Anode release](https://img.shields.io/github/v/release/ozgurdenizakgun/anode?label=Anode&color=f0844a)](https://github.com/ozgurdenizakgun/anode/releases/latest) [![Anode Studio release](https://img.shields.io/github/v/release/ozgurdenizakgun/anode-studio?label=Anode%20Studio&color=5bbcf5)](https://github.com/ozgurdenizakgun/anode-studio/releases/latest)

**New:** 61 live instruments in both, from grand piano, violin and brass to bağlama, ud and ney, and 76 live drum and percussion sounds in the studio. All of them are modelled; there are no samples. Hear the [piano](https://github.com/ozgurdenizakgun/anode/blob/main/docs/demos/anode_grand_piano.wav), the [violin](https://github.com/ozgurdenizakgun/anode/blob/main/docs/demos/anode_solo_violin.wav) and the [bağlama](https://github.com/ozgurdenizakgun/anode/blob/main/docs/demos/anode_baglama.wav).

<table>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/ozgurdenizakgun/anode"><img src="https://raw.githubusercontent.com/ozgurdenizakgun/anode/main/docs/screenshot.png" alt="Anode synthesizer interface"></a>

### [Anode](https://github.com/ozgurdenizakgun/anode)

A hybrid wavetable synthesizer: two morphing oscillators, a zero-delay-feedback filter, a live modulation matrix and 118 presets. Its analog stage is Thermion, a 12AX7 triode solved in the time domain followed by tape hysteresis. For macOS (Apple Silicon and Intel), Windows and the browser.

`C++17` `JUCE 8` `AU / VST3 / Standalone` `WebAssembly`

**[Download](https://github.com/ozgurdenizakgun/anode/releases/latest)** · [Play in the browser](https://ozgurdenizakgun.github.io/anode/) · [Listen](https://github.com/ozgurdenizakgun/anode#listen)

</td>
<td width="50%" valign="top">

<a href="https://ozgurdenizakgun.github.io/anode-studio/"><img src="assets/anode-studio.jpg" alt="Anode Studio channel rack with ud, bağlama, ney and Anatolian percussion"></a>

### [Anode Studio](https://github.com/ozgurdenizakgun/anode-studio)

A groovebox in the browser around three Anode engines in one WebAssembly module, with 174 synthesised drum sounds in 7 kits, a piano roll, a mixer and a song mode. Record live, export WAV, stems or MIDI, and keep working offline. All 118 presets render bit-identical to the plug-in's engine.

`TypeScript` `AudioWorklet` `WebAssembly` `C++17`

**[Open the studio](https://ozgurdenizakgun.github.io/anode-studio/)** · [Offline copy](https://github.com/ozgurdenizakgun/anode-studio/releases/latest) · [Source](https://github.com/ozgurdenizakgun/anode-studio)

</td>
</tr>
</table>

**[Thermion](https://github.com/ozgurdenizakgun/thermion-dsp)**, the saturation stage on its own: a tube and tape plug-in that solves the circuit and magnetic hysteresis equations in real time. The DSP core is header-only C++17 with no dependencies. `VST3 / AU` · [Download](https://github.com/ozgurdenizakgun/thermion-dsp/releases/latest)

## Physics, simulation and machine learning

<table>
<tr>
<td width="50%" valign="top">

<a href="https://ozgurdenizakgun.github.io/fno-room-acoustics/"><img src="https://raw.githubusercontent.com/ozgurdenizakgun/fno-room-acoustics/main/docs/figures/demo.jpg" alt="Double slit in the live room acoustics demo"></a>

### [Real-time room acoustics](https://github.com/ozgurdenizakgun/fno-room-acoustics)

A Fourier neural operator learns the 2D wave equation in rooms of any shape and runs at 60 fps in the browser. On 100 unseen rooms its median error after 66 ms is 6.5%, against 49% for a standard FNO of the same size.

`PyTorch` `WebGPU` · **[Live demo](https://ozgurdenizakgun.github.io/fno-room-acoustics/)**

</td>
<td width="50%" valign="top">

<a href="https://ozgurdenizakgun.github.io/neural-radiation-shielding/"><img src="https://raw.githubusercontent.com/ozgurdenizakgun/neural-radiation-shielding/main/docs/figures/scene.jpg" alt="Interactive 3D view of a simulated radiation shield"></a>

### [Neural radiation shielding](https://github.com/ozgurdenizakgun/neural-radiation-shielding)

A 3D U-Net trained on Geant4 Monte Carlo runs predicts the dose behind layered shields, with uncertainty and inverse design. On 60 unseen shields, 93.7% (photons) and 96.2% (neutrons) of voxels pass a 3% / 5 mm gamma test.

`PyTorch` `Geant4` · **[Interactive 3D scene](https://ozgurdenizakgun.github.io/neural-radiation-shielding/)**

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [Adversarial Foundry](https://github.com/ozgurdenizakgun/adversarial-foundry)

Does training against a worst-case adversary make a photonic wavelength splitter more robust to fabrication errors? At equal compute, random errors gave a higher yield (91.8%) than the adversary (81.4%). The Maxwell solver and its adjoint are written from scratch.

`NumPy` `SciPy`

</td>
<td width="50%" valign="top">

### [Thermal diode panel](https://github.com/ozgurdenizakgun/termal-diyot)

A panel that passes heat far more easily in one direction: melting wax closes an air gap and raises the simulated forward/reverse ratio to about 12. Python and 3D ANSYS models agree; nothing was built or measured. Docs in Turkish.

`Python` `ANSYS`

</td>
</tr>
</table>

## Apps

<table>
<tr>
<td width="50%" valign="top">

### [BIO-HUD](https://github.com/ozgurdenizakgun/bio-hud)

A macOS heads-up display that reads heart rate and HRV from an ordinary webcam and tracks posture and eye fatigue. Data stays in a local database. Not a medical device.

`PyQt6` `MediaPipe`

</td>
<td width="50%" valign="top">

### [E-Kampüs](https://github.com/ozgurdenizakgun/e-kampus)

An Android and iOS app for class schedules, absences and grade averages, with an offline catalogue of 10,642 course records. Interface in Turkish.

`Flutter` · [Android build](https://github.com/ozgurdenizakgun/e-kampus/releases/latest)

</td>
</tr>
</table>

<p align="center"><sub>C++ · JUCE · WebAssembly · TypeScript · Python · PyTorch · Geant4 · Flutter</sub></p>
