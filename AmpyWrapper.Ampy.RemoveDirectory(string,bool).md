### [AmpyWrapper](AmpyWrapper.md 'AmpyWrapper').[Ampy](AmpyWrapper.Ampy.md 'AmpyWrapper.Ampy')

## Ampy.RemoveDirectory(string, bool) Method

Forcefully remove a folder and all its children from the board.

```csharp
public System.Threading.Tasks.Task RemoveDirectory(string remoteFolder, bool missingOkay=false);
```
#### Parameters

<a name='AmpyWrapper.Ampy.RemoveDirectory(string,bool).remoteFolder'></a>

`remoteFolder` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

Remote folder path.

<a name='AmpyWrapper.Ampy.RemoveDirectory(string,bool).missingOkay'></a>

`missingOkay` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')

Ignore if the directory does not exist.

#### Returns
[System.Threading.Tasks.Task](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task 'System.Threading.Tasks.Task')

### Example
  
```csharp  
await RemoveDirectory("adafruit_library")  
```