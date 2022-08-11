Here's some basic instructions for getting the environment up and running.
Windows 10 or newer is assumed.

### 1. Installing the WSL2 (_Windows Subsystem for Linux 2_) and Ubuntu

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

Then open the _File Explorer_ and go to directory `C:\Users\YOUR_USER\AppData\Local\Packages`. Right click on directory named `CanonicalGroupLimited.UbuntuonWindows_...`, select **Properties > Advanced...**, and unselect both _file compression_ and _encryption_.

After that you can re-run the previous `wsl.exe ...` command.

After Ubuntu installation is done you will get a prompt like this:

	Installing, this may take a few minutes...
	Please create a default UNIX user account. The username does not need to match your Windows username.
	For more information visit: https://aka.ms/wslusers
	Enter new UNIX username:

Type a short username (use lowercase letters only, no spaces or special characters), f.ex. `amauran`, `tero`, `nipnip`...
You will be asked a password:

	New password:

Type a simple one, because this is not going to be a public system, and you are going to type the password a lot.

**Note:** The cursor will not move when you are typing the password!

After re-typing the same password, the installation is done. Output: 

	Retype new password:
	passwd: password updated successfully
	Installation successful!
	To run a command as administrator (user "root"), use "sudo <command>".
	See "man sudo_root" for details.

	Welcome to Ubuntu 20.04 LTS (GNU/Linux 5.10.16.3-microsoft-standard-WSL2 x86_64)

	 * Documentation:  https://help.ubuntu.com
	 * Management:     https://landscape.canonical.com
	 * Support:        https://ubuntu.com/advantage

	  System information as of Thu Aug 11 18:16:07 EEST 2022

	  System load:  0.15               Processes:             8
	  Usage of /:   0.4% of 250.98GB   Users logged in:       0
	  Memory usage: 3%                 IPv4 address for eth0: 172.28.18.72
	  Swap usage:   0%

	0 updates can be installed immediately.
	0 of these updates are security updates.

	The list of available updates is more than a week old.
	To check for new updates run: sudo apt update

### 2. Updating the Ubuntu

Let's do what the system suggests. Run:

	sudo apt update

and type in your password. There's probably a ton of packages that can be upgraded. Output:

	...
	Get:42 http://archive.ubuntu.com/ubuntu focal-backports/universe amd64 Packages [24.0 kB]
	Get:43 http://archive.ubuntu.com/ubuntu focal-backports/universe Translation-en [16.0 kB]
	Get:44 http://archive.ubuntu.com/ubuntu focal-backports/universe amd64 c-n-f Metadata [860 B]
	Get:45 http://archive.ubuntu.com/ubuntu focal-backports/multiverse amd64 c-n-f Metadata [116 B]
	Fetched 25.6 MB in 13s (1926 kB/s)
	Reading package lists... Done
	Building dependency tree
	Reading state information... Done
	277 packages can be upgraded. Run 'apt list --upgradable' to see them.

So let's upgrade them. Type (and follow with your password if prompted):

	sudo apt upgrade -y

In the future you can use these two commands to keep your Ubuntu system up-to-date.

### 3. Installing additional software

Now that we have an up-to-date system we can install some software.

	sudo apt install -y \
	    build-essential libssl-dev libffi-dev git \
	    python3-pip python3-dev python3-venv

(The slash character (`\`) means that the command continues on the next line.)

I'm basically following these instructions:<br>
https://www.digitalocean.com/community/tutorials/how-to-install-python-3-and-set-up-a-programming-environment-on-an-ubuntu-20-04-server

But, after all that you can start writing python programs!
(Or run _Ansible_, or _RobotFramework_, or other python related stuff.)

Here's an E-book about python coding:<br>
https://www.digitalocean.com/community/books/digitalocean-ebook-how-to-code-in-python

### Removing the installation

When you do not need the environment anymore, you can remove Ubuntu with the following command (run in a PowerShell window with administrative rights):

	wsl --unregister Ubuntu

If you do not want to use WSL2 anymore you can remove it by following these instructions: https://pureinfotech.com/uninstall-wsl2-windows-10/

