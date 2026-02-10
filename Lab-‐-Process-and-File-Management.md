# Process and File Management - PowerShell Scripts

## Assignment Objectives
Create basic PowerShell commands to perform process and service management tasks.

---

## 1. List Processes Starting with 'C'

**Objective:** List every process where ProcessName starts with 'C'

```powershell
Get-Process | Where-Object {$_.ProcessName -like 'C*'}
```

**Alternative with formatted output:**
```powershell
Get-Process | Where-Object {$_.ProcessName -like 'C*'} | Format-Table ProcessName, Id, CPU, WorkingSet -AutoSize
```

**Explanation:**
- `Get-Process` retrieves all running processes
- `Where-Object` filters the results
- `$_.ProcessName -like 'C*'` matches process names starting with 'C'
- The wildcard `*` matches any characters after 'C'

---

## 2. List Processes NOT in System32

**Objective:** List every process where the path does NOT include "system32"

```powershell
Get-Process | Where-Object {$_.Path -notlike '*system32*'}
```

**Alternative with better output:**
```powershell
Get-Process | Where-Object {$_.Path -notlike '*system32*'} | Select-Object ProcessName, Id, Path | Format-Table -AutoSize
```

**Note:** Some processes may not have a Path property (like system processes), which will also be included in results.

**To handle null paths explicitly:**
```powershell
Get-Process | Where-Object {$_.Path -and $_.Path -notlike '*system32*'} | Select-Object ProcessName, Id, Path
```

**Explanation:**
- `Get-Process` retrieves all running processes
- `Where-Object` filters based on the Path property
- `-notlike '*system32*'` excludes any path containing "system32"
- The `$_.Path -and` part ensures Path exists before checking

---

## 3. Export Stopped Services to CSV

**Objective:** List every stopped service, order alphabetically, and save to CSV

```powershell
Get-Service | Where-Object {$_.Status -eq 'Stopped'} | Sort-Object Name | Export-Csv -Path "StoppedServices.csv" -NoTypeInformation
```

**To specify a full path:**
```powershell
Get-Service | Where-Object {$_.Status -eq 'Stopped'} | Sort-Object Name | Export-Csv -Path "C:\Users\$env:USERNAME\Desktop\StoppedServices.csv" -NoTypeInformation
```

**To view the results before exporting:**
```powershell
Get-Service | Where-Object {$_.Status -eq 'Stopped'} | Sort-Object Name
```

**Explanation:**
- `Get-Service` retrieves all Windows services
- `Where-Object {$_.Status -eq 'Stopped'}` filters only stopped services
- `Sort-Object Name` orders alphabetically by service name
- `Export-Csv` saves to a CSV file
- `-NoTypeInformation` prevents the type information header in the CSV

**Output Location:**
- If no path specified, saves to current PowerShell directory
- Use `Get-Location` or `pwd` to see current directory

---

## 4. Chrome Management Script

**Objective:** 
- If Chrome is NOT running: Start Chrome and navigate to Champlain.edu
- If Chrome IS running: Stop all Chrome instances

```powershell
# Check if Chrome is running
$chromeProcess = Get-Process -Name "chrome" -ErrorAction SilentlyContinue

if ($chromeProcess) {
    # Chrome is running - stop it
    Write-Host "Chrome is running. Stopping all Chrome processes..." -ForegroundColor Yellow
    Stop-Process -Name "chrome" -Force
    Write-Host "Chrome has been stopped." -ForegroundColor Green
} else {
    # Chrome is not running - start it
    Write-Host "Chrome is not running. Starting Chrome..." -ForegroundColor Yellow
    Start-Process "chrome.exe" "https://www.champlain.edu"
    Write-Host "Chrome started and navigated to Champlain.edu" -ForegroundColor Green
}
```

**Save as:** `Manage-Chrome.ps1`

**To run the script:**
```powershell
.\Manage-Chrome.ps1
```

**Explanation:**
- `Get-Process -Name "chrome" -ErrorAction SilentlyContinue` checks for Chrome processes without throwing errors
- `if ($chromeProcess)` checks if any Chrome process was found
- If found: `Stop-Process -Name "chrome" -Force` kills all Chrome instances
- If not found: `Start-Process "chrome.exe" "https://www.champlain.edu"` launches Chrome with the URL
- `Write-Host` provides user feedback with colored output

**Notes:**
- The script assumes Chrome is installed in a standard location (in PATH)
- `-Force` parameter forcefully closes Chrome without prompting
- Chrome executable name is typically "chrome" on Windows systems
- The URL parameter launches Chrome with Champlain.edu loaded

**Alternative Chrome Path (if needed):**
```powershell
$chromePath = "C:\Program Files\Google\Chrome\Application\chrome.exe"
Start-Process $chromePath "https://www.champlain.edu"
```

---

## Deliverables Checklist

- [ ] Screenshot of command 1 running and showing results
- [ ] Screenshot of command 2 running and showing results  
- [ ] Screenshot of command 3 running and showing CSV file created
- [ ] Screenshot of command 4 running (both scenarios: starting and stopping)
- [ ] Upload Manage-Chrome.ps1 (script #4) to GitHub
- [ ] Share GitHub link for script #4

---

## Tips for Screenshots

1. **Open PowerShell as Administrator** for best results (some processes require elevated privileges)
2. **Use PowerShell ISE or VS Code** for better script editing and testing
3. **Clear screen between commands** using `cls` for cleaner screenshots
4. **Show the command AND the output** in each screenshot
5. **For CSV output**, take a screenshot of both the command and the resulting file (open in Excel/Notepad)

---

## Common Issues and Solutions

**Issue:** "Execution of scripts is disabled on this system"  
**Solution:** 
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

**Issue:** Chrome not found  
**Solution:** Verify Chrome installation path and use full path in script

**Issue:** Access denied stopping processes  
**Solution:** Run PowerShell as Administrator

---

## GitHub Repository Setup

For uploading script #4:

```bash
# Initialize repository
git init
git add Manage-Chrome.ps1
git commit -m "Add Chrome management PowerShell script"

# Link to remote repository
git remote add origin <your-github-repo-url>
git push -u origin main
```

---

**Created by:** Dan  
**Course:** SYS265 - Network Management  
**Date:** February 2026
