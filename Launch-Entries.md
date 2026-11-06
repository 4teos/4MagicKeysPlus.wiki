The agent starts an application on a hotkey. An entry is a subkey of `HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\4MagicKeysPlus\Parameters\Hotkeys` with:

| Value | Type | |
|-------|------|-|
| `VkKey` | DWORD | Windows virtual-key code of the hotkey ([list](https://learn.microsoft.com/windows/win32/inputdev/virtual-key-codes)) |
| `VkModifier` | DWORD | optional modifiers, default `0`: `1` Alt, `2` Ctrl, `4` Shift, `8` Win (sum them) |
| `Path` | SZ | what to start: an executable, shortcut, ... |
| `Comment` | SZ | optional label used in the agent log |

Both `VkKey` and `Path` are needed; a subkey with exactly one of the two gets a warning in the agent log. Example, a calculator on F16 (virtual-key `0x7F`):

```
reg add "HKLM\SYSTEM\CurrentControlSet\Services\4MagicKeysPlus\Parameters\Hotkeys\Launch_00_7F" /v VkKey /t REG_DWORD /d 0x7F /f
reg add "HKLM\SYSTEM\CurrentControlSet\Services\4MagicKeysPlus\Parameters\Hotkeys\Launch_00_7F" /v Path /t REG_SZ /d "C:\Windows\System32\calc.exe" /f
```

The agent reads the entries at start and registers the hotkeys; restart it after changes. The agent sees ordinary Windows keystrokes, so Fn cannot be a part of a hotkey directly (map Fn+key to a free key such as F20 with a rule and launch on that). Hotkey registration errors and other problems go to `%LOCALAPPDATA%\4MagicKeysPlus\agent.log`.
