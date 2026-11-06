There are two versions, each declared in one place:

| Version | Covers | Where it is |
| --- | --- | --- |
| Application | `4MagicKeysPlus.exe`, `4MagicKeysPlusAgent.exe`, `4MagicKeysPlus.Core.dll` (and the test assemblies) | `MkpAppVersion` in `Directory.Build.props` in the root of the repository |
| Driver | `4MagicKeysPlus.sys`, `.inf` | the version after the date in the `DriverVer` line of `4MagicKeysPlusDriver\4MagicKeysPlus.inf` |

The application version is one number `a.b.c.d`; the SDK takes `AssemblyVersion`, `FileVersion` and the product version from it, so a new .NET project of the repository gets the version, the company, the product name and the copyright from `Directory.Build.props` without declaring anything (a project only gives its `AssemblyTitle`, the "file description"). The driver file gets its version resource from `4MagicKeysPlusDriver\Driver.rc`, which takes the number from the `DriverVer` line of the `.inf` (through `MkpDriverVersion` in the project file), so the `.sys` and the INF cannot differ; the date in that line is still set by hand. The `.inf` and `.cat` are not executables and have no file version of their own, `DriverVer` is the version of the driver package. The tests check all of this.

The "Product version" in the file properties of a .NET file is followed by `+` and the commit it was built from; that is added by the SDK and is meant to be there. Since the libraries share the version of the application, copy the app, the agent and `4MagicKeysPlus.Core.dll` together: an assembly does not load a library with a lower version than the one it was built against.
