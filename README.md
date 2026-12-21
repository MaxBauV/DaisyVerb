# Dattorro Verb

A true-stereo plate reverb for the Electrosmith Daisy, running on **Versio**-format hardware
(`DaisyVersio` from libDaisy; knob names follow the Desmodus Versio panel).

Based on https://github.com/adion12/DaisyVerb (https://www.youtube.com/watch?v=PNHGs7RQc_o),
which implements ***a plate reverberator “in the style of Griesinger” as proposed by Jon Dattorro.***
***Very close to the plate algorithms found on the original Lexicon 224.*** - https://kaseypocius.github.io/MUMT618-DREV/about.html.

<img src="docs/img/DRev-SignalPath.png" alt="Dattorro reverb signal path" width="600">

## Controls

| Control  | Function                                         |
|----------|--------------------------------------------------|
| BLEND    | Dry/wet mix                                      |
| SIZE     | Decay                                            |
| DENSE    | Damping                                          |
| SPEED    | Modulation speed                                 |
| INDEX    | Modulation depth                                 |
| TONE     | Low-pass filter on the wet signal                |
| REGEN    | Pitch-shifter transposition                      |
| Switch 1 | High-pass filter on the wet signal (off / 400 Hz / 1 kHz) |
| Switch 2 | Pitch-shifter range (±24 st / off / ±12 st)      |

## Project layout

- `DattorroVerb.cpp`: hardware setup and audio callback
- `src/DattorroReverb.*`: the reverb engine
- `src/AllpassFilter.h`: allpass filter used by the engine
- `libs/`: libDaisy and DaisySP as git submodules

## Getting the source

```
git clone --recursive
```

or

```
git clone
git submodule update --init
```

## Building

Build the libraries once, then the firmware:

```
make -C libs/libDaisy
make -C libs/DaisySP
make
make program-dfu
```
