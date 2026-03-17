
## Setup

1. Copy `Courses2026SP.html` into `C:\xampp\htdocs\`
2. Start Apache via XAMPP Control Panel
3. Confirm the page loads at `http://localhost/Courses2026SP.html`
4. Right-click → Inspect to verify the data lives inside `<tr>` / `<td>` tags

---

## File Structure

```
Scraping Champlain Classes/
├── Get-CourseTable.ps1   # scraper function + translator function
├── main.ps1              # dot-sources Get-CourseTable.ps1, prints raw table
└── queries.ps1           # dot-sources Get-CourseTable.ps1, runs all queries
```

---

## Get-CourseTable.ps1

Contains both the scraper and the translator. Dot-source this file from any other script to load both functions.

Column notes:
- `Number` from the HTML is renamed to `Class Code`
- `Times` is split into `Time Start` and `Time End` on the `-` separator
- TBA rows (9 cells) get an empty string inserted at index 5 before column mapping to fix the column shift

```powershell
function Get-CourseTable {
    param(
        [string]$Url = "http://localhost/Courses2026SP.html"
    )

    $response = Invoke-WebRequest -Uri $Url
    $table    = $response.ParsedHtml.getElementsByTagName("table") | Select-Object -First 1

    # @() forces COM collection into a real PS array so integer indexing works
    $rows = @($table.getElementsByTagName("tr"))

    # Extract headers as plain strings
    $headers     = @()
    $headerCells = @($rows[0].getElementsByTagName("th"))
    if ($headerCells.Count -eq 0) {
        $headerCells = @($rows[0].getElementsByTagName("td"))
    }
    foreach ($cell in $headerCells) {
        $headers += $cell.innerText.Trim()
    }

    $courses = @()
    for ($i = 1; $i -lt $rows.Count; $i++) {
        $comCells = @($rows[$i].getElementsByTagName("td"))
        if ($comCells.Count -eq 0) { continue }

        # Extract all innerText into a plain string array before any manipulation
        $vals = @()
        foreach ($cell in $comCells) {
            $vals += $cell.innerText.Trim()
        }

        # TBA rows omit Times column (9 strings instead of 10)
        # Insert empty string at index 5 to realign columns
        if ($vals.Count -eq 9) {
            $vals = $vals[0..4] + @("") + $vals[5..8]
        }

        $obj = [PSCustomObject]@{}
        for ($j = 0; $j -lt $headers.Count; $j++) {
            $v = if ($j -lt $vals.Count) { $vals[$j] } else { "" }
            $obj | Add-Member -NotePropertyName $headers[$j] -NotePropertyValue $v
        }

        # Rename Number -> Class Code
        $obj | Add-Member -NotePropertyName "Class Code" -NotePropertyValue $obj.Number
        $obj.PSObject.Properties.Remove("Number")

        # Split Times -> Time Start / Time End
        $times = $obj.Times
        if ($times -match "^(.+?)-(.+)$") {
            $obj | Add-Member -NotePropertyName "Time Start" -NotePropertyValue $Matches[1]
            $obj | Add-Member -NotePropertyName "Time End"   -NotePropertyValue $Matches[2]
        } else {
            $obj | Add-Member -NotePropertyName "Time Start" -NotePropertyValue $times
            $obj | Add-Member -NotePropertyName "Time End"   -NotePropertyValue ""
        }
        $obj.PSObject.Properties.Remove("Times")

        $courses += $obj
    }

    return $courses
}


function Translate-Days {
    param(
        [Parameter(Mandatory)][array]$CourseTable
    )

    foreach ($course in $CourseTable) {
        $raw      = $course.Days
        $dayArray = @()

        # R = Thursday to avoid clash with T = Tuesday
        if ($raw -like "*M*") { $dayArray += "Monday"    }
        if ($raw -like "*T*") { $dayArray += "Tuesday"   }
        if ($raw -like "*W*") { $dayArray += "Wednesday" }
        if ($raw -like "*R*") { $dayArray += "Thursday"  }
        if ($raw -like "*F*") { $dayArray += "Friday"    }

        $course.Days = $dayArray
    }

    return $CourseTable
}
```

---

## main.ps1

```powershell
. .\Get-CourseTable.ps1

$FullTable  = Get-CourseTable
$translated = Translate-Days -CourseTable $FullTable

$FullTable
```

---

## queries.ps1

```powershell
. .\Get-CourseTable.ps1

$FullTable  = Get-CourseTable
$translated = Translate-Days -CourseTable $FullTable


# i) List all the classes of the instructor Furkan Paligu
Write-Host "`n--- i) Furkan Paligu's Classes ---`n"
$FullTable | Where-Object { $_.Instructor -eq "Furkan Paligu" } |
    Select-Object "Class Code", Instructor, Location, Days, "Time Start", "Time End"


# ii) List all the classes in FREE 105 on Wednesdays, only display Class Code and Times
Write-Host "`n--- ii) FREE 105 on Wednesdays (Class Code + Times) ---`n"
$translated | Where-Object {
    $_.Location -eq "FREE 105" -and
    $_.Days -contains "Wednesday"
} | Select-Object "Time Start", "Time End", "Class Code"


# iii) Make a list of all instructors that teach at least 1 SYS/NET/SEC/FOR/CSI/DAT course
# Sort by name and make it unique
Write-Host "`n--- iii) CIS-track Instructors (sorted, unique) ---`n"
$ITSInstructors = $FullTable | Where-Object {
    $_."Class Code" -like "SYS*" -or
    $_."Class Code" -like "NET*" -or
    $_."Class Code" -like "SEC*" -or
    $_."Class Code" -like "FOR*" -or
    $_."Class Code" -like "CSI*" -or
    $_."Class Code" -like "DAT*"
} | Select-Object Instructor | Sort-Object Instructor -Unique
$ITSInstructors


# iv) Group all instructors by number of classes, sort by class count
Write-Host "`n--- iv) Instructors by Number of Classes ---`n"
$FullTable |
    Where-Object { $_.Instructor -in $ITSInstructors.Instructor } |
    Group-Object Instructor |
    Select-Object Count, Name |
    Sort-Object Count -Descending
```

---
