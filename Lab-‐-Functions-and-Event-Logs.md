
## 1) Get Login and Logoff Records from Windows Events

Get login and logoff records from Windows Events using `Get-EventLog`:

```powershell
# Get login and logoff records from Windows Events
Get-EventLog <LogName> -source Microsoft-Windows-<SourceName>
```

**Example Output:**

| Index | Time         | EntryType   | Source              | InstanceID | Message       |
|-------|-------------|-------------|---------------------|------------|---------------|
| 1256  | Jan 26 07:42 | Information | Microsoft-Windows-... | 7001       | User Logon    |
| 1202  | Jan 21 16:27 | Information | Microsoft-Windows-... | 7002       | User Logoff   |

---

## 2) Create Custom Objects from Event Logs

Create an empty array. Loop over each log returned by `Get-EventLog` and process the records one by one to form a new custom return object.

### A) New Object Properties

The new object will have 4 properties for display:

1. **Time** — `TimeGenerated` obtained originally from event logs
2. **Id** — `InstanceId` obtained originally from event logs
3. **Event** — Depending on the value of `InstanceID`, it will be `Logon` or `Logoff`
4. **User** — Obtained from the `ReplacementStrings` (an array) obtained originally from event logs

### B) Time Range

Event logs will be obtained for the last **14 days**.

---

## 3) Translate User SID to Username

Use `System.Security.Principal.SecurityIdentifier` to translate the user ID to a username. Do this on the **User** property.

**Expected Output:**

| Time                    | Id   | Event  | User                         |
|-------------------------|------|--------|------------------------------|
| 1/26/2024 7:42:24 AM   | 7001 | Logon  | DESKTOP-7QJFFJL\champuser   |
| 1/21/2024 4:27:22 PM   | 7002 | Logoff | DESKTOP-7QJFFJL\champuser   |
| 1/21/2024 4:21:23 PM   | 7001 | Logon  | DESKTOP-7QJFFJL\champuser   |
| 1/21/2024 4:20:39 PM   | 7002 | Logoff | DESKTOP-7QJFFJL\champuser   |

---

## 4) Turn Script into a Function

Convert your script into a function such that:

- **A)** It will take **1 input variable** and return the table of results.
- **B)** The input is the **number of days** for which you will obtain the logs.
- **C)** Call your function with the parameter and print the results on the screen.

---

## 5) Create a Function for Start and Shutdown Times

Create another function to obtain computer **start** and **shut-down** times. The returned object will have the same properties as your first function.

### Object Properties

1. **Time** — `TimeGenerated` obtained originally from event logs
2. **Id** — `EventId` *(Not InstanceId)* obtained originally from event logs
3. **Event** — Assign a custom string value based on `EventId`
4. **User** — Use the constant value: `"System"`

### Event IDs

- **Shutdown:** `6006`
- **Startup:** Find the EventId yourself

> **Note:** You can use a single function or two functions based on your choice.

**Expected Output:**

| Time                    | Id   | Event    | User   |
|-------------------------|------|----------|--------|
| 1/16/2024 9:15:17 AM   | 6006 | Shutdown | System |
| 1/16/2024 9:15:48 AM   | 6005 | Startup  | System |
| 1/16/2024 9:14:27 AM   | 6005 | Startup  | System |

---

## 6) Create a Separate Script Using Dot Notation

Create another script file and use **dot notation** to call functions from your first script file.

```powershell
. (Join-Path $PSScriptRoot "<YourScriptName>.ps1")
```

### Main Script Example Structure

```powershell
. (Join-Path $PSScriptRoot "String-Helper.ps1")

clear

# Get Login and Logoffs from the last 15 days
$loginoutsTable = <FunctionCall>
$loginoutsTable

# Get Shut Downs from the last 25 days
$shutdownsTable = <FunctionCall>
$shutdownsTable

# Get Start Ups from the last 25 days
$startupsTable = <FunctionCall>
$startupsTable
```

> **P.S.** In the example, two different functions were used to obtain shut-downs and starts. You can use a single function or two functions based on your choice.
