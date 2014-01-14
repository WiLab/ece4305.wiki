Change Ethernet port connected to USRP to Static DNS.

sudo nano /etc/network/interfaces

Assuming eth0 is the NIC connected to the USRP:

1.) Remove line, if it exists: 

    iface eth0 inet dhcp

2.) Append:

    iface eth0 inet static
    address 192.168.10.1
    netmask 255.255.255.0

3.) Save changes

4.) Restart network service:

    sudo /etc/init.d/networking restart

5.) Restart Physical Interface:

    sudo ifconfig eth0 down
    sudo ifconfig eth0 up

6.) Reboot or:

    sudo ifconfig eth0 192.168.10.1 netmask 255.255.255.0 up

7.) Check if computer can see USRP:

    uhd_usrp_probe 