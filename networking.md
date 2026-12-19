ifconfig
netstat -a
iwconfig - 
sudo ifconfig eth0 192.168.181.115
sudo ifconfig eth0 192.168.181.115 netmask 255.255.0.0 broadcast 192.168.1.255

sudo ifconfig eth0 down
sudo ifconfig eth0 hw ether 00:11:22:33:44:55 
sudo ifconfig eth0 up

sudo dhclient eth0
