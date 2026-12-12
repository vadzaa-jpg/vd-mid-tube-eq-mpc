# VD Mid Tube EQ for Akai MPC

Free passive tube EQ plugin for Akai MPC standalone (MPC OS 3.10.1 or later, Akai plugin SDK build for Gen1 and Gen2). A circuit model of a classic 1950s passive tube midrange equalizer with three bands: low peak 200 Hz–1 kHz, dip 200 Hz–7 kHz, high peak 1.5–5 kHz.

![VD Mid Tube EQ on the MPC](screenshot.png)

**Status: early build 0.1.1, not yet tested on MPC hardware.** Please report what you find in [Issues](../../issues): does it load, CPU load on your model, any crash.

## Controls

- Low peak: frequency 200 / 300 / 500 / 700 / 1000 Hz and boost
- Dip: frequency 200 Hz–7 kHz and cut
- High peak: frequency 1.5 / 2 / 3 / 4 / 5 kHz and boost
- EQ In, Input, Output, Mode (Stereo / Dual / M-S), Mix, Unit (NMNL / VNTG)

## Install

1. Download `VD-Mid-Tube-EQ-0.1.1-mpc-sdk.zip` from [Releases](../../releases).
2. Copy the folder `VD Audio - VST - VD Mid Tube EQ` into a folder named exactly `VST2 Plugins` at the top level of a USB drive, SD card or the MPC's internal drive (create that folder if it doesn't exist). Keep the plugin folder name as it is.
3. On the MPC: Preferences → Enhancements (Beta) → turn on "Enable Enhancements" and "External Plugin Support". Plug in the drive, or restart the MPC if the plugin does not appear.
4. The plugin appears under "External Plugins"; add it as an insert effect.

Third-party plugins are not supported by Akai; save your work often. If an earlier version is installed, delete its folder first. To remove, delete the folder from `VST2 Plugins`. Full notes are in `INSTALL.txt` inside the zip.

## Desktop version

The same model for Mac (AU, VST3, AAX, standalone) and Windows (VST3, AAX, standalone), free: https://vd-audio-plugins.netlify.app/free-eq.html

## About

Made by VD Audio. I'm a sound engineer, not a career programmer: the code was written with AI coding tools under my direction, and every model was checked against an ngspice simulation of the circuit. The MPC build uses a lighter core than the desktop version (no oversampling).

Free to use. The source code is not published; this repository holds the MPC builds only.
