### [AmpyWrapper](AmpyWrapper.md 'AmpyWrapper').[Ampy](AmpyWrapper.Ampy.md 'AmpyWrapper.Ampy')

## Ampy.Run(string) Method

Upload and run a script, wait for it to finish and return its output.

```csharp
public System.Threading.Tasks.Task<AmpyWrapper.AmpyOutput> Run(string localFile);
```
#### Parameters

<a name='AmpyWrapper.Ampy.Run(string).localFile'></a>

`localFile` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

Path to local file that will be executed

#### Returns
[System.Threading.Tasks.Task&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')[AmpyWrapper.AmpyOutput](https://docs.microsoft.com/en-us/dotnet/api/AmpyWrapper.AmpyOutput 'AmpyWrapper.AmpyOutput')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')  
AmpyOutput containing the output of the executed file.