# DUST & BRASS

![DUST & BRASS](docs/screenshot.png)

**DUST & BRASS** is a free, closed-source instrument plugin for Akai MPC standalone devices. It is a layered boom-bap stab instrument built for dirty New York-style hip-hop production: dark strings, brass hits and ghostly keys/choir layers that can be played from the MPC pads or a MIDI keyboard and shaped into short stabs, tense chords, cinematic swells and dusty melodic fragments.

This repository contains the release package, documentation and issue tracker only. The source code is not published.

## What it is

DUST & BRASS combines three independently controlled layers:

- **STRINGS** - Staccato Hit, Tremolo Suspense, Dark Pizzicato and High Squeak.
- **BRASS** - NY Stabs, Bari Growl and Mafia Swell.
- **GHOST** - Mellotron Choir, Dusty Rhodes and Organ Grit.

Each layer has its own sound selection, gain, octave shift and mute. The layers are synthesized in the plugin; version 1.1.5 does not bundle sample content, ROMs or firmware.

The instrument has 12 polyphonic voices and three voice modes:

- **Poly** - normal polyphonic playing.
- **Minor Stab** - one note builds a minor stab voicing across the layers: brass on the root, ghost at +3 semitones and strings at +7 semitones.
- **Choke** - a new note chokes the previous one, like cutting a sample on the pads.

## What it is for

Use DUST & BRASS when a beat needs an instant musical hook without digging for a sample first:

- boom-bap and hardcore hip-hop stabs;
- dark cinematic string and brass chords;
- mafia / noir / crime-film atmospheres;
- tense tremolo beds under drums;
- dusty Rhodes, organ and choir fragments;
- one-note minor stabs for fast pad performance;
- chopped, sample-like phrases using Choke mode and short notes.

## How it works

1. Load DUST & BRASS on an MPC plugin track.
2. Pick one of the 36 presets on the **PRESETS** page, or start from **Default**.
3. Play notes on the pads or a MIDI keyboard. In **Minor Stab** mode, one pad gives a full minor voicing; in **Poly** mode, play chords normally; in **Choke** mode, each new note cuts the previous one.
4. Balance the three layers on **MAIN** / **LAYERS**: choose the sound for STRINGS, BRASS and GHOST, set each layer gain from -inf to +6 dB, shift octaves -1 / 0 / +1, and mute layers you do not want.
5. Shape the age and space on **FX**: add **GRIT** for 12-bit / SP-style crush, gated vinyl noise and a darker low-pass character; add **TAPE** wow/flutter for unstable pitch; add **CELLAR** for a short, dark reverb / slapback room; use **CHOP** to tighten the envelope into sample-like cuts.
6. Set the final level with **OUT / MASTER**. A tanh limiter keeps stacked stabs under control.
7. Press **RANDOM** when you want a new combination of layer sounds and settings as a starting point.

Q-Link banks follow the panel left to right in groups of four parameters, so the main controls can be played from the hardware knobs.

## Controls

### MAIN

- Layer tiles for STRINGS, BRASS and GHOST with sound selection.
- Voice mode: Poly / Minor Stab / Choke.
- GRIT vinyl knob - bit-crush, vinyl noise and darkening.
- CELLAR level and OUT level with VU meter.
- RANDOM dice - momentary randomizer.

### LAYERS

- Per layer: sound preset, gain (-inf to +6 dB), octave (-1 / 0 / +1), mute.
- Layer balance for building stabs: for example brass loud and dry, strings one octave up and quieter, ghost layer underneath for body.

### FX

- **GRIT** - 12-bit / SP-style crush, gated vinyl noise, dark low-pass.
- **TAPE** - wow and flutter pitch instability.
- **CELLAR** - short dark reverb / slapback.
- **CHOP** - tighter, sample-like envelope cutting.
- **MASTER / OUT** - output level into a tanh limiter.

### PRESETS

36 presets, Default first:

Default, NY Mafia Stabs, Cellar Choke, 95 Queensbridge, Shaolin Chamber, Murky Alley, Griselda Alley, Slicers Delight, SP-1200 Crush, Guillotine Stabs, Vinyl Flip 93, Godfathers Choir, The Alchemist Brew, Brooklyn Symphony, Statue of Liberty, Midnight Jazz Joint, Smokey Basement, Detuned Dusk, Tired Needle, Bronx Bunker, Slasher Violin, Pizzicato Heist, Rusted Horn Dub, Pad Chop Massacre, Noir Brass Hit, Catacomb Choir, AKAI Ghost 94, Subway Tremolo, Brass Knuckles, Dusty Rhodes Minor, Bari Growl Drop, Foggy Harbor, Crunchy Organ Stab, Dead Cassette, Final Curtain, Queens Encore.

