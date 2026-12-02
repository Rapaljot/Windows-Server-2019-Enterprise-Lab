# Windows Server 2019 — PowerShell Administration

## 1. Overview

After configuring the Windows Server 2019 Enterprise Lab, I began learning PowerShell administration.

Windows PowerShell is a command-line shell and scripting environment developed by Microsoft.

It allows system administrators to manage Windows operating systems, Active Directory, network configurations, services, and other system components using commands and scripts.

PowerShell is particularly useful in enterprise environments because administrators can automate repetitive tasks instead of performing every operation manually through graphical management tools.

In this section, I practiced PowerShell administration on my Windows Server 2019 Domain Controller.

### Objectives

The objectives of this lab are to:

1. Understand PowerShell commands and syntax.
2. Retrieve Windows Server system information.
3. Check network configurations.
4. Manage Active Directory using PowerShell.
5. Retrieve employee account information.
6. Verify Organizational Units.
7. Inspect Active Directory security groups.
8. Verify AGDLP group nesting.
9. Practice account administration.
10. Inspect shared folders and NTFS permissions.
11. Monitor Windows Server services.
12. Review Windows event logs.
13. Export administrative reports to CSV files.

## Lab Environment

| Component | Configuration |
|---|---|
| Operating System | Windows Server 2019 |
| Virtualization | VMware Workstation |
| Domain Controller | DC01 |
| Domain | rapaljotlab.local |
| Departments | HR, Finance, Sales, IT |
| PowerShell Version | Windows PowerShell 5.1 |
| Management Module | ActiveDirectory |

> **Note:** Commands that make changes should only be used on authorized lab accounts and resources. Read-only commands are used first to understand the environment before making changes.

---

# Step 1 — Open Windows PowerShell

## 1.1 Purpose

The first step was to open Windows PowerShell on the Domain Controller.

PowerShell provides a command-line interface for performing administrative tasks.

## 1.2 Configuration Steps

1. Started the Windows Server 2019 virtual machine in VMware Workstation.
2. Logged in using the domain Administrator account.
3. Opened the **Start** menu.
4. Searched for **Windows PowerShell**.
5. Right-clicked **Windows PowerShell**.
6. Selected **Run as administrator**.
7. Accepted the User Account Control prompt, if displayed.

The Windows PowerShell console opened.
![alt text](../images/13-powershell-administration/01-open-powershell.png)

*Figure 1: Opening Windows PowerShell with administrative privileges on DC01.*

---

# Step 2 — Verify the PowerShell Version

After opening PowerShell, I checked the version installed on Windows Server.

## 2.1 Run the Version Command

I executed:

```powershell
$PSVersionTable
```

### Explanation

The `$PSVersionTable` variable displays information about the current PowerShell environment.

It includes properties such as:

- PSVersion
- PSEdition
- OS or platform information, depending on the edition
- Compatible PowerShell versions

On Windows Server 2019, the built-in Windows PowerShell version is normally 5.1.

### Verification Command

To display only the PowerShell version:

```powershell
$PSVersionTable.PSVersion
```

![alt text](../images/13-powershell-administration/02-powershell-version.png)

*Figure 2: Verifying the installed Windows PowerShell version.*

---

# Step 3 — Learn Basic PowerShell Commands

Before performing administrative tasks, I practiced several basic PowerShell commands.

PowerShell commands are called **cmdlets**.

Most cmdlets follow a Verb-Noun naming convention.

For example:

```powershell
Get-Service
```

Here:

- `Get` represents the action.
- `Service` represents the object being retrieved.

## 3.1 Display Available Commands

```powershell
Get-Command
```

This command displays commands available in the current PowerShell session.

To display commands related to services:

```powershell
Get-Command *Service*
```

## 3.2 Learn About a Command

```powershell
Get-Help Get-Service
```

This displays help information about the `Get-Service` cmdlet.

To view examples:

```powershell
Get-Help Get-Service -Examples
```

## 3.3 Display Running Processes

```powershell
Get-Process
```

This command retrieves processes running on the server.

## 3.4 Display Windows Services

```powershell
Get-Service
```

This command retrieves Windows service information.

![alt text](../images/13-powershell-administration/03-basic-powershell-commands.png)

*Figure 3: Practicing basic PowerShell administrative commands.*

---

# Step 4 — Retrieve Windows Server Information

In this step, I used PowerShell to retrieve system information from DC01.

## 4.1 Verify the Computer Name

```powershell
hostname
```

Expected output:

