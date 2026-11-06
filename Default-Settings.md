What a keyboard of a model starts with is kept in a file for the model, `defaults\<model>.json` in the root of the repository (`A1843.json`); the build copies the folder next to the exe of the configuration app. The file has the layout of a profile, and comments (`//`, `/* */`) and trailing commas are allowed in it:

```json
{
  "model": "A1843",
  "fnLock": true,
  "rules": [
    { "source": "0x0100003A", "target": "0x01000070", "fnLockAware": true, "comment": "Fn+F1 -> Brightness Down" }
  ]
}
```

`model` is the name of the model and has to be the name of the file. `fnLock` is optional (default `false`). `source` and `target` are the raw values of a rule (see [Key Rules](Key-Rules)) as hex texts, `0x` and up to eight digits; `fnLockAware` is optional (default `false`); `comment` is only for the reader. A source has one rule at most, and there are 128 rules at most, as for a profile.

The driver cannot read the files, so they are put into the registry as the defaults of their models, under

```
HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\4MagicKeysPlus\Parameters\Defaults\<product ID>
```

The subkey is named by the USB product ID of the model as four hex digits (`026C` for the A1843; it is the same over Bluetooth) and laid out like a profile: `FnLock` and the `Rules` subkey (see [Key Rules](Key-Rules)). An installer puts them there with the configuration app, from an administrative command prompt:

```
start /wait 4MagicKeysPlus.exe --install-defaults [folder]
```

The folder is the `defaults` folder next to the exe unless given. The exit code is 0 when all the files went into the registry and 1 when something did not, and nothing is written unless every file is good (it must be named by its model, which it names inside). What happened is written to the console the app was started from, or to the file its output is redirected to. The defaults of a model are replaced by the file; the profiles of the keyboards are never touched.

They are used in two places:

- The driver gives them to a keyboard that has no profile, or no identity (see [Keyboard Profiles](Keyboard-Profiles)), so a new keyboard works with them before the configuration app has made its profile.
- The configuration app makes a new profile (a new keyboard, or **No, another one**) a copy of them (the Fn Lock and the rules). A copy, not a link: changing the defaults later leaves the keyboards that are set up already as they are. A model that has no defaults in the registry starts with an empty profile.
