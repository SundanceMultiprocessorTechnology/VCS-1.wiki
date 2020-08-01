# WiFi support
## Recompile the kernel (Petalinux) with the following options on:
> Networking Support -> Wireless -> cfg80211 - wireless configuration API <br/>

> Networking Support -> Wireless -> Generic IEEE 802.11 Networking Stack (mac80211) <br/>

> Device Drivers -> Network device support -> Wireless LAN -> [\*] rt2800usb - Include support for rt53xx devices (EXPERIMENTAL) <br/>

> Device Drivers -> Network device support -> Wireless LAN \<\*\> -> MediaTek MT7601U (USB) support 

> Device Drivers -> Network device support -> Wireless LAN -> Ralink driver support<br/>

> Device Drivers -> Network device support -> Wireless LAN -> Ralink driver support -> Ralink rt27xx/rt28xx/rt30xx<br/>

> Device Drivers -> Network device support -> Wireless LAN -> [\*] Realtek Devices<br/>

> Device Drivers -> Network device support -> Wireless LAN -> \<\*\> Realtek rtlwifi family of devices <br/> 

> Device Drivers -> Network device support -> Wireless LAN -> \<\*\> Realtek rtlwifi family of devices -> \<\*\> Realtek RTL8192CU/RTL8188CU USB Wireless Network Adapter <br/>

> Device Drivers -> Network device support -> Wireless LAN -> \<\*\> Realtek rtlwifi family of devices -> \<\*\>   Realtek RTL8188EE Wireless Network Adapter <br/>

> Device Drivers -> [\*] Staging Drivers <br/>

> Device Drivers -> [\*] Staging Drivers -> \<M\> Realtek RTL8188EU Wireless LAN NIC driver <br/>

> Device Drivers -> [\*] Staging Drivers -> [\*] Realtek RTL8188EU AP mode (NEW) <br/>

## Generate the kernel and copy the boot files using the steps described [here](https://github.com/SundanceMultiprocessorTechnology/VCS-1/wiki/Build-Firmware)

## Boot the OS and login and install required packets
```
$ sudo apt update
$ sudo apt upgrade -y
$ sudo apt purge wpasupplicant network-manager -y
$ sudo apt install linux-firmware wpasupplicant -y
```

## Modify the device name to wlan0
```
$ ln -s /dev/null /etc/systemd/network/99-default.link
$ sudo nano /etc/udev/rules.d/72-wifi-name.rules
```
>SUBSYSTEM=="net", ACTION=="add", ATTR{address}=="<MAC>", NAME="wlan0"

**Add the user to the group netdev
```
$ sudo addgroup <user> netdev
```
add the wifi configurations
```
$ cat /etc/network/interfaces
```
add
> iface wlan0 inet dhcp <br/>
> 	wpa-driver wext <br/>
> 	wpa-ssid Setnofaxe <br/>
> 	wpa-ap-scan 1 <br/>
> 	wpa-proto RSN <br/>
> 	wpa-pairwise CCMP <br/>
> 	wpa-group CCMP <br/>
> 	wpa-key-mgmt WPA-PSK <br/>
> 	wpa-psk BSRPVAAY <br/>

Reboot
```
$ sudo reboot
```
## Start stop wlan0
```
$ sudo ifup wlan0 
$ sudo ifdown wlan0
```

[Return to the build page](https://github.com/SundanceMultiprocessorTechnology/VCS-1/wiki/Build-Firmware)