### [AmpyWrapper](AmpyWrapper.md 'AmpyWrapper').[Ampy](AmpyWrapper.Ampy.md 'AmpyWrapper.Ampy')

## Ampy.ListDirectory(string, bool, bool) Method

List contents of a directory on the board.

```csharp
public System.Threading.Tasks.Task<AmpyWrapper.AmpyOutput> ListDirectory(string directory="/", bool longFormat=false, bool recursive=false);
```
#### Parameters

<a name='AmpyWrapper.Ampy.ListDirectory(string,bool,bool).directory'></a>

`directory` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

Path to the directory.

<a name='AmpyWrapper.Ampy.ListDirectory(string,bool,bool).longFormat'></a>

`longFormat` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')

Print long format info including size of files. Note the size of directories is not supported and will show 0 values.

<a name='AmpyWrapper.Ampy.ListDirectory(string,bool,bool).recursive'></a>

`recursive` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')

Recursively list all files and (empty) directories.

#### Returns
[System.Threading.Tasks.Task&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')[AmpyWrapper.AmpyOutput](https://docs.microsoft.com/en-us/dotnet/api/AmpyWrapper.AmpyOutput 'AmpyWrapper.AmpyOutput')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')  
A string of files and folders.

### Example
  
```csharp  
string rootPaths = await ListDirectory();  
```