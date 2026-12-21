ifconfig - show active network information
ip addr - show active network information (modern)
ip -br addr - show interfaces and IP addresses in a simpler format.
ip route - Shows routing information and the default gateway.
netstat -a - Shows active and listening network connections.
iwconfig - check wireless devices information like router
sudo ifconfig eth0 192.168.181.115 - we can change our ip address to a new one
sudo ifconfig eth0 192.168.181.115 netmask 255.255.0.0 broadcast 192.168.1.255 - Changing Network Mask and Broadcast Address

Spoofing MAC Address:
sudo ifconfig eth0 down
sudo ifconfig eth0 hw ether 00:11:22:33:44:55 
sudo ifconfig eth0 up

sudo dhclient eth0 - Assigning IP Addresses, broadcast address,netmask address from the DHCP Server
dig hacker-arise.com ns - gather DNS information about a target domain of nameserver
dig hacker-arise.com mx - gather DNS information about a target domain of mailserver
cat /etc/resolv.conf - Displays DNS resolver configuration.
/etc/resolv.conf - to change dns server
/etc/hosts - in this file we can redirect a website to our own given ip address
dnsspoof - a cybersecurity tool used to demonstrate DNS spoofing by providing fake DNS responses on a network.

nameserver - DNS is the system that converts website names (like google.com) into IP addresses. A nameserver is a server that stores or provides that DNS information.
Spoof	- Faking an identity or information to deceive someone.
daemon - a process that runs in the background
DHCP - Automatically provides IP and other network settings.
Netmask	- Defines which part of an IP address represents the network.
Broadcast - address	Address used to send packets to all devices on a subnet.
MAC address -	Hardware/network interface identifier.
