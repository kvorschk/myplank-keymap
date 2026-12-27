# myplank keymap and firmware

Collection of "myplank" QMK keymap exports, compiled firmware, and keyboard source,
gathered from the Windows install and the `\\fx8350\dump\keyboard_firmware` share.

## Contents

Keymap exports (QMK Configurator JSON):

- `myplank.json` — dated 2025-08-26.
- `myplank1.json` — dated 2025-10-20 (newer).

Compiled firmware (ATmega32u4, 4×12 matrix):

- `firmware/myplank.hex` — dated 2025-08-26, matches `myplank.json`.
- `firmware/myplank1.hex` — dated 2025-10-20, matches `myplank1.json`.
- `firmware/myplank2.hex` — dated 2025-10-23.
- `firmware/myplank3.hex` — dated 2025-10-25; believed to be the firmware currently
  running on the cyberdeck. No matching JSON export exists for 2 or 3.

Keyboard source, extracted from the two firmware source archives on the share:

- `source/myplank/keyboards/kb/` — from `myplank_source.zip` (2025-08-26), matches `myplank.json`.
- `source/myplank1/keyboards/kb/` — from `myplank.zip` (2025-10-25), matches `myplank1.json`.

Each archive was a snapshot of the QMK tree with the board under `keyboards/kb`;
the archives themselves are kept in `archives/`:

- `archives/myplank_source.zip` — 2025-08-26, matches `myplank.json`.
- `archives/myplank.zip` — 2025-10-25, matches `myplank1.json` (and likely `myplank3.hex`).

The two archives differ only in `keyboards/kb/keymaps/default/keymap.c`
(the base-layer bottom row).

## Layout

4×12 matrix (48 keys). The keymap has 5 active layers (base, nav, fn, num, sym)
out of 16 configurator slots. Matrix pins: rows F4 F5 F6 F7, cols
D1 D0 D4 C6 D7 E6 B4 B5 B6 B2 B3 B1, COL2ROW.

## Difference between myplank and myplank1

Base layer bottom row only:

- `[3,6]` (legend "fnc"): `KC_SPC` → `MO(3)`
- `[3,7]` (legend "spc"): `MO(3)` → `KC_SPC`
- `[3,9]` (legend "nav"): `KC_RGUI` → `KC_RALT`
- `[3,10]`: `KC_RALT` → `KC_RGUI`
