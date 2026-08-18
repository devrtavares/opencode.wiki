# Welcome to the opencode wiki!

https://nodejs.org/en/download

|node.js install|
|--|
|- download and install|
|+ standalone configuration download .zip| 

## Standalone
Download ZIP
Edit PATH Add Current Diretory

```powershell
$currentPath = [Environment]::GetEnvironmentVariable("Path", "User")
$newPath = $currentPath + ";[standalone configuration dir]"
[Environment]::SetEnvironmentVariable("Path", $newPath, "User")
```

next 

```typescript
npm init -y
```

next

```typescript
npm install -g opencode-ai
```
