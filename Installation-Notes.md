


Raspbian
 - https://www.raspberrypi.org/downloads/
 - Extract Image from the zip file 
 - Use Usb Image Tool (http://www.alexpage.de/usb-image-tool/) to copy img to sdcard


Boot Raspbian
 - Expand Filesystem 
 - (Advanced Options) Enable SSH
 - (Advanced Options) set memory to 16M
 - set password
 - set hostname

Reboot
 - Set Network Interface to have a static address 
	Commander address is 192.168.1.13
	Control1 Default address is 192.168.1.14
	Control2 Default address is 192.168.1.15

	/etc/network/interfaces
	-	iface eth0 inet dhcp
	+	iface eth0 inet static
        +		address 192.168.1.1x
        +		netmask 255.255.255.0
        +		gateway 192.168.1.254



Create Repository
 -  git clone https://github.com/allena29/brewerslab
 -  git config --global user.name "YOUR NAME"
 -  git config --global user.email "xxxxxx@users.noreply.github.com"


Download Packages
 -  apt-get update
 -  apt-get install screen vim tcpdump bridge-utils python-rrdtool ntpdate nfs-kernel-server i2c-tools python-smbus



