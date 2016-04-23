# Setup

Step 1:

Install Raspbian onto an SD Card and follow the [Installation Notes](https://github.com/allena29/brewerslab/wiki/Installation-Notes) for the Slave.

Raspberry PI 3's inbuilt WIFI not tested
Raspberry PI B with RTL8188 chipset USB Wifi dongle

Step 2:

Connect DSB1820 Probe 

 - Ground to Pin 9
 - Data to Pin 7
 - +VCC to Pin 1 
 - 4.7K resistor between Data and +VCC

Connect an LED 
 - anode to Pin 17 via a 200ohm resistor (3.3v)
 - cathode to Pin 23   


Step 3:

Reboot



# Usage

If the indicator is constantly lit, the temperature monitor is in the first stage of booting (linux)
If the indicator is flashing steadily, the temperature monitor is either starting the monitoring code, re-configuring, or about to reboot.

During temperature monitoring the indicator will blink with each temperature reading.
While idle the indicator will blink once every 10 seconds.

If the indicator remains lit or unlit for 10 minutes there is a problem which needs to be investigated.


# Web-Configuration

The temperature monitor provides an open local WIFI access via the SSID "aaaBREWERSLAB", the web based administration is available at [http://172.12.12.122:54661/cgi/index.py](http://172.12.12.122:54661/cgi/index.py).

From the web administration settings it is possible to setup access to a WIFI hotspot (must be WPA secured). 
It is recommended that the router/gateway on the network provides a fixed address via DHCP to the temperature monitor..
When connected to a preferred wifi hotspot the web configuration is accessible via http://<LAN_IP>:54661/cgi/index.py

To enable remote access the gateway router on the LAN may need port-forwarding rules setup t forward TCP port 54661 to the local LAN_IP.

Each time the temperature monitor reboots the local WIFI hostpot will first be enabled for 5 minutes before any preferred wifi access is enabled. The configured wifi hotspot can be disabled via [http://172.12.12.122:54661/cgi/index.py](http://172.12.12.122:54661/cgi/index.py) during the first 5 minutes.



# Time and Date

The raspberry-pi does not have a persistent hardware clock is not connected to the internet it will be necessary to manually set the time and data via the web-based settings.


# Probe Configuration

Each DS18B20 temperature probe has a burnt-in identifier (e.g. 28-00044efeaaff). It is necessary to configure the probe-id via the web settings. It can take 30 seconds for a probe to be discovered/undiscovered - the probe configuration page shows all visible probe-id's.

# Password

Configuration of settings requires the password "brewerslabaaa123"

