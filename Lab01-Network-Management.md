Give web01 and IP, hostname, and sudo user

To add account 
useradd name
passwd name
(type Password)

to give user sudo privileges:
usermod name -aG wheel 

Make sure there are look up zone for all systems

Enabling SNMP

log into firewall from workstation
admin/pfsense

services tab >SNMP

Enable the SNMP Daemon and its controls
Use your name as the system contact
take note of community string/ change it to something you will remember (Champlain123)

configure nmon02 

root/Ch@mpl@1n!20

nmtui to set IP, gateway, DNS, domain, and hostname.

add nmon02 to DNS

Disable root ssh:
vi /etc/ssh/ssh_config
add PermitRootLogin no