```text
DC01
```

## 4.2 Display Windows Operating System Information

```powershell
Get-ComputerInfo
```

This command retrieves detailed information about the operating system and computer.

The output may include:

- Computer name
- Windows edition
- Operating system version
- Build number
- Hardware information
- System configuration

## 4.3 Display Selected Information

To display only important information, I executed:

```powershell
Get-ComputerInfo |
    Select-Object CsName, WindowsProductName, OsVersion, OsBuildNumber
```

### Explanation

The pipeline operator `|` passes results from one command to another.

In this example, `Get-ComputerInfo` retrieves system information, while `Select-Object` displays only the selected properties.

![alt text](../images/13-powershell-administration/04-server-system-information.png)

*Figure 4: Retrieving Windows Server 2019 system information using PowerShell.*

---

# Step 5 — Verify Network Configuration

After retrieving system information, I used PowerShell to examine the network configuration.

## 5.1 Display Network Adapter Information

```powershell
Get-NetAdapter
```

This command displays network adapters installed on the computer.

The output includes information such as:

- Adapter name
- Interface description
- Connection status
- Link speed
- MAC address

## 5.2 Display IPv4 Addresses

```powershell
Get-NetIPAddress -AddressFamily IPv4
```

This command displays IPv4 addresses assigned to network interfaces.

## 5.3 Display Network Configuration

```powershell
Get-NetIPConfiguration
```

This command displays important network settings, including:

- IPv4 address
- Default gateway
- DNS server information
- Network interface information

## 5.4 Display DNS Server Addresses

```powershell
Get-DnsClientServerAddress -AddressFamily IPv4
```

This command identifies the DNS server addresses configured on the network adapters.

![alt text](../images/13-powershell-administration/05-network-configuration.png)

*Figure 5: Verifying Windows Server network configuration using PowerShell.*

---

# Step 6 — Test Network Connectivity

Network troubleshooting is one of the most common responsibilities of an IT Support Technician.

PowerShell provides commands to diagnose connectivity problems.

## 6.1 Test Connectivity to DC01

```powershell
Test-Connection -ComputerName DC01 -Count 4
```

This command sends four ICMP echo requests to DC01.

## 6.2 Test External Connectivity

If internet access is available, execute:

```powershell
Test-Connection -ComputerName 1.1.1.1 -Count 4
```

This tests connectivity to an external IP address.

A firewall or network policy may block ICMP traffic, so unsuccessful ping responses do not always mean connectivity is completely unavailable.

## 6.3 Test DNS Resolution

```powershell
Resolve-DnsName dc01.rapaljotlab.local
```

### Purpose

This command performs a DNS lookup for the Domain Controller.

The expected result is a DNS record resolving DC01 to its configured IP address.

![alt text](../images/13-powershell-administration/06-network-connectivity-test.png)

*Figure 6: Testing network connectivity and DNS resolution with PowerShell.*

---

# Step 7 — Import the Active Directory PowerShell Module

Windows Server provides a PowerShell module specifically designed for Active Directory administration.

This module contains cmdlets for managing users, computers, groups, Organizational Units, and domains.

## 7.1 Import the Module

I executed:

```powershell
Import-Module ActiveDirectory
```

### Explanation

The `Import-Module` cmdlet loads a PowerShell module into the current session.

The `ActiveDirectory` module provides commands such as:

- Get-ADUser
- Get-ADGroup
- Get-ADGroupMember
- Get-ADComputer
- Get-ADOrganizationalUnit
- Get-ADDomain
- Get-ADDomainController

## 7.2 Verify the Module

```powershell
Get-Module ActiveDirectory
```

## 7.3 Display Active Directory Commands

```powershell
Get-Command -Module ActiveDirectory
```

![alt text](../images/13-powershell-administration/07-active-directory-module.png)

*Figure 7: Loading and verifying the Active Directory PowerShell module.*

---

# Step 8 — Retrieve Active Directory Domain Information

After loading the Active Directory module, I retrieved information about the configured domain.

## 8.1 Display Domain Information

```powershell
Get-ADDomain
```

### Purpose

The `Get-ADDomain` command retrieves information about the Active Directory domain.

It can display:

- DNS domain name
- NetBIOS domain name
- Domain functional level
- Domain Controllers
- Domain identifiers

## 8.2 Display Selected Domain Properties

```powershell
Get-ADDomain |
    Select-Object DNSRoot, NetBIOSName, DomainMode
```

The expected domain information includes:

