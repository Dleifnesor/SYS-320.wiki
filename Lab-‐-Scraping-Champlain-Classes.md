
## Bug Fix — COM Collection Indexing

`getElementsByTagName` returns a COM object (`__ComObject`), not a native PowerShell array. Integer indexing (`$collection[$j]`) on a raw COM collection returns `$null`, which is why every cell access throws `InvokeMethodOnNull`.

Fix: wrap every `getElementsByTagName` call in `@()` to coerce the result into a real PS array before indexing into it. Also switch `.length` to `.Count` to stay consistent with PS array semantics.

---

## Setup

1. Copy `Courses2026SP.html` into `C:\xampp\htdocs\`
2. Start Apache via XAMPP Control Panel
3. Confirm the page loads at `http://localhost/Courses2026SP.html`
4. Right-click → Inspect to verify the data lives inside `<tr>` / `<td>` tags

---

## File Structure

```
scraping-champlain-classes/
├── Get-CourseTable.ps1   # scraper function + translator function
├── main.ps1              # dot-sources Get-CourseTable.ps1, prints raw table
└── queries.ps1           # dot-sources Get-CourseTable.ps1, runs all queries
```

---

## Step 3 — Scraper Function

**`Get-CourseTable.ps1`**

Contains both the scraper and the translator so `main.ps1` and `queries.ps1` get both by dot-sourcing a single file.

```powershell
function Get-CourseTable {
    param(
        [string]$Url = "http://localhost/Courses2026SP.html"
    )

    $response = Invoke-WebRequest -Uri $Url
    $table    = $response.ParsedHtml.getElementsByTagName("table") | Select-Object -First 1

    # @() forces the COM collection into a real PS array so integer indexing works
    $rows = @($table.getElementsByTagName("tr"))

    # Pull headers from <th> tags; fall back to first row <td> if no <th> present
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
        $cells = @($rows[$i].getElementsByTagName("td"))
        if ($cells.Count -eq 0) { continue }

        $obj = [PSCustomObject]@{}
        for ($j = 0; $j -lt $headers.Count; $j++) {
            $val = if ($j -lt $cells.Count) { $cells[$j].innerText.Trim() } else { "" }
            $obj | Add-Member -NotePropertyName $headers[$j] -NotePropertyValue $val
        }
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

        # Wildcards per lab hint — R = Thursday to avoid clash with T = Tuesday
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

## Step 4 — Call via Dot Notation

**`main.ps1`**

```powershell
. .\Get-CourseTable.ps1

$courses = Get-CourseTable
$courses
```

Run with:

```powershell
.\main.ps1
```

Expected output is the raw course table as custom objects, with `Days` still as a raw string (e.g. `MWF`, `TR`).

---

## Step 5 — Translator Output

Still in `main.ps1`, or tested interactively:

```powershell
. .\Get-CourseTable.ps1

$courses    = Get-CourseTable
$translated = Translate-Days -CourseTable $courses
$translated
```

`Days` is now an array — e.g. `{Monday, Wednesday, Friday}` — which enables `-contains` filtering in subsequent queries.

---

## Step 6 — Queries

**`queries.ps1`**

```powershell
. .\Get-CourseTable.ps1

$courses    = Get-CourseTable
$translated = Translate-Days -CourseTable $courses


# i) All classes taught by Furkan Paligu
Write-Host "`n--- i) Furkan Paligu's Classes ---`n"
$courses | Where-Object { $_.Instructor -eq "Furkan Paligu" }


# ii) FREE 105 sections on Wednesdays — display Class Code and Times only
Write-Host "`n--- ii) FREE 105 on Wednesdays (Class Code + Times) ---`n"
$translated | Where-Object {
    $_."Class Code" -like "*FREE 105*" -and
    $_.Days -contains "Wednesday"
} | Select-Object "Class Code", Times


# iii) Unique instructors teaching at least one SYS/NET/SEC/FOR/CSI/DAT course
Write-Host "`n--- iii) CIS-track Instructors (sorted, unique) ---`n"
$courses | Where-Object {
    $_."Class Code" -like "SYS*" -or
    $_."Class Code" -like "NET*" -or
    $_."Class Code" -like "SEC*" -or
    $_."Class Code" -like "FOR*" -or
    $_."Class Code" -like "CSI*" -or
    $_."Class Code" -like "DAT*"
} | Select-Object -ExpandProperty Instructor | Sort-Object -Unique


# iv) All instructors grouped by class count, sorted descending
Write-Host "`n--- iv) Instructors by Number of Classes ---`n"
$courses |
    Group-Object Instructor |
    Select-Object Name, Count |
    Sort-Object Count -Descending
```

---

## Query Notes

| Query | Filter logic | Output fields |
|-------|-------------|---------------|
| i     | `Instructor -eq "Furkan Paligu"` | all columns |
| ii    | `"Class Code" -like "*FREE 105*"` + `Days -contains "Wednesday"` | Class Code, Times |
| iii   | subject prefix wildcard on Class Code | Instructor (sorted, unique) |
| iv    | `Group-Object Instructor` | Name, Count |

`-like "*FREE 105*"` accounts for variations in spacing or additional characters in the Class Code field. Adjust to `-eq "FREE 105"` if the field contains exactly that string.

---

## Deliverables

- [ ] Screenshot of `queries.ps1` script
- [ ] Screenshot of query i result
- [ ] Screenshot of query ii result
- [ ] Screenshot of query iii result
- [ ] Screenshot of query iv result
- [ ] GitHub link with all three `.ps1` files

