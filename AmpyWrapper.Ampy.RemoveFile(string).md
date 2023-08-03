### [AmpyWrapper](AmpyWrapper.md 'AmpyWrapper').[Ampy](AmpyWrapper.Ampy.md 'AmpyWrapper.Ampy')

## Ampy.RemoveFile(string) Method

Remove a file from the board.

```csharp
public System.Threading.Tasks.Task RemoveFile(string remoteFile);
```
#### Parameters

<a name='AmpyWrapper.Ampy.RemoveFile(string).remoteFile'></a>

`remoteFile` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

Remote file path.

#### Returns
[System.Threading.Tasks.Task](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task 'System.Threading.Tasks.Task')

### Example
  
```csharp  
await RemoveFile("main.py")  
```