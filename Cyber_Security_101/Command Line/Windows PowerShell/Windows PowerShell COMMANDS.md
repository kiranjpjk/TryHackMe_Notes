### Windows PowerShell — TryHackMe Cyber Security 101 (Complete Command Notes)

These are every PowerShell command introduced in the TryHackMe Windows PowerShell room (Command Line → Windows PowerShell), organized task-by-task with explanations, syntax, examples, and why they're useful in CTFs and cybersecurity. The room covers PowerShell basics, file navigation, piping/filtering, system & network enumeration, real-time analysis, and basic scripting.

![](https://www.google.com/s2/favicons?domain=https://tryhackme.com&sz=32)

TryHackMe+2

> This format is suitable for your GitHub `TryHackMe_Notes` repository.

### Task 3 — PowerShell Basics

### 1. `Get-Command`

Purpose: Lists PowerShell cmdlets, functions, aliases, and applications available on the system.

Syntax

PowerShell

```
Get-Command
```

Example

PowerShell

```
Get-Command
```

Output

Shows hundreds of available PowerShell commands.

Cybersecurity Use

Useful for discovering available enumeration commands on a Windows machine.

### 2. `Get-Command -Name Remove*`

Purpose: Finds commands whose names start with Remove.

Syntax

PowerShell

```
Get-Command -Name Remove*
```

Example Output

```
Remove-Item
Remove-Service
Remove-Variable
Remove-Module
```

TryHackMe Question

Used to search commands beginning with a specific verb.

![](https://www.google.com/s2/favicons?domain=https://dev.to&sz=32)

RSCyberTech+1

### 3. `Get-Help`

Purpose: Displays documentation for a cmdlet.

Syntax

PowerShell

```
Get-Help <cmdlet>
```

Examples

PowerShell

```
Get-Help Get-Service
Get-Help New-LocalUser
```

Cybersecurity Use

Learn unfamiliar PowerShell commands directly from the terminal.

### 4. `Get-Help -Examples`

Purpose: Shows example usage for a command.

Syntax

PowerShell

```
Get-Help <cmdlet> -Examples
```

Example

PowerShell

```
Get-Help New-LocalUser -Examples
```

Displays sample commands for creating users.

### 5. `Write-Output`

Purpose: Prints output to the console.

Syntax

PowerShell

```
Write-Output "Hello"
```

Alias

PowerShell

```
echo "Hello"
```

Output

```
Hello
```

Note

TryHackMe highlights that `echo` is an alias for `Write-Output`.

![](https://www.google.com/s2/favicons?domain=https://dev.to&sz=32)

RSCyberTech+1

### 6. `Get-Alias`

Purpose: Lists aliases in PowerShell.

Syntax

PowerShell

```
Get-Alias
```

Example Output

|  
Alias

|

Cmdlet

|  
| --- | --- |  
|

ls

|

Get-ChildItem

|  
|

pwd

|

Get-Location

|  
|

cat

|

Get-Content

|  
|

echo

|

Write-Output

|

### Task 4 — Navigating the File System & Working with Files

### 7. `Get-Location`

Purpose: Shows the current working directory.

Syntax

PowerShell

```
Get-Location
```

Alias

PowerShell

```
pwd
```

Example Output

```
Path
----
C:\Users\User
```

### 8. `Set-Location`

Purpose: Changes directories.

Syntax

PowerShell

```
Set-Location C:\Users
```

Alias

PowerShell

```
cd C:\Users
```

### 9. `Get-ChildItem`

Purpose: Lists files and folders.

Syntax

PowerShell

```
Get-ChildItem
```

Aliases

PowerShell

```
ls
dir
```

### Show Specific Directory

PowerShell

```
Get-ChildItem C:\Users
```

Lists everything inside `C:\Users`.

### Show Hidden Files

PowerShell

```
Get-ChildItem -Force
```

Useful during CTFs.

### Recursive Search

PowerShell

```
Get-ChildItem -Recurse
```

Lists all files inside subdirectories.

### 10. `Get-Content`

Purpose: Reads file contents.

Syntax

PowerShell

```
Get-Content file.txt
```

Aliases

PowerShell

```
cat file.txt
type file.txt
```

Output

Displays text inside a file.

### First Few Lines

PowerShell

```
Get-Content file.txt -Head 10
```

### Last Few Lines

PowerShell

```
Get-Content file.txt -Tail 20
```

Useful for log analysis.

### 11. `New-Item`

Purpose: Creates files or folders.

Create File

PowerShell

```
New-Item notes.txt -ItemType File
```

Create Folder

PowerShell

```
New-Item Reports -ItemType Directory
```

### 12. `Copy-Item`

Purpose: Copies files or directories.

PowerShell

```
Copy-Item flag.txt C:\Temp
```

### 13. `Move-Item`

Purpose: Moves files.

PowerShell

```
Move-Item report.txt C:\Backup
```

### 14. `Rename-Item`

Purpose: Renames a file or folder.

PowerShell

```
Rename-Item report.txt report_old.txt
```

### 15. `Remove-Item`

Purpose: Deletes files or folders.

Delete File

PowerShell

```
Remove-Item notes.txt
```

Delete Folder Recursively

PowerShell

```
Remove-Item Logs -Recurse
```

### Task 5 — Piping, Filtering & Sorting Data

PowerShell passes objects through the pipeline.

PowerShell

```
Command1 | Command2
```

### 16. `Where-Object`

Purpose: Filters output.

Syntax

PowerShell

```
Where-Object <condition>
```

### Filter Files Larger Than 100 Bytes

PowerShell

```
Get-ChildItem |
Where-Object Length -GT 100
```

TryHackMe Example

![](https://www.google.com/s2/favicons?domain=https://dev.to&sz=32)

RSCyberTech+1

### Filter Running Services

PowerShell

```
Get-Service |
Where-Object Status -EQ Running
```

### Filter Local Users

PowerShell

```
Get-LocalUser |
Where-Object Enabled -EQ True
```

### 17. `Sort-Object`

Purpose: Sorts objects.

### Sort Alphabetically

PowerShell

```
Get-Service |
Sort-Object Name
```

### Sort Descending

PowerShell

```
Get-Process |
Sort-Object CPU -Descending
```

Shows highest CPU usage.

### 18. `Select-Object`

Purpose: Selects specific properties.

### Show Process Name and PID

PowerShell

```
Get-Process |
Select-Object Name, Id
```

### First Five Items

PowerShell

```
Get-Service |
Select-Object -First 5
```

### Last Five Items

PowerShell

```
Get-Service |
Select-Object -Last 5
```

### 19. `Measure-Object`

Purpose: Counts or measures objects.

### Count Files

PowerShell

```
Get-ChildItem |
Measure-Object
```

### Count Cmdlets

PowerShell

```
Get-Command |
Measure-Object
```

TryHackMe uses this command.

![](https://www.google.com/s2/favicons?domain=https://dev.to&sz=32)

RSCyberTech+1

### Task 6 — System and Network Information

### 20. `Get-LocalUser`

Purpose: Lists local Windows user accounts.

PowerShell

```
Get-LocalUser
```

Output Includes

- Name
    
- Enabled
    
- Password Required
    
- Description
    

### Specific User

PowerShell

```
Get-LocalUser Administrator
```

### Lookup User by SID

PowerShell

```
Get-LocalUser -SID S-1-5-21-...
```

Used in TryHackMe questions.

![](https://www.google.com/s2/favicons?domain=https://dev.to&sz=32)

RSCyberTech+1

### 21. `Get-LocalGroup`

Purpose: Lists local groups.

PowerShell

```
Get-LocalGroup
```

Example groups:

- Administrators
    
- Users
    
- Guests
    
- Backup Operators
    

### 22. `Get-LocalGroupMember`

Purpose: Lists members of a group.

PowerShell

```
Get-LocalGroupMember Administrators
```

Shows all administrator accounts.

### 23. `Get-ComputerInfo`

Purpose: Displays Windows system information.

PowerShell

```
Get-ComputerInfo
```

Returns:

- OS Version
    
- Hostname
    
- BIOS
    
- Manufacturer
    
- RAM
    
- Build Number
    

### Only OS Version

PowerShell

```
(Get-ComputerInfo).OsVersion
```

Used in TryHackMe.

![](https://www.google.com/s2/favicons?domain=https://happycamper84.medium.com&sz=32)

by Rich+1

### Hostname Only

PowerShell

```
(Get-ComputerInfo).CsName
```

### 24. `Get-NetIPAddress`

Purpose: Displays IP addresses.

PowerShell

```
Get-NetIPAddress
```

Shows:

- IPv4
    
- IPv6
    
- Interface Alias
    
- Prefix Length
    

### IPv4 Only

PowerShell

```
Get-NetIPAddress -AddressFamily IPv4
```

Useful in CTF enumeration.

### 25. `Get-NetTCPConnection`

Purpose: Displays TCP connections.

PowerShell

```
Get-NetTCPConnection
```

Shows:

- Local Address
    
- Remote Address
    
- Port
    
- State
    

### Listening Ports

PowerShell

```
Get-NetTCPConnection |
Where-Object State -EQ Listen
```

### Specific Port

PowerShell

```
Get-NetTCPConnection |
Where-Object LocalPort -EQ 445
```

TryHackMe uses port 445.

![](https://www.google.com/s2/favicons?domain=https://dev.to&sz=32)

RSCyberTech+1

### 26. `Get-NetRoute`

Purpose: Shows routing table.

PowerShell

```
Get-NetRoute
```

Displays gateways and routes.

### 27. `Get-NetNeighbor`

Purpose: Shows ARP/neighbor table.

PowerShell

```
Get-NetNeighbor
```

Lists nearby devices.

### 28. `Get-DnsClientServerAddress`

Purpose: Displays configured DNS servers.

PowerShell

```
Get-DnsClientServerAddress
```

Useful for network troubleshooting.

### Task 7 — Real-Time System Analysis

### 29. `Get-Process`

Purpose: Lists running processes.

PowerShell

```
Get-Process
```

Shows:

- Name
    
- PID
    
- CPU
    
- Memory
    

### Specific Process

PowerShell

```
Get-Process explorer
```

### Highest CPU Processes

PowerShell

```
Get-Process |
Sort-Object CPU -Descending
```

### 30. `Stop-Process`

**