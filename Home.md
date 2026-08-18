Welcome to the opencode wiki!

|node.js install|
|--|
|- download and install|
|+ standalone configuration download .zip| 

## Standalone
Download ZIP
Edit PATH Add Current Diretory

```powershell
$currentPath = [Environment]::GetEnvironmentVariable("Path", "User")
$newPath = $currentPath + ";[standalone configuration dir"]
[Environment]::SetEnvironmentVariable("Path", $newPath, "User")
```