```text
DNSRoot      : rapaljotlab.local
NetBIOSName  : RAPALJOTLAB
```

## 8.3 Display Domain Controllers

```powershell
Get-ADDomainController -Filter * |
    Select-Object HostName, IPv4Address, Site
```

This command displays Domain Controllers found in the domain.

![alt text](../images/13-powershell-administration/08-domain-information.png)

*Figure 8: Retrieving Active Directory domain and Domain Controller information.*

---

# Step 9 — Retrieve Active Directory Organizational Units

In the previous lab sections, I created Organizational Units for the fictional company.

I used PowerShell to verify the Organizational Unit structure.

## 9.1 Display All Organizational Units

```powershell
Get-ADOrganizationalUnit -Filter *
```

## 9.2 Display Organizational Unit Names and Paths

```powershell
Get-ADOrganizationalUnit -Filter * |
    Select-Object Name, DistinguishedName |
    Format-Table -AutoSize
```

### Explanation

The `DistinguishedName` property identifies the location of an Active Directory object.

For example:

```text
OU=HR,OU=Users,OU=RapaljotLab,DC=rapaljotlab,DC=local
```

This identifies the HR Organizational Unit inside the company's Active Directory structure.

## 9.3 Display Company Organizational Units

```powershell
Get-ADOrganizationalUnit -Filter * `
    -SearchBase "OU=RapaljotLab,DC=rapaljotlab,DC=local" |
    Select-Object Name, DistinguishedName
```

![alt text](../images/13-powershell-administration/09-organizational-units.png)

*Figure 9: Verifying the company's Active Directory Organizational Units with PowerShell.*

---

# Step 10 — Retrieve Active Directory User Accounts

One of the most useful PowerShell skills for IT administrators is retrieving employee information from Active Directory.

## 10.1 Display All Domain Users

```powershell
Get-ADUser -Filter *
```

This command retrieves user accounts from the Active Directory domain.

It may include built-in administrative accounts as well as employee accounts.

## 10.2 Display Usernames and Account Status

```powershell
Get-ADUser -Filter * |
    Select-Object Name, SamAccountName, Enabled |
    Format-Table -AutoSize
```

### Explanation

The output includes:

- `Name` — Employee's display name
- `SamAccountName` — Employee's domain username
- `Enabled` — Whether the account is enabled

## 10.3 Retrieve a Specific Employee

To retrieve Sarah Johnson's account:

```powershell
Get-ADUser -Identity "sarah.johnson"
```

## 10.4 Display Additional User Properties

```powershell
Get-ADUser -Identity "sarah.johnson" `
    -Properties Department, Title, EmailAddress |
    Select-Object Name, SamAccountName, Department, Title, EmailAddress, Enabled
```

Some additional properties may be empty if they have not yet been configured.

![alt text](../images/13-powershell-administration/10-active-directory-users.png)

*Figure 10: Retrieving employee information using Active Directory PowerShell commands.*

---

# Step 11 — Display Users by Department

In this lab, the company contains four departments:

- HR
- Finance
- Sales
- IT

Each department has a separate Organizational Unit.

I used PowerShell to retrieve the employees assigned to each department.

## 11.1 Display HR Employees

```powershell
Get-ADUser -Filter * `
    -SearchBase "OU=HR,OU=Users,OU=RapaljotLab,DC=rapaljotlab,DC=local" |
    Select-Object Name, SamAccountName
```

## 11.2 Display Finance Employees

```powershell
Get-ADUser -Filter * `
    -SearchBase "OU=Finance,OU=Users,OU=RapaljotLab,DC=rapaljotlab,DC=local" |
    Select-Object Name, SamAccountName
```

## 11.3 Display Sales Employees

```powershell
Get-ADUser -Filter * `
    -SearchBase "OU=Sales,OU=Users,OU=RapaljotLab,DC=rapaljotlab,DC=local" |
    Select-Object Name, SamAccountName
```

## 11.4 Display IT Employees

```powershell
Get-ADUser -Filter * `
    -SearchBase "OU=IT,OU=Users,OU=RapaljotLab,DC=rapaljotlab,DC=local" |
    Select-Object Name, SamAccountName
```

![alt text](../images/13-powershell-administration/11-department-users.png)

*Figure 11: Retrieving Active Directory users from departmental Organizational Units.*

---

# Step 12 — Count Employee Accounts

After displaying the employee accounts, I verified how many employees existed in the company's Active Directory structure.

## 12.1 Count All Employees

