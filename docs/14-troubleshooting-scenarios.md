# Windows Server 2019 — Troubleshooting Scenarios

## 1. Project Overview

In this phase of my Windows Server 2019 Enterprise Lab, I practiced troubleshooting common issues encountered in an Active Directory domain environment.

The purpose of this lab is to develop practical troubleshooting skills used by IT Help Desk Technicians, Desktop Support Specialists, and System Administrators.

Instead of only configuring Windows Server services, I will intentionally simulate problems in my isolated virtual lab, investigate their causes, apply solutions, and verify that normal functionality has been restored.

## Lab Environment

| Component | Configuration |
|---|---|
| Virtualization | VMware Workstation |
| Server OS | Windows Server 2019 |
| Domain Controller | DC01 |
| Active Directory Domain | rapaljotlab.local |
| Client OS | Windows 10 |
| Server IP Address | 192.168.164.10 |
| Network | 192.168.164.0 |
| DNS Server | DC01 |
| Server Roles | AD DS, DNS, DHCP |

> **Lab Safety:** These troubleshooting exercises should be performed only in an isolated test environment. Before intentionally changing configurations, record the original settings and create a VMware snapshot if appropriate.

---

# Scenario 1 — Windows 10 Cannot Locate the Domain Controller

## Step 1 — Understand the Problem

### 1.1 Scenario Description

A Windows 10 computer is unable to locate the Active Directory Domain Controller.

The client computer is connected to the network, but domain-related operations may fail.

Possible symptoms include:

- The computer cannot locate the domain.
- Domain authentication fails when cached credentials are unavailable.
- Group Policy updates fail.
- Domain resources become inaccessible.
- The client reports that the domain cannot be contacted.

For this exercise, I will intentionally configure an incorrect DNS server address on the Windows 10 client to simulate the issue.

### 1.2 Example Help Desk Ticket

| Field | Information |
|---|---|
| Ticket ID | INC-001 |
| Category | Network / Active Directory |
| Affected Device | Windows 10 Client |
| Server | DC01 |
| Priority | Medium |
| Issue | Computer cannot locate Domain Controller |
| Suspected Cause | Incorrect DNS configuration |
| Status | Open — Troubleshooting |

### 1.3 Troubleshooting Objectives

The objectives of this exercise are to:

1. Verify network connectivity before making changes.
2. Record the original DNS settings.
3. Simulate an incorrect DNS configuration.
4. Identify the symptoms.
5. Diagnose DNS resolution problems.
6. Restore the correct DNS server address.
7. Verify Domain Controller discovery.
8. Document the troubleshooting process.

---

# Step 2 — Verify the Existing Network Configuration

Before introducing the problem, I checked the Windows 10 client's network configuration.

This provides a baseline for comparing the configuration before and after troubleshooting.

## 2.1 Start the Virtual Machines

### Configuration Steps

1. Open VMware Workstation.
2. Start the Windows Server 2019 virtual machine named DC01.
3. Wait for the server to finish starting.
4. Confirm that Active Directory and DNS services are available.
5. Start the Windows 10 virtual machine.
6. Sign in using an account with permission to change the client's network settings.

The Windows Server and Windows 10 virtual machines must be connected to networks that allow them to communicate.

## 2.2 Check the Client's IP Configuration

On Windows 10:

1. Open the Start menu.
2. Search for **Command Prompt**.
3. Open Command Prompt.
4. Execute:

```cmd
ipconfig /all
```

### Purpose

The `ipconfig /all` command displays detailed network configuration information.

I checked:

- IPv4 address
- Subnet mask
- Default gateway
- DNS servers
- DHCP status

### Example Configuration

| Setting | Example Value |
|---|---|
| IPv4 Address | 192.168.164.102 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 192.168.164.2 |
| Preferred DNS | 192.168.164.10 |

I recorded the original DNS settings and whether they were assigned automatically or manually, so I could restore them after the test.

![alt text](../images/14-troubleshooting-scenarios/01-original-network-configuration.png)

*Figure 1: Recording the Windows 10 network configuration before simulating a DNS issue.*

---

# Step 3 — Verify Domain Controller Connectivity

