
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


# i) List all the classes of the instructor Furkan Paligu

# ii) List all the classes in FREE 105 on Wednesdays, only display Class Code and Times

# iii) Make a list of all instructors that teach at least 1 SYS/NET/SEC/FOR/CSI/DAT course

# iv) Group all instructors by number of classes, sort by class count

