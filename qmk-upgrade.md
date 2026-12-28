# Upgrading QMK: notes (2026-12-28)

**Decision: stay on 0.22.14** (qmk_firmware `0379d1f59e`, Nov 2023). It works.

`mycorne/ari` was ported to 0.35.2 in a separate copy. It compiles, but was
never flashed or tested on the keyboard. `rani` and `ari230904` were not ported.

## Reason to upgrade later

**Flow Tap** (`FLOW_TAP_TERM`): treats tap/hold keys as plain taps during fast typing.
`MOD_SPC` is a layer-tap and `HOLD_ON_OTHER_KEY_PRESS` is on, so a letter pressed before
Space is released can come out as a number or a modifier. Worth it if that happens often.
Enter (`NAV_ENT`) is not covered by default, it needs `is_flow_tap_key()`.

Others: TrackPoint click and drag-scroll fixes, Speculative Hold (instant Shift on
`SHF_TAB`), Chordal Hold, built-in Layer Lock (we have our own), Community Modules.

## Changes needed for 0.35.2

- `info.json` -> `keyboard.json`; move `features.lto` to `build.lto`
- `config.h`: remove the `BOOTMAGIC_LITE_*` defines
- `color.h` / `color.c` hide QMK's own `color.h`: rename (used `led_color.*`), also in
  the includes and `rules.mk`
- `oled.c`: rename the type `mod_t` (used `oled_mod_t`)
- `keymap.c`, mouse keys: `KC_BTN1` -> `MS_BTN1`, `KC_MS_L/D/U/R` -> `MS_LEFT/DOWN/UP/RGHT`,
  `KC_WH_L/D/U/R` -> `MS_WHLL/WHLD/WHLU/WHLR`
- The local `PAL_MODE_OUTPUT_OPENDRAIN` edit in `ps2_io.c` was not needed
- `qmk config user.keyboard` must name an existing keyboard (it was `navigator/ari`)
- `make` can exit 0 without building anything: check that the `.uf2` is new

Check on the keyboard: OLEDs (`OLED_DISPLAY_128X32` was removed from QMK, width and height
are still set), TrackPoint, LEDs, one-shot keys, resize keys. Saved settings may reset.

## Testing safely

On ari-popos, `~/qmk_upgrade_test` has `current-working-0.22.14.uf2`, `new-0.35.2.uf2`
and `upgrade.patch` (all the changes above).

Flash **both** halves with the same version, USB into each in turn (BOOT button on the
controller for the left one). Unplug USB before touching the cable between the halves.
To go back, flash the old `.uf2` to both; the BOOT button works even if the firmware does not start.

## Freeze after flashing (0.22.14)

After flashing the right half, the keyboard freezes on its first start: power it off and on
once. A normal restart (`QK_RBT`) is fine. Cause not found. One suspect is `ps2_vendor.c`:
when its receive queue is full, the interrupt handler returns without reading the data, so it
can fire forever. The code is the same in 0.35.2, so an upgrade may not help.