Before simulating the problem, I verified that the Windows 10 client could communicate with DC01.

## 3.1 Test Connectivity Using Ping

I opened Command Prompt and executed:

```cmd
ping 192.168.164.10
```

### Purpose

The ping command tests whether the target device responds to ICMP echo requests.

A successful reply indicates that ICMP communication with the destination is working.

An unsuccessful ping does not always mean the server is unreachable, because Windows Firewall or other security settings may block ICMP.

## 3.2 Verify DNS Resolution

Next, I executed:

```cmd
nslookup dc01.rapaljotlab.local
```

### Purpose

This command tests whether the configured DNS server can resolve DC01's hostname to an IP address.

The expected result is an address matching DC01's static IPv4 address.

## 3.3 Verify Domain Controller Discovery

I also executed:

```cmd
nltest /dsgetdc:rapaljotlab.local /force
```

### Purpose

The `nltest` command can be used to locate a Domain Controller for an Active Directory domain.

The `/dsgetdc` option requests Domain Controller discovery, while `/force` requests a fresh discovery rather than relying on cached information.

A successful result should identify DC01 and display information about the Domain Controller.

![alt text](../images/14-troubleshooting-scenarios/02-domain-controller-baseline.png)

*Figure 2: Verifying that Windows 10 can locate DC01 before introducing the problem.*

---

# Step 4 — Simulate an Incorrect DNS Configuration

After confirming that the Windows 10 client could locate DC01, I simulated a DNS configuration issue.

For this exercise, I intentionally changed the preferred DNS server on the Windows 10 client.

**Important:** The incorrect DNS setting must be applied only to the Windows 10 test computer, not DC01.

## 4.1 Open Network Connections

### Configuration Steps

1. On Windows 10, press `Windows + R`.
2. Enter:

```cmd
ncpa.cpl
```

3. Press **Enter**.
4. Locate the active Ethernet adapter.
5. Right-click the adapter.
6. Select **Properties**.

## 4.2 Open IPv4 Configuration

1. Select **Internet Protocol Version 4 (TCP/IPv4)**.
2. Click **Properties**.
3. Review the existing configuration.

The client should normally use DC01 or another appropriate internal Active Directory DNS server for domain name resolution.

## 4.3 Configure an Incorrect DNS Server

For this simulated troubleshooting scenario, I changed the preferred DNS server to:

```text
1.1.1.1
```

This public DNS resolver does not normally contain the private DNS records for the `rapaljotlab.local` domain.

### Configuration Steps

1. Selected **Use the following DNS server addresses**.
2. Entered `1.1.1.1` as the preferred DNS server.
3. Left the alternate DNS server blank for the test.
4. Clicked **OK**.
5. Closed the network adapter settings.

I did not modify the IPv4 address, subnet mask, or default gateway.

![alt text](../images/14-troubleshooting-scenarios/03-incorrect-dns-configuration.png)

*Figure 3: Intentionally configuring an incorrect DNS resolver on the Windows 10 client.*

---

# Step 5 — Identify the DNS Problem

After configuring the incorrect DNS server, I investigated whether the Windows 10 computer could still locate Active Directory services.

## 5.1 Clear the DNS Resolver Cache

I opened Command Prompt and executed:

```cmd
ipconfig /flushdns
```

### Purpose

This command clears the Windows DNS client resolver cache.

It helps ensure that subsequent DNS lookups do not simply use previously cached DNS responses.

## 5.2 Verify the Incorrect DNS Address

I executed:

```cmd
ipconfig /all
```

I examined the Ethernet adapter settings to confirm that the DNS server had been changed to `1.1.1.1`.

## 5.3 Test Domain Name Resolution

Next, I executed:

```cmd
nslookup dc01.rapaljotlab.local
```

### Expected Problem

The public DNS resolver would not normally have a record for the private lab Domain Controller.

The lookup may return a DNS error, such as a nonexistent domain response, or time out if the configured resolver cannot be reached.

## 5.4 Test Domain Controller Discovery

I executed:

```cmd
nltest /dsgetdc:rapaljotlab.local /force
```

If the client cannot discover a Domain Controller, the command may return an error such as:

