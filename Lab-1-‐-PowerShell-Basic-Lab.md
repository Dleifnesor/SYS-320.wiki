# PowerShell Lab Documentation

## Objective
Complete the commands to obtain the results given

## Deliverables
Take screenshot for every command returning the results as intended (showing full command)

---

## Part-1 Networking

### #1 - Get IPv4 Address from Ethernet Interface

**Command:**
```powershell
# Get IPv4 Address from Ethernet Interface
(Get-NetIPAddress | Where-Object {$_.InterfaceAlias -ilike "Ethernet*"}).IPAddress
```

**Result:**
```
10.0.17.5
```

**Explanation:**
- `Get-NetIPAddress` retrieves IP address configuration
- Pipeline `|` passes all IP addresses to the next command
- `Where-Object {$_.InterfaceAlias -ilike "Ethernet*"}` filters for interfaces with "Ethernet" in the name
- `.IPAddress` property extracts just the IP address value

---

### #2 - Get IPv4 PrefixLength from Ethernet Interface

**Command:**
```powershell
# Get IPv4 PrefixLength from Ethernet Interface
(Get-NetIPAddress -AddressFamily IPv4 | Where-Object {$_.InterfaceAlias -ilike "Ethernet*"}).PrefixLength
```

**Result:**
```
24
```

**Explanation:**
- `-AddressFamily IPv4` filters for IPv4 addresses only
- Pipeline passes results to `Where-Object`
- `Where-Object {$_.InterfaceAlias -ilike "Ethernet*"}` filters for interfaces with "Ethernet" in the name (wildcard match)
- `.PrefixLength` extracts the subnet mask length (CIDR notation)

---

### #3 - Show me what classes there is of Win32 library that starts with net
### #4 - Sort alphabetically

**Command:**
```powershell
# Show what classes there is of win32 library that starts with Net, sort alphabetically
Get-WmiObject -List | Where-Object {$_.Name -ilike "Win32_Net*"} | Sort-Object Name
```

**Result:**
```
NameSpace: ROOT\cimv2

Name                     Methods              Properties
----                     -------              ----------
Win32_NetworkAdapter     {SetPowerState, R... {AdapterType, AdapterTypeId, AutoSens...
```

**Explanation:**
- `Get-WmiObject -List` retrieves all available WMI classes
- `Where-Object {$_.Name -ilike "Win32_Net*"}` filters classes starting with "Win32_Net"
- `Sort-Object Name` sorts results alphabetically by name

---

### #5 - Get DHCP Server IP
### #6 - Hide the table headers

**Command:**
```powershell
# Get dhcp server ip and hide the table headers
Get-CimInstance Win32_NetworkAdapterConfiguration -Filter "DHCPEnabled=true" | Select-Object DHCPServer | Format-Table -HideTableHeaders
```

**Result:**
```
10.0.17.2
```

**Explanation:**
- `Get-CimInstance Win32_NetworkAdapterConfiguration` retrieves network adapter configuration
- `-Filter "DHCPEnabled=true"` filters for DHCP-enabled adapters
- `Select-Object DHCPServer` selects only the DHCP server property
- `Format-Table -HideTableHeaders` formats output as table without headers

---

### #7 - Get DNS Server IPs for Ethernet interface and only display the first one

**Command:**
```powershell
# Get dns server ips and display only the first one
(Get-DnsClientServerAddress -AddressFamily IPv4 | Where-Object {$_.InterfaceAlias -ilike "Ethernet*"}).ServerAddresses[0]
```

**Result:**
```
10.0.17.2
```

**Explanation:**
- `Get-DnsClientServerAddress` retrieves DNS server addresses
- `-AddressFamily IPv4` filters for IPv4 addresses
- `Where-Object {$_.InterfaceAlias -ilike "Ethernet*"}` filters for Ethernet interfaces with wildcard matching
- `.ServerAddresses[0]` selects only the first DNS server from the array

---

## Part-2 Directory Listings

### #8 - List all the files in your working directory
(or any other directory that has .ps1 files) that has the extension ".ps1"

**Command:**
```powershell
# Choose a directory where you have some .ps1 files
cd $PSScriptRoot

# List files based on the file name
$files=(Get-ChildItem)
for ($j=0; $j -le $files.Count; $j++){
    if ($files[$j].Name -ilike "*.ps1"){
        Write-Host $files[$j].Name
    }
}
```

**Result:**
```
Basic.ps1
ProcessManagement.ps1
windows.ps1
```

**Explanation:**
- `cd $PSScriptRoot` changes to the script's directory
- `Get-ChildItem` retrieves all items in current directory
- Loop iterates through each file
- `-ilike "*.ps1"` filters for files with .ps1 extension
- `Write-Host` displays matching filenames

---

### #9 - Create a folder called "outfolder" if it does not already exists

