# Z1ControlPanel

JSFX plugin to program a Korg Z1 remotely over MIDI. A modern replacement for Korg's old Mac editor, built from the "Z1 MIDI Implementation" rev 1.0 (1997).

## Install

1. Copy `Z1ControlPanel.jsfx` into your REAPER Effects folder (Options > Show REAPER resource path, then `Effects/`).
2. Put it on a track whose MIDI input is the Z1's MIDI OUT and whose MIDI hardware output goes to the Z1's MIDI IN.

## On the Z1

- Global MIDI channel: match the plugin's **MIDI Channel** slider.
- SysEx Receive: ENABLE.
- SysEx Transmit: ON, so edits made on the synth show up in the panel.

## Use

- **GET** asks the Z1 for its current program and fills in the panel.
- **< / >** and **BANK** change program and fetch it.
- Turning a knob sends a SysEx Parameter Change to the Z1.
- **WRITE** (click twice to confirm) stores the edited program on the Z1.

Pages: OSC 1, OSC 2 (each oscillator type gets its own controls), Mix, Filter, Amp, EG 1–4, LFO, FX, Common, Controllers/Arpeggio, and a modulation matrix.

## To verify on hardware

- If every knob lands on the wrong parameter, flip **Parameter ID Base**.
- Negative values are sent as 14-bit two's complement.
- Bank select is CC0 = 0, CC32 = 0 (A) or 1 (B), then Program Change.

## Not in this version

FX1/FX2/Master effect parameter pages, Performance Editor knob assignments, Multi/Pattern/Global editing, per-oscillator-type mod routings, and program name editing.

## License

GPL-3.0. See `LICENSE`.
