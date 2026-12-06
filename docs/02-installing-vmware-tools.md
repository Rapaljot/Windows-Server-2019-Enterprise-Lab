
## Installing VMware Tools

VMware Tools was installed on the Windows Server 2019 virtual machine to improve performance, usability, and integration with VMware Workstation.

VMware Tools provides additional drivers and utilities that allow the guest operating system to communicate more efficiently with the virtualization platform.

### Step 1 — Start the Virtual Machine

1. Open **VMware Workstation**.
2. Select the **Windows Server 2019** virtual machine.
3. Click **Power on this virtual machine**.
4. Wait for Windows Server 2019 to start.
5. Log in using the local **Administrator** account.

![Windows Server 2019 Virtual Machine](../images/02-installing-vmware-tools/01.png)

*Figure 1: Windows Server 2019 virtual machine running in VMware Workstation.*

### Step 2 — Mount VMware Tools

1. Make sure the Windows Server 2019 virtual machine is running.
2. From the VMware Workstation menu, select:

   **VM > Install VMware Tools**

3. VMware Workstation will mount the VMware Tools installation media as a virtual CD/DVD inside the Windows Server virtual machine.

![Mount VMware Tools](../images/02-installing-vmware-tools/02.png)

*Figure 2: Selecting the Install VMware Tools option from VMware Workstation.*

### Step 3 — Open the VMware Tools Installer

1. Open **File Explorer** inside Windows Server 2019.
2. Select **This PC** from the navigation panel.
3. Locate the mounted **VMware Tools CD/DVD Drive**.
4. Double-click the virtual drive to open it.
5. Run the VMware Tools installer.
6. If a User Account Control (UAC) prompt appears, click **Yes** to allow the installation.

![VMware Tools Installation Media](../images/02-installing-vmware-tools/03.png)

*Figure 3: Accessing the mounted VMware Tools installation media inside Windows Server 2019.*

### Step 4 — Install VMware Tools

1. Wait for the **VMware Tools Setup Wizard** to appear.
2. On the welcome screen, click **Next**.

![VMware Tools Setup Wizard](../images/02-installing-vmware-tools/04.png)

*Figure 4: VMware Tools Setup Wizard welcome screen.*

3. Select **Complete** as the installation type.

4. Click **Next** to continue.

![VMware Tools Installation Type](../images/02-installing-vmware-tools/05.png)

*Figure 5: Selecting the complete installation option in the VMware Tools Setup Wizard.*

5. Review the installation settings.
6. Click **Install** to begin the installation.
7. Wait while Windows Server installs the VMware Tools components.

![VMware Tools Installation](../images/02-installing-vmware-tools/06.png)

*Figure 6: Starting the VMware Tools installation process.*

### Step 5 — Complete the Installation

1. Wait for the VMware Tools installation process to finish.
2. Confirm that the installation wizard displays a successful completion message.
3. Click **Finish** to close the setup wizard.

![VMware Tools Installation Progress](../images/02-installing-vmware-tools/07.png)

*Figure 7: VMware Tools installation progress inside Windows Server 2019.*

![VMware Tools Installation Completed](../images/02-installing-vmware-tools/08.png)

*Figure 8: Completing the VMware Tools Setup Wizard.*

### Step 6 — Restart Windows Server 2019

After installation, Windows Server may require a restart to load the newly installed VMware Tools components.

1. If prompted to restart, click **Yes**.
2. Wait for Windows Server 2019 to restart.
3. Log back in using the **Administrator** account.
4. Confirm that the operating system starts normally.

![Restart Windows Server](../images/02-installing-vmware-tools/09.png)

*Figure 9: Restarting Windows Server 2019 after installing VMware Tools.*

### Step 7 — Verify VMware Tools Installation

After restarting the virtual machine, I checked that VMware Tools was installed successfully.

#### Verification Procedure

1. Log in to Windows Server 2019.
2. Press **Windows + R**.
3. Type:

   ```text
   services.msc
   ```

4. Press **Enter** to open the Services console.
5. Locate the **VMware Tools** service.
6. Verify that its status is **Running**.

Alternatively, VMware Tools can be checked in **Control Panel > Programs > Programs and Features** to confirm that it appears in the list of installed applications.

![VMware Tools Verification](../images/02-installing-vmware-tools/10.png)

*Figure 10: Verifying the VMware Tools installation on Windows Server 2019.*

### Benefits of Installing VMware Tools

Installing VMware Tools provides several important improvements:

- **Improved Mouse Integration:** Allows smoother movement of the mouse pointer between the host computer and the virtual machine.
- **Improved Display Performance:** Provides display drivers and supports improved screen-resolution handling.
- **Guest Operating System Communication:** Improves communication between VMware Workstation and the Windows Server guest operating system.
- **Improved Device Support:** Provides VMware-specific drivers and utilities for supported virtual hardware.
- **Guest Shutdown and Restart:** Supports guest operating system management through VMware Workstation.
- **Time Synchronization:** Provides optional time synchronization functionality between the host and guest operating systems.

### Result

VMware Tools was installed on the Windows Server 2019 virtual machine.

After installation, the virtual machine was restarted and the VMware Tools installation was checked.

This completed an important part of the initial Windows Server 2019 virtual machine setup and prepared the environment for further server configuration and administration.

---
