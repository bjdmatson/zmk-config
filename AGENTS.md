# AGENTS.md — ZMK Corne 5-Column (`nice_nano_v2`)

Guide for AI agents maintaining this keyboard firmware repository.

## Hardware & Environment
- **Keyboard:** Typeractive Corne wireless split, **5 columns × 3 rows + 3 thumb keys per side** (**36 keys total**, `&foostan_corne_5col_layout`).
- **MCUs & Displays:** `nice_nano_v2` (left and right) with `nice_view_adapter` + `nice_view` (`build.yaml`).
- **Host OS & Layout Model:** macOS with the host OS set to **standard US QWERTY**. The keyboard translates base alphas to **Dvorak** in firmware so no OS-level layout install is needed. Shortcuts use macOS `Cmd` (`LGUI` / `RGUI` / `LG(...)`).
- **Active Branch:** `custom-miryoku` (Miryoku-inspired 7-layer layout).
- **Primary Use Case:** Software development and AI prompting (heavy symbol usage, brackets, arrows, quotes, underscores, colons, navigation, and shortcuts).

## Build, Flash, and ZMK Studio Workflow
- **ZMK Version:** `v0.3` (`config/west.yml`).
- **Compilation:** Handled by GitHub Actions (`.github/workflows/build.yml` + `build.yaml`), which outputs `.uf2` firmware artifacts for `corne_left` (with `studio-rpc-usb-uart` snippet), `corne_right`, and `settings_reset`. There is no local `west` toolchain required to edit configs, though any syntax errors will fail the Actions build.
- **ZMK Studio:** Enabled in `config/nice_nano_v2.conf` (`CONFIG_ZMK_STUDIO=y`, `CONFIG_ZMK_STUDIO_LOCKING=n`).
  - Connect the **left half** over USB to inspect layers and test live key swaps in ZMK Studio without flashing.
  - **Limitations:** ZMK Studio cannot inspect or modify `behaviors` (`hold-tap` timings/flavors, `mod-morph`, `macros`, `combos`). Live Studio edits are stored in flash settings and will be overwritten by reflashing (or conversely, existing flash settings can mask newly flashed keymap edits until **Restore Stock Settings** is run in Studio).
  - Keep `display-name` defined on every layer in `config/nice_nano_v2.keymap` so ZMK Studio renders clean layer names.
- **Deprecated Tooling:** `nickcoutsos/keymap-editor` is deprecated; edit `config/nice_nano_v2.keymap` and `config/nice_nano_v2.conf` directly.

## Key Position Index Map (36 Keys)
Use these exact indices for `hold-trigger-key-positions` and `combos`:

```text
Left Hand                         Right Hand
 0   1   2   3   4   (Top)         5   6   7   8   9
10  11  12  13  14   (Home)       15  16  17  18  19
20  21  22  23  24   (Bottom)     25  26  27  28  29
        30  31  32   (Thumbs)     33  34  35
```

- Left half keys: `0..4, 10..14, 20..24, 30..32`
- Right half keys: `5..9, 15..19, 25..29, 33..35`

## Layer Architecture (`config/nice_nano_v2.keymap`)
| # | Name | Trigger (from `Base`) | Purpose |
|---|------|-----------------------|---------|
| `0` | `Base` | Default | Dvorak alphas, home-row mods (`A O E U I` / `D H T N S` + `Y`/`F` Meh), 6 thumb layer-taps |
| `1` | `Numbers` | Left Middle (`TAB`) | Right-hand numpad (`789/456/123`), `0`/`.`/`ENTER` on right thumbs, `=`/`,`, `+ - * /` |
| `2` | `Navigation` | Left Inner (`SPACE`) | Right-hand Vim arrows (`H T N S`), `Home/PgDn/PgUp/End`, macOS `Cmd+Z/X/C/V/Shift+Z`, `CAPS` |
| `3` | `Mouse` | Left Outer (`DELETE`) | Right-hand `&mmv` movement, `&msc` scrolling, `MB1/MB2/MB3` on right thumbs, `Cmd+Z/X/C/V` |
| `4` | `Symbols` | Right Inner (`BACKSPACE`) | Full 2-handed coding symbol layout (mirrored brackets top, operators home, `->`/`=>`/`$`/`` ` ``/`%` bottom, `DEL`/`TAB`/`SPACE` left thumbs) |
| `5` | `Media` | Right Middle (`ENTER`) | Bluetooth profiles (`BT_SEL 0..4`, `BT_CLR`, `OUT_TOG`), media/brightness/lock, `gresc` |
| `6` | `Func` | Right Outer (`ESCAPE`) | Left-hand `F1–F12` numpad, right-hand home-row modifiers |

## Behavior Design Conventions
1. **Home-Row Mods (`lh_balanced` / `rh_balanced`):**
   - Used for `Ctrl`, `Alt`, `Gui`, `Meh`, and `Hyper` on `Base`.
   - Must use `flavor = "balanced"` with `hold-trigger-key-positions` and `hold-trigger-on-release` (Urob timeless pattern). Never revert these to `tap-preferred`, as that forces a full `tapping-term-ms` wait on every opposite-hand shortcut.
   - Use `require-prior-idle-ms` (~`140ms`) to avoid accidental holds while rolling letters.
2. **Home-Row Shift (`lh_shift` / `rh_shift`):**
   - Separate from `lh_balanced` / `rh_balanced` so `Shift` (`A`, `S`) has `require-prior-idle-ms = <0>` and a crisp `tapping-term-ms` (`200ms`). This prevents dropped capitals in `camelCase`, `PascalCase`, and after `Space`.
3. **Thumb Layer-Taps (`thumb_lt`):**
   - Custom `hold-tap` (`bindings = <&mo>, <&kp>`) with `flavor = "balanced"` and `quick-tap-ms = <175>` (so double-tap-hold repeats `Space`, `Backspace`, and `Delete`).
   - Do **not** add `hold-trigger-key-positions` or `require-prior-idle-ms` to `thumb_lt`; thumb layers must trigger immediately regardless of typing cadence or which hand presses next.
4. **Zero-Lag Symbols:**
   - Avoid `tap-dance` for common coding sequences like `->` (it introduces `tapping-term-ms` lag); use dedicated keys/macros (`&dash_arrow`, `&equal_arrow`) or `mod-morph` (`<(MOD_LSFT|MOD_RSFT)>`) instead.
   - `Symbols` (`layer 4`) intentionally drops upper-layer home-row modifiers so all 30 main keys provide unshifted, single-tap access to coding symbols and idioms.
   - Keep `LALT` consistent across `Base` and upper layers (avoid mixing `LALT` and `RALT`).

## Agent Checklist Before Committing Keymap Changes
1. Verify every layer in `keymap` has **exactly 36 bindings** (10 + 10 + 10 + 6).
2. Confirm all `#include` headers (`behaviors.dtsi`, `bt.h`, `keys.h`, `outputs.h`, `pointing.h`) cover every binding used and target ZMK `v0.3`.
3. Check for unused behaviors or duplicate labels.
4. Keep `AGENTS.md` updated if layer indices, thumb assignments, or behavior conventions change.