```text
ERROR_NO_SUCH_DOMAIN
```

This is an example of a possible failure, not a guaranteed result. Existing discovery mechanisms and the client's environment can affect the outcome.

![alt text](../images/14-troubleshooting-scenarios/04-domain-controller-discovery-failure.png)

*Figure 4: Investigating Active Directory discovery failure caused by incorrect DNS settings.*

---

# Step 6 — Investigate the Root Cause

After identifying that domain-related name resolution was failing, I compared the client's DNS configuration with the DNS service running on DC01.

## 6.1 Test DC01 Directly by IP Address

I executed:

```cmd
ping 192.168.164.10
```

If the ping command succeeds while domain name resolution fails, this suggests that basic IP connectivity may still be working.

However, it does not prove that every required Active Directory service is reachable.

## 6.2 Query DC01's DNS Server Directly

I then tested DNS resolution by explicitly querying the DC01 DNS server:

```cmd
nslookup dc01.rapaljotlab.local 192.168.164.10
```

This command tells `nslookup` to use the specified DNS server instead of the client's configured default resolver.

### Purpose

If the direct query succeeds but the query using the client's default resolver fails, the difference helps identify an incorrect client DNS configuration.

## 6.3 Verify Active Directory Service Records

Active Directory uses DNS Service (SRV) records to help clients locate Domain Controllers.

I executed:

```cmd
nslookup -type=SRV _ldap._tcp.dc._msdcs.rapaljotlab.local 192.168.164.10
```

A successful response should include a service record identifying a Domain Controller such as:

```text
dc01.rapaljotlab.local
```

This verifies that DC01's DNS server can return the expected Domain Controller locator record.

## 6.4 Identify the Root Cause

Based on the troubleshooting results, the simulated problem was an incorrect DNS resolver configured on the Windows 10 client.

The computer was using a public DNS service instead of the DNS server responsible for resolving the Active Directory domain.

As a result, the client could not reliably locate the Domain Controller through DNS.

![alt text](../images/14-troubleshooting-scenarios/05-dns-root-cause-analysis.png)

*Figure 5: Comparing default DNS resolution with direct queries to DC01.*

---

# Step 7 — Restore the Correct DNS Configuration

After identifying the cause of the problem, I restored the correct DNS settings.

## 7.1 Open IPv4 Properties

### Configuration Steps

1. Pressed `Windows + R`.
2. Entered `ncpa.cpl`.
3. Pressed **Enter**.
4. Right-clicked the Ethernet adapter.
5. Selected **Properties**.
6. Selected **Internet Protocol Version 4 (TCP/IPv4)**.
7. Clicked **Properties**.

## 7.2 Restore the Original DNS Settings

If DNS was originally configured manually, I restored the original internal DNS server address.

For example:

```text
Preferred DNS Server: 192.168.80.10
```

If DNS was originally supplied by DHCP, I selected:

**Obtain DNS server address automatically**

I then verified that the DHCP configuration supplied DC01's actual internal DNS address.

I clicked **OK** to save the changes.

![alt text](../images/14-troubleshooting-scenarios/06-restore-dns-settings.png)

*Figure 6: Restoring the Windows 10 client's correct Active Directory DNS configuration.*

---

# Step 8 — Clear DNS Cache and Verify the Fix

After restoring the correct DNS settings, I performed several verification tests.

## 8.1 Clear the DNS Cache

I executed:

```cmd
ipconfig /flushdns
```

This removed cached DNS responses from the Windows DNS client.

## 8.2 Verify the DNS Configuration

I executed:

```cmd
ipconfig /all
```

I confirmed that the DNS server address matched the internal DNS configuration.

## 8.3 Verify Domain Name Resolution

I executed:

```cmd
nslookup dc01.rapaljotlab.local
```

### Expected Result

The query should return the static IP address assigned to DC01.

## 8.4 Verify Domain Controller Discovery

I executed:

```cmd
nltest /dsgetdc:rapaljotlab.local /force
```

### Expected Result

The command should successfully identify a Domain Controller for the domain.

For this lab, the expected Domain Controller is:

```text
DC01
```

## 8.5 Verify Access to SYSVOL

