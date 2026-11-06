All settings are in the registry at:

```
HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\4MagicKeysPlus\Parameters
```

The profiles of the keyboards are under `Keyboards` (see [Keyboard Profiles](Keyboard-Profiles)) and the default settings of the models under `Defaults` (see [Default Settings](Default-Settings)); nothing else is read. The profile of a keyboard (or the defaults of its model) is read when the keyboard connects and when the driver is told to reload (see below).

## Applying Changes

The configuration app does this for you. After changing the registry by hand, apply the changes in one of these ways:

- Tell the driver to reload (below). It looks up the profile of every connected keyboard again (or the default settings of its model, when it has none) and applies it, to all of them at once.
- Or restart the device (Administrative command prompt):

  ```
  pnputil /restart-device /deviceid "BTHENUM\{00001124-0000-1000-8000-00805f9b34fb}_VID&0001004c_PID&026C"
  ```

  Replace the device instance ID with the appropriate one for your keyboard model. You can also disconnect/reconnect the keyboard or reboot.

**Control device.** While at least one keyboard is connected, the driver has a device `\\.\4MagicKeysPlus`, open to administrators and SYSTEM only. The request `IOCTL_MKP_RELOAD_CONFIG` (`0x0022A000`, `CTL_CODE(FILE_DEVICE_UNKNOWN, 0x800, METHOD_BUFFERED, FILE_WRITE_ACCESS)`) makes the driver reload. It takes no input; the optional output is three DWORDs: the rules read, the rules the driver could interpret (both summed over the keyboards) and the number of keyboards. The definitions are in `4MagicKeysPlusDriver\DriverInterface.h`.

Open the device, send the request and close the handle at once; never keep it open. An open handle keeps the device alive after the last keyboard is gone, which blocks unloading the driver (an update then needs a reboot) and makes reloading fail the next time a keyboard connects. `CreateFile` fails with error 2 when no keyboard is connected or the driver is older than this feature, and with error 5 when not elevated.

For example, from an elevated Windows PowerShell 5.1:

```powershell
Add-Type -TypeDefinition @"
using System;
using System.ComponentModel;
using System.Runtime.InteropServices;
using Microsoft.Win32.SafeHandles;

public static class MagicKeysDriver {
    [DllImport("kernel32.dll", SetLastError = true, CharSet = CharSet.Unicode)]
    static extern SafeFileHandle CreateFile(string name, uint access, uint share, IntPtr security, uint disposition, uint flags, IntPtr template);

    [DllImport("kernel32.dll", SetLastError = true)]
    static extern bool DeviceIoControl(SafeFileHandle device, uint code, IntPtr input, uint inputSize, uint[] output, uint outputSize, out uint returned, IntPtr overlapped);

    public static uint[] Reload() {
        using (SafeFileHandle device = CreateFile(@"\\.\4MagicKeysPlus", 0x40000000, 3, IntPtr.Zero, 3, 0, IntPtr.Zero)) {
            if (device.IsInvalid) throw new Win32Exception(Marshal.GetLastWin32Error());
            uint[] result = new uint[3];
            uint returned;
            if (!DeviceIoControl(device, 0x0022A000, IntPtr.Zero, 0, result, 12, out returned, IntPtr.Zero))
                throw new Win32Exception(Marshal.GetLastWin32Error());
            return result;
        }
    }
}
"@
$r = [MagicKeysDriver]::Reload()
"Rules read: $($r[0]), accepted: $($r[1]), keyboards: $($r[2])"
```

The rules read are those of the profiles the connected keyboards have found, counted per keyboard; a keyboard that has found none counts the rules of the default settings of its model instead. So the count alone does not tell a profile from the defaults when they have the same rules (the Debug build prints which one a keyboard got). `0` for a keyboard whose profile has rules means that it did not find the profile and its model has no defaults in the registry (check its [identity](Keyboard-Profiles)).

## FnLock (DWORD)

A value of the profile of the keyboard, so every keyboard has its own. Used by rules with `FnLockAware=1` (see [How the rules are applied](Key-Rules#how-the-rules-are-applied)); any non-zero value means on. Does not affect rules that are not `FnLockAware`. Default: `0`.

The older `KeyMap`, `ModMap` and `SpecialModMap` binary values are no longer read and the driver INF no longer creates them; they can be deleted. So can `Rules` and `FnLock` directly under `Parameters`: the driver reads the profiles only.
