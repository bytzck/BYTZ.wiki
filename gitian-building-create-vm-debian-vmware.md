Create Debian VM using VMWare
=============================

* ### Download the most recent Debian ISO from [https://www.debian.org/download](https://www.debian.org/download) (Version 11 at the time of writing)

* ### Start VMWare Workstation and click on Create a New Virtual Machine

![VMWare New](vmware-wizard-debian/create_new.png)

* ### On the next screen select Custom Configuration

![setup1](vmware-wizard-debian/wizard1.png)

* ### Select the machine capability (in this case Workstation 16.x)

![setup2](vmware-wizard-debian/wizard2.png)

* ### Browse to the location you saved the Debian iso file and select it here

![setup3](vmware-wizard-debian/wizard3.png)

* ### Select guest operating system as Linux and select the most recent version of Debian (in this case 10)

![setup4](vmware-wizard-debian/wizard4.png)

* ### Give the VIrtual Machine a name (Debian 11.x 64-bit used here)

![setup5](vmware-wizard-debian/wizard5.png)

* ### Select the number of processors for the virtual machine (4 in this case)

![setup6](vmware-wizard-debian/wizard6.png)

* ### Select the amount of memory for this machine (4Gb shown here)

![setup7](vmware-wizard-debian/wizard7.png)

* ### Set the networking type (NAT is the default)

![setup8](vmware-wizard-debian/wizard8.png)

* ### Leave the I/O controller as LSI Logic (unless you have a good reson to change it)

![setup9](vmware-wizard-debian/wizard9.png)

* ### The disk type should stay as SCSI

![setup10](vmware-wizard-debian/wizard10.png)

* ### Select "Create a new virtual disk"

![setup11](vmware-wizard-debian/wizard11.png)

* ### Set the disk capacity you want (512 GB shown here for reerence)

![setup12](vmware-wizard-debian/wizard12.png)

* ### Specify the name you want to use for the disk file

![setup13](vmware-wizard-debian/wizard13.png)

* ### Check the settings and click Finish

![wizard finish](vmware-wizard-debian/wizard_finish.png)<br>