```powershell
Get-ADUser -Filter * `
    -SearchBase "OU=Users,OU=RapaljotLab,DC=rapaljotlab,DC=local" |
    Measure-Object
```

### Expected Result

If all 15 planned accounts have been created inside the departmental OUs:

```text
Count : 15
```

## 12.2 Count HR Employees

```powershell
(
    Get-ADUser -Filter * `
        -SearchBase "OU=HR,OU=Users,OU=RapaljotLab,DC=rapaljotlab,DC=local"
).Count
```

### Expected Result

```text
4
```

![alt text](../images/13-powershell-administration/12-user-count.png)

*Figure 12: Counting employee accounts using PowerShell.*

---

# Step 13 — Retrieve Active Directory Security Groups

In the Active Directory Security Groups section of this lab, department-based security groups were created.

I used PowerShell to retrieve the group information.

## 13.1 Display Domain Security Groups

```powershell
Get-ADGroup -Filter "GroupCategory -eq 'Security'" |
    Select-Object Name, GroupScope |
    Format-Table -AutoSize
```

### Explanation

Active Directory groups can have different scopes, including:

- Global
- Domain Local
- Universal

Group scopes determine how groups can be used and how membership works.

## 13.2 Retrieve the HR Global Group

```powershell
Get-ADGroup -Identity "GG-HR-Users"
```

## 13.3 Display Group Members

```powershell
Get-ADGroupMember -Identity "GG-HR-Users" |
    Select-Object Name, SamAccountName, ObjectClass
```

This command displays the users or other objects that belong directly to the HR Global Group.

![alt text](../images/13-powershell-administration/13-security-group-members.png)

*Figure 13: Verifying security group membership using PowerShell.*

---

# Step 14 — Verify AGDLP Group Nesting

In the previous Active Directory configuration, I used the AGDLP model to manage departmental access permissions.

AGDLP represents:

- **A** — Accounts
- **G** — Global Groups
- **DL** — Domain Local Groups
- **P** — Permissions

For example, the HR Global Group is nested inside the HR Domain Local Group.

## 14.1 Verify HR Group Nesting

```powershell
Get-ADGroupMember -Identity "DL-FS-HR-Modify" |
    Select-Object Name, ObjectClass
```

### Expected Result

If the AGDLP configuration is correct, the output should include:

```text
Name          ObjectClass
----          -----------
GG-HR-Users   group
```

## 14.2 Verify All Departmental Groups

To verify the four departments together, I executed:

```powershell
$Groups = @(
    "DL-FS-HR-Modify"
    "DL-FS-Finance-Modify"
    "DL-FS-Sales-Modify"
    "DL-FS-IT-Modify"
)

$Results = foreach ($Group in $Groups) {
    Get-ADGroupMember -Identity $Group |
        Select-Object @{
            Name = "DomainLocalGroup"
            Expression = { $Group }
        }, Name, ObjectClass
}

$Results | Format-Table -AutoSize
```

### Explanation

This script performs the following actions:

1. Creates a list of departmental Domain Local Groups.
2. Uses a `foreach` loop to examine each group.
3. Retrieves the direct members of each group.
4. Records the Domain Local Group name.
5. Displays the results in a formatted table.

The expected nesting is:

| Domain Local Group | Global Group |
|---|---|
| DL-FS-HR-Modify | GG-HR-Users |
| DL-FS-Finance-Modify | GG-Finance-Users |
| DL-FS-Sales-Modify | GG-Sales-Users |
| DL-FS-IT-Modify | GG-IT-Users |

The PowerShell output should be checked against the groups actually created in Active Directory.

![alt text](../images/13-powershell-administration/14-agdlp-group-verification.png)

*Figure 14: Verifying departmental AGDLP group nesting using PowerShell.*

---

# Step 15 — Practice Active Directory Account Administration

PowerShell can also be used to enable, disable, and unlock employee accounts.

These operations are common IT Help Desk responsibilities.

## 15.1 Check User Account Status

Before making any changes, I checked the current account status.

```powershell
Get-ADUser -Identity "ryan.walker" |
    Select-Object Name, Enabled
```

## 15.2 Preview Disabling a User Account

```powershell
Disable-ADAccount -Identity "ryan.walker" -WhatIf
```

### Explanation

The `-WhatIf` parameter shows what the command would do without actually disabling the account.

This is useful when learning administrative commands.

## 15.3 Disable a Lab User Account

If the account is specifically selected for the exercise, the following command can be executed:

```powershell
Disable-ADAccount -Identity "ryan.walker" -Confirm
```

PowerShell requests confirmation before performing the operation.

## 15.4 Verify Account Status

```powershell
Get-ADUser -Identity "ryan.walker" |
    Select-Object Name, Enabled
```

The `Enabled` property should be `False` after a successful disable operation.

## 15.5 Re-enable the Account

After completing the test:

```powershell
Enable-ADAccount -Identity "ryan.walker" -Confirm
```

I verified that the account was enabled again.

![alt text](../images/13-powershell-administration/15-account-administration.png)

*Figure 15: Practicing Active Directory account administration with PowerShell.*

---

# Step 16 — Inspect Shared Folders

PowerShell can also retrieve information about folders shared over the network.

In this lab, departmental shared folders were configured for HR, Finance, Sales, and IT.

## 16.1 Display SMB Shares

```powershell
Get-SmbShare
```

### Explanation

The `Get-SmbShare` cmdlet retrieves SMB shares available on the local Windows Server.

The output may include:

- Share name
- Local folder path
- Share description

On a Domain Controller, system shares such as SYSVOL and NETLOGON may also appear.

## 16.2 Display Share Names and Paths

```powershell
Get-SmbShare |
    Select-Object Name, Path, Description |
    Format-Table -AutoSize
```

## 16.3 Inspect Share Permissions

After identifying the actual share name, the permissions can be inspected using:

```powershell
Get-SmbShareAccess -Name "HR"
```

![alt text](../images/13-powershell-administration/16-shared-folders.png)

*Figure 16: Inspecting Windows Server shared folders and SMB permissions.*

---

# Step 17 — Verify NTFS Permissions

In addition to SMB share permissions, Windows Server uses NTFS permissions to control file and folder access.

PowerShell can retrieve NTFS access control information.

## 17.1 Inspect Folder Permissions

First, identify the actual folder path used in the file server lab.

For example, if the HR folder is stored at `C:\Shares\HR`, execute:

```powershell
Get-Acl -Path "C:\Shares\HR"
```

## 17.2 Display Detailed Access Rules

```powershell
(Get-Acl -Path "C:\Shares\HR").Access |
    Select-Object IdentityReference, FileSystemRights, AccessControlType, IsInherited |
    Format-Table -AutoSize
```

### Explanation

The output shows:

- Identity or security group
- Assigned NTFS permissions
- Allow or Deny access rule
- Whether the rule is inherited

This information helps administrators troubleshoot folder access problems.

![alt text](../images/13-powershell-administration/17-ntfs-permissions.png)

*Figure 17: Verifying NTFS folder permissions using PowerShell.*

---

# Step 18 — Monitor Windows Server Services

PowerShell provides commands for checking the status of Windows services.

This is useful when troubleshooting Active Directory, DNS, DHCP, and other server components.

## 18.1 Display Running Services

```powershell
Get-Service |
    Where-Object { $_.Status -eq "Running" }
```

## 18.2 Check Active Directory Services

```powershell
Get-Service -Name NTDS, Netlogon
```

## 18.3 Check DNS Service

```powershell
Get-Service -Name DNS
```

## 18.4 Check DHCP Service

If the DHCP Server role is installed on DC01:

```powershell
Get-Service -Name DHCPServer
```

### Explanation

The `Get-Service` cmdlet retrieves the current status of Windows services.

Administrators can use this command to determine whether important services are running or stopped.

![alt text](../images/13-powershell-administration/18-server-services.png)

*Figure 18: Checking Active Directory, DNS, and DHCP service status using PowerShell.*

---

# Step 19 — Review Windows Event Logs

Windows Event Logs record information about system activities, warnings, and errors.

IT administrators use event logs to investigate system problems.

## 19.1 Retrieve Recent System Events

```powershell
Get-WinEvent -LogName System -MaxEvents 20
```

This command retrieves up to 20 recent events from the System log.

## 19.2 Retrieve Recent Application Events

```powershell
Get-WinEvent -LogName Application -MaxEvents 20
```

## 19.3 Filter Recent Errors and Warnings

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = "System"
    Level = 2, 3
    StartTime = (Get-Date).AddDays(-7)
} -MaxEvents 20 |
    Select-Object TimeCreated, Id, LevelDisplayName, ProviderName, Message |
    Format-Table -Wrap
