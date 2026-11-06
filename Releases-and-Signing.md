## What a release is

A release is one archive, `4MagicKeysPlus-<version>-win-x64.zip`, where `<version>` is `MkpAppVersion` from `Directory.Build.props` (see [Versions](Versions)):

```
app\                     the configuration app and the agent, self-contained: the .NET runtime is in the folder
driver\                  4MagicKeysPlus.inf, 4MagicKeysPlus.sys and 4magickeysplus.cat
sign.cmd, sign.ps1       sign the driver and the agent on the machine of the user
signing-key-readme.txt   becomes README.txt next to the signing key
```

The driver and the agent are not signed in the archive: the project has no certificate that Windows would trust, so `sign.cmd` makes one on the computer of the user and signs there (see below).

## Building the archive by hand

You need what [Building from Source](Building-from-Source) needs. From the root of the repository:

```
powershell -NoProfile -ExecutionPolicy Bypass -File scripts\package-release.ps1
powershell -NoProfile -ExecutionPolicy Bypass -File scripts\archive-release.ps1
```

`scripts\package-release.ps1` empties `bin\publish` and fills it:

- The driver is built with the 64-bit MSBuild that `vswhere` finds (Release, x64, `-p:SignMode=Off`), into `obj\release\` instead of `bin\Release`, so the signed driver of an ordinary local build stays where it is. The `.inf`, `.sys` and the `.cat` that Inf2Cat makes go to `driver\`.
- Both apps are published with `dotnet publish -c Release -r win-x64 --self-contained` into the same `app\` folder, so they share one runtime. There is no trimming (WPF does not support it) and no single-file. Only the `en` and `ru` satellite languages are kept, and the `.pdb` files are removed. `-p:MkpSignAgent=false` skips the signing of the agent with the test certificate that a normal Release build does.
- The content of the `packaging` folder (`sign.cmd`, `sign.ps1`, `signing-key-readme.txt`) is copied to the root.

`scripts\archive-release.ps1` zips `bin\publish` into `bin\4MagicKeysPlus-<version>-win-x64.zip` (no top-level folder) and writes the `.sha256` file next to it, in the format `sha256sum -c` reads.

To try the result on your own computer, start `bin\publish\sign.cmd` and follow [Installation](Installation) from step 4. The script runs in about 6 seconds.

## sign.cmd

`sign.cmd` asks for administrator rights and starts `sign.ps1`, which:

1. Checks that `driver\*.sys`, `driver\*.cat` and `app\4MagicKeysPlusAgent.exe` are next to it, and removes the Mark-of-the-Web from the files of the archive.
2. Takes the key folder `C:\ProgramData\4MagicKeysPlusSigning`. Every user may create folders in ProgramData, so a folder that is already there has to be owned by Administrators or SYSTEM, otherwise the script stops. A new folder is made readable by Administrators and SYSTEM only.
3. Makes the certificate `CN=4MagicKeysPlus local signing` (valid until 2040) if there is no `signing-key.pfx` in the folder yet, saves it there without a password and removes it, with its private key, from the certificate store of the computer where it was made. Next time the same file is used, and only if its certificate is already trusted by the computer, so that a planted file is not used.
4. Puts the public part of the certificate into the Local Machine stores **Trusted Root Certification Authorities** and **Trusted Publishers**.
5. Signs the `.sys`, the `.cat` and `4MagicKeysPlusAgent.exe` (SHA-256) and stops if any of them does not come out `Valid`.
6. Warns when TESTSIGNING is off.

The two things it leaves behind are different:

- The `.pfx` is needed only to sign. The signed driver and agent carry their signatures in their own files, so deleting the folder does not affect them.
- The certificate in the stores is what makes Windows trust them. The agent does not start without it; remove it only after uninstalling. `README.txt` in the key folder has the PowerShell commands that remove it.

Old certificates of earlier runs are never removed.

## Making a release

1. Raise `MkpAppVersion` in `Directory.Build.props` (and the version in the `DriverVer` line of the `.inf` when the driver changed) in a pull request, and merge it.
2. The `CI` workflow runs on `main` (see [Continuous Integration](Continuous-Integration)). When its `driver`, `dotnet` and `package` jobs have passed, the `release` job:
   - takes the archive that `package` built,
   - signs a build provenance attestation for the zip (`actions/attest`),
   - makes a **draft** release `v<MkpAppVersion>` for the commit that was built, with the zip and the `.sha256` attached, generated release notes and a short text about `sign.cmd` and how to check the download.
3. Review the draft on the [Releases](https://github.com/4teos/4MagicKeysPlus/releases) page and publish it. GitHub makes the tag `v<MkpAppVersion>` on that commit when the draft is published.

A merge to `main` that does not change `MkpAppVersion` replaces the draft of that version: the job deletes the old draft and makes it again for the new commit. Once a release for the version is published, later merges leave it alone, and the job only prints a notice; a new release needs a new version.
