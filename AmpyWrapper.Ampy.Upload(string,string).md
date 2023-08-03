### [AmpyWrapper](AmpyWrapper.md 'AmpyWrapper').[Ampy](AmpyWrapper.Ampy.md 'AmpyWrapper.Ampy')

## Ampy.Upload(string, string) Method

Put a file or folder and its contents on the board.

```csharp
public System.Threading.Tasks.Task Upload(string local, string? remote=null);
```
#### Parameters

<a name='AmpyWrapper.Ampy.Upload(string,string).local'></a>

`local` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

Local file or folder path.

<a name='AmpyWrapper.Ampy.Upload(string,string).remote'></a>

`remote` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

Remote file or folder path.

#### Returns
[System.Threading.Tasks.Task](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task 'System.Threading.Tasks.Task')

### Example
To upload a main.py from the current directory to the board's root:  
  
```csharp  
await Upload("C:/main.py")  
```  
To upload a board_boot.py from a ./foo subdirectory and save it as boot.py in the board's root:  
  
```csharp  
await Upload("./foo/board_boot.py", "boot.py")  
```  
To upload a local folder adafruit_library and all of its child files/folders as an item under the board's root:  
  
```csharp  
await Upload("adafruit_library")  
```  
To put a local folder adafruit_library on the board under the path /lib/adafruit_library on the board:  
  
```csharp  
await Upload("adafruit_library", "/lib/adafruit_library")  
```