# Windows Server 2019 Enterprise Home Lab

**A hands-on Windows Server administration and IT support lab built with VMware Workstation, Active Directory, DNS, DHCP, Group Policy, a dedicated file server (FS01), Windows 10, and PowerShell.**

[Explore the documentation](./docs/) · [View lab screenshots](./images/) · [GitHub repository](https://github.com/Rapaljot/Windows-Server-2019-Enterprise-Lab)

---

## 1. Project Overview

This project documents the design, installation, configuration, administration, and troubleshooting of a **Windows Server 2019 enterprise-style home lab**. It uses virtual machines in **VMware Workstation** to simulate the services that an IT support technician or junior systems administrator might manage in a small business.

The lab focuses on practical tasks: setting up a domain controller, managing Active Directory users and groups, configuring DNS and DHCP, joining a Windows 10 workstation to a domain, applying Group Policy, configuring file shares on **FS01**, controlling access with NTFS and share permissions, using PowerShell, and diagnosing common client/server problems.

Each lab activity is documented with configuration steps, screenshots, and verification or troubleshooting notes where available.

### Project Goals

- Build and administer a Windows Server 2019 domain environment.
- Understand how **Active Directory Domain Services (AD DS)**, DNS, and DHCP work together.
- Manage users, security groups, organizational units (OUs), and client computers.
- Practice Windows 10 domain joining and domain-user support.
- Configure and test Group Policy Objects (GPOs).
- Configure **FS01** as a dedicated file server for departmental shares and NTFS permissions.
- Apply group-based access controls and validate file access from CLIENT01.
- Practice PowerShell-based administration and diagnostic commands.
- Document problems using an incident-style approach: symptoms, tests, root cause, resolution, and validation.

---

## 2. Tools and Technologies

| Technology | Use in the Lab |
| --- | --- |
| VMware Workstation | Hosts the virtual machines and virtual network |
| Windows Server 2019 | Server operating system for DC01 and FS01 |
| Windows 10 | Domain-joined client workstation |
| Active Directory Domain Services | Centralized domain authentication and directory management |
| DNS Server | Domain and host name resolution |
| DHCP Server | IP address and network configuration distribution |
| Group Policy Management | Centralized configuration of domain users and computers |
| Active Directory Users and Computers | OU, user, group, and computer administration |
| NTFS and SMB file sharing | Departmental file access and permission management |
| Windows PowerShell | Administration, verification, and troubleshooting |
| Server Manager | Windows Server role installation and management |

---

## 3. Lab Architecture

The lab uses a VMware virtual network connecting **DC01**, **FS01**, and **CLIENT01**. DC01 provides Active Directory, DNS, and DHCP services. FS01 is the dedicated Windows Server 2019 file server for departmental network shares. CLIENT01 joins the domain and is used to test authentication, Group Policy, connectivity, and access to the shared folders. Exact virtual-network settings and server IP addresses are documented in the relevant configuration guides rather than assumed here.

```text
                       VMware Workstation
                        Virtual Lab Network
                                |
             +------------------+------------------+
             |                  |                  |
       +-----+------+     +-----+------+     +-----+-------+
       | DC01       |     | FS01       |     | CLIENT01     |
       | Windows    |     | Windows    |     | Windows 10   |
       | Server 2019|     | Server 2019|     |             |
       |            |     |            |     | Domain-     |
       | AD DS      |     | SMB file   |     | joined      |
       | DNS / DHCP |     | shares     |     | workstation |
       | GPO        |     | NTFS access|     |             |
       +------------+     +------------+     +-------------+

         Domain: rapaljotlab.local
         CLIENT01 -> DC01: domain authentication and DNS
         CLIENT01 -> FS01: departmental shared-folder access

         Future expansion: DC02 (additional domain controller)
```

### Virtual Machines

| Hostname | Operating System | Role | Status |
| --- | --- | --- | --- |
| `DC01` | Windows Server 2019 | Primary domain controller; AD DS, DNS, and DHCP lab services | Lab server |
| `FS01` | Windows Server 2019 | Dedicated file server; departmental SMB shares and NTFS permissions | Lab file server |
| `CLIENT01` | Windows 10 | Domain-joined client for user, policy, network, and file-access testing | Lab workstation |
| `DC02` | Windows Server 2019 (proposed) | Additional domain controller for redundancy and replication practice | **Planned — not claimed as deployed** |

### Active Directory Domain

| Setting | Value |
| --- | --- |
| Domain name | `rapaljotlab.local` |
| Primary domain controller | `DC01` |
| File server | `FS01` |
| Client operating system | Windows 10 |
| Virtualization platform | VMware Workstation |

> **Networking note:** Domain-joined Windows clients must use an internal DNS server that can resolve Active Directory records. Using an unrelated DNS server can prevent domain-controller discovery even when basic IP connectivity works.

---

## 4. Active Directory Organization

The lab models common business departments so accounts, computers, policies, and permissions can be managed in an organized way.

### Organizational Unit Design

```text
rapaljotlab.local
|
+-- OU=Users
|   +-- OU=HR
|   +-- OU=Finance
|   +-- OU=Sales
|   +-- OU=IT
|
+-- OU=Computers
+-- OU=Servers
+-- OU=Groups
```

This is the **intended logical OU design** for the lab. Active Directory also provides built-in containers and the default **Domain Controllers** OU, which are not the same as custom OUs shown above.

### Administration Concepts Practiced

- Creating and organizing user accounts in departmental OUs.
- Creating security groups and assigning users to appropriate groups.
- Managing client computer objects in Active Directory.
- Understanding the relationship between OU placement and GPO application.
- Using groups to simplify access management instead of assigning permissions separately to every user.

---

## 5. Lab Activities and Documentation

The repository's [`docs/`](./docs/) folder contains the detailed walkthroughs. Topics covered by the project include:

| Lab Area | What the Activity Covers |
| --- | --- |
| Windows Server installation | Creating the server VM and installing Windows Server 2019 |
| VMware Tools | Installing guest integration tools and checking VM usability |
| Active Directory setup | Installing AD DS and setting up the domain controller |
| Active Directory administration | Working with OUs, user accounts, and security groups |
| DNS configuration and testing | Resolving domain names and validating domain-related DNS |
| DHCP configuration | Configuring IP address allocation and DHCP options |
| Windows 10 domain joining | Connecting the client to `rapaljotlab.local` |
| Group Policy | Creating, linking, updating, and verifying GPOs |
| File server (`FS01`) and NTFS permissions | Configuring departmental SMB shares on FS01, group-based access controls, and client access testing |
| PowerShell administration | Managing and inspecting Windows Server services and settings |
| Troubleshooting scenarios | Investigating common domain and client connectivity problems |

**Browse the supporting evidence:** [step-by-step documentation](./docs/) · [screenshots](./images/)

### Suggested Hands-on Validation

| Service or Feature | Verification Method |
| --- | --- |
| Client IP and DNS settings | `ipconfig /all` |
| Connectivity to DC01 | `ping` using the server's configured IP address |
| DNS lookup | `nslookup DC01.rapaljotlab.local` |
| Domain controller discovery | `nltest /dsgetdc:rapaljotlab.local` |
| Group Policy application | `gpupdate /force` and `gpresult /r` |
| File server connectivity | `Test-NetConnection FS01 -Port 445` from CLIENT01 |
| Domain file-share access | Open `\\FS01\<share-name>` from CLIENT01, replacing the placeholder with a configured share |
| NTFS access controls | Review the folder's **Security** tab and test with the intended user account |

A successful test should be supported by its actual output or screenshot. A command listed here is a **verification method**, not a claim that every test has passed.

---

## 6. FS01 File Server and Access Control

**FS01** is the dedicated **Windows Server 2019 file server** in this lab. It hosts departmental folders and SMB network shares, while **DC01** provides the Active Directory domain accounts and groups used to control access. Users connect to shared folders from the domain-joined **CLIENT01** workstation.

### File Server Responsibilities

| Component | Purpose |
| --- | --- |
| `FS01` | Hosts departmental folders, SMB shares, and NTFS permissions |
| `DC01` | Authenticates domain users and maintains AD security groups |
| `CLIENT01` | Tests mapped or UNC-based shared-folder access as a domain user |

### Departmental Access Model

The lab's departmental access model covers **HR, Finance, Sales, and IT**. Security groups are used to manage access rather than granting permissions to each user individually. Both **SMB share permissions** and **NTFS permissions** must allow the requested action for access to succeed.

Example file access path (replace `<share-name>` with a share that exists on FS01):

```text
\\FS01\<share-name>
```

### Configuration and Verification Workflow

1. Configure folders and shared-folder access on **FS01**.
2. Assign the relevant Active Directory security group to each departmental folder.
3. Configure the intended **NTFS permissions** and **SMB share permissions**.
4. Sign in to **CLIENT01** with a domain account from the department being tested.
5. Open the departmental share using the configured UNC path, such as `\\FS01\<share-name>`.
6. Test creating, opening, editing, saving, and deleting a sample file as permitted by the access policy.
7. Use an account from another department to verify restricted access where appropriate.
8. If a test fails, inspect group membership, inherited NTFS permissions, share permissions, and connectivity to FS01.

Useful verification commands:

```powershell
# From CLIENT01: check that the SMB service on FS01 is reachable
Test-NetConnection FS01 -Port 445

# From FS01: inspect the shares configured on the file server
Get-SmbShare
```

**Verification note:** The commands and steps describe how to test the file server. Successful access should only be recorded after confirming it with the relevant user account and keeping the screenshot or output. The detailed [file server documentation](./docs/) contains the configuration walkthrough.

---

## 7. Troubleshooting Case Study: INC-001

### Windows 10 Client Cannot Locate the Domain Controller

**Incident ID:** `INC-001`  
**Affected device:** Windows 10 client  
**Domain controller:** `DC01`  
**Domain:** `rapaljotlab.local`

**Problem:** The Windows 10 workstation could communicate with the domain controller by IP address, but it could not reliably resolve the controller's name, discover the domain controller, or access the domain's `SYSVOL` share.

**Root cause:** The client was configured to use an incorrect DNS server instead of the DNS service required for the Active Directory domain.

### Troubleshooting Process

1. Checked the client's network and DNS configuration with `ipconfig /all`.
2. Confirmed IP connectivity to the domain controller.
3. Tested hostname resolution with `nslookup`.
4. Tested Active Directory domain-controller discovery with `nltest`.
5. Identified the incorrect DNS server configuration.
6. Restored the client to the correct internal DNS configuration.
7. Repeated the DNS, domain-discovery, and file-share access tests.

### Before and After Results

| Test | Before DNS Correction | After DNS Correction |
| --- | --- | --- |
| Client IP address | `192.168.164.102` | `192.168.164.102` |
| Ping DC01 by IP address | Successful | Successful |
| Resolve DC01 hostname | Unsuccessful | Successful |
| Locate domain controller | Unsuccessful | Successful |
| Access `SYSVOL` | Unsuccessful | Successful |

**Resolution:** Correcting the client's DNS configuration restored domain-controller name resolution and discovery.

**Key lesson:** Successful IP connectivity does not prove that Active Directory DNS is working. When a domain client cannot locate a domain controller, verify its DNS server settings and the necessary AD DNS records before changing domain membership or credentials.

For the screenshots and expanded investigation, see the [troubleshooting documentation](./docs/).

---

## 8. PowerShell and Command-Line Skills

This lab uses Windows administration tools to inspect configuration, troubleshoot issues, and verify services.

```powershell
# Display client network configuration
ipconfig /all

# Resolve the domain controller's name
nslookup DC01.rapaljotlab.local

# Discover a domain controller for the lab domain
nltest /dsgetdc:rapaljotlab.local

# Update Group Policy on the client
gpupdate /force

# Display the Resultant Set of Policy summary
gpresult /r

# From CLIENT01: check file-server SMB connectivity
Test-NetConnection FS01 -Port 445
```

These are example commands used for learning and validation. Administrative commands should be run on the relevant machine with appropriate permissions.

---

## 9. Repository Structure

```text
Windows-Server-2019-Enterprise-Lab/
|
+-- README.md             # Project overview (this file)
+-- docs/                 # Detailed lab setup and troubleshooting guides
+-- images/               # Screenshots supporting the documentation
+-- interview Question/   # Interview preparation notes
+-- .vscode/              # Editor configuration
```

The project is organized so that **the README explains the environment**, **the `docs/` folder shows how tasks were performed**, and **the `images/` folder provides visual evidence**. Filenames may change as the documentation is refined; the folder links above are intended to remain stable.

---

## 10. Skills Demonstrated

| Skill Area | Practical Experience |
| --- | --- |
| Virtualization | VMware VM setup and guest administration |
| Windows Server | Role installation, configuration, and server management |
| Active Directory | Domain concepts, OUs, users, groups, and computer objects |
| Networking | TCP/IP, DNS, DHCP, and connectivity testing |
| Windows Client Support | Windows 10 domain membership and client-side diagnostics |
| Group Policy | Policy configuration, scope, refresh, and verification |
| File Server Administration | FS01 SMB sharing, NTFS permissions, and group-based departmental access |
| PowerShell / CLI | Administrative and troubleshooting commands |
| IT Troubleshooting | Incident documentation, root-cause analysis, and retesting |
| Technical Documentation | Reproducible procedures, screenshots, and test results |

### Roles This Project Supports

This project provides practical experience relevant to entry-level positions such as **IT Help Desk Technician**, **Desktop Support Technician**, **IT Support Specialist**, and **Junior System Administrator**.

---

## 11. Future Improvements

The lab will continue to grow. Planned enhancements include:

- [ ] Add and configure `DC02` as an additional Windows Server 2019 domain controller.
- [ ] Validate Active Directory and DNS replication between domain controllers.
- [ ] Expand troubleshooting scenarios for GPO failures, DHCP issues, and permission problems.
- [ ] Add repeatable PowerShell scripts for routine administration and reporting.
- [ ] Create a dedicated network diagram with verified IP addresses and VMware network settings.
- [ ] Add documented backup, restore, and recovery testing for DC01 and FS01.
- [ ] Review access control and security configuration against least-privilege principles.

These are **future objectives**, not completed features.

---

## 12. What I Learned

Building this lab has helped me connect individual administrative tasks into a working IT environment. In particular, it demonstrates why DNS is fundamental to Active Directory, how a domain-joined client depends on shared infrastructure services, how FS01 file-share access depends on both NTFS and SMB permissions and must be tested with the correct account, and how careful verification can identify a root cause faster than guessing.

Just as importantly, the project emphasizes clear technical documentation: recording the intended configuration, the steps performed, the commands used, the observed results, and any outstanding problems.

---

## Author

**Rapaljot Singh**  
GitHub: [@Rapaljot](https://github.com/Rapaljot)

*This is an educational home lab created to develop and demonstrate practical Windows Server, Active Directory, networking, and IT support skills.*
