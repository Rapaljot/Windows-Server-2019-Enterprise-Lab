# Windows Server 2019 — File Server and NTFS Permissions Configuration

## 1. Overview

In this section of my Windows Server 2019 Enterprise Lab, I configured a Windows File Server to provide centralized file storage for different departments.

The File Server allows authorized employees to access shared folders over the network while preventing unauthorized access to confidential departmental files.

I used Active Directory security groups and NTFS permissions to control access to shared resources.

This lab demonstrates the implementation of the **AGDLP (Accounts → Global Groups → Domain Local Groups → Permissions)** model.

### Objectives

The objectives of this lab are to:

1. Prepare a Windows Server for file sharing.
2. Install the File Server role.
3. Create departmental shared folders.
4. Understand SMB sharing and NTFS permissions.
5. Verify Active Directory security groups.
6. Configure NTFS permissions using Domain Local Groups.
7. Configure SMB share permissions.
8. Apply the AGDLP model.
9. Access shared folders from Windows 10.
10. Test authorized and unauthorized access.
11. Verify permissions using PowerShell.
12. Document configuration and testing results.

---

## 2. Lab Environment

| Component | Configuration |
|---|---|
| Virtualization | VMware Workstation |
| Operating System | Windows Server 2019 |
| Domain Controller | DC01 |
| File Server | FS01 |
| Domain | rapaljotlab.local |
| Client Computer | Windows 10 |
| File Sharing Protocol | SMB |
| File System | NTFS |
| Permission Model | AGDLP |

**Note:** This guide uses `FS01` as a separate domain-joined member server. If using DC01 for a small isolated lab instead, replace `FS01` with `DC01` in the relevant steps and paths. A separate member server is recommended for production environments.

For simplicity, this lab uses `C:\Shares`. A separate data volume, such as `D:\Shares`, is preferable when available.

---

# Step 1 — Prepare the File Server

Before configuring file sharing, I prepared a Windows Server 2019 virtual machine to function as the organization's file server.

## 1.1 Create the File Server Virtual Machine

If a separate file server has not already been created, perform the following steps:

1. Open VMware Workstation.
2. Click **Create a New Virtual Machine**.
3. Select **Typical (recommended)**.
4. Attach the Windows Server 2019 ISO.
5. Select the appropriate Windows Server 2019 edition with **Desktop Experience**.
6. Name the virtual machine `FS01`.
7. Allocate suitable RAM, CPU, and storage resources.
8. Connect the virtual network adapter to the same VMware lab network used by DC01.
9. Complete the Windows Server installation.
10. Install VMware Tools.

Use a fresh Windows Server installation rather than cloning the already-promoted Domain Controller.

## 1.2 Rename the Server

1. Log in to Windows Server 2019.
2. Open **Server Manager**.
3. Select **Local Server**.
4. Click the current computer name.
5. Click **Change**.
6. Enter `FS01`.
7. Click **OK**.
8. Restart the server.

Verify the computer name using:

```powershell
hostname
```

Expected output:

```text
FS01
```

## 1.3 Configure Network Settings

Configure FS01 with an unused static IPv4 address in the same lab network as DC01.

The preferred DNS server must point to DC01's IP address so that FS01 can resolve the Active Directory domain.

| Setting | Configuration |
|---|---|
| Computer Name | FS01 |
| IPv4 Address | 192.168.164.11 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 192.168.164.2 |
| Preferred DNS | 192.168.164.10 |

Verify the configuration:

```cmd
ipconfig /all
```

Test domain name resolution:

```cmd
nslookup rapaljotlab.local
```

## 1.4 Join FS01 to the Domain

1. Press `Windows + R`.
2. Enter `sysdm.cpl`.
3. Open the **Computer Name** tab.
4. Click **Change**.
5. Select **Domain**.
6. Enter `rapaljotlab.local`.
7. Click **OK**.
8. Enter authorized domain administrator credentials.
9. Confirm the successful domain-join message.
10. Restart FS01.

After restarting, sign in with a domain account that has administrative permissions on FS01.

Verify domain membership using:

```powershell
(Get-CimInstance Win32_ComputerSystem).Domain
```

Expected result:

```text
rapaljotlab.local
```
![alt text](../images/12-file-server-and-ntfs-permissions-configuration/01-file-server-domain-membership.png)

