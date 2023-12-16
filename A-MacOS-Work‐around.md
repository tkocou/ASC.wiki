### For Intel based MacOS hardware.

Summary: You will be running ASC-DB in a virtual machine which is running Linux.

Download and install VirtualBox for MacOS - https://www.virtualbox.org/wiki/Downloads

In an accessable location (like the Desktop), download a Live-DVD image of Linux Mint - https://linuxmint.com/download.php 

Start up VirtualBox via Finder and follow this tutorial - https://itsfoss.com/install-linux-mint-in-virtualbox/
While the tutorial was written around a Windows host, it is still applicable for MacOS.

Once you have Linux up and running in a VirtualBox VM, using Firefox in Linux Mint, 
follow the Linux installation instructions in this wiki page: https://github.com/tkocou/ASC/wiki/Installing-ASC-DB-into-Linux

### A different approach for M1 / M2 systems

Download the **install_ASC_macOS.sh** script. Edit the script if you need certain features enabled by deleting the 
the single '#' in front of the command. Then save your edit.

**brew install nano** will give you a simple text editor to run inside the terminal window. The editor commands are the _Control_ key plus a **letter**.
Example: to save your edits, a _Control-O_ (that is a letter **O**, not a zero '0') will bring up the save function.

**WARNING:** While the _install_ASC_macOS.sh_ script will properly install ASC-DB on a Intel based MacOS system, the level of MacOS for Intel systems
will not handle the ASC-DB GUI properly. All you will get is a blank window. Use the Intel based MacOS instructions.

Invoke the script with **/bin/bash install_ASC_macOS.sh**

I recommend the following:

1) The line _git clone https://github.com/tkocou/ASC_ be left enabled. When you invoke the **install_ASC_macOS.sh** script,
any updates will be added to your machine automatically.

2) Leave the **install_ASC_macOS.sh** script in your home directory