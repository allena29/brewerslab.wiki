


Raspbian
 - https://www.raspberrypi.org/downloads/
 - Extract Image from the zip file 
 - Use Usb Image Tool (http://www.alexpage.de/usb-image-tool/) to copy img to sdcard


Boot Raspbian
 - Expand Filesystem 
 - (Advanced Options) Enable SSH
 - (Advanced Options) set memory to 16M
 - (Advance Options - enable I2C)
 - set password
 - set hostname

Reboot
 - Set Network Interface to have a static address 
	Commander address is 192.168.1.13
	Control1 Default address is 192.168.1.14
	Control2 Default address is 192.168.1.15

 - Older versions of Debian
	/etc/network/interfaces

        (Remove)	iface eth0 inet dhcp
	(Add)	        iface eth0 inet static
        (Add)		 address 192.168.1.1$x
        (Add)		 netmask 255.255.255.0
        (Add)		 gateway 192.168.1.254

 - Newer versions of Debian (Jessie+)
   Add at the top of /etc/dhcpcd/dhcpcd.conf

                interface eth0
                   static ip_address=192.168.1.1$x/24
                   static routers=192.168.1.254
                   static domain_name_servers=192.168.1.254



Add User


  	sudo useradd beer -s /bin/bash
	sudo mkdir /home/beer
	sudo cp .bashrc  .profile  /home/beer/

	Commander:
		echo "cd brewerslab/commander" >>/home/beer/.profile
	Master:
		echo "cd brewerslab/master" >>/home/beer/.profile
	Slave:
		echo "cd brewerslab/slave" >>/home/beer/.profile

	sudo chown beer:beer /home/beer -R
	sudo chmod 700 /home/beer/

	add to /etc/sudoers
	+	beer ALL=(ALL)  NOPASSWD: ALL

	sudo passwd beer

Log out and Log back in


Download Packages

	sudo apt-get update
	sudo apt-get install screen vim tcpdump python-rrdtool ntpdate nfs-kernel-server i2c-tools python-smbus python-mysqldb python-mysql.connector

Commander Only:

	sudo apt-get install mysql-server lighttpd


Create Repository

	git clone https://github.com/allena29/brewerslab
	git config --global user.name "YOUR NAME"
	git config --global user.email "xxxxxx@users.noreply.github.com"


Log out and Log back in.



Make Default Directories

	sudo mkdir /currentdata
	sudo mkdir /archivedata
	sudo mkdir /var/log/beer
	sudo chown beer:beer /currentdata
	sudo chown beer:beer /archivedata
	

	

Enable Init Script

	sudo cp .init.script /etc/init.d/brewerslab
	sudo chmod 775 /etc/init.d/brewerslab
	sudo /usr/sbin/update-rc.d brewerslab defaults


Enable rsyslog

	sudo cp .rsyslog.conf /etc/rsyslog.d/01.pitm.conf
	sudo cp .logrotate.conf /etc/logrotate.d/beer	


Enable NFS export (master only)

	Add the following line to /etc/export
	"/home/beer/brewerslab/master/ipc" 192.168.1.15(rw,sync,no_root_squash)  

ssh keys

	ssh-keygen -t rsa

	copy public key into the authorized keys of other hosts
	ensure ssh works without password or prompts.

	ensure user/group id match 

Setup SQL (Commander Only)

	 mysqladmin -uroot -p<password> create brewerslab
	 mysql -uroot -p<password> mysql
	 mysql> GRANT ALL PRIVILEGES ON brewerslab.* TO 'brewerslab'@'localhost' IDENTIFIED BY 'beer';
 	 mysql> FLUSH PRIVILEGES;
	 mysql -ubrewerslab -pbeer mysql <brewerslab-example.sql


			
Setup crontab (Slave Only)


	MAILTO=""
	1 * * * * sudo sh /home/beer/brewerslab/slave/doGraphs
	11 * * * * sudo sh /home/beer/brewerslab/slave/doGraphs
	21 * * * * sudo sh /home/beer/brewerslab/slave/doGraphs
	31 * * * * sudo sh /home/beer/brewerslab/slave/doGraphs
	41 * * * * sudo sh /home/beer/brewerslab/slave/doGraphs
	51 * * * * sudo sh /home/beer/brewerslab/slave/doGraphs
