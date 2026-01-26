# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This repository contains custom Kaleidoscope firmware sketches for Keyboardio keyboards:
- **Model 01**: `keyboardio-sketch.ino` (root directory)
- **Atreus 2**: `Atreus2/Atreus2.ino`

Kaleidoscope is the Arduino-based firmware framework for Keyboardio keyboards.

## Build Commands

### Prerequisites
Kaleidoscope must be installed at one of:
- `$KALEIDOSCOPE_DIR` (if set)
- `$ARDUINO_DIRECTORIES_USER/hardware/keyboardio/avr/libraries/Kaleidoscope`
- macOS: `~/Documents/Arduino/hardware/keyboardio/avr/libraries/Kaleidoscope`
- Linux: `~/Arduino/hardware/keyboardio/avr/libraries/Kaleidoscope`

### Building and Flashing

```bash
# Model 01 (from root directory)
make flash          # Build and flash (hold PROG key when prompted)

# Atreus 2 (from Atreus2 directory)
cd Atreus2 && make flash
```

The `make flash` command compiles and uploads. When the build completes, hold the "PROG" key on the keyboard and press Enter to flash.

## Architecture

### Sketch Structure
Each `.ino` file is a complete firmware configuration containing:
1. **Plugin includes** - Kaleidoscope plugins for features (OneShot, Qukeys, MouseKeys, LEDs, etc.)
2. **Custom key definitions** - Macros like `Key_MyHyper`, `Key_Magic`, `Key_CommandShift`
3. **Layer enum** - Named layer indices (PRIMARY, FUNCTION, NUMPAD, etc.)
4. **Keymap definitions** - `KEYMAPS()` macro with `KEYMAP_STACKED` for each layer
5. **Plugin initialization** - `KALEIDOSCOPE_INIT_PLUGINS()` order matters for plugin precedence
6. **setup()** - Plugin configuration (Qukeys, MouseKeys, LED settings, OneShot)
7. **loop()** - Just calls `Kaleidoscope.loop()`

### Key Plugins Used
- **OneShot** - Sticky modifiers (OSM) and layer shifts (OSL)
- **Qukeys** - Dual-function keys (tap vs hold behavior)
- **TapDance** - Multi-tap key behaviors
- **MouseKeys** - Mouse emulation via keyboard
- **LED plugins** - Various LED effects (Rainbow, Chase, Heatmap)
- **Macros** - Custom macro actions

### Layer System
Layers are 0-indexed. Use:
- `ShiftToLayer(n)` / `MO(n)` - Momentary layer switch while held
- `LockLayer(n)` / `TG(n)` - Toggle layer on/off
- `OSL(n)` - OneShot layer (active for next keypress only)
- `___` - Transparent (falls through to lower layer)
- `XXX` - Blocked key

### Modifier Chords
Keys can be chorded with modifiers: `LCTRL()`, `LSHIFT()`, `LALT()`, `LGUI()`, `RALT()`

Example: `LCTRL(LALT(Key_Delete))`

## Board Configuration

- Model 01 FQBN: `keyboardio:avr:model01` (sketch.json)
- Atreus 2 FQBN: `keyboardio:avr:atreus` (Atreus2/sketch.yaml)
