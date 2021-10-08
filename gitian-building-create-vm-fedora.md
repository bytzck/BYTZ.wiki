# Setup Fedora virtual machine on VirtualBox

Table of Contents
------------------

- [Create a new VirtualBox VM](#create-a-new-virtualbox-vm)
- [Connecting to the VM](#connecting-to-the-vm)

Create a new VirtualBox VM
---------------------------

In the VirtualBox GUI click "New" and choose the following parameters in the wizard:

![](vbox-create-fedora/VBox1.png)
* ### Type: Linux, Fedora (64-bit)
* ###  Memory Size: at least 4096MB, anything less and the build might not complete.
* ###  Hard Disk: Create a virtual hard disk now
* ###  Click `Create`
![](vbox-create-fedora/VBox2.png)

* ### Hard Disk file type: Use the default, VDI (VirtualBox Disk Image)
* ### Storage on physical hard disk: Dynamically Allocated
* ###  File location and size: at least 40GB; as low as 20GB *may* be possible, but better to err on the safe side
* ###  Click `Create`

![](vbox-create-fedora/VBox3.png)

After creating the VM, we need to configure it.
* ###  Click the `Settings` button, then go to `System` tab and `Processor` sub-tab. Increase the number of processors to the number of cores on your machine if you want builds to be faster.

![](vbox-create-fedora/VBox4.png)
* ### Go to the `Network` tab. Adapter 1 should be attached to `NAT`.

![](vbox-create-fedora/VBox5.png)
* ### - Click `Advanced`, then `Port Forwarding`. We want to set up a port through which we can reach the VM to get files in and out.
* ###  Create a new rule by clicking the plus icon.

![](vbox-create-fedora/VBox6.png)

* ### Set up the new rule the following way:
 - Name: `SSH`
 - Protocol: `TCP`
 - Leave Host IP empty
 - Host Port: `22222`
 - Leave Guest IP empty
 - Guest Port: `22`
- * ### Click `Ok` twice to save.

Get the [Fedora 34 Netinstall Image](https://download.fedoraproject.org/pub/fedora/linux/releases/34/Everything/x86_64/iso/Fedora-Everything-netinst-x86_64-34-1.2.iso) (any resonably recent release should work as well, see [Fedora Workstation Download page](https://getfedora.org/en/workstation/download/)).
This DVD image can be [validated](https://getfedora.org/verify) using a SHA256 hashing tool, for example on
Unixy OSes by entering the following in a terminal:

    echo "eb617779a454f9792a84985d1d6763f78c485e89a0d09e9e62b4dabcd540aff9  Fedora-Everything-netinst-x86_64-34-1.2.iso" | sha256sum -c
    # (must return OK)

Replace `sha256sum` with `shasum` on OSX.

* ### Start the VM. On the first launch you will be asked for a CD or DVD image. Choose the downloaded ISO by selecting "Add" when given the list of media.

![](vbox-create-fedora/VBox7.png)

* ### Select the Fedora 34 ISO file that you downloaded above

![](vbox-create-fedora/VBox8.png)

* ### Click Start and your virtual machine will start using the Fedora installer ISO

![](vbox-create-fedora/VBox9.png)

Installing Fedora
------------------

This section will explain how to install Fedora on the newly created VM.

- Choose the default option. This will start the graphical installer.

![](vbox-create-fedora/setup1.png)

- Pick the language, locale and keyboard settings of your choice. You can just go with the defaults or select your own information.

![](vbox-create-fedora/setup3.png)

- The VM will detect network settings using DHCP, this should all proceed automatically
- Afterward, the installer will automatically pick an appropriate *Installation Source* (closest mirror) and starts fetching the package metadata.

- The *Installation Summary* should look like this:

![](vbox-create-fedora/setup4.png)

- Open the settings for *Installation Destination* and click *Done*. The default settings are just fine.

![](vbox-create-fedora/setup5.png)

- Choose a root password and enter it twice (remember it for later)

![](vbox-create-fedora/setup6.png)
- Confirm by clicking on *Begin Installation*.

![](vbox-create-fedora/setup7.png)

* ### Wait for the VM to finish installing

![](vbox-create-fedora/setup8.png)
* ### The system is now installed click `Reboot System`

![](vbox-create-fedora/setup9.png)

* ### *If the greeter asks you to install fedora, make sure to remove the ISO: In the running VirtualBox instance, select *Devices* > *Optical Drives* > *Remove disk from virtual drive*. Then reboot again.
* ### After reboot you will have a working Fedora VM. Congratulations!

You'll be presented with a screen similar to this.
![](vbox-create-fedora/setup10.png)
Connecting to the VM
----------------------
The next step in the guide involves logging in as root via SSH.

After the VM has booted you can connect to it using SSH, and files can be copied from and to the VM using a SFTP utility.
Connect to `localhost`, port `22222` (or the port configured when installing the VM).
On Windows you can use [putty](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html) and [WinSCP](http://winscp.net/eng/index.php).

For example, to connect as `root` from a Linux command prompt use

```
$ ssh root@localhost -p 22222
The authenticity of host '[localhost]:22222 ([127.0.0.1]:22222)' can't be established.
ECDSA key fingerprint is SHA256:Px5l4jnEItv44YnaESVlPMTu9gPYopIELKok99CjCvo.
Are you sure you want to continue connecting (yes/no)? yes
Warning: Permanently added '[localhost]:22222' (ECDSA) to the list of known hosts.
root@localhost's password: (enter root password configured during install)
[root@localhost ~]#
```
* ### After logging in as root, create a new user for building "gitianuser"
```
[root@localhost ~]# useradd -m -s /bin/bash -d /home/gitianuser gitianuser
[root@localhost ~]# passwd gitianuser
Changing password for user gitianuser.
New password: 
Retype new password: 
passwd: all authentication tokens updated successfully.
[root@localhost ~]# echo "gitianuser ALL=(ALL) NOPASSWD: ALL" >> /etc/sudoers
[root@localhost ~]# 
```


Replace `root` with `gitianuser` to log in as user.
