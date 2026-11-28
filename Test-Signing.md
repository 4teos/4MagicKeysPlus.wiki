The 4MagicKeys+ driver is not signed by Microsoft. Windows loads a kernel driver only when Microsoft has signed it, or when the computer runs in **test-signing mode** (TESTSIGNING), where a driver signed with any certificate that the computer trusts is loaded too. Getting the Microsoft signature needs an EV code-signing certificate registered with Microsoft, which this free project does not have, so 4MagicKeys+ uses test-signing mode.

## How the driver gets its signature

There is no certificate in the release files. The installer (or `sign.cmd` from the release archive) makes a self-signed certificate on your computer, adds it to the Local Machine stores **Trusted Root Certification Authorities** and **Trusted Publishers**, and signs the driver and the agent with it. The private key stays in `C:\ProgramData\4MagicKeysPlusSigning`, readable only by administrators. See [Releases and Signing](Releases-and-Signing) for the details.

## What test-signing mode changes

- Windows loads any driver signed with a test certificate that the computer trusts. Malware that gets administrator rights could use this to load a driver of its own, so the computer is less protected than with the mode off.
- Windows shows a **Test Mode** watermark in the bottom right corner of the desktop.
- Some anti-cheat systems of online games and some DRM-protected software refuse to run in test-signing mode.

## Secure Boot

Windows does not allow test-signing mode while Secure Boot is on. Turn Secure Boot off in the UEFI (BIOS) settings of the computer first; how it is done depends on the manufacturer of the computer or the motherboard. The installer stops and says so when Secure Boot is on.

## Turning it on

The installer turns test-signing mode on by itself when it is off, and asks for a restart at the end. By hand (Administrative command prompt), then restart:

```
bcdedit.exe -set TESTSIGNING ON
```

## Turning it off

When you uninstall 4MagicKeys+ through **Settings → Apps**, the uninstaller offers to turn test-signing mode off (the box is not checked by default, other software may need the mode). By hand (Administrative command prompt), then restart:

```
bcdedit.exe -set TESTSIGNING OFF
```

Turn it off only after the driver is uninstalled: with the mode off Windows does not load the driver, and a keyboard that still has it does not start.