```

### Explanation

This command searches the System event log for errors and warnings recorded during the previous seven days.

- Level `2` represents Error.
- Level `3` represents Warning.

If no matching events are found, the command may return a message indicating that no events matched the query.

![alt text](../images/13-powershell-administration/19-windows-event-logs.png)

*Figure 19: Retrieving Windows Server system event logs using PowerShell.*

---

# Step 20 — Export Active Directory Users to CSV

One of the most useful PowerShell capabilities is exporting information into reports.

In enterprise environments, IT administrators may generate reports containing account information, group membership, and system configurations.

For this exercise, I created an Active Directory user report.

## 20.1 Create a Reports Folder

First, I created a directory to store the generated reports.

```powershell
New-Item -ItemType Directory -Path "C:\LabReports" -Force
```

## 20.2 Export User Information

I executed:

```powershell
Get-ADUser -Filter * `
    -SearchBase "OU=Users,OU=RapaljotLab,DC=rapaljotlab,DC=local" `
    -Properties Department |
    Select-Object Name, SamAccountName, Department, Enabled |
    Export-Csv -Path "C:\LabReports\AD-Users.csv" -NoTypeInformation
```

### Explanation

This command performs the following actions:

1. Retrieves user accounts from the company's Users OU.
2. Retrieves department information.
3. Selects the relevant account properties.
4. Exports the results into a CSV file.

The resulting file is saved as:

```text
C:\LabReports\AD-Users.csv
```

## 20.3 Verify the Exported File

I opened File Explorer and navigated to:

```text
C:\LabReports
```

I verified that the CSV file had been created.

I then opened the file to review the exported user information.

![alt text](../images/13-powershell-administration/20-export-users-csv.png)

*Figure 20: Exporting Active Directory user information to a CSV report.*


---

# Step 21 — Create a Server Administration Report

After exporting Active Directory user information, I created a basic system report.

## 21.1 Export Server Information

```powershell
Get-ComputerInfo |
    Select-Object CsName, WindowsProductName, OsVersion, OsBuildNumber |
    Export-Csv -Path "C:\LabReports\Server-Information.csv" -NoTypeInformation
