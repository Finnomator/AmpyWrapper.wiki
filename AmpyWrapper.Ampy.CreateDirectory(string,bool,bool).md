### [AmpyWrapper](AmpyWrapper.md 'AmpyWrapper').[Ampy](AmpyWrapper.Ampy.md 'AmpyWrapper.Ampy')

## Ampy.CreateDirectory(string, bool, bool) Method

Create a directory on the board.

```csharp
public System.Threading.Tasks.Task CreateDirectory(string directory, bool existsOkay=false, bool makeParents=false);
```
#### Parameters

<a name='AmpyWrapper.Ampy.CreateDirectory(string,bool,bool).directory'></a>

`directory` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

Directory path.

<a name='AmpyWrapper.Ampy.CreateDirectory(string,bool,bool).existsOkay'></a>

`existsOkay` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')

Ignore if the directory already exists.

<a name='AmpyWrapper.Ampy.CreateDirectory(string,bool,bool).makeParents'></a>

`makeParents` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')

Create any missing parents.

#### Returns
[System.Threading.Tasks.Task](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task 'System.Threading.Tasks.Task')

### Example
  
```csharp  
await CreateDirectory("/not/existing/directory/", makeParents = true);  
```