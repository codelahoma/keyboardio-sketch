# Atreus2 Firmware Configuration

## Plugins

| Plugin | Purpose |
|--------|---------|
| Qukeys | Dual-function keys (tap vs hold) |
| EEPROMSettings | Store settings in EEPROM |
| Focus | Serial communication with host |
| FocusEEPROMCommand | EEPROM commands via Focus |
| FocusSettingsCommand | Settings commands via Focus |
| OneShot | Sticky modifiers and layers |
| EscapeOneShot | Cancel OneShot with Escape |
| MouseKeys | Mouse emulation |
| Macros | Custom macro actions |

---

## Custom Key Definitions

### Modifier Combos

| Key | Definition |
|-----|------------|
| `Key_MyHyper` | Ctrl+Alt+Shift+Gui |
| `Key_Magic` | Ctrl+Alt+Gui |
| `Key_Meh` | Ctrl+Alt+Shift |
| `Key_CommandShift` | Shift+Gui |

### Shifted Symbols

| Key | Output |
|-----|--------|
| `Key_Exclamation` | ! |
| `Key_At` | @ |
| `Key_Hash` | # |
| `Key_Dollar` | $ |
| `Key_Percent` | % |
| `Key_Caret` | ^ |
| `Key_And` | & |
| `Key_Star` | * |
| `Key_LeftParen` | ( |
| `Key_RightParen` | ) |
| `Key_Plus` | + |
| `Key_Underscore` | _ |
| `Key_Colon` | : |
| `Key_Tilde` | ~ |
| `Key_LCBracket` | { |
| `Key_RCBracket` | } |

### Media Keys

| Key | Action |
|-----|--------|
| `Key_PrevTrack` | Previous track |
| `Key_NextTrack` | Next track |
| `Key_PlayPause` | Play/Pause |
| `Key_VolUp` / `Key_VolumeUp` | Volume up |
| `Key_VolDn` / `Key_VolumeDown` | Volume down |
| `Key_Mute` | Mute |

### Aliases

| Key | Maps To |
|-----|---------|
| `Key_BSpc` | Backspace |
| `Key_Up` | UpArrow |
| `Key_Down` | DownArrow |
| `Key_Left` | LeftArrow |
| `Key_Right` | RightArrow |
| `MO(n)` | ShiftToLayer(n) |
| `TG(n)` | LockLayer(n) |

---

## Layers

| Index | Name | Purpose |
|-------|------|---------|
| 0 | `_QWERTY` | Base QWERTY layout |
| 1 | `_LOWER` | Symbols & navigation (right hand) |
| 2 | `_RAISE` | Media controls & misc |
| 3 | `_MOUSE` | Mouse emulation |
| 4 | `_FUNCTION` | F1-F24 keys |
| 5 | `_PUNCNUMB` | Numbers & punctuation |
| 6 | `_NUMPAD` | Numpad layout (right hand) |
| 7 | `_EMPTY` | Transparent layer |

---

## Plugin Configuration

### OneShot

```
enableAutoModifiers() - Auto-release modifiers after next keypress
```

### MouseKeys

```
speed = 10
accelDelay = 35
```

### Qukeys

```
setOverlapThreshold(100)   // default: 80
setMaxIntervalForTapRepeat(0)
```

### Qukey Mappings (hold behavior)

| Key | Position | Hold Action |
|-----|----------|-------------|
| R | (0,3) | Meh |
| U | (0,8) | Meh |
| A | (1,0) | Hyper |
| S | (1,1) | → _PUNCNUMB layer |
| D | (1,2) | → _LOWER layer |
| F | (1,3) | Command |
| G | (1,4) | Option |
| H | (1,7) | Option |
| J | (1,8) | Command |
| K | (1,9) | → _RAISE layer |
| L | (1,10) | → _PUNCNUMB layer |
| ; | (1,11) | Hyper |
| C | (2,2) | → _NUMPAD layer |
| V | (2,3) | Magic |
| B | (2,4) | CommandShift |
| N | (2,7) | CommandShift |
| M | (2,8) | Magic |
| Esc | (3,3) | Control |

---

## Macros

| ID | Name | Action |
|----|------|--------|
| 0 | `MACRO_QWERTY` | Move to _QWERTY layer (legacy) |
| 1 | `MACRO_VERSION_INFO` | Type firmware version string |
