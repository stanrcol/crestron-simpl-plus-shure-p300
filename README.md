# Shure P300 Control for Crestron SIMPL+

## v0.1.0-beta.1

This version of the module ran for several months in one production room with no reported issues. Additional Crestron processors, P300 firmware versions, and room configurations have yet to be validated.

The module exposes gain and mute controls with feedback, ten preset recalls, device mute, call hook state, and group resets. The package includes the SIMPL+ source (`.usp`), its symbol header (`.ush`), and the original help PDF.

## Setup

1. Keep the three module files together and compile the `.usp` in Crestron SIMPL+.
2. Wire `sTX` and `sRX` to a TCP client connected to the P300's Shure Control IP on port `2202`.
3. Pulse `do_sync` once the TCP session is established. Verify feedback on reconnect and after recalling a preset.
4. Test gain, mute, and reset at a controlled listening level before using the module in an occupied room. The group resets set the configured gain and unmute their channels. The full reset also clears device mute.

## Corrections to the help PDF

| Channel | P300 channel number |
| --- | --- |
| Dante inputs 1–10 | 01–10 |
| Analog inputs 1–2 | 11–12 |
| Dante outputs 1–2 | 15–16 |
| Analog outputs 1–2 | 17–18 |

`STEP_DB` uses tenths of a dB. Enter `10` for 1 dB or `5` for 0.5 dB. `DEFAULT_GAIN_NORM` uses the Crestron 0–65535 scale. A value of `46811` targets approximately 0 dB. The `led_mute_*` joins send Shure's `DEVICE_AUDIO_MUTE` command. Verify its effect in your P300 configuration before wiring the joins.

## Beta feedback

Beta checks: Verify gain and mute feedback after startup, reconnect, full sync, and preset recall. Try two quick mute toggles and confirm the panel matches the P300. Change a setting in Shure Designer and check that the panel updates. If feedback is wrong or missing, report the Crestron processor, P300 firmware, and steps to reproduce.

Include the Crestron processor firmware if available. Remove site details from any logs you share.

[Shure P300 command reference](https://www.shure.com/en-US/docs/commandstrings/P300)