*Figure 1: Verifying that FS01 has joined the Active Directory domain.*

---

# Step 2 — Install the File Server Role

## 2.1 Purpose

Windows Server provides File and Storage Services for managing shared folders, storage volumes, and network file access.

The **File Server** role service provides SMB file sharing functionality.

## 2.2 Open Add Roles and Features

1. Log in to FS01.
2. Open **Server Manager**.
3. Click **Manage**.
4. Select **Add Roles and Features**.
5. On the Before You Begin page, click **Next**.
6. Select **Role-based or feature-based installation**.
7. Click **Next**.
8. Select FS01 as the destination server.
9. Click **Next**.

## 2.3 Select the File Server Role

On the Server Roles page:

1. Expand **File and Storage Services**.
2. Expand **File and iSCSI Services**.
3. Locate **File Server**.
4. Select the checkbox if it is not already installed.
5. Click **Next**.
6. Continue through the Features page.
7. Review the installation summary.
8. Click **Install** if installation is required.

The File Server role service may already be installed by default.

![alt text](../images/12-file-server-and-ntfs-permissions-configuration/02-file-server-role.png)

*Figure 2: Reviewing or installing the File Server role service in Server Manager.*

## 2.4 Verify the Installation

Open PowerShell and execute:

```powershell
Get-WindowsFeature FS-FileServer
```

The role should display an installed state.

![alt text](../images/12-file-server-and-ntfs-permissions-configuration/03-verify-file-server-role.png)

*Figure 3: Verifying the installation status of the File Server role.*

---

# Step 3 — Understand Share Permissions and NTFS Permissions

Before configuring the shared folders, I reviewed the difference between SMB share permissions and NTFS permissions.

## 3.1 Share Permissions

Share permissions control access to a folder when users connect over the network through SMB.

The common share permissions are:

| Permission | Description |
|---|---|
| Read | View and read shared files |
| Change | Read, create, modify, and delete files |
| Full Control | Includes Change and control of share permissions |

## 3.2 NTFS Permissions

NTFS permissions control access to files and folders stored on an NTFS volume.

These permissions apply to both local access and network access.

| Permission | Description |
|---|---|
| Read | Open and read files |
| Write | Create or write files |
| Read & Execute | Read files and run applications |
| Modify | Read, create, edit, and delete files |
| Full Control | Includes Modify and permission-management capabilities |

## 3.3 Effective Permissions

When users access an SMB shared folder over the network, both share permissions and NTFS permissions are evaluated.

The user's effective access is limited by whichever permission layer is more restrictive.

For example:

| Share Permission | NTFS Permission | Network Access |
|---|---|---|
| Read | Modify | Read |
| Change | Read | Read |
| Change | Modify | Modify |
| Full Control | Read | Read |

For this lab, the appropriate Domain Local Groups will receive **Change** share permissions and **Modify** NTFS permissions.

---

# Step 4 — Plan the Departmental Folder Structure

I designed a shared folder structure for the company's four departments.

Each department will have its own shared folder with controlled permissions.

## 4.1 Planned Folder Structure

```text
C:\
└── Shares
    ├── HR
    ├── Finance
    ├── Sales
    └── IT
```

## 4.2 Departmental Access Requirements

| Department | Folder | Required Access |
|---|---|---|
| Human Resources | HR | Modify |
| Finance | Finance | Modify |
| Sales | Sales | Modify |
| IT | IT | Modify |

Each department should be able to modify its own files but should not automatically have access to other departments' folders.

For example:

- HR employees can access the HR folder.
- Finance employees can access the Finance folder.
- Sales employees can access the Sales folder.
- IT employees can access the IT folder.

This provides a practical example of access control based on job responsibilities.

---

# Step 5 — Create Departmental Folders

## 5.1 Create the Parent Folder

1. Open **File Explorer** on FS01.
2. Select **This PC**.
3. Open **Local Disk (C:)**.
4. Right-click an empty area.
5. Select **New > Folder**.
6. Name the folder:

   `Shares`

The folder path is:

```text
C:\Shares
```

## 5.2 Create the HR Folder

1. Open `C:\Shares`.
2. Right-click an empty area.
3. Select **New > Folder**.
4. Enter:

   `HR`

5. Press **Enter**.

