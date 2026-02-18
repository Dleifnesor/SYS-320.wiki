## Script 1 — `functions.ps1`

Defines both functions. Sourced by `main.ps1` via dot notation — not meant to be run directly.

```powershell
# functions.ps1
# Contains two functions: Get-LoginLogoff and Get-StartupShutdown

function Get-LoginLogoff {
    param([int]$days)

    $loginouts = Get-EventLog -LogName System -Source "Microsoft-Windows-Winlogon"

    $loginoutsTable = @()

    for ($i = 0; $i -lt $loginouts.Count; $i++) {

        $event = ""
        if ($loginouts[$i].EventID -eq 7001) { $event = "Logon" }
        if ($loginouts[$i].EventID -eq 7002) { $event = "Logoff" }

        $rawUser = $loginouts[$i].ReplacementStrings[1]

        $user = try {
            $sid = New-Object System.Security.Principal.SecurityIdentifier($rawUser)
            $sid.Translate([System.Security.Principal.NTAccount]).Value
        } catch {
            $rawUser
        }

        $loginoutsTable += [PSCustomObject]@{
            "Time"  = $loginouts[$i].TimeGenerated
            "Id"    = $loginouts[$i].EventID
            "Event" = $event
            "User"  = $user
        }
    }

    return $loginoutsTable
}

function Get-StartupShutdown {
    param([int]$days)

    $startups = Get-EventLog -LogName System -Source "Microsoft-Windows-Kernel-General" -InstanceId 1, 13 -ErrorAction SilentlyContinue

    $startupsTable = @()

    for ($i = 0; $i -lt $startups.Count; $i++) {

        $event = ""
        if ($startups[$i].EventID -eq 1)  { $event = "System Startup" }
        if ($startups[$i].EventID -eq 13) { $event = "System Shutdown" }

        $startupsTable += [PSCustomObject]@{
            "Time"  = $startups[$i].TimeGenerated
            "Id"    = $startups[$i].EventID
            "Event" = $event
            "User"  = "System"
        }
    }

    return $startupsTable
}
```

---

## Script 2 — `main.ps1`

Dot-sources `functions.ps1` and calls both functions.

```powershell
# main.ps1
# Uses dot notation to load functions from functions.ps1

. "$PSScriptRoot\functions.ps1"

# Call Get-LoginLogoff and print results
Write-Host "=== Login and Logoff Events (All Time) ===" -ForegroundColor Cyan
$loginResults = Get-LoginLogoff -days 0
$loginResults | Format-Table -AutoSize

# Call Get-StartupShutdown and print results
Write-Host "=== System Startup and Shutdown Events (All Time) ===" -ForegroundColor Cyan
$startupResults = Get-StartupShutdown -days 0
$startupResults | Format-Table -AutoSize
```

---

## Key Concepts Explained

### Dot Notation
```powershell
. "$PSScriptRoot\functions.ps1"
```
The leading `.` (dot-source operator) runs `functions.ps1` in the **current scope** rather than a child scope, making both functions available to `main.ps1`. `$PSScriptRoot` resolves to the directory of the running script so the path works on any machine as long as both files are in the same folder.

### SID Translation
```powershell
$sid = New-Object System.Security.Principal.SecurityIdentifier($rawUser)
$sid.Translate([System.Security.Principal.NTAccount]).Value
```
Winlogon events store the user as a **Security Identifier (SID)** like `S-1-5-21-2392754933-...`. This converts it to a readable `DOMAIN\Username` string. The `try/catch` means if translation fails (deleted account, unknown SID) it falls back to displaying the raw SID instead of crashing.

### Event ID Reference

| Log | Source | Event ID | Meaning |
|-----|--------|----------|---------|
| System | Microsoft-Windows-Winlogon | 7001 | User Logon |
| System | Microsoft-Windows-Winlogon | 7002 | User Logoff |
| System | Microsoft-Windows-Kernel-General | 1 | System Startup |
| System | Microsoft-Windows-Kernel-General | 13 | System Shutdown |

> **Note:** Event IDs 6005/6006 (EventLog source) are the classic startup/shutdown events but are not present on all Windows builds. Kernel-General 1/13 are the reliable modern equivalents.

---
