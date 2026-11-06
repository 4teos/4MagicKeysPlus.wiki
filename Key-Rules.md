The driver has no built-in key mappings. Everything - Fn combinations, media keys, modifier swaps - is a rule under the profile of the keyboard:

```
HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\4MagicKeysPlus\Parameters\Keyboards\<profile>\Rules\<subkey>
```

The subkey name does not matter to the driver; the convention is the 8-digit hex of `Source` (`01000041`), which also keeps two rules from sharing a source. Values:

| Value | Type | |
|-------|------|-|
| `Source` | DWORD | what is remapped |
| `Target` | DWORD | what it becomes |
| `FnLockAware` | DWORD | optional, default `0` (see below) |
| `Comment` | SZ | optional, ignored by the driver; the configuration app writes the text of the rule it saves here (`Fn+F1 -> Brightness Down`) |

A subkey without both `Source` and `Target` is not a key rule and is ignored. Rules the driver cannot interpret are ignored too, as are rules beyond the first 128.

## Source and Target encoding

Both are the same 32-bit value:

```
bits  0-15   code: a HID key code (see the HID Key Code Reference), F0 = Eject, F1 = Fn, F2 = Lock (Source only),
             or, in a Target with the consumer flag, a Consumer Control usage
bits 16-23   modifier mask (see Modifier Bits in the HID Key Code Reference)
bit  24      Source: "only while Fn is held" (Fn layer)
             Target: the code is a Consumer Control usage, not a key
bits 25-31   reserved, a rule with any of these set is ignored
```

The key codes and the modifier bits are listed in the [HID Key Code Reference](HID-Key-Code-Reference).

Supported rule shapes:

| Source | Target | Example |
|--------|--------|---------|
| key | key (optionally plus modifiers) | `Source=0x68` (F13), `Target=0x46` (Print Screen) |
| key | modifiers only | `Source=0x01000068`, `Target=0x00030000` (Fn+F13 -> Ctrl+Shift) |
| key | consumer usage | `Source=0x01000041`, `Target=0x010000CD` (Fn+F8 -> Play/Pause) |
| modifier(s) | modifier(s) | `Source=0x00040000`, `Target=0x00080000` (Left Alt -> Left Cmd) |
| modifier(s) | Fn / Eject | `Source=0x00010000`, `Target=0xF1` (Left Ctrl -> Fn) |
| Fn / Eject / Lock | modifier(s) | `Source=0xF1`, `Target=0x00010000` (Fn -> Left Ctrl) |
| Fn / Eject / Lock | Fn / Eject | `Source=0xF0`, `Target=0xF1` (Eject -> Fn) |
| Fn / Eject / Lock | key | `Source=0xF1`, `Target=0x49` (Fn -> Insert) |

Not supported: a key as the source together with modifiers (e.g. Cmd+L -> F12), a key mapped to Fn/Eject, anything mapped to Lock, and a modifier mapped to a key. Windows receives a modifier before the key that follows it, so a replaced combination would leak the modifier (the Start menu opening on a Win tap, Alt activating menus).

## How the rules are applied

- Each keyboard report is processed in one pass from its original state. Rules do not chain: a rule producing Fn does not trigger the Fn rules in the same report, and a swap (Alt <-> Cmd) stays a swap.
- Only the source side of a rule is cleared; the target is added.
- A Fn-layer rule (bit 24 in the source) applies while Fn is held and wins over the plain rule of the same key. Otherwise the plain rule applies, so e.g. a plain `F13 -> Print Screen` keeps working while Fn is held.
- `FnLockAware` flips the Fn requirement of a Fn-layer rule while `FnLock` is `0`. With `FnLock=1`, F8 is F8 and Fn+F8 is Play/Pause; with `FnLock=0` it is the other way round. One `Fn+F8 -> Play/Pause` rule with `FnLockAware=1` covers both. Rules without `FnLockAware` ignore `FnLock`.
- If several rules have the same source, the first one found wins. If two media keys are pressed at once, the first one wins and the other one is swallowed.
- Keys produced by Fn/Eject/Lock -> key rules are added after the key pass and are not remapped again.

Rules are read when a keyboard connects and when the driver is told to reload them; see [Applying Changes](Driver-Settings#applying-changes).

## Typical rules

The usual Apple-keyboard set (Fn combinations for the keys a Windows keyboard has, and the F-row actions). `FnLockAware` is `1` for the media rows only:

```
Fn+Left   -> Home           Source=0x01000050  Target=0x0000004A
Fn+Right  -> End            Source=0x0100004F  Target=0x0000004D
Fn+Up     -> Page Up        Source=0x01000052  Target=0x0000004B
Fn+Down   -> Page Down      Source=0x01000051  Target=0x0000004E
Fn+Return -> Insert         Source=0x01000028  Target=0x00000049
Fn+P      -> Print Screen   Source=0x01000013  Target=0x00000046
Fn+S      -> Scroll Lock    Source=0x01000016  Target=0x00000047
Fn+B      -> Pause/Break    Source=0x01000005  Target=0x00000048

Fn+F1  -> Brightness Down   Source=0x0100003A  Target=0x01000070
Fn+F2  -> Brightness Up     Source=0x0100003B  Target=0x0100006F
Fn+F7  -> Previous Track    Source=0x01000040  Target=0x010000B6
Fn+F8  -> Play/Pause        Source=0x01000041  Target=0x010000CD
Fn+F9  -> Next Track        Source=0x01000042  Target=0x010000B5
Fn+F10 -> Mute              Source=0x01000043  Target=0x010000E2
Fn+F11 -> Volume Down       Source=0x01000044  Target=0x010000EA
Fn+F12 -> Volume Up         Source=0x01000045  Target=0x010000E9
```

Consumer usages used above: `6F` Brightness Up, `70` Brightness Down, `B5` Scan Next Track, `B6` Scan Previous Track, `CD` Play/Pause, `E2` Mute, `E9` Volume Up, `EA` Volume Down.

Adding one rule from an administrative command prompt (Fn+F8 -> Play/Pause):

```
reg add "HKLM\SYSTEM\CurrentControlSet\Services\4MagicKeysPlus\Parameters\Keyboards\{6F1D2C3A-8B4E-4F70-9A21-5C3E7D8B0A11}\Rules\01000041" /v Source /t REG_DWORD /d 0x01000041 /f
reg add "HKLM\SYSTEM\CurrentControlSet\Services\4MagicKeysPlus\Parameters\Keyboards\{6F1D2C3A-8B4E-4F70-9A21-5C3E7D8B0A11}\Rules\01000041" /v Target /t REG_DWORD /d 0x010000CD /f
reg add "HKLM\SYSTEM\CurrentControlSet\Services\4MagicKeysPlus\Parameters\Keyboards\{6F1D2C3A-8B4E-4F70-9A21-5C3E7D8B0A11}\Rules\01000041" /v FnLockAware /t REG_DWORD /d 1 /f
```

Other examples: swap Left Alt and Left Cmd needs two rules (`0x00040000 -> 0x00080000` and `0x00080000 -> 0x00040000`); Eject as Fn is `0xF0 -> 0xF1`; Fn typing Insert is `0xF1 -> 0x49`; Lock typing Insert is `0xF2 -> 0x49`.

The configuration app edits the rules of the selected keyboard, so hand editing is meant for development and for advanced users.
