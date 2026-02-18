
## Script 1 — `functions.ps1`

This file defines both functions. It is **not meant to be run directly** — it is sourced by `main.ps1` via dot notation.

```powershell
# functions.ps1
# Contains two functions:
#   1. Get-LoginLogoff   - retrieves Logon/Logoff events from the System log
#   2. Get-StartupShutdown - retrieves system Startup/Shutdown events from the System log

# ─────────────────────────────────────────────────────────────────────────────
# FUNCTION 1: Get-LoginLogoff
#   Input:  [int] $days  - how many days back to search
#   Output: PSObject[]   - table with Time, Id, Event, User columns
#
# Event Source : Microsoft-Windows-Winlogon (System log)
# Event IDs    : 7001 = Logon, 7002 = Logoff
# User field   : ReplacementStrings[1] contains the user SID
#                SID is translated to a readable username where possible
# ─────────────────────────────────────────────────────────────────────────────
function Get-LoginLogoff {
    param(
        [int]$days
    )

    # Pull only 7001 and 7002 events from the last $days days
    $events = Get-EventLog -LogName System `
                           -Source "Microsoft-Windows-Winlogon" `
                           -After (Get-Date).AddDays(-$days) `
                           -InstanceId 7001, 7002

    $resultsTable = @()

    for ($i = 0; $i -lt $events.Count; $i++) {

        # Map Event ID to a human-readable label
        $eventLabel = switch ($events[$i].EventID) {
            7001 { "Logon" }
            7002 { "Logoff" }
        }

        # ReplacementStrings[1] holds the user SID for Winlogon events
        $rawUser = $events[$i].ReplacementStrings[1]

        # Translate SID to a readable NTAccount (DOMAIN\Username) where possible
        $translatedUser = try {
            $sid = New-Object System.Security.Principal.SecurityIdentifier($rawUser)
            $sid.Translate([System.Security.Principal.NTAccount]).Value
        } catch {
            $rawUser  # Fall back to raw SID if translation fails
        }

        $resultsTable += [PSCustomObject]@{
            "Time"  = $events[$i].TimeGenerated
            "Id"    = $events[$i].EventID
            "Event" = $eventLabel
            "User"  = $translatedUser
        }
    }

    return $resultsTable
}


# ─────────────────────────────────────────────────────────────────────────────
# FUNCTION 2: Get-StartupShutdown
#   Input:  [int] $days  - how many days back to search
#   Output: PSObject[]   - table with Time, Id, Event, User columns
#
# Event Source : EventLog (System log)
# Event IDs    : 6005 = System Startup, 6006 = System Shutdown
# User field   : Hardcoded to "System" (no user context for these events)
# ─────────────────────────────────────────────────────────────────────────────
function Get-StartupShutdown {
    param(
        [int]$days
    )

    # Pull only 6005 and 6006 events from the last $days days
    $events = Get-EventLog -LogName System `
                           -Source "EventLog" `
                           -After (Get-Date).AddDays(-$days) `
                           -InstanceId 6005, 6006

    $resultsTable = @()

    for ($i = 0; $i -lt $events.Count; $i++) {

        # Map Event ID to a human-readable label
        $eventLabel = switch ($events[$i].EventID) {
            6005 { "System Startup" }
            6006 { "System Shutdown" }
        }

        $resultsTable += [PSCustomObject]@{
            "Time"  = $events[$i].TimeGenerated
            "Id"    = $events[$i].EventID
            "Event" = $eventLabel
            "User"  = "System"
        }
    }

    return $resultsTable
}
```

---

## Script 2 — `main.ps1`

This file uses **dot notation** to load `functions.ps1` and then calls both functions.

```powershell
# main.ps1
# Uses dot notation to import functions defined in functions.ps1,
# then calls each function and displays the results.

# ─────────────────────────────────────────────────────────────────────────────
# Dot notation: loads functions.ps1 into the current scope
# The . (dot) followed by the path executes the script in THIS scope,
# making Get-LoginLogoff and Get-StartupShutdown available here.
# ─────────────────────────────────────────────────────────────────────────────
. "$PSScriptRoot\functions.ps1"

# ─────────────────────────────────────────────────────────────────────────────
# Call Get-LoginLogoff with 14 days and display results
# ─────────────────────────────────────────────────────────────────────────────
Write-Host "=== Login and Logoff Events (Last 14 Days) ===" -ForegroundColor Cyan
$loginResults = Get-LoginLogoff -days 14
$loginResults | Format-Table -AutoSize

# ─────────────────────────────────────────────────────────────────────────────
# Call Get-StartupShutdown with 14 days and display results
# ─────────────────────────────────────────────────────────────────────────────
Write-Host "=== System Startup and Shutdown Events (Last 14 Days) ===" -ForegroundColor Cyan
$startupResults = Get-StartupShutdown -days 14
$startupResults | Format-Table -AutoSize
```

---

## Key Concepts Explained

### Dot Notation
```powershell
. "$PSScriptRoot\functions.ps1"
```
The leading `.` (dot-source operator) runs `functions.ps1` in the **current scope** rather than a child scope. This makes any functions, variables, or aliases defined in that file available to the calling script. Without the dot, the functions would be created and immediately discarded in a temporary child scope.

`$PSScriptRoot` resolves to the directory containing the currently running script — this keeps the path relative so it works on any machine.

### SID Translation
```powershell
$sid = New-Object System.Security.Principal.SecurityIdentifier($rawUser)
$sid.Translate([System.Security.Principal.NTAccount]).Value
```
Winlogon events store the user as a **Security Identifier (SID)** — a numeric string like `S-1-5-21-2392754933-...`. This code converts that SID into a human-readable `DOMAIN\Username` string using .NET's `SecurityIdentifier` class. A `try/catch` wraps it so that well-known SIDs or SIDs for deleted accounts fall back to displaying the raw SID instead of throwing an error.

### Event ID Reference

| Log | Source | Event ID | Meaning |
|-----|--------|----------|---------|
| System | Microsoft-Windows-Winlogon | 7001 | User Logon |
| System | Microsoft-Windows-Winlogon | 7002 | User Logoff |
| System | EventLog | 6005 | System Startup (Event Log service started) |
| System | EventLog | 6006 | System Shutdown (Event Log service stopped) |

---

## Expected Output

```
=== Login and Logoff Events (Last 14 Days) ===

Time                   Id  Event   User
----                   --  -----   ----
1/26/2024 7:42:24 AM  7001 Logon   DESKTOP-ABC\Dan
1/21/2024 4:27:22 PM  7002 Logoff  DESKTOP-ABC\Dan
1/21/2024 4:21:23 PM  7001 Logon   DESKTOP-ABC\Dan
1/21/2024 4:20:39 PM  7002 Logoff  DESKTOP-ABC\Dan

=== System Startup and Shutdown Events (Last 14 Days) ===

Time                   Id    Event             User
----                   --    -----             ----
1/26/2024 7:40:11 AM  6005  System Startup    System
1/21/2024 4:28:05 PM  6006  System Shutdown   System
```

---

