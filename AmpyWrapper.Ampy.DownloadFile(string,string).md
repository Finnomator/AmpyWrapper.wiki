### [AmpyWrapper](AmpyWrapper.md 'AmpyWrapper').[Ampy](AmpyWrapper.Ampy.md 'AmpyWrapper.Ampy')

## Ampy.DownloadFile(string, string) Method

Download a file from the board.

```csharp
public System.Threading.Tasks.Task DownloadFile(string remoteFile, string localFile);
```
#### Parameters

<a name='AmpyWrapper.Ampy.DownloadFile(string,string).remoteFile'></a>

`remoteFile` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

Path to the file on the board.

<a name='AmpyWrapper.Ampy.DownloadFile(string,string).localFile'></a>

`localFile` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

Local path to save the file to.

#### Returns
[System.Threading.Tasks.Task](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task 'System.Threading.Tasks.Task')  
AmpyOutput that contains the file content.

### Example
  
```csharp  
await GetFileContent("main.py", "C:\main.py");  
```