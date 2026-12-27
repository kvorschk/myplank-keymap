# myplank keymap

QMK keymap files for the "myplank" keyboard, recovered from the Windows install on the internal drive.

## Contents

- `myplank.json` — QMK Configurator keymap export, dated 2025-08-26.
- `myplank1.json` — QMK Configurator keymap export, dated 2025-10-20 (newer).
- `firmware/myplank.hex` — compiled firmware matching `myplank.json`.
- `firmware/myplank1.hex` — compiled firmware matching `myplank1.json`.

Original locations:

- JSON: `C:\Users\ryanw\OneDrive\Desktop\myplank.json` and `myplank1.json`
- HEX: `C:\Users\ryanw\qmk_firmware\myplank.hex` and `myplank1.hex`

## Keymap

4×12 matrix (48 keys), 5 active layers (base, nav, fn, num, sym) out of 16 configurator slots.

## Difference between the two versions

Only the base layer bottom row changed:

- `[3,6]` (legend "fnc"): was `KC_SPC`, now `MO(3)`
- `[3,7]` (legend "spc"): was `MO(3)`, now `KC_SPC`
- `[3,9]` (legend "nav"): was `KC_RGUI`, now `KC_RALT`
- `[3,10]`: was `KC_RALT`, now `KC_RGUI`

`myplank1` is the latest.
