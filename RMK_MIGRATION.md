# RMK Migration Guide — Typeractive Corne 5-Column (`nice!nano v2`)

Instructions for an AI agent to implement a feature-parity **RMK (Rust Mechanical Keyboard)** firmware clone of the ZMK layout in this repository so the user can evaluate RMK + Vial against ZMK.

---

## 0. Branching & Safety Prerequisites (Do This First)

1. **Create a new branch off `custom-miryoku`** (do **not** branch off `main` and do **not** modify `custom-miryoku`):
   ```bash
   git fetch origin
   git checkout custom-miryoku
   git checkout -b rmk-migration custom-miryoku
   ```
2. **Preserve ZMK rollback artifacts first:** Before flashing RMK, remind the user to run/download the latest `custom-miryoku` GitHub Actions artifacts so they have:
   - `corne_left-nice_nano_v2-zmk.uf2`
   - `corne_right-nice_nano_v2-zmk.uf2`
   - `settings_reset-nice_nano_v2-zmk.uf2`
3. **Read [AGENTS.md](./AGENTS.md) and [config/nice_nano_v2.keymap](./config/nice_nano_v2.keymap)** on `custom-miryoku` as the authoritative layout specification.

---

## 1. Hardware & Firmware Constraints

- **Keyboard:** Typeractive wireless Corne, **5 columns × 3 rows + 3 thumb keys per side** (**36 keys total**).
- **Controllers:** Dual `nice!nano v2` (`nrf52840`) with Adafruit nRF52 UF2 bootloader (`SoftDevice S140`).
- **Displays:** `nice!view` (Sharp Memory LCD `LS013B7DH03` over SPI: `CS=P0.06`, `MOSI=P0.17`, `SCK=P0.20`).
- **Host OS Model:** **macOS set to standard US QWERTY.** Firmware outputs **Dvorak** alphas and macOS `Cmd` (`LGUI`/`RGUI`) shortcuts directly—no OS-level layout required.

