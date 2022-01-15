## Windows Virtual Machine Installation on Windows

### Install from ISO
1. Download Windows 10 from https://www.microsoft.com/en-us/software-download/windows10/ link. On this page, click "Download tool now" and follow the instructions until the windows ISO is downloaded.
2. Ensure VirtualBox is installed. Open VirtualBox. Select the New button to create a new Virtual Machine (VM) and a popup (dialog) will open.

### Install from OVA
1. Download Windows 11 from https://developer.microsoft.com/en-us/windows/downloads/virtual-machines/ by selecting your preferred virtualization software. After the download completes, extract the virtual appliance from the .zip file.
2. Open VirtualBox, and select File > Import Appliance (Ctrl+i)
3. Select Source: Local File System, and provide the path to the .ova file that was extracted in step #1. Click on "Next" and "Import".
4. Power on the virtual machine.
5. Create a snapshot from the initial state that can be rolled back to after the evaluation period ends by selecting Snapshot > Take (Ctrl+Shift+T) in the VirtualBox menu.
