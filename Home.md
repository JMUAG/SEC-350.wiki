# Environment Setup
## RW01
- Sudo -i
- Adduser *username*
- Usermod -aG sudo *username*
- Su - *username*
- Cd /etc/netplan
- Had to go into the settings to find the advanced network configuration tab and then add the gateway and necessary ip addresses.
- https://ubuntu.com/server/docs/network-configuration
- Had to make sure that the name server and everything was included in the yaml config file. Also had to verify in the advanced settings that the proper ethernet device was being called upon along with the DNS.
- To change hostname you must edit /etc/hostname and /etc/hosts and then reboot your computer.

## FW01
- Make sure your network adapters are in the proper order *WAN.DMZ.LAN*

https://docs.google.com/document/d/1l0ROa_lKPQsI_6tjtbcw9JpLhfjrpfWcHYVExsXCWpE/edit
