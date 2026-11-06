Requirements:
- Visual Studio 2026 with the **Desktop development with C++** workload
- The **Windows Driver Kit** individual component (installed via the Visual Studio Installer - adds the driver project templates and build tooling)
- A Windows SDK whose build number matches your installed WDK build number exactly (e.g. both `10.0.28000.x`)
- The .NET 10 SDK for the agent, the configuration app and their tests

This project currently targets KMDF 1.35, which ships with the latest WDK (`10.0.28000.x`, for Visual Studio 2026) - it won't build against an older WDK/SDK pair (e.g. the `10.0.26100.x` kit that ships for Visual Studio 2022) without changes. If you want to build on Visual Studio 2022 instead, either install the latest WDK/SDK alongside it, or lower `KMDF_VERSION_MAJOR`/`KMDF_VERSION_MINOR` in `4MagicKeysPlusDriver\4MagicKeysPlusDriver.vcxproj` to a version your installed WDK actually provides (check `C:\Program Files (x86)\Windows Kits\10\Lib\wdf\kmdf\x64\` for the KMDF versions installed on your machine).

Build the `4MagicKeysPlusDriver` project for x64 (Debug or Release). The .NET projects build with `dotnet build`, or from the solution in Visual Studio.

The build output goes to `bin\<Configuration>` (`bin\Debug`, `bin\Release`) next to the solution file: the executables and libraries of the application directly into it, the driver (`.sys`, `.inf`, `.cer` and the package folder with the catalog) into its `driver` subfolder. The tests keep their own output folders. The release archive is built by a script of its own, see [Releases and Signing](Releases-and-Signing).

## Installing a local build

A local build is signed with the test certificate (see below), so the certificate has to be trusted on the machine. The machine has to run in TESTSIGNING mode (see [Installation](Installation)). From an administrative command prompt, in the folder with `4MagicKeysPlus.cer` (it is made together with the test certificate):

```
certutil -addstore "TrustedPublisher" 4MagicKeysPlus.cer
certutil -addstore "Root" 4MagicKeysPlus.cer
```

Then install the driver via Device Manager the way [Installation](Installation) describes, pointing it at `bin\Release\driver`, and, to give the keyboards their default settings, run `start /wait 4MagicKeysPlus.exe --install-defaults` from the build output (see [Default Settings](Default-Settings)).

## Test Certificate

The build test-signs the driver using `4MagicKeysPlusDriver\4MagicKeysPlus.pfx`, which is **not checked into git** (`.pfx` is gitignored, since it bundles the private key). If you get an MSBuild error like `Invalid argument <...4MagicKeysPlus.pfx> for property <TestCertificate>`, generate a new self-signed test certificate locally (PowerShell, run from the `4MagicKeysPlusDriver\` folder):

```powershell
$cert = New-SelfSignedCertificate -Type CodeSigningCert -Subject "CN=4MagicKeysPlus" -CertStoreLocation Cert:\CurrentUser\My -HashAlgorithm SHA256 -KeyExportPolicy Exportable -Provider "Microsoft Strong Cryptographic Provider" -NotAfter (Get-Date "2040-01-01")
Export-Certificate -Cert $cert -FilePath 4MagicKeysPlus.cer
[System.IO.File]::WriteAllBytes("4MagicKeysPlus.pfx", $cert.Export([System.Security.Cryptography.X509Certificates.X509ContentType]::Pfx, ""))
Remove-Item "Cert:\CurrentUser\My\$($cert.Thumbprint)" -Force
certutil -addstore "TrustedPublisher" 4MagicKeysPlus.cer
certutil -addstore "Root" 4MagicKeysPlus.cer
```

Notes:
- The `-Provider "Microsoft Strong Cryptographic Provider"` flag is required. Without it, `New-SelfSignedCertificate` defaults to a CNG key, and the resulting `.pfx` fails the build with `error : Invalid certificate or password` (from `WindowsDriver.common.targets`'s `SignTask`) even though the password is correct — the WDK's driver-signing tooling expects a legacy CAPI-backed key.
