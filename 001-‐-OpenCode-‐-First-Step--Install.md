# OpenCode 

[NodeJS](https://nodejs.org/en/download)
## Auto configuration 

start.bat
```Bat
@echo off
echo ========================================
echo  Buscando informacoes sobre Node.js...
echo ========================================
powershell.exe -ExecutionPolicy Bypass -File "%~dp0Get-NodeInfo.ps1"

set "NODE_EXE_PATH="
if exist "%~dp0node-exe-path.txt" (
    set /p NODE_EXE_PATH=<"%~dp0node-exe-path.txt"
    echo ========================================
    echo  Processo principal: %NODE_EXE_PATH%
    echo ========================================
)

pause
```

Get-NodeInfo.ps1
```Powershell
# Get-NodeInfo.ps1
# Faz o download e extrai a versao mais atual do Node.js

# ==================== CONFIGURACAO ====================
$nodeDistIndexUrl = "https://nodejs.org/dist/index.json"
$nodeDistBaseUrl = "https://nodejs.org/dist"
$winArch = "win-x64"
$jsonDepth = 20
# ======================================================

Write-Host "Buscando versao mais atual do Node.js..." -ForegroundColor Cyan

try {
    $response = Invoke-RestMethod -Uri $nodeDistIndexUrl -UseBasicParsing
    $latestLts = $response | Where-Object { $_.lts } | Select-Object -First 1

    if (-not $latestLts) {
        Write-Host "Erro: Nao foi possivel encontrar a versao LTS mais recente." -ForegroundColor Red
        exit 1
    }

    $version = $latestLts.version
    $ltsName = $latestLts.lts
    Write-Host "Versao encontrada: $version (LTS: $ltsName)" -ForegroundColor Green

    $scriptDir = $PSScriptRoot
    if (-not $scriptDir) { $scriptDir = Split-Path -Parent $MyInvocation.MyCommand.Path }

    $zipFile = "$scriptDir\node-$version-$winArch.zip"

    Write-Host "Baixando..." -ForegroundColor Cyan
    $ProgressPreference = 'SilentlyContinue'
    Invoke-WebRequest -Uri "$nodeDistBaseUrl/$version/node-$version-$winArch.zip" -OutFile $zipFile -UseBasicParsing
    $ProgressPreference = 'Continue'

    $fileSize = [math]::Round((Get-Item $zipFile).Length / 1MB, 2)
    Write-Host "Download concluido! Tamanho: $fileSize MB" -ForegroundColor Green
    Write-Host "Salvo em: $zipFile" -ForegroundColor Green
    Write-Host ""

    Write-Host "Lendo metadata do zip..." -ForegroundColor Cyan
    Add-Type -AssemblyName System.IO.Compression.FileSystem
    $zip = [System.IO.Compression.ZipFile]::OpenRead($zipFile)

    Write-Host "Identificando extensoes executaveis do Windows..." -ForegroundColor Cyan
    $pathExt = $env:PATHEXT -split ';' | ForEach-Object { $_.ToLower() } | Where-Object { $_ }

    $allExtensions = $zip.Entries |
        ForEach-Object { [System.IO.Path]::GetExtension($_.FullName).ToLower() } |
        Where-Object { $_ } |
        Sort-Object -Unique

    $execExtensions = $allExtensions | Where-Object { $_ -in $pathExt }

    Write-Host "Extensões no zip: $($allExtensions.Count) | Executaveis: $($execExtensions.Count)" -ForegroundColor DarkGray

    Write-Host "Analisando metadados para identificar processos principais..." -ForegroundColor Cyan
    $allEntries = @($zip.Entries)

    $rootExecs = @{}
    $subExecs = @{}
    foreach ($entry in $allEntries) {
        $ext = [System.IO.Path]::GetExtension($entry.FullName).ToLower()
        if ($ext -notin $execExtensions) { continue }
        $name = [System.IO.Path]::GetFileNameWithoutExtension($entry.FullName).ToLower()
        $parts = $entry.FullName -split '/'
        if ($parts.Count -eq 1) {
            $rootExecs[$name] = $entry.FullName
        } else {
            if (-not $subExecs.ContainsKey($name)) { $subExecs[$name] = @() }
            $subExecs[$name] += $entry.FullName
        }
    }

    $depDirs = @{}
    foreach ($name in $subExecs.Keys) {
        if ($rootExecs.ContainsKey($name)) {
            foreach ($subPath in $subExecs[$name]) {
                $topDir = ($subPath -split '/')[0]
                $depDirs[$topDir] = $true
            }
        }
    }

    Write-Host "Diretorios identificados como dependencias: $($depDirs.Keys -join ', ')" -ForegroundColor DarkGray

    $fileTree = @{}
    foreach ($entry in $allEntries) {
        $ext = [System.IO.Path]::GetExtension($entry.FullName).ToLower()
        if ($ext -notin $execExtensions) { continue }

        $parts = $entry.FullName -split '/'
        if ($parts.Count -gt 1 -and $depDirs.ContainsKey($parts[0])) { continue }

        $current = $fileTree
        for ($i = 0; $i -lt $parts.Count; $i++) {
            $part = $parts[$i]
            if ($i -eq $parts.Count - 1) {
                if ($part) { $current[$part] = $null }
            } else {
                if (-not $current.ContainsKey($part)) { $current[$part] = @{} }
                $current = $current[$part]
            }
        }
    }
    $zip.Dispose()

    $json = $fileTree | ConvertTo-Json -Depth $jsonDepth
    $jsonFile = "$scriptDir\node-$version-$winArch.json"
    $json | Out-File -FilePath $jsonFile -Encoding UTF8
    Write-Host "Metadata salvo em: $jsonFile" -ForegroundColor Green

    Write-Host "Extraindo arquivos..." -ForegroundColor Cyan
    $extractPath = "$scriptDir\node-$version-$winArch"
    Expand-Archive -Path $zipFile -DestinationPath $extractPath -Force

    $nested = Join-Path $extractPath "node-$version-$winArch"
    if (Test-Path $nested) {
        Copy-Item "$nested\*" -Destination $extractPath -Recurse -Force
        Remove-Item $nested -Recurse -Force -ErrorAction SilentlyContinue
        Write-Host "Estrutura duplicada corrigida." -ForegroundColor Yellow
    }

    $mainExe = Get-ChildItem $extractPath -Filter "*.exe" -File | Select-Object -First 1
    if ($mainExe) {
        $exePathFile = "$scriptDir\node-exe-path.txt"
        $mainExe.FullName | Out-File -FilePath $exePathFile -Encoding UTF8 -NoNewline
        Write-Host "Processo principal: $($mainExe.Name)" -ForegroundColor Green
        Write-Host "Path salvo em: $exePathFile" -ForegroundColor Green
    }

    $dirName = Split-Path $extractPath -Leaf
    $initBat = "$scriptDir\$dirName-init.bat"
    $escapedPath = $extractPath -replace '\\','\\'
    $batContent = @"
@echo off
echo Adicionando %~dp0$dirName ao PATH do usuario...
powershell.exe -Command "`$currentPath = [Environment]::GetEnvironmentVariable('PATH', 'User'); if (`$currentPath -notlike '*$escapedPath*') { [Environment]::SetEnvironmentVariable('PATH', `$currentPath + ';${escapedPath}', 'User'); echo PATH atualizado com sucesso! } else { echo O PATH ja contem este diretorio. }"
set "PATH=%PATH%;%~dp0$dirName"
echo.
echo Inicializando projeto npm...
call npm init -y
pause
"@
    $batContent | Out-File -FilePath $initBat -Encoding ASCII
    Write-Host "Arquivo init gerado: $initBat" -ForegroundColor Green

    Write-Host "Extraido em: $extractPath" -ForegroundColor Green

} catch {
    Write-Host "Erro: $($_.Exception.Message)" -ForegroundColor Red
    exit 1
}
```

Por ultimo instalar o opencode
```Powershell
npm install -g opencode-ai
```


para começar a programar basta abrir um cmd em qualquer pasta de projeto ou vazia e digitar **opencode**