```

## 21.2 Export Windows Service Information

```powershell
Get-Service |
    Select-Object Name, DisplayName, Status |
    Export-Csv -Path "C:\LabReports\Windows-Services.csv" -NoTypeInformation
```

### Purpose

These reports can help administrators document:

- Server identity
- Operating system information
- Installed Windows services
- Current service status

The reports can also be used for troubleshooting, inventory management, and documentation.

![alt text](../images/13-powershell-administration/21-powershell-reports.png)

*Figure 21: Generating Windows Server administration reports using PowerShell.*

---

# Step 22 — Final Verification

After performing the PowerShell exercises, I reviewed the commands and results to verify the server configuration.

## Verification Checklist

| Task | Expected Result |
|---|---|
| Open PowerShell | Successful |
| Verify PowerShell version | Version displayed |
| Retrieve system information | DC01 information displayed |
| Verify IPv4 configuration | Network settings displayed |
| Test domain DNS resolution | Domain Controller resolved |
| Import Active Directory module | Successful |
| Retrieve domain information | Domain information displayed |
| Retrieve Organizational Units | OUs displayed |
| Retrieve employee accounts | Users displayed |
| Verify departmental users | Accounts listed by OU |
| Verify security groups | Group information displayed |
| Verify AGDLP nesting | Expected memberships shown |
| Inspect shared folders | SMB shares displayed |
| Inspect NTFS permissions | Access rules displayed |
| Check Windows services | Service status displayed |
| Retrieve event logs | Events displayed |
| Export CSV reports | Files created |

## Screenshots

The screenshots captured during this section provide evidence of the PowerShell commands executed and the results returned by Windows Server.

---

# Conclusion

In this section, I practiced Windows Server 2019 administration using Windows PowerShell.

I used PowerShell to inspect operating system information, verify network configuration, retrieve Active Directory objects, examine security groups, and troubleshoot server services.

I also practiced common administration tasks, including inspecting NTFS permissions, reviewing Windows event logs, and generating CSV reports.

These exercises helped me develop practical PowerShell skills that are useful for IT Help Desk, Desktop Support, and Windows System Administrator roles.

## Skills Practiced

- PowerShell commands and syntax
- PowerShell pipelines
- Windows Server management
- Network troubleshooting
- Active Directory administration
- User account management
- Organizational Unit verification
- Security group management
- AGDLP group nesting
- SMB and NTFS permission inspection
- Windows service monitoring
- Windows Event Log analysis
- CSV report generation

---