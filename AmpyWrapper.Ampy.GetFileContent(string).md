### [AmpyWrapper](AmpyWrapper.md 'AmpyWrapper').[Ampy](AmpyWrapper.Ampy.md 'AmpyWrapper.Ampy')

## Ampy.GetFileContent(string) Method

Retrieve a file from the board.

```csharp
public System.Threading.Tasks.Task<AmpyWrapper.AmpyOutput> GetFileContent(string remoteFile);
```
#### Parameters

<a name='AmpyWrapper.Ampy.GetFileContent(string).remoteFile'></a>

`remoteFile` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

Path to the file on the board.

#### Returns
[System.Threading.Tasks.Task&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')[AmpyWrapper.AmpyOutput](https://docs.microsoft.com/en-us/dotnet/api/AmpyWrapper.AmpyOutput 'AmpyWrapper.AmpyOutput')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')  
AmpyOutput that contains the file content.

### Example
  
```csharp  
string fileContent = await GetFileContent("main.py");  
```