## 5.3 Create Remaining Departmental Folders

I repeated the process for the remaining departments.

The following folders were created:

```text
C:\Shares\HR
C:\Shares\Finance
C:\Shares\Sales
C:\Shares\IT
```

![alt text](../images/12-file-server-and-ntfs-permissions-configuration/04-departmental-folders.png)

*Figure 4: Creating separate folders for the HR, Finance, Sales, and IT departments.*

---

# Step 6 — Verify Active Directory Security Groups

Before assigning file permissions, I verified the Active Directory groups created in the earlier AGDLP lab.

The security groups are used to assign access to shared folders without granting permissions directly to individual employees.

## 6.1 Global Security Groups

The following Global Groups contain departmental users:

| Global Group | Department |
|---|---|
| GG-HR-Users | HR |
| GG-Finance-Users | Finance |
| GG-Sales-Users | Sales |
| GG-IT-Users | IT |

## 6.2 Domain Local Security Groups

The following Domain Local Groups are used to assign permissions to shared folders:

| Domain Local Group | Resource |
|---|---|
| DL-FS-HR-Modify | HR Folder |
| DL-FS-Finance-Modify | Finance Folder |
| DL-FS-Sales-Modify | Sales Folder |
| DL-FS-IT-Modify | IT Folder |

## 6.3 Verify Group Nesting

On DC01:

1. Open **Active Directory Users and Computers**.
2. Navigate to the Groups OU.
3. Locate `DL-FS-HR-Modify`.
4. Right-click the group and select **Properties**.
5. Open the **Members** tab.
6. Verify that `GG-HR-Users` is a member.

Repeat this verification for the other departments.

The intended group membership is:

```text
GG-HR-Users
    └── DL-FS-HR-Modify

GG-Finance-Users
    └── DL-FS-Finance-Modify

GG-Sales-Users
    └── DL-FS-Sales-Modify

GG-IT-Users
    └── DL-FS-IT-Modify
```

## 6.4 Verify Using PowerShell

On DC01, execute:

```powershell
Get-ADGroupMember -Identity "DL-FS-HR-Modify"
```

This displays the direct members of the HR Domain Local Group.

To display nested user accounts:

```powershell
Get-ADGroupMember -Identity "DL-FS-HR-Modify" -Recursive |
    Select-Object Name, SamAccountName
```

![alt text](../images/12-file-server-and-ntfs-permissions-configuration/05-verify-agdlp-groups.png)

*Figure 5: Verifying the Active Directory security groups used for file permissions.*

---

# Step 7 — Configure NTFS Permissions for the HR Folder

The next step was to configure NTFS security permissions for the HR departmental folder.

## 7.1 Open HR Folder Properties

1. Log in to FS01 with an administrative account.
2. Open **File Explorer**.
3. Navigate to:

   `C:\Shares`

4. Right-click the `HR` folder.
5. Select **Properties**.
6. Open the **Security** tab.

The Security tab displays the users and groups that currently have permissions to the folder.

![alt text](../images/12-file-server-and-ntfs-permissions-configuration/06-hr-folder-security.png)

*Figure 6: Viewing the existing NTFS security permissions for the HR folder.*

---

## 7.2 Understand Permission Inheritance

By default, newly created folders can inherit security permissions from their parent folders.

For example, the HR folder may inherit permissions from:

`C:\Shares`

These inherited permissions can include access for broad groups such as Users or Authenticated Users.

For departmental folders containing restricted information, I wanted to assign permissions explicitly.

## 7.3 Disable Permission Inheritance

1. In the HR folder Properties window, open the **Security** tab.
2. Click **Advanced**.
3. Locate the inheritance settings.
4. Click **Disable inheritance**.
5. Select:

   **Convert inherited permissions into explicit permissions on this object**

This converts the inherited entries into permissions that can be managed directly on the HR folder.

**Important:** Do not remove the `SYSTEM` or `Administrators` access entries. Verify that these identities retain Full Control before changing other permissions.

![alt text](../images/12-file-server-and-ntfs-permissions-configuration/07-disable-ntfs-inheritance.png)

*Figure 7: Disabling inherited permissions on the HR folder.*

---

## 7.4 Remove Unnecessary Broad Access

After disabling inheritance, I reviewed the existing permission entries.

