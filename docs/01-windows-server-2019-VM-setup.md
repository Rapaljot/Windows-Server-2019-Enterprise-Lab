# Windows Server 2019 — VMware Workstation Installation

This guide documents the initial setup of a **Windows Server 2019** virtual machine in **VMware Workstation Pro** for an enterprise home lab. The virtual machine will be named **DC01** and can later be configured with Active Directory Domain Services (AD DS), DNS, and other server roles.

---

## 1. Download VMware Workstation

The first step was to download **VMware Workstation Pro**, the virtualization software used to create and manage the virtual machines for this lab.

### Steps

1. Open a web browser.
2. Navigate to the official VMware/Broadcom website.
3. Locate **VMware Workstation Pro**.
4. Select the installer for Windows.
5. Download the VMware Workstation installer.
6. Save the installer on the host computer.

![Downloading VMware Workstation Pro](../images/01-windows-server-2019-VM-setup/01.png)

*Figure 1: Downloading VMware Workstation Pro.*

---

## 2. Install VMware Workstation

After downloading VMware Workstation, I installed it on the host computer.

### Steps

1. Locate the downloaded VMware Workstation installer.
2. Double-click the installer to start setup.
3. Click **Next**.
4. Review and accept the license agreement.
5. Continue through the installation wizard.
6. Keep the default installation options unless a different configuration is required.
7. Click **Install**.
8. Wait for the installation to complete.
9. Click **Finish**.
10. Open VMware Workstation.

<!-- No installation screenshot was referenced in the uploaded file. Add the actual screenshot here if available. -->

---

## 3. Verify VMware Workstation Installation

After installation, I opened VMware Workstation to verify that it launched successfully. The home screen confirmed that I could proceed with creating virtual machines.

![VMware Workstation home screen](../images/01-windows-server-2019-VM-setup/03.png)

*Figure 2: VMware Workstation opened successfully.*

---

## 4. Download Windows Server 2019

Next, I downloaded the **Windows Server 2019 ISO image**. An ISO contains the installation files and can be connected to a virtual machine as a virtual DVD.

### Steps

1. Open a web browser.
2. Navigate to the official Microsoft Windows Server Evaluation Center.
3. Locate **Windows Server 2019**.
4. Select the **ISO** download option, if available.
5. Select the required language.
6. Start the download.
7. Save the ISO file somewhere easy to find.

```text
Downloads/Windows_Server_2019.iso
```

![Windows Server 2019 ISO download](../images/01-windows-server-2019-VM-setup/04.png)

*Figure 3: Downloading the Windows Server 2019 installation ISO.*

---

## 5. Create a New Virtual Machine

After downloading the ISO, I created a new virtual machine in VMware Workstation.

### Steps

1. Open **VMware Workstation**.
2. Select **Create a New Virtual Machine** (or choose **File > New Virtual Machine**).
3. The **New Virtual Machine Wizard** opens.

### 5.1 Select the Virtual Machine Configuration

I used the **Typical (recommended)** option, which configures commonly used virtual machine settings automatically.

1. Select **Typical (recommended)**.
2. Click **Next**.

![Typical virtual machine configuration option](../images/01-windows-server-2019-VM-setup/06.png)

*Figure 4: Selecting the Typical virtual machine configuration.*

### 5.2 Choose the Operating System Installation Method

At this stage, I selected **I will install the operating system later**. This creates the VM first; the Windows Server 2019 ISO will be attached before powering it on.

1. Select **I will install the operating system later**.
2. Click **Next**.
3. Continue to the guest operating system selection screen.

![Install the operating system later option](../images/01-windows-server-2019-VM-setup/07.png)

*Figure 5: Selecting the option to install the operating system later.*

### 5.3 Select the Guest Operating System

I manually selected the guest operating system.

**Configuration:**

```text
Guest operating system: Microsoft Windows
Version: Windows Server 2019
```

1. Select **Microsoft Windows**.
2. Choose **Windows Server 2019** from the version menu.
3. Click **Next**.

![Guest operating system selection in VMware](../images/01-windows-server-2019-VM-setup/08.png)

*Figure 6: Selecting Windows Server 2019 as the guest operating system.*

### 5.4 Name the Virtual Machine

I used the name **DC01** to identify the virtual machine as the intended domain controller in this lab.

1. Enter the virtual machine name: `DC01`.
2. Choose the host computer folder where the virtual machine files will be saved.
3. Click **Next**.

![Entering the DC01 virtual machine name](../images/01-windows-server-2019-VM-setup/09A.png)

