Windows 10 version 2004 (20H1) or newer, x64; tested on Windows 11. Installing the driver and starting the configuration app need administrator rights.

**DISCLAIMER:** The driver is signed with a self-signed (test) certificate that the installer (or `sign.cmd`) makes on your computer. Windows will not load the driver unless running in **TESTSIGNING** mode, see [Test-Signing Mode](Test-Signing). Permanently running Windows in TESTSIGNING mode leaves your system open to potential security risks. Any consequence is solely your own responsibility. 4MagicKeys+ is ***free software*** that you build and/or use completely ***at your own risk.*** If your system runs UEFI with **Secure Boot** enabled, you will need to disable **Secure Boot** in BIOS first.

## With the installer

1. Download `4MagicKeysPlus-<version>-setup.exe` from [Releases](https://github.com/4teos/4MagicKeysPlus/releases) and start it. It is not signed, so Windows SmartScreen may warn about an unknown publisher (**More info** → **Run anyway**). To check the download first, see [Verifying the download](#verifying-the-download).
2. When TESTSIGNING is off, Setup shows a page about it and turns it on; the driver starts working after the restart Setup asks for at the end.
3. Setup copies the apps to `C:\Program Files\4MagicKeysPlus` (or the folder you choose), makes the signing certificate the same way `sign.cmd` does and signs the driver and the agent with it, installs the driver on the keyboards, puts the default settings of the keyboard models into the registry and, if you leave the box checked, starts the agent with Windows.

A newer installer updates an installed version in place, the settings stay. Uninstall through **Settings → Apps → 4MagicKeys+**: it removes everything the [Manual Uninstall](Manual-Uninstall) page lists, in that order, and can also turn TESTSIGNING off and remove the settings of the app for all Windows users.

## From the release archive

1. Enable TESTSIGNING mode (Administrative command prompt), then reboot:

   ```
   bcdedit.exe -set TESTSIGNING ON
   ```

2. Download `4MagicKeysPlus-<version>-win-x64.zip` from [Releases](https://github.com/4teos/4MagicKeysPlus/releases) and unpack it anywhere. Keep the `app` and `driver` folders and the `sign.cmd` file together as they are. To check the download first, see [Verifying the download](#verifying-the-download).

3. Start `sign.cmd` (it asks for administrator rights). It makes a signing certificate on your computer, makes Windows trust it and signs the driver and the agent with it, because the files in the archive are not signed. It also leaves the signing key in `C:\ProgramData\4MagicKeysPlusSigning`, with a `README.txt` there that says what it is and how to remove it. The next `sign.cmd` (a new version) uses the same key. See [Releases and Signing](Releases-and-Signing) for the details.

4. Install the driver via Device Manager:
   - Find your Apple keyboard under **Human Interface Devices**
   - Right-click → **Update driver** → **Browse my computer** → **Let me pick from a list** → **Have Disk...**
   - Point to the `driver` folder (it holds `4MagicKeysPlus.inf`, `4MagicKeysPlus.sys` and the catalog)

5. Copy the `app` folder to a folder of its own under `C:\Program Files`, for example `C:\Program Files\4MagicKeysPlus` (the commands on this page use that one). The agent has to live under Program Files: with `uiAccess` it receives its hotkeys over elevated windows, and Windows starts such a program only when it is signed and in a protected folder. The apps carry the .NET runtime, so nothing else has to be installed.

6. Put the default settings of the keyboard models into the registry, if you want a keyboard to start with them (Administrative command prompt; see [Default Settings](Default-Settings)):

   ```
   start /wait "" "C:\Program Files\4MagicKeysPlus\4MagicKeysPlus.exe" --install-defaults
   ```

7. Disconnect and reconnect the keyboard (or reboot). Start `4MagicKeysPlus.exe` from the folder (it asks for administrator rights), and turn on **Start with Windows** on its Settings screen to have the agent running at logon (see [Agent and Configuration App](Agent-and-Configuration-App#settings-screen)).

## Verifying the download

The installer and the archive each come with a `.sha256` file. In PowerShell, the hash of the file has to be the one in its `.sha256` file (the same for `4MagicKeysPlus-<version>-setup.exe`):

```powershell
(Get-FileHash .\4MagicKeysPlus-<version>-win-x64.zip -Algorithm SHA256).Hash
Get-Content .\4MagicKeysPlus-<version>-win-x64.zip.sha256
```

The release is also built by GitHub Actions from the commit it is made for, and the installer and the archive have a signed build provenance attestation. With the [GitHub CLI](https://cli.github.com/) it is checked like this:

```
gh attestation verify .\4MagicKeysPlus-<version>-win-x64.zip --repo 4teos/4MagicKeysPlus
```

## Updating

Do the same with the new archive: start its `sign.cmd` (it reuses the key), update the driver through Device Manager the way step 4 describes, stop the agent and the app, and replace the contents of the folder under Program Files that holds the app (`C:\Program Files\4MagicKeysPlus` in the examples) with the new `app` folder. Every installed driver version stays in the driver store as a package of its own; uninstalling removes all of them.

## Uninstalling

Follow the [Manual Uninstall](Manual-Uninstall) page, in the order it gives. It lists everything 4MagicKeys+ puts on the computer: the driver packages in the driver store and the entry the driver adds to each keyboard device, its keys in the registry, the folders in Program Files, ProgramData and the user profile, the signing certificate and the TESTSIGNING setting. The order matters: the entry on the keyboard devices has to go before the registry key and the file of the driver, otherwise Windows cannot start those keyboards.
