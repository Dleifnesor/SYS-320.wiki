## Overview

Parse every record from an Apache `access.log` file into a `PSCustomObject` (one property per field), then query the resulting objects with `Where-Object`.

---

## Apache Combined Log Format Reference

Each line follows this structure:

```
IP Ident AuthUser [Date Time] "Method Page Protocol" Status Size "Referrer" "UserAgent"
```

When split word-by-word (`.Split(' ')`), the index positions map as:

| Index | Field      |
|-------|------------|
| 0     | IP         |
| 1     | Ident      |
| 2     | AuthUser   |
| 3     | Date       |
| 4     | Time       |
| 5     | Method     |
| 6     | Page       |
| 7     | Protocol   |
| 8     | Status     |
| 9     | Size       |
| 10    | Referrer   |
| 11    | UserAgent  |

---

## File 1 — `Parse-ApacheLogs.ps1`

Contains the `Parse-ApacheLogs` function. Reads `access.log`, loops over each line, splits into an array, and builds a `PSCustomObject` per record.

```powershell
function Parse-ApacheLogs {
    param (
        [string]$LogPath = ".\access.log"
    )

    $logs = Get-Content -Path $LogPath
    $parsedLogs = @()

    foreach ($line in $logs) {
        $words = $line.Split(' ')

        $entry = [PSCustomObject]@{
            IP        = $words[0]
            Ident     = $words[1]
            AuthUser  = $words[2]
            Date      = $words[3].TrimStart('[')
            Time      = $words[4].TrimEnd(']')
            Method    = $words[5].TrimStart('"')
            Page      = $words[6]
            Protocol  = $words[7].TrimEnd('"')
            Status    = $words[8]
            Size      = $words[9]
            Referrer  = $words[10].Trim('"')
            UserAgent = $words[11].TrimStart('"')
        }

        $parsedLogs += $entry
    }

    return $parsedLogs
}
```

---

## File 2 — `main.ps1`

Dot-sources the function file, calls `Parse-ApacheLogs`, stores the results, then produces two filtered outputs.

```powershell
# Dot-source the function file
. .\Parse-ApacheLogs.ps1

# Call the function and store results
$allLogs = Parse-ApacheLogs -LogPath ".\access.log"

# Deliverable 1 — Print all logs filtered to the 10.* network
Write-Host "=== All Logs (10.* Network) ===" -ForegroundColor Cyan
$allLogs | Where-Object { $_.IP -ilike "10.*" } | ForEach-Object {
    Write-Host $_
}

# Deliverable 2 — Filter by Page containing "page2.html" AND Referrer containing "index.html"
Write-Host "`n=== Filtered: Page='page2.html' & Referrer='index.html' ===" -ForegroundColor Cyan
$allLogs | Where-Object { $_.Page -ilike "*page2.html*" -and $_.Referrer -ilike "*index.html*" } | ForEach-Object {
    Write-Host $_
}
```

---

## Usage

```powershell
# From the directory containing both files and access.log:
.\main.ps1
```

---

## Notes

- `access.log` must be in the same directory as both scripts, or update `-LogPath` accordingly.
- The function strips bracket and quote characters from Date, Time, Method, Protocol, Referrer, and UserAgent fields during parsing.
- `$parsedLogs += $entry` builds the array incrementally — for very large log files, consider using a `[System.Collections.Generic.List[object]]` instead for better performance.
- Submit both `.ps1` files to GitHub and share the repo link.