*Figure 7: Naming the virtual machine DC01.*

![Specify Disk Capacity](../images/01-windows-server-2019-VM-setup/09B.png)

*Figure 8: Specify Disk Capacity.*

---

## 6. Configure Virtual Machine Hardware

Before installation, I reviewed the virtual hardware: memory, CPU, virtual disk, network adapter, and CD/DVD drive. The appropriate allocation depends on the available resources of the host computer.

![VMware virtual machine hardware settings](../images/01-windows-server-2019-VM-setup/09C.png)

*Figure 9: Reviewing the virtual machine hardware settings.*

### 6.1 Configure Memory (RAM)

1. Open the VM's **Memory** settings.
2. Set the memory to **1024 MB**, if your host has insufficient RAM.
3. Save the change.

```text
Recommended memory: 4096 MB (4 GB)
Minimum for Desktop Experience: 1024 MB (1 GB)
```

![Memory allocation in VMware Workstation](../images/01-windows-server-2019-VM-setup/10.png)

*Figure 10: Configuring virtual machine memory.*

### 6.2 Configure the Processor (CPU)

For a basic Windows Server lab, **2 vCPUs** is a practical starting point. VMware calculates the total virtual CPUs by multiplying the number of processors by the number of cores per processor.

```text
Recommended number of processors: 2
Recommended cores per processor: 4
Total virtual CPUs: 2 × 4 = 8
```

1. Open the VM's **Processors** settings.
2. Set **Number of processors** to **2**.
3. Set **Number of cores per processor** to **4**.
4. Save the settings.

![Processor settings in VMware Workstation](../images/01-windows-server-2019-VM-setup/11.png)

*Figure 11: Configuring virtual CPU resources.*

### 6.3 Configure the Virtual Hard Disk

I created a virtual hard disk to store the operating system, applications, and server configuration.

**Example configuration:**

```text
Virtual disk capacity: 60 GB
```

The virtual hard disk is represented by one or more files on the host computer.

![Virtual hard disk capacity settings](../images/01-windows-server-2019-VM-setup/12.png)

*Figure 12: Configuring the virtual hard disk.*

### 6.4 Configure the Network Adapter

The virtual network adapter allows DC01 to communicate with the other VMs in the lab. VMware Workstation offers these common network modes:

- **NAT:** VMs typically share the host's network connection through VMware NAT.
- **Bridged:** The VM connects to the same external network as the host.
- **Host-only:** Communication is limited to the host and the corresponding virtual network, unless additional routing is configured.

**Record the setting actually selected in VMware:**

| Setting | Value |
| --- | --- |
| Network mode | **NAT** |
| DC01 network adapter | Connected |

1. Open the VM's **Network Adapter** settings.
2. Select the virtual network mode used for the lab.
3. Ensure the network adapter is connected.
4. Check that the other lab VMs use a compatible virtual network.
5. Save the settings.


![Network adapter settings in VMware Workstation](../images/01-windows-server-2019-VM-setup/13.png)

*Figure 13: Reviewing the selected virtual network adapter mode.*

---

## 7. Review the VM Configuration and Attach the ISO

Before starting the virtual machine, I reviewed the virtual hardware and connected the Windows Server 2019 ISO file.

### 7.1 Attach the Windows Server 2019 ISO

1. Open the VM's **Virtual Machine Settings** or **Customize Hardware** screen.
2. Select the **CD/DVD** drive (the device label may vary).
3. Choose **Use ISO image file**.
4. Click **Browse**.
5. Select the Windows Server 2019 ISO downloaded earlier.
6. Enable **Connect at power on**, if shown.
7. Save the hardware settings.

![Selecting the Windows Server 2019 ISO in VMware](../images/01-windows-server-2019-VM-setup/14A.png)

*Figure 14: Attaching the Windows Server 2019 ISO to the virtual CD/DVD drive.*

### 7.2 Review and Complete the Virtual Machine Setup

I reviewed these hardware settings before finishing the wizard:

- Memory allocation
- Number of virtual processors
- Virtual hard disk capacity
- Network adapter
- CD/DVD drive connected to the Windows Server 2019 ISO

After confirming the settings, I clicked **Finish** to complete the new VM wizard, if it was still open.

![Final virtual machine configuration review](../images/01-windows-server-2019-VM-setup/14B.png)

*Figure 15: Reviewing the final virtual machine configuration.*

---

## 8. Start the Windows Server 2019 Virtual Machine

After creating the VM and connecting the ISO, I powered it on.

### Steps

