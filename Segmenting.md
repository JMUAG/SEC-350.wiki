## Wks01
- Change network adapter to SEC-350-LAN
- Add your jahseem.maxwell-adm account to the administrators group
    - Add someone to this PC
    - Change account type
    - Search lusrmgr.msc
    - New User --> Memeber of --> add, type administrators--> apply
 - Change workstations hostname
 - Set the IP, Netmask, Gateway, DNS

## Fw01
- Creating a rule for LAN TO WAN
 - set nat source rule 15 description "NAT FROM LAN TO WAN"
 - set nat source rule 15 outbound-interface eth2
 - set nat source rule 15 source address 172.16.150.0/24
 - set nat source rule 15 translation address masquerade
 - commit --> save
### Dns Forwarding
 - We need to tell fw01 to forward DNS Requests from the WAN interface
 - set service DNS forwarding listen-address 10.0.17.152
 - set service DNS forwarding allow-from 10.0.17.0/24
 - commit/save
 - Should be able to go to your web server(172.16.50.3) on the LAN
## Fw-mgmt
 - The main purpose firewall is used to separate the main LAN from the systems used by administrators to manage the network. 
 - Change Network adapter to Sec350-LAN and the NEW NETWORK sec350-MGMT
 - Configure fw01 firewalls with address and interfaces
In config mode
 - delete interfaces ethernet eth* address dhcp (delete any with dhcp)
    - set interfaces ethernet eth0 address 172.16.150.3/24
    - set interfaces ethernet eth1 address 172.16.200.2/28
    - commit/save 
    - set interfaces ethernet eth0 descriptipn JAHSEEM-LAN
    - set interfaces ethernet eth1 description JAHSEEM-MGMT
    - commit/save
### NAT and DNS
 - set nat source rule 10 description "NAT FROM MGMT TO LAN"
 - set nat source rule 10 outbound-interface eth0
 - set nat source rule 10 source address 172.16.200.0/28
 - set nat source rule 10 translation address masquerade
 - commit save
 - set service DNS forwarding listen-address 172.16.200.2
 - set service DNS forwading allow-from 172.16.200.0/28
## Fw01
 - set protocols static route 172.16.200.0/28 next-hop 172.16.150.3
 - commit/save
## Log01
 - delete everything present in the remote-syslog directory
 - change all the ip addresses to the new one *172.16.200.10*
### On Fw01
 - set system syslog host 172.16.200.10 facility authpriv level info
 - commit/save
### On fw01-mgmt run:
 - set system syslog 172.16.200.10 facility authpriv level info
 - commit/save