### Critical Hardware & Bootloader Rules
- **Respect the Adafruit UF2 Bootloader:** Configure `memory.x` for `nrf52840` with the Adafruit bootloader offset (`FLASH : ORIGIN = 0x00001000, LENGTH = 1020K`, `RAM : ORIGIN = 0x20000008, LENGTH = 255K` — verify against RMK's current `nice!nano` template) and enable RMK's `adafruit_bl` feature so `cargo make uf2 --release` outputs drag-and-drop `.uf2` files. Never instruct the user to run a raw SWD chip erase (`probe-rs erase`) unless they want to re-flash the Adafruit bootloader.
- **Matrix Pinout Verification:** Verify the exact `nice!nano v2` (`pro_micro` → `P0_xx` / `P1_xx`) row and column pins against upstream ZMK `corne.dtsi` / `corne_left.overlay` / `corne_right.overlay` and Typeractive's Corne 5-column docs. Note that 5-column Corne boards typically use the standard 4×6 Corne PCB wiring with the outer column snapped off/unpopulated—verify which column index is unpopulated on left vs. right before mapping the 5×3 + 3 matrix!
- **Reserved `nice!nano` Pins:** Do **not** assign `P0.04` (battery ADC) to the key matrix. Handle `P0.13` (external VCC power gate) appropriately for deep sleep / battery life.
- **Split Safety:** Never connect a TRRS cable between halves when batteries are connected; split communication is **BLE only**.

### Phased Strategy for `nice!view`
RMK's `keyboard.toml` built-in `[display]` options target I2C OLED drivers (`ssd1306`, `sh1106`, etc.), **not** SPI Sharp Memory LCDs (`nice!view`).
- **Phase 1 (Ship First):** Get a clean, working **BLE split + Vial + 7-layer Dvorak** `.uf2` pair compiling and flashing first without blocking on `nice!view`.
- **Phase 2 (Follow-Up):** Once typing, BLE, and Vial are verified on hardware, add a custom Rust `DisplayProcessor` using an SPI Sharp Memory LCD driver (`embedded-graphics`) for `nice!view`.

---

## 2. Project Scaffolding & Toolchain

1. Check the latest stable RMK release (`0.9.x` or newer) and `rmkit` docs (`https://rmk.rs`) before writing `Cargo.toml` / `keyboard.toml` so field names match the exact RMK version you install.
2. Standard RMK dependencies/features for this target:
   - `rmk` with `nrf52840_ble`, `split`, `adafruit_bl`, and persistent storage (`storage`) enabled for Vial.
   - Toolchain: `rustup target add thumbv7em-none-eabihf`, `cargo-make`, `cargo-hex-to-uf2` (or `rmkit` / `flip-link` per current RMK docs).
3. Configure **two split `.uf2` build targets**:
   - **Central (Left Half)** (`central_side = "left"`): BLE host + BLE peripheral receiver + USB/BLE Vial server.
   - **Peripheral (Right Half)**: BLE split peripheral sender.
4. Add/update a GitHub Actions workflow on `rmk-migration` (`.github/workflows/build.yml`) to compile both `left` and `right` `.uf2` artifacts automatically on push, mirroring the ZMK workflow convenience.

---

## 3. Exact Behavior & Timing Parity Rules

Replicate the ZMK behaviors from `custom-miryoku` using RMK's `[behavior.morse]` engine (check exact TOML/Rust key names in your RMK version):

| ZMK Behavior | Keys Using It | Required RMK Equivalent |
|---|---|---|
| `lh_balanced` / `rh_balanced` | `O, E, U, I, Y` and `F, D, H, T, N` (`Ctrl`, `LALT`, `Gui`, `Meh`, `Hyper`) | Morse profile `HRM`: `permissive_hold = true`, `unilateral_tap = true` (bilateral hand-locking), `hold_timeout = "260ms"`, Flow Tap enabled (`prior_idle_time ≈ 140ms`). |
| `lh_shift` / `rh_shift` | `A` (`LShift`), `S` (`RShift`) | Morse profile `SHIFT`: `permissive_hold = true`, `unilateral_tap = true`, `hold_timeout = "200ms"`, **prior-idle suppression disabled (`0ms`)** so capitals in `camelCase` / after `Space` never drop. |
| `thumb_lt` | All 6 thumbs (`30–35`) | Morse profile `THUMB`: `permissive_hold = true`, `hold_timeout = "200ms"`, quick-tap repeat enabled (`~175ms`), **no `unilateral_tap` and no `prior_idle_time`**. |
| `caps-lock` combo | `A + S` (`10 + 19`) | RMK combo triggering `CapsWord`. |
| `dash_arrow` / `equal_arrow` | Layer 4 keys `26` and `25` | RMK macros sending `- >` (`->`) and `= >` (`=>`). |

> **Important Vial Caveat:** Document in the repo which parameters Vial can edit live (keymaps, macros, combos, key overrides, basic `MT`/`LT`) vs. which RMK Morse settings (`unilateral_tap`, `enable_flow_tap`, `prior_idle_time`, per-key profiles) remain statically defined in `keyboard.toml` / Rust.

---

## 4. Exact 36-Key Layout Reference (All 7 Layers)

Key indices (`0–35`):
```text
Left Hand                         Right Hand
 0   1   2   3   4   (Top)         5   6   7   8   9
10  11  12  13  14   (Home)       15  16  17  18  19
20  21  22  23  24   (Bottom)     25  26  27  28  29
        30  31  32   (Thumbs)     33  34  35
```

### Layer 0 — `Base` (Dvorak on QWERTY Host)
- **Top:** `;` `,` `.` `P` `HRM(Meh, Y)` | `HRM(Meh, F)` `G` `C` `R` `L`
- **Home:** `SHIFT(LShift, A)` `HRM(LCtrl, O)` `HRM(LAlt, E)` `HRM(LGui, U)` `HRM(Hyper, I)` | `HRM(RHyper, D)` `HRM(RGui, H)` `HRM(LAlt, T)` `HRM(RCtrl, N)` `SHIFT(RShift, S)`
- **Bottom:** `'` `Q` `J` `K` `X` | `B` `M` `W` `V` `Z`
- **Thumbs:** `THUMB(L3, DEL)` `THUMB(L1, TAB)` `THUMB(L2, SPACE)` | `THUMB(L4, BSPC)` `THUMB(L5, ENT)` `THUMB(L6, ESC)`

### Layer 1 — `Numbers` (Hold Left Middle Thumb `31`)
- **Top:** `NO` `NO` `NO` `NO` `LMeh` | `/` `7` `8` `9` `+`
- **Home:** `LShift` `LCtrl` `LAlt` `LGui` `LHyper` | `=` `4` `5` `6` `-`
- **Bottom:** `NO` `NO` `NO` `NO` `NO` | `,` `1` `2` `3` `*`
- **Thumbs:** `NO` `NO` `NO` | `.` `0` `ENT`

### Layer 2 — `Navigation` (Hold Left Inner Thumb `32`)
- **Top:** `NO` `NO` `NO` `NO` `LMeh` | `Cmd+Shift+Z` `Cmd+C` `Cmd+V` `Cmd+X` `Cmd+Z`
- **Home:** `LShift` `LCtrl` `LAlt` `LGui` `LHyper` | `CAPS` `LEFT` `DOWN` `UP` `RIGHT`
- **Bottom:** `NO` `NO` `NO` `NO` `NO` | `NO` `HOME` `PGDN` `PGUP` `END`
- **Thumbs:** `NO` `NO` `NO` | `TRNS` `TRNS` `TRNS`

### Layer 3 — `Mouse` (Hold Left Outer Thumb `30`)
- **Top:** `NO` `NO` `NO` `NO` `LMeh` | `Cmd+Shift+Z` `Cmd+C` `Cmd+V` `Cmd+X` `Cmd+Z`
- **Home:** `LShift` `LCtrl` `LAlt` `LGui` `LHyper` | `NO` `MS_L` `MS_D` `MS_U` `MS_R`
- **Bottom:** `NO` `NO` `NO` `NO` `NO` | `NO` `WH_L` `WH_D` `WH_U` `WH_R`
- **Thumbs:** `NO` `NO` `NO` | `BTN1` `BTN2` `BTN3`

*(Tune `mouse_key_interval` and `mouse_wheel_interval` in `[rmk]` so pointer speed feels natural.)*

### Layer 4 — `Symbols` (Hold Right Inner Thumb `33`)
Full two-handed coding layout (home-row modifiers intentionally omitted):
- **Top:** `~` `[` `{` `(` `<` | `>` `)` `}` `]` `\`
- **Home:** `#` `!` `*` `=` `-` | `/` `_` `:` `"` `+`
- **Bottom:** `^` `@` `&` `|` `?` | `Macro(=>)` `Macro(->)` `$` `` ` `` `%`
- **Thumbs:** `DEL` `TAB` `SPACE` | `TRNS` `ENT` `ESC`

### Layer 5 — `Media` (Hold Right Middle Thumb `34`)
- **Top:** `BLE_0` `BLE_1` `BLE_2` `BLE_3` `BLE_4` | `RMeh` `~ / ESC (gresc or ESC)` `NO` `NO` `NO`
- **Home:** `MUTE` `VOLD` `VOLU` `NO` `OUT_TOG` | `RHyper` `RGui` `LAlt` `RCtrl` `RShift`
- **Bottom:** `Ctrl+Cmd+Q` `BRID` `BRIU` `NO` `BLE_CLR` | `NO` `NO` `NO` `NO` `NO`
- **Thumbs:** `MPRV` `MNXT` `MPLY` | `NO` `NO` `NO`

*(Map RMK's equivalent BLE profile selection / output toggle / clear-bonds keycodes, plus a `Bootloader` key if desired for easy reflashing without tweezers/buttons.)*

### Layer 6 — `Func` (Hold Right Outer Thumb `35`)
- **Top:** `F10` `F7` `F8` `F9` `NO` | `NO` `NO` `NO` `NO` `NO`
- **Home:** `F11` `F4` `F5` `F6` `NO` | `RHyper` `RGui` `LAlt` `RCtrl` `RShift`
- **Bottom:** `F12` `F1` `F2` `F3` `NO` | `NO` `NO` `NO` `NO` `NO`
- **Thumbs:** `NO` `NO` `NO` | `NO` `NO` `NO`

---

## 5. Vial Integration & Testing Checklist

1. Generate/provide `vial.json` matching the 36-key 5-column Corne layout so Vial displays keys cleanly (no ghost 6th column keys).
2. Configure a safe Vial unlock combo (e.g., holding outer corners or inner keys) if Vial security locking is enabled.
3. Verify locally before pushing:
   - Both `left` (central) and `right` (peripheral) `.uf2` targets compile cleanly.
   - GitHub Actions workflow passes and uploads both `.uf2` artifacts.
4. Provide the user with flashing + rollback steps:
   - **ZMK → RMK:** Double-tap reset on both halves → flash `settings_reset-nice_nano_v2-zmk.uf2` → double-tap reset → flash RMK `left.uf2` / `right.uf2` → Forget & re-pair in macOS Bluetooth.
   - **RMK → ZMK (Rollback):** Double-tap reset on both halves → flash `settings_reset-nice_nano_v2-zmk.uf2` → double-tap reset → flash saved ZMK `.uf2` files → Forget & re-pair in macOS Bluetooth.
