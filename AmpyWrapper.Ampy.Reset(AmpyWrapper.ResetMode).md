### [AmpyWrapper](AmpyWrapper.md 'AmpyWrapper').[Ampy](AmpyWrapper.Ampy.md 'AmpyWrapper.Ampy')

## Ampy.Reset(ResetMode) Method

Perform soft reset/reboot of the board.

```csharp
public System.Threading.Tasks.Task Reset(AmpyWrapper.ResetMode resetMode=AmpyWrapper.ResetMode.Repl);
```
#### Parameters

<a name='AmpyWrapper.Ampy.Reset(AmpyWrapper.ResetMode).resetMode'></a>

`resetMode` [ResetMode](AmpyWrapper.ResetMode.md 'AmpyWrapper.ResetMode')

The reset mode.

#### Returns
[System.Threading.Tasks.Task](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task 'System.Threading.Tasks.Task')

#### Exceptions

[System.ArgumentOutOfRangeException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException')