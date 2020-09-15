Nagios

Installation:
https://www.tecmint.com/install-nagios-in-linux/ 

Disable SELinux 

vi /etc/selinux/config
set: SELinux to disabled instead of enforcing

make sure to add port 80 to the firewall

add plugins to add hosts: https://kifarunix.com/how-to-install-nagios-plugins-and-nrpe-agents-on-centos-7-rhel-7-fedora-29/ 

adding hosts: https://kifarunix.com/add-hosts-to-nagios-server-for-monitoring/ <-- you are here