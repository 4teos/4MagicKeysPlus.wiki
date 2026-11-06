The settings belong to a keyboard, not to the driver: every physical keyboard has a profile, a subkey of

```
HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\4MagicKeysPlus\Parameters\Keyboards\<profile>
```

The name of the subkey does not matter to the driver (the configuration app names it by a GUID in braces, and lists only the profiles that are named so and have a `Model`). Values:

| Value | Type | |
|-------|------|-|
| `Identities` | MULTI_SZ | how the driver recognizes the keyboard, see below |
| `FnLock` | DWORD | optional, default `0`, see [FnLock](Driver-Settings#fnlock-dword) |
| `Rules` | subkey | the key rules of the keyboard, see [Key Rules](Key-Rules) |
| `Layout` | SZ | optional, `Ansi` or `Iso` (default), for the configuration app, ignored by the driver; how the picture of the keyboard is drawn |
| `Index` | DWORD | optional, default `1`, for the configuration app, ignored by the driver; tells apart the keyboards of one model: the app shows a keyboard by its model, followed by the index in brackets from 2 up |
| `Model` | DWORD | the USB product ID of the model (`0x0267` A1644, `0x026C` A1843, `0x029A` A2449, `0x029C` A2450, `0x029F` A2520, `0x0321` A3118, `0x0322` A3119, `0x0320` A3203), for the configuration app, ignored by the driver |

An identity is a text in upper case: `bt:` and the 12 hex digits of the Bluetooth address of the keyboard (`bt:C4141104498E`), or `usb:` and its serial number (`usb:F0T125100BWJKPGAS`). One keyboard has both: Windows sees its cable and its Bluetooth pairing as unrelated devices, so a profile lists both, and then the keyboard has the same settings whichever way it is connected.

When a keyboard connects the driver works out its identity (the address from the instance ID of the paired Bluetooth device, the serial number from the instance ID of the USB device the interface belongs to; the Debug build prints it) and takes the first profile that lists it, ignoring case. A keyboard that has no profile, or no identity (a USB device without a serial number), gets the default settings of its model (see [Default Settings](Default-Settings)), or no rules and Fn Lock off when the model has none. A profile that lists the identity is never mixed with them, even if it has no rules. List an identity in one profile only. The older `Parameters\Rules` and `Parameters\FnLock` are not read any more.

The identities of your keyboards are in the instance IDs of the devices:

```powershell
Get-PnpDevice -PresentOnly | Where-Object { $_.InstanceId -match '^(USB\\VID_05AC&PID_026[7C]\\|BTHENUM\\\{00001124-.*_VID&0001004C_PID&026[7C]\\)' } | Select-Object InstanceId
```

`BTHENUM\{00001124-...}\D&15B70467&0&C4141104498E_C00000000` is `bt:C4141104498E` (the 12 digits before `_C0000000`), `USB\VID_05AC&PID_026C\F0T125100BWJKPGAS` is `usb:F0T125100BWJKPGAS`. A profile for a keyboard, from an administrative command prompt (the settings of the keyboard are under it; the rules are described in [Key Rules](Key-Rules)):

```
reg add "HKLM\SYSTEM\CurrentControlSet\Services\4MagicKeysPlus\Parameters\Keyboards\{6F1D2C3A-8B4E-4F70-9A21-5C3E7D8B0A11}" /v Identities /t REG_MULTI_SZ /d "bt:C4141104498E\0usb:F0T125100BWJKPGAS" /f
reg add "HKLM\SYSTEM\CurrentControlSet\Services\4MagicKeysPlus\Parameters\Keyboards\{6F1D2C3A-8B4E-4F70-9A21-5C3E7D8B0A11}" /v Model /t REG_DWORD /d 0x026C /f
reg add "HKLM\SYSTEM\CurrentControlSet\Services\4MagicKeysPlus\Parameters\Keyboards\{6F1D2C3A-8B4E-4F70-9A21-5C3E7D8B0A11}" /v FnLock /t REG_DWORD /d 1 /f
```