For the HR departmental folder, I removed unnecessary broad access entries such as:

- Everyone
- Users
- Authenticated Users
- Domain Users

Only remove these entries if present, and only after confirming the required administrative and departmental access.

I retained the necessary system and administrator permissions.

---

## 7.5 Add the HR Domain Local Group

To assign departmental access:

1. Opened the HR folder's **Advanced Security Settings** window.
2. Clicked **Add**.
3. Clicked **Select a principal**.
4. Entered:

   `DL-FS-HR-Modify`

5. Clicked **Check Names**.
6. Confirmed that the name resolved to the intended domain group.
7. Clicked **OK**.
8. Set **Type** to `Allow`.
9. Under **Basic permissions**, selected:

   **Modify**

10. Verified that the permission applies to:

    **This folder, subfolders and files**

11. Clicked **OK**.
12. Applied the changes.

![alt text](../images/12-file-server-and-ntfs-permissions-configuration/08-assign-hr-ntfs-permissions.png)

*Figure 8: Assigning Modify permissions to DL-FS-HR-Modify.*

---

## 7.6 Verify HR Folder Permissions

The intended NTFS configuration is:

| Security Principal | Permission |
|---|---|
| SYSTEM | Full Control |
| Administrators | Full Control |
| DL-FS-HR-Modify | Modify |

Any additional legitimate system or owner entries should be reviewed rather than removed without understanding their purpose.

### Explanation

The HR folder permissions are assigned to the Domain Local Group rather than directly to individual employee accounts.

This follows the AGDLP model and simplifies future access management.

If a new HR employee joins the company, an administrator can add them to `GG-HR-Users`.

Because this Global Group is nested inside `DL-FS-HR-Modify`, the employee receives the appropriate resource permissions after group membership is recognized in their sign-in session.

![alt text](../images/12-file-server-and-ntfs-permissions-configuration/09-verify-hr-ntfs-permissions.png)

*Figure 9: Verifying the NTFS permission entries assigned to the HR folder.*

---

# Step 8 — Configure NTFS Permissions for Remaining Departments

After configuring the HR folder, I repeated the process for Finance, Sales, and IT.

## 8.1 Finance Folder

Folder path:

```text
C:\Shares\Finance
```

Assigned:

| Security Principal | Permission |
|---|---|
| SYSTEM | Full Control |
| Administrators | Full Control |
| DL-FS-Finance-Modify | Modify |

## 8.2 Sales Folder

Folder path:

```text
C:\Shares\Sales
```

Assigned:

| Security Principal | Permission |
|---|---|
| SYSTEM | Full Control |
| Administrators | Full Control |
| DL-FS-Sales-Modify | Modify |

## 8.3 IT Folder

Folder path:

```text
C:\Shares\IT
```

Assigned:

| Security Principal | Permission |
|---|---|
| SYSTEM | Full Control |
| Administrators | Full Control |
| DL-FS-IT-Modify | Modify |

## 8.4 Verification

For each departmental folder, I confirmed that the corresponding Domain Local Group had Modify permission.

![alt text](../images/12-file-server-and-ntfs-permissions-configuration/10-departmental-ntfs-permissions.png)

*Figure 10: Verifying the NTFS permissions configured for the departmental folders.*

---

# Step 9 — Configure SMB Share Permissions

After configuring NTFS permissions, I made the departmental folders available over the network using SMB.

SMB stands for **Server Message Block**.

It is the protocol used by Windows computers to access shared files and folders over the network.

## 9.1 Share the HR Folder

1. Open **File Explorer** on FS01.
2. Navigate to:

   `C:\Shares`

3. Right-click the `HR` folder.
4. Select **Properties**.
5. Open the **Sharing** tab.
6. Click **Advanced Sharing**.
7. Select:

   **Share this folder**

8. Enter the share name:

   `HR`

9. Click **Permissions**.

![alt text](../images/12-file-server-and-ntfs-permissions-configuration/11-create-hr-share.png)

*Figure 11: Enabling SMB sharing for the HR departmental folder.*

---

## 9.2 Configure HR Share Permissions

In the share permissions window:

1. Reviewed the existing permission entries.
2. Added the `Administrators` group with Full Control.
3. Clicked **Add**.
4. Entered:

   `DL-FS-HR-Modify`

5. Clicked **Check Names**.
6. Clicked **OK**.
7. Selected the group.
8. Enabled **Change** and **Read** under Allow.
9. Removed the default `Everyone` entry if present.
10. Verified that administrative Full Control was retained.
11. Clicked **Apply** and **OK**.
12. Closed the Advanced Sharing dialog.

The intended share permissions are:

| Security Principal | Share Permission |
|---|---|
| Administrators | Full Control |
| DL-FS-HR-Modify | Change |

![alt text](../images/12-file-server-and-ntfs-permissions-configuration/12-hr-share-permissions.png)

*Figure 12: Assigning SMB share permissions to the HR Domain Local Group.*

---

# Step 10 — Share Remaining Departmental Folders

I repeated the SMB sharing process for Finance, Sales, and IT.

Each folder was shared using its departmental name.

## 10.1 Share Configuration

| Folder | Share Name | Domain Local Group |
|---|---|---|
| C:\Shares\HR | HR | DL-FS-HR-Modify |
| C:\Shares\Finance | Finance | DL-FS-Finance-Modify |
| C:\Shares\Sales | Sales | DL-FS-Sales-Modify |
| C:\Shares\IT | IT | DL-FS-IT-Modify |

Each corresponding Domain Local Group was assigned Change share permissions.

Administrators retained Full Control.

Broad entries such as Everyone were removed from the departmental share permissions after the required entries were confirmed.

## 10.2 Network Paths

After configuring the SMB shares, the folders were available through the following paths:

```text
\\FS01\HR
\\FS01\Finance
\\FS01\Sales
\\FS01\IT
```

These addresses are called **UNC paths** (Universal Naming Convention paths).

UNC paths allow Windows clients to access shared resources over the network.

![alt text](../images/12-file-server-and-ntfs-permissions-configuration/13-departmental-smb-shares.png)

*Figure 13: Verifying the four departmental SMB shares on FS01.*

---

# Step 11 — Verify SMB Shares Using PowerShell

After configuring the shares, I used PowerShell to verify the file-sharing configuration.

## 11.1 List SMB Shares

On FS01, execute:

```powershell
Get-SmbShare
```

This displays SMB shares configured on the server.

The output should include the four departmental shares.

Other administrative shares may also appear.

## 11.2 Verify Share Permissions

To inspect permissions assigned to the HR share:

```powershell
Get-SmbShareAccess -Name "HR"
```

This command displays the access control entries associated with the HR SMB share.

Repeat for the other departments:

```powershell
Get-SmbShareAccess -Name "Finance"
Get-SmbShareAccess -Name "Sales"
Get-SmbShareAccess -Name "IT"
```

## 11.3 Verify NTFS Permissions

To inspect the NTFS permissions on the HR folder:

```powershell
Get-Acl "C:\Shares\HR" |
    Format-List Access
```

Alternatively:

```cmd
icacls C:\Shares\HR
```

The results help verify that the expected Domain Local Group has been assigned access.

![alt text](../images/12-file-server-and-ntfs-permissions-configuration/14-powershell-share-verification.png)

*Figure 14: Verifying SMB share permissions and NTFS permissions using PowerShell.*

---

# Step 12 — Test Shared Folder Access from Windows 10

After configuring the File Server, I tested access from a domain-joined Windows 10 client computer.

The purpose of this test was to confirm that employees could access only the shared folders authorized for their department.

## 12.1 Verify Domain Connectivity

On the Windows 10 virtual machine:

1. Logged in using a domain user account.
2. Opened Command Prompt.
3. Verified that the client could resolve FS01:

```cmd
nslookup FS01.rapaljotlab.local
```

4. Tested SMB connectivity using PowerShell:

```powershell
Test-NetConnection FS01 -Port 445
```

The SMB port test should succeed when DNS, routing, and Windows Firewall rules are correctly configured.

---

## 12.2 Sign In as an HR Employee

For the first test, I used the fictional HR employee:

**Sarah Johnson**

Username:

```text
RAPALJOTLAB\sarah.johnson
```

I logged in to the Windows 10 domain-joined client using Sarah's account.

If a first-logon password change was required, I completed it before testing network access.

---

## 12.3 Access the HR Shared Folder

After logging in:

1. Opened **File Explorer**.
2. Clicked the address bar.
3. Entered:

```text
\\FS01\HR
```

4. Pressed **Enter**.

The HR shared folder should open because Sarah's account belongs to the HR Global Security Group.

Through AGDLP, that membership grants access to the HR Domain Local Group, which has the required share and NTFS permissions.

![alt text](../images/12-file-server-and-ntfs-permissions-configuration/15-hr-user-access.png)

*Figure 15: Testing authorized access to the HR shared folder from Windows 10.*

---

# Step 13 — Test File Creation and Modification

After accessing the HR folder, I tested whether Sarah could create and modify files.

## Configuration Steps

1. Opened the HR shared folder.
2. Right-clicked an empty area.
3. Selected **New > Text Document**.
4. Named the file:

   `HR-Test.txt`

5. Opened the text file.
6. Entered sample test information.
7. Saved the file.
8. Closed and reopened it to verify the changes.

### Purpose

This test verifies that the HR user has the expected Modify permissions.

The user should be able to:

- Create files
- Open files
- Modify files
- Save changes
- Delete files, subject to applicable NTFS permissions

![alt text](../images/12-file-server-and-ntfs-permissions-configuration/16-hr-file-modification-test.png)

*Figure 16: Verifying that an authorized HR employee can create and modify files.*

---

# Step 14 — Test Unauthorized Access

One of the most important parts of this lab was verifying that users could not access other departments' confidential files.

## 14.1 Test HR Access to Finance

While logged in as Sarah Johnson, I attempted to open:

```text
\\FS01\Finance
```

Because Sarah belongs to the HR department and does not have Finance permissions, access should be denied.

The expected result is an access-denied message or another indication that the user does not have permission to open the share.

![alt text](../images/12-file-server-and-ntfs-permissions-configuration/17-unauthorized-folder-access.png)

*Figure 17: Verifying that an HR user cannot access the Finance shared folder.*

---

## 14.2 Test Other Departments

I repeated the process using employees from the remaining departments.

Each user was tested in a separate domain sign-in session to avoid cached credentials or existing SMB sessions.

### Access Test Matrix

| User | HR | Finance | Sales | IT |
|---|---|---|---|---|
| Sarah Johnson (HR) | Allow | Deny | Deny | Deny |
| Mike Brown (Finance) | Deny | Allow | Deny | Deny |
| David Smith (Sales) | Deny | Deny | Allow | Deny |
| Jennifer Lee (IT) | Deny | Deny | Deny | Allow |

These are the expected results for the permission configuration designed in this lab.

### Explanation

This configuration demonstrates the principle of least privilege.

Employees are granted access only to the resources required for their departmental responsibilities.

Even IT departmental users are not automatically granted access to HR or Finance resources.

Administrative access is handled separately.

---

# Step 15 — Map a Network Drive

As an additional exercise, I configured a network drive for a domain user.

Mapping a network drive allows employees to access shared folders using a drive letter rather than entering the UNC path each time.

## 15.1 Map the HR Share

While logged in as an authorized HR employee:

1. Opened **File Explorer**.
2. Selected **This PC**.
3. Clicked **Map network drive**.
4. Selected drive letter:

   `H:`

5. Entered the folder path:

```text
\\FS01\HR
```

6. Selected **Reconnect at sign-in** if persistent access was required.
7. Clicked **Finish**.

The HR shared folder appeared as a mapped network drive.

![alt text](../images/12-file-server-and-ntfs-permissions-configuration/18-map-network-drive.png)

*Figure 18: Mapping the HR shared folder as a network drive.*

---

## 15.2 Verify the Mapped Drive

I opened Command Prompt and executed:

```cmd
net use
```

This displayed the network drives and connections associated with the user session.

The HR mapped drive should appear in the output.

### Alternative PowerShell/Command-Line Method

```cmd
net use H: \\FS01\HR /persistent:yes
```

This command maps the HR shared folder to drive letter H.

---

# Step 16 — Troubleshoot File Share Access

During file-sharing configuration, several common issues can occur.

## Issue 1 — Windows Cannot Access FS01

Possible causes:

- FS01 is powered off.
- Windows 10 and FS01 cannot communicate.
- Incorrect DNS configuration.
- SMB traffic is blocked by Windows Firewall.
- Incorrect network connection.

### Troubleshooting Commands

```cmd
nslookup FS01
```