As an additional test, I opened File Explorer on the Windows 10 client and entered:

```text
\\DC01\SYSVOL
```

Alternatively, from Command Prompt:

```cmd
dir \\DC01\SYSVOL
```

The SYSVOL share contains domain-related files, including Group Policy templates.

Successful access with an appropriately authenticated domain account provides additional evidence that the client can resolve and access DC01.

![alt text](../images/14-troubleshooting-scenarios/07-domain-controller-connectivity-restored.png)

*Figure 7: Verifying that DNS resolution and Domain Controller discovery work after correcting the client configuration.*

---

# Step 9 — Document the Troubleshooting Results

After completing the simulation and restoring connectivity, I recorded the troubleshooting findings.

## 9.1 Troubleshooting Summary

| Field | Details |
|---|---|
| Ticket ID | INC-001 |
| Issue | Windows 10 cannot locate Domain Controller |
| Affected Device | Windows 10 Client |
| Domain Controller | DC01 |
| Root Cause | Incorrect DNS server configuration on the Windows 10 client |
| Troubleshooting Tools | ipconfig, ping, nslookup, nltest |
| Resolution | Restored the correct internal DNS server configuration |
| Final Status | Resolved Successfully |

## 9.2 Before and After Comparison

| Test | Incorrect DNS | After Correction |
|---|---|---|
| Windows 10 IPv4 Address | 192.168.164.102 | 192.168.164.102 |
| Ping DC01 by IP | Successful | Successful |
| Resolve DC01 Hostname | Unsuccessful | Successful |
| Locate Domain Controller | Unsuccessful | Successful |
| Access SYSVOL | Unsuccessful | Successful |

## 9.3 Troubleshooting Conclusion

During this troubleshooting scenario, I investigated an issue where the Windows 10 client was unable to locate the Domain Controller (DC01).

Initially, the client could successfully ping the Domain Controller using its IP address. However, DNS name resolution, Domain Controller discovery, and SYSVOL access were unsuccessful.

After restoring the correct internal DNS server configuration, I repeated the troubleshooting tests.

All tests completed successfully, confirming that the Windows 10 client could resolve the Domain Controller hostname, locate the Domain Controller, and access the SYSVOL shared folder.

**Final Result:** The issue was successfully resolved by correcting the DNS server configuration on the Windows 10 client.

Only record results actually observed during testing.

---

# Step 10 — Create a Help Desk Ticket Resolution Note

After resolving the issue, I prepared a professional troubleshooting note similar to one that would be entered into an IT service management ticketing system.

## Example Ticket Resolution

**Incident ID:** INC-001

**Issue Description:** Windows 10 client was unable to locate the Active Directory Domain Controller in the lab environment.

**Investigation:** Reviewed the client's IPv4 and DNS settings using `ipconfig /all`. Tested Domain Controller name resolution using `nslookup` and Domain Controller discovery using `nltest`. Identified an incorrect DNS server address.

**Root Cause:** The Windows 10 client's DNS configuration was pointing to a public DNS resolver that could not resolve the internal Active Directory domain.

**Resolution:** Restored the client DNS settings to use the internal DNS server hosted on DC01. Cleared the DNS resolver cache and repeated the connectivity tests.

**Verification:** Confirmed successful DNS name resolution and Domain Controller discovery after correcting the configuration.

**Ticket Status:** Resolved, once all verification tests pass.

---

# Conclusion

In this troubleshooting exercise, I simulated an Active Directory connectivity issue caused by an incorrect DNS configuration on a Windows 10 client.

I practiced a structured troubleshooting approach by checking the original configuration, reproducing the issue, testing network connectivity, querying DNS, locating the root cause, and restoring the correct settings.

This exercise demonstrates practical skills in:

- Windows networking
- DNS troubleshooting
- Active Directory Domain Controller discovery
- Command Prompt diagnostics
- Incident investigation
- Root cause analysis
- Help Desk ticket documentation

## Next Scenario

**Scenario 2 — Troubleshooting Active Directory User Login Failures**

In the next scenario, I will investigate why an employee cannot sign in to a domain-joined computer.

The troubleshooting process will include checking account status, password-related problems, account lockouts, and domain connectivity.

---