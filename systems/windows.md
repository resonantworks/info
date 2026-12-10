# Windows

## Issues

### Cannot rename folder in Explorer (W10 LTSC)

Repair OneDrive missing registery values. Run as admin powershell:

```powershell
$base = 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\FolderDescriptions'
$guid = '{A52BBA46-E9E1-435F-B3D9-28DAA648C0F6}'
$key = "$base\$guid"

# Back up existing registry configuration
reg.exe export "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\FolderDescriptions\$guid" "$env:USERPROFILE\OneDrive-FolderDescription-backup.reg" /y

if ($LASTEXITCODE -ne 0) {
    throw "Registry backup failed."
}

# Restore missing values
New-ItemProperty -Path $key -Name 'ParentFolder' `
    -Value '{5E6C858F-0E22-4760-9AFE-EA3317B67173}' `
    -PropertyType String -Force -ErrorAction Stop

New-ItemProperty -Path $key -Name 'RelativePath' `
    -Value 'OneDrive' `
    -PropertyType String -Force -ErrorAction Stop

# Verify
Get-ItemProperty $key | Format-List
```
