Here's some basic instructions for getting the environment up and running.
Windows 10 or newer is assumed.

### 1. Install WSL2 (_Windows Subsystem for Linux 2_) and Ubuntu

Open PowerShell with administrative rights and run the following command:

	wsl.exe --install --distribution Ubuntu

Output: 

	Installing: Virtual Machine Platform
	Virtual Machine Platform has been installed.
	Installing: Windows Subsystem for Linux
	Windows Subsystem for Linux has been installed.
	Downloading: WSL Kernel
	Installing: WSL Kernel
	WSL Kernel has been installed.
	Downloading: Ubuntu
	The requested operation is successful. Changes will not be effective until the system is rebooted.

Reboot the computer, and Ubuntu will install.

If you get an error message like:

	WslRegisterDistribution failed with error: 0xc03a001a
	Error: 0xc03a001a The requested operation could not be completed due to a virtual disk system limitation.  Virtual hard disk files must be uncompressed and unencrypted and must not be sparse.

Then open the File Explorer and go to directory `C:\Users\YOUR_USER\AppData\Local\Packages`. Right click on directory named `CanonicalGroupLimited.UbuntuonWindows_...`, select **Properties > Advanced...**, and unselect both file compression and encryption.

After that you can re-run the previous `wsl.exe ...` command.

### Removing the installation

When you do not need the environment anymore, you can remove Ubuntu with the following command (run in a PowerShell window with administrative rights):

	wsl --unregister Ubuntu

If you do not want to use WSL2 anymore you can remove it by following these instructions: https://pureinfotech.com/uninstall-wsl2-windows-10/

