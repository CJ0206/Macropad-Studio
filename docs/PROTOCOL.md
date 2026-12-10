# Protocol notes for the 1189:8890 macropad

How the pad is configured over USB HID. This describes what `index.html` sends. It was derived by analysing the configuration software supplied with the pad, for interoperability, and checked against one unit. It may not match every revision of this hardware.

## Transport

- USB vendor ID `1189`, product ID `8890`, full-speed, bus powered.
- The pad enumerates as a composite device with **four HID interfaces**:

| Interface | Role |
|---|---|
| 0 | Keyboard (boot protocol) |
| 1 | **Configuration** (accepts output reports) |
| 2 | Consumer / media keys |
| 3 | Mouse (boot protocol) |

- Configuration is done by writing **HID output reports** to the configuration interface. In the browser, WebHID's `sendReport(reportId, data)` is used on whichever collection reports an output report.
- Every report carries **64 bytes** of data. Unused bytes are zero.
- The **report ID** depends on the firmware: `0` (no report ID), `2` or `3`. `index.html` reads it from the HID descriptor and prints it in the Connection log. The report ID changes some details below.

## Control numbers

| Control | Number |
|---|---|
| Key 1, 2, 3 | `1`, `2`, `3` |
| Knob turn left | `13` |
| Knob press | `14` |
| Knob turn right | `15` |

## Packet sequence

To program one control, send in order:

1. **Layer select** (only if report ID is not `0`): `A1 01`
2. The **action packet(s)** for that control (below)
3. **Save**: `AA AA`

To set the light, send:

1. **Layer select** (only if report ID is not `0`): `A1 01`
2. **Light**: `B0 <0x08 or 0x18> <mode>`
3. **Save light**: `AA A1`

A short pause between packets (about 15 ms, and about 200 ms after a save packet) keeps the pad reliable.

## Action packets

`L` below is the **layer nibble**. If the report ID is not `0` it is `0x10` (layer 1) and is OR-ed into the type byte; if the report ID is `0` it is omitted.

Byte positions are zero-based within the 64-byte data.

### Keys and macros (type 1)

A sequence of `n` steps (`n` from 1 to 5) is sent as **`n + 1` packets**, with the index running `0` to `n`:

| Byte | Meaning |
|---|---|
| 0 | Control number |
| 1 | `0x01` OR `L` |
| 2 | `n`, the number of steps |
| 3 | Index `i` of this packet (`0` to `n`) |
| 4 | Modifier bits of step `i` (for `i = 0`, those of the first step) |
| 5 | HID key usage of step `i` (`0` when `i = 0`) |

So packet `0` announces the sequence, and packets `1` to `n` carry the steps. A blank step (modifier `0`, key `0`) is used as a pause.

**Modifier bits:** `0x01` Left Ctrl, `0x02` Left Shift, `0x04` Left Alt, `0x08` Left Win, `0x10` Right Ctrl, `0x20` Right Shift, `0x40` Right Alt, `0x80` Right Win.

**Key usage:** standard USB HID Keyboard/Keypad page (`0x07`) codes, for example `0x04` = A, `0x28` = Enter, `0x3A` to `0x45` = F1 to F12, `0x68` to `0x73` = **F13 to F24**. The pad is expected to pass the code through unchanged, so codes outside a typical list can be tried with the custom hex option. Not every code has been tested.

> The "+" style entries in the editor are an app convenience: they send the base key with the Shift modifier added. There is nothing special on the wire.

### Media (type 2)

| Byte | Meaning |
|---|---|
| 0 | Control number |
| 1 | `0x02` OR `L` |
| 2, 3 | Depends on report ID, see below |

- **Report ID 3:** bytes 2 and 3 are a 16-bit **Consumer Control usage**, little-endian. Play/Pause `0x00CD`, Next `0x00B5`, Previous `0x00B6`, Mute `0x00E2`, Volume up `0x00E9`, Volume down `0x00EA`.
- **Report ID 0 or 2:** older firmware uses fixed byte pairs per action instead; the tables are in the `MEDIA` object in `index.html`.

### Mouse (type 3)

| Byte | Meaning |
|---|---|
| 0 | Control number |
| 1 | `0x03` OR `L` |
| 2 | Button bits: `0x01` left, `0x02` right, `0x04` middle |
| 3, 4 | `0` |
| 5 | Wheel: `0x01` up, `0xFF` down |
| 6 | Modifier bits held during the action (same bits as keys) |

## Light

| Byte | Meaning |
|---|---|
| 0 | `0xB0` (light command) |
| 1 | `0x08`, OR `0x10` when the report ID is not `0` |
| 2 | Mode: `0` off, `1` light a key while pressed, `2` fast glow |

Adding colour bits to byte 2 makes the pad ignore the mode, and no colour field is known for this firmware.