**Command:**
```powershell
# Create folder if it does not exist
$folderpath="$PSScriptRoot\outfolder"
if (Test-Path $folderpath){
    Write-Host "Folder Already Exists"
}
else{
    New-Item -ItemType Directory -Path $folderpath
}
```

**Result:**
```
Directory: C:\Users\champuser\SYS320-01\week2

Mode        LastWriteTime      Length Name
----        -------------      ------ ----
d-----      1/26/2024  8:12 AM        outfolder

Folder Already Exists
```

**Explanation:**
- `$folderpath` stores the target folder path
- `Test-Path` checks if folder exists
- `New-Item -ItemType Directory` creates the folder if it doesn't exist
- Displays appropriate message based on existence

---

### #10 - List all the files in your working directory
(or any other directory that has .ps1 files) that has the extension ".ps1"
and save the results to out.csv file in "outfolder" directory

**Command:**
```powershell
cd $PSScriptRoot
$files=Get-ChildItem

$folderPath = "$PSScriptRoot/outfolder/"
$filePath = Join-Path $folderPath "out.csv"

# List all the files that has the extension ".ps1" and
# Save the results to out.csv file
$files | Where-Object {$_.Extension -eq ".ps1"} | Select-Object Name, Length, LastWriteTime | Export-Csv -Path $filePath
```

**Result:**
```
PS C:\Users\champuser\SYS320-01\week2> ls outfolder

Directory: C:\Users\champuser\SYS320-01\week2\outfolder

Mode        LastWriteTime      Length Name
----        -------------      ------ ----
-a----      1/26/2024  8:21 AM    3255 out.csv
```

**Explanation:**
- `Get-ChildItem` retrieves all files in directory
- `Where-Object {$_.Extension -eq ".ps1"}` filters for files with .ps1 extension
- `Select-Object` chooses specific properties to export (Name, Length, LastWriteTime)
- `Export-Csv` saves results to CSV file in outfolder

---

### #11 - Without changing the directory (do your operations recursively without getting in to the child directory), find every .csv file and change their extensions to .log. Then recursively display all the files

**Command:**
```powershell
# Without changing directory (don't go in outfolder), find
# every .csv file recursively and change extensions to .log
# Recursively display all the files (not directories)

$files=Get-ChildItem -Recurse -File
$files | Where-Object {$_.Extension -eq '.csv'} | Rename-Item -NewName {$_.Name -replace '.csv', '.log'}
Get-ChildItem -Recurse -File
```

**Result:**
```
Directory: C:\Users\champuser\SYS320-01\week2

Mode        LastWriteTime      Length Name
----        -------------      ------ ----
-a----      1/26/2024  8:27 AM    2005 Basic.ps1
-a----      1/26/2024  7:43 AM     256 ProcessManagement.ps1
-a----      1/21/2024  4:26 PM    3059 windows.ps1

Directory: C:\Users\champuser\SYS320-01\week2\outfolder

Mode        LastWriteTime      Length Name
----        -------------      ------ ----
-a----      1/26/2024  8:21 AM    3255 out.log
```

**Explanation:**
- `Get-ChildItem -Recurse -File` gets all files recursively (including subdirectories)
- `Where-Object {$_.Extension -eq '.csv'}` filters for CSV files
- `Rename-Item -NewName {$_.Name -replace '.csv', '.log'}` changes .csv extension to .log using string replacement
- Final `Get-ChildItem -Recurse -File` displays all files after the rename operation

---

## Key PowerShell Concepts Used

### Cmdlets
- `Get-NetIPAddress` - Network IP configuration
- `Get-WmiObject` / `Get-CimInstance` - Windows Management Instrumentation queries
- `Get-DnsClientServerAddress` - DNS configuration
- `Get-ChildItem` - File system navigation
- `Test-Path` - Path existence checking
- `New-Item` - Create files/folders
- `Export-Csv` - Export data to CSV
- `Rename-Item` - Rename files/folders

### Filtering & Selection
- `Where-Object` - Filter objects based on conditions
- `Select-Object` - Choose specific properties
- `-ilike` - Case-insensitive wildcard matching
- `-eq` - Equality comparison

### Formatting
- `Format-Table` - Table output formatting
- `Sort-Object` - Sort results

### Parameters Used
- `-Recurse` - Include subdirectories
- `-File` - Files only (exclude directories)
- `-HideTableHeaders` - Hide table headers
- `-AddressFamily` - Specify IP version
- `-InterfaceAlias` - Network interface name

### Variables & Operators
- `$variable` - Variable declaration
- `.Property` - Property access
- `[index]` - Array indexing
- `-replace` - String replacement
- `Join-Path` - Path combination

---

## Notes

- All commands use proper PowerShell syntax with appropriate cmdlets
- Network commands require appropriate permissions
- File operations respect current working directory unless specified otherwise
- Recursive operations use `-Recurse` flag to traverse subdirectories