```powershell
Test-NetConnection FS01 -Port 445
```

If TCP port 445 is blocked, review the File and Printer Sharing SMB firewall rules for the Domain network profile.

Do not disable Windows Firewall entirely or expose SMB directly to the public internet.

---

## Issue 2 — Access Is Denied

Possible causes:

- User is not a member of the required Global Group.
- Incorrect AGDLP group nesting.
- Missing SMB share permissions.
- Missing NTFS permissions.
- Old group memberships are cached in the user session.

### Troubleshooting Steps

1. Verify user membership in the departmental Global Group.
2. Verify that the Global Group is nested in the correct Domain Local Group.
3. Check SMB share permissions.
4. Check NTFS permissions.
5. Sign out and sign back in after group membership changes.
6. Repeat the access test.

---

## Issue 3 — User Can Open Files but Cannot Modify Them

Possible causes:

- Share permission is Read instead of Change.
- NTFS permission is Read instead of Modify.
- The file has more restrictive permissions.
- The file is marked read-only or locked by another process.

### Troubleshooting

Verify both permission layers:

```powershell
Get-SmbShareAccess -Name "HR"
```

```cmd
icacls C:\Shares\HR
```

Both permission layers must allow the intended operation.

---

## Issue 4 — Unauthorized User Can Access a Departmental Folder

Possible causes:

- Broad permissions were not removed.
- The user belongs to another authorized group.
- Group nesting is incorrect.
- The user has administrative privileges.
- An additional NTFS access entry allows access.

### Troubleshooting

1. Review the share permissions.
2. Review NTFS permissions.
3. Inspect the user's group memberships.
4. Check the **Effective Access** tab under Advanced Security Settings.
5. Remove unnecessary broad permissions after confirming required administrator access.

Avoid using explicit Deny permissions as the default method for restricting access. Correctly scoped Allow permissions are usually easier to maintain.

---

# Step 17 — Final Verification

After completing the File Server and NTFS permissions configuration, I reviewed the intended settings and tested the access control model.

## Verification Checklist

- [ ] FS01 is joined to the domain.
- [ ] The File Server role is installed.
- [ ] HR, Finance, Sales, and IT folders are created.
- [ ] SMB shares are configured.
- [ ] NTFS permissions are assigned to the correct Domain Local Groups.
- [ ] AGDLP group nesting is verified.
- [ ] Authorized employeesFS01 can access their folders.
- [ ] Authorized employees can create and modify files.
- [ ] Employees cannot access unauthorized departmental folders.
- [ ] SMB share permissions are verified with PowerShell.
- [ ] NTFS permissions are verified.
- [ ] Network drive mapping is tested.

## Expected Final Configuration

| Shared Folder | SMB Share | NTFS Permission Group |
|---|---|---|
| C:\Shares\HR | \\FS01\HR | DL-FS-HR-Modify |
| C:\Shares\Finance | \\FS01\Finance | DL-FS-Finance-Modify |
| C:\Shares\Sales | \\FS01\Sales | DL-FS-Sales-Modify |
| C:\Shares\IT | \\FS01\IT | DL-FS-IT-Modify |

Each corresponding group is assigned Modify NTFS permission and Change SMB share permission.

---

# Conclusion

In this lab, I implemented centralized file sharing on Windows Server 2019 using SMB shares, NTFS permissions, and Active Directory security groups.

I created separate shared folders for Human Resources, Finance, Sales, and Information Technology.

I used the AGDLP model to organize permission assignments through Global Groups and Domain Local Groups.

I also tested file access from a Windows 10 domain-joined client to verify that authorized employees could work with their department's files while unauthorized users were restricted.

This lab demonstrates practical skills in:

- Windows Server File Services
- SMB file sharing
- NTFS permissions
- Active Directory security groups
- AGDLP permission management
- Network drive mapping
- Access control troubleshooting
- PowerShell verification

These skills are applicable to IT Help Desk, Desktop Support, and Windows System Administration roles.

---

## Next Phase

After completing the File Server and NTFS Permissions lab, the next tasks may include:

- Automatically mapping network drives using Group Policy.
- Configuring read-only departmental access groups.
- Auditing access to shared folders.
- Implementing file server quotas using File Server Resource Manager.
- Testing backup and restore procedures.
