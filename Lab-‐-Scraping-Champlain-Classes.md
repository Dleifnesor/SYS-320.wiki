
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

        # TBA rows omit the Times column (9 cells instead of 10)
        # Insert an empty string at index 5 to realign columns before mapping
        if ($cells.Count -eq 9) {
            $cells = $cells[0..4] + @("") + $cells[5..8]
        }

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


# ii) FREE 105 on Wednesdays — display Number and Times only
Write-Host "`n--- ii) FREE 105 on Wednesdays (Number + Times) ---`n"
$translated | Where-Object {
    $_.Number -like "*FREE 105*" -and
    $_.Days -contains "Wednesday"
} | Select-Object Number, Times


# iii) Unique instructors teaching at least one SYS/NET/SEC/FOR/CSI/DAT course
Write-Host "`n--- iii) CIS-track Instructors (sorted, unique) ---`n"
$courses | Where-Object {
    $_.Number -like "SYS*" -or
    $_.Number -like "NET*" -or
    $_.Number -like "SEC*" -or
    $_.Number -like "FOR*" -or
    $_.Number -like "CSI*" -or
    $_.Number -like "DAT*"
} | Select-Object -ExpandProperty Instructor |
    Where-Object { $_ -and $_ -notmatch "^\d" } |
    Sort-Object -Unique


# iv) All instructors grouped by number of classes, sorted descending
Write-Host "`n--- iv) Instructors by Number of Classes ---`n"
$courses |
    Where-Object { $_.Instructor -and $_.Instructor -notmatch "^\d" } |
    Group-Object Instructor |
    Select-Object Name, Count |
    Sort-Object Count -Descending
```

---

## Query Notes

The column header in the HTML is `Number`, not `Class Code`. The TBA rows (internships, field experience) omit the `Times` cell entirely, causing a column shift — fixed in `Get-CourseTable` by inserting an empty string at index 5 for any 9-cell row. Rows where `Instructor` parses as a date string (e.g. `1/12 - 5/01`) are filtered out in queries iii and iv with `-notmatch "^\d"`.

---

## Expected Results

**i) Furkan Paligu's Classes**

| Number | Course Title | Days | Times |
|---|---|---|---|
| CCC 410ITS-01 | Capstone Design | TF | 8:55AM-9:45AM |
| CCC 412-01 | ITS Capstone Senior Project | MTH | 8:30AM-9:45AM |
| CSI 230-01 | Linux/Unix Programming | W | 12:15PM-3PM |
| SEC 335-01 | Eth. Hacking & Pen. Testing | T | 10AM-12:45PM |
| SYS 320-01 | Automation and Scripting | W | 12:15PM-3PM |
| SYS 360-01 | Cloud Admin & Deploy. | F | 10AM-12:45PM |

**ii) FREE 105 on Wednesdays**

No results — `FREE` is not a course prefix in this catalog. The assignment uses it as a placeholder example the same way it shows `JOYC 310`. The empty output is correct.

**iii) CIS-track Instructors (SYS/NET/SEC/FOR/CSI/DAT), sorted unique**

```
Alexandre Tolstenko Nogueira
Amy Keigwin
Brian Hall
David Ginter
Dean Lawson
Frank Canovatchel
Furkan Paligu
Joe Eastman
Joseph Letourneau
Lakysha Patnode
Mariam Khader
Murat Gungor
Paul Igo
Ryan Gillen
Vikas Thammanna Gowda
Wei Kian Chen
```

**iv) All Instructors by Class Count (descending, top 20 shown)**

```
21  Craig Pepin
20  Robert Wakefield
18  Dana Steinhoff
15  Jennifer Vincent
13  Christopher Mendenhall
 8  Rachel Hooper
 7  Valerie Esposito
 7  Joe Eastman
 6  Kel Bachus
 6  Tarn Foerg
 6  Furkan Paligu
 6  Sarah Stack
 6  Alexandre Tolstenko Nogueira
 6  Michael Quayle
 6  John Donovan
 6  April Mentzer
 6  Zoltan Sachs
 6  David Ginter
 5  Barrie Silver
 5  Parthiv Patel
...
```

---

## Deliverables

- [ ] Screenshot of `queries.ps1` script
- [ ] Screenshot of query i result
- [ ] Screenshot of query ii result
- [ ] Screenshot of query iii result
- [ ] Screenshot of query iv result
- [ ] GitHub link with all three `.ps1` files

---

## GitHub

```
https://github.com/Dleifnesor/sys320/tree/main/scraping-champlain-classes
```