## Example workflows

- **One-pad boom-bap stab:** load NY Mafia Stabs, set Minor Stab mode, play single pads on the beat and let the drums leave space around the hits.
- **Cinematic bed:** load Godfathers Choir or Brooklyn Symphony, use Poly mode, hold minor chords and raise CELLAR for a dark room.
- **Sample-chop feel:** load Cellar Choke or Pad Chop Massacre, use Choke mode, play short repeated notes and add GRIT until it sounds like a worn record.
- **Dusty keys fragment:** mute BRASS, keep GHOST Dusty Rhodes with a little STRINGS Pizzicato, add TAPE wow/flutter and play a sparse melody.
- **Tension under a verse:** use Tremolo Suspense strings at low gain, brass muted, ghost choir underneath, and automate layer gain or GRIT with Q-Links.

## Requirements

- Akai MPC standalone device supported by external plugins (Gen1 arm32 and Gen2 arm64 builds are included).
- MPC OS **3.10.1 or later**.
- **External Plugin Support** enabled in MPC settings.
- Not for MPC Sample.
- No samples, ROMs, firmware, network connection or licence activation are required.

## Installation

### With Open MPC Plugin Manager

1. Open Plugin Manager on the MPC.
2. Find **DUST & BRASS** in the catalog. It is marked **Closed source**.
3. Press **INSTALL** and accept the closed-source warning.
4. Restart / rescan plugins if the MPC asks, then load DUST & BRASS on a plugin track.

### Manual installation

1. Download `dust-brass-1.1.5-mpc-sdk.zip` from the GitHub release.
2. Unzip it. Inside is one folder: `Underdog - VST - DUST & BRASS`.
3. Copy that folder to `VST2 Plugins/` at the root of the MPC internal drive, SD card or USB drive.
4. On the MPC, enable **External Plugin Support** (MPC OS 3.10.1+), then rescan plugins or restart the MPC.
5. Create or select a plugin track and load **DUST & BRASS** by Underdog.

To update, replace the old `Underdog - VST - DUST & BRASS` folder with the new one and rescan / restart. Save your project before updating.

## Licence

DUST & BRASS is freeware. It is free to download and use, including in commercial music productions. The source code is closed; see `LICENSE` in this repository. Do not redistribute modified packages or sell the plugin itself.

## Support

Please report problems through GitHub Issues in this repository. Include your MPC model, MPC OS version, plugin version and the preset / steps that reproduce the problem.

## FAQ / Questions and contact

### How do I install DUST & BRASS?

Download `dust-brass-1.1.5-mpc-sdk.zip` from the [v1.1.5 release](https://github.com/onlydee90s/dust-brass/releases/tag/v1.1.5), unzip it, and copy the `Underdog - VST - DUST & BRASS` folder to `VST2 Plugins/` at the root of the MPC internal drive, SD card or USB drive. Then rescan plugins or restart the MPC and load DUST & BRASS on a plugin track. It is also listed in the Open MPC catalog as a closed-source package.

### What do I need to run it?

An Akai MPC standalone device with MPC OS 3.10.1 or later and External Plugin Support enabled. Gen1 (arm32) and Gen2 (arm64) builds are included. It is not for MPC Sample.

### Is it free? Is the source code available?

Yes, DUST & BRASS is free to download and use, including in commercial music productions — see [LICENSE](LICENSE). It is closed source: this repository contains the release package, documentation and issue tracker only, and the source code is not published.

### How many presets are included?

36 presets, built from the STRINGS, BRASS and GHOST layers with Poly, Minor Stab and Choke voice modes. See the preset list and examples above.

### The plugin does not show up, or something does not work. What can I do?

Check that External Plugin Support is enabled, that you are on MPC OS 3.10.1 or later, and that the `Underdog - VST - DUST & BRASS` folder sits directly inside `VST2 Plugins/`. Then rescan plugins or restart the MPC. Save your project before installing or updating plugins. If it still does not work, open an issue (below) with your MPC model, MPC OS version and what happens.

### Questions, bug reports and contact

Please use [GitHub Issues](https://github.com/onlydee90s/dust-brass/issues) in this repository for questions, bug reports, feature requests and any other contact about DUST & BRASS. When reporting a problem, include your MPC model, MPC OS version, the plugin version and the steps that trigger the issue. There is no support email — Issues is the contact channel, so answers stay visible for other users too.