1. Select **DC01** in VMware Workstation.
2. Click **Power on this virtual machine**.
3. Boot from the attached Windows Server 2019 ISO when prompted.

![Starting the DC01 virtual machine](../images/01-windows-server-2019-VM-setup/15.png)

*Figure 16: Starting the Windows Server 2019 virtual machine.*

---

## 9. Start the Windows Server 2019 Installation

When the Windows Setup screen appeared, I chose the installation language, regional format, and keyboard layout.

### Steps

1. Select **Language to install** (for example, English).
2. Select the appropriate **Time and currency format**.
3. Select the appropriate **Keyboard or input method**.
4. Click **Next**.

![Windows Server installation language and keyboard settings](../images/01-windows-server-2019-VM-setup/16.png)

*Figure 17: Selecting installation language and keyboard settings.*

---

## 10. Begin the Windows Server Installation

On the Windows Setup screen, I clicked **Install now**.

![Windows Server Install now screen](../images/01-windows-server-2019-VM-setup/17.png)

*Figure 18: Starting Windows Server 2019 setup.*

---

## 11. Select the Windows Server Edition

I selected a Windows Server 2019 edition with **Desktop Experience**, which includes the graphical desktop and management tools such as Server Manager.

**Record the edition actually selected:**

```text
Windows Server 2019 Standard (Desktop Experience)
```

1. Choose the desired edition with **Desktop Experience**.
2. Click **Next**.


![Windows Server 2019 edition selection](../images/01-windows-server-2019-VM-setup/18.png)

*Figure 19: Selecting a Windows Server 2019 edition with Desktop Experience.*

---

## 12. Accept the License Agreement

Before continuing, I reviewed and accepted the Windows Server license terms.

### Steps

1. Read the license terms.
2. Select **I accept the license terms**.
3. Click **Next**.

![Windows Server 2019 license terms](../images/01-windows-server-2019-VM-setup/19A.png)

*Figure 20: Accepting the Windows Server 2019 license terms.*

---

## 13. Select the Installation Type

Because this was a fresh installation, I selected **Custom: Install Windows only (advanced)**.

![Windows Server Custom installation type](../images/01-windows-server-2019-VM-setup/19B.png)

*Figure 21: Selecting a clean Windows Server installation.*

---

## 14. Select the Installation Disk

I selected the virtual hard disk created earlier in VMware Workstation.

### Steps

1. Select the available virtual disk.
2. Verify the selected disk is the intended blank lab disk.
3. Click **Next** to begin installation.

![Selecting a virtual disk for Windows Server](../images/01-windows-server-2019-VM-setup/20.png)

*Figure 22: Selecting the virtual disk for Windows Server 2019.*

### Windows Server Installation Progress

Windows Setup automatically performed the following tasks:

- Copied Windows installation files
- Prepared files for installation
- Installed Windows features and required components
- Completed the installation and restarted the virtual machine

![Windows Server 2019 installation progress](../images/01-windows-server-2019-VM-setup/21.png)

*Figure 23: Windows Server 2019 installation in progress.*

---

## 15. Configure the Administrator Password

After the operating system installation, Windows Server prompted me to configure the built-in **Administrator** account.

### Steps

1. Enter a strong Administrator password.
2. Confirm the password.
3. Click **Finish**.

![Initial Windows Server Administrator password setup](../images/01-windows-server-2019-VM-setup/22.png)

*Figure 24: Setting the built-in Administrator account password.*

> **Security reminder:** Never include real administrator passwords, recovery keys, or other sensitive information in public GitHub screenshots.

---

## 16. Log In to Windows Server

After setting the Administrator password, I signed in to Windows Server 2019. The desktop loaded, and **Server Manager** opened.

Server Manager can be used to:

- Install server roles and features
- View server information
- Manage local and remote servers
- Configure services
- Monitor server status

This confirmed that the base Windows Server 2019 installation was complete.

![Windows Server 2019 desktop and Server Manager](../images/01-windows-server-2019-VM-setup/23.png)

*Figure 25: Windows Server 2019 desktop and Server Manager after installation.*

---

## Installation Summary

At this stage, I have:

- Installed and launched VMware Workstation.
- Downloaded the Windows Server 2019 installation ISO.
- Created a VM named **DC01**.
- Reviewed the VM's CPU, memory, disk, and network settings.
- Attached the Windows Server 2019 ISO to the virtual CD/DVD drive.
- Installed Windows Server 2019 with Desktop Experience.
- Set the built-in Administrator password.
- Signed in and opened Server Manager.

