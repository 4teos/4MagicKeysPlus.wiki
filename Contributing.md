Changes come as pull requests to `main` from a branch of your fork or of the repository. A pull request is merged when the checks pass: `format`, `driver` and `dotnet` (see [Continuous Integration](Continuous-Integration)).

## The repository

| Folder | What is in it |
|--------|---------------|
| `4MagicKeysPlusDriver` | the kernel-mode driver (C and C++) and its `.inf` |
| `4MagicKeysPlusDriverTests` | tests of the driver logic, built as plain user-mode C++ |
| `4MagicKeysPlusCore` | the library shared by the app and the agent: keyboards, identities, battery |
| `4MagicKeysPlusAgent`, `4MagicKeysPlusAgentTests` | the agent and its tests |
| `4MagicKeysPlus`, `4MagicKeysPlusTests` | the configuration app and its tests |
| `defaults` | the default settings of the keyboard models, see [Default Settings](Default-Settings) |
| `scripts` | the formatter, the CI helpers and the release scripts |
| `packaging` | the files of the release archive that are not built, see [Releases and Signing](Releases-and-Signing) |

How the parts work together is in [Architecture](Architecture).

## Before a pull request

- Build and run the tests (see [Building from Source](Building-from-Source) and [Tests](Tests)). A change comes with tests for what it does.
- Enable the pre-commit hook once per clone, `git config core.hooksPath .githooks`; it formats what you commit (see [Code Formatting](Code-Formatting)).
- Raise the version when the change has to reach users: `MkpAppVersion` for the application, the `DriverVer` line of the `.inf` for the driver (see [Versions](Versions)). A release is made from the version in `main` (see [Releases and Signing](Releases-and-Signing)).
- The code explains itself: names and structure carry the meaning, and a comment is written only for what the code cannot say, such as a reason that is not obvious.
