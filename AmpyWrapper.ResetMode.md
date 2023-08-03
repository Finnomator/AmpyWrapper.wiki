### [AmpyWrapper](AmpyWrapper.md 'AmpyWrapper')

## ResetMode Enum

```csharp
public enum ResetMode
```
### Fields

<a name='AmpyWrapper.ResetMode.Bootloader'></a>

`Bootloader` 0

Reboot into the bootloader

<a name='AmpyWrapper.ResetMode.Hard'></a>

`Hard` 1

Perform a hard reboot, including running init.py

<a name='AmpyWrapper.ResetMode.Repl'></a>

`Repl` 2

Perform a soft reboot, entering the REPL

<a name='AmpyWrapper.ResetMode.Safe'></a>

`Safe` 3

Perform a safe-mode reboot. User code will not be run and the filesystem will be writeable over USB