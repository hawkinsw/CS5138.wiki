# Steps for Installing Kali and Windows guest on Ubuntu 20.04:
* First install VirtualBox via Ubuntu Software Store
* Download Kali and extract:
	https://www.kali.org/get-kali/#kali-virtual-machines (64 bit VBox version)
* Download Windows and extract:
	https://developer.microsoft.com/en-us/windows/downloads/virtual-machines/ (VirtualBox)
* Helps to extract both of these to /home/{user}/VirtualBox VMs
* Kali VM Install:
	Click 'New'
	Fill out a Name, Leave Machine Folder as default, and Version as Oracle 64-bit
	Set memory size to 2048
	Set 'Use an existing virtual hard disk file' and select the Kali.vdi you extracted
	Start VM. Default user and password is kali:kali
* Windows VM Install:
	Click 'Import'
	Select the extracted Windows .ova
	Start the VM
* Take a snapshot of both VMs so you can always have a clean VM if something happens
- Mount a shared folder
