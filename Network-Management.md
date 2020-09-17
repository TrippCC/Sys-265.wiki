Nagios

Installation:
https://www.tecmint.com/install-nagios-in-linux/ 

Disable SELinux 

vi /etc/selinux/config
set: SELinux to disabled instead of enforcing

make sure to add port 80 to the firewall

add plugins to add hosts: https://www.cloud2help.com/how-to-add-hosts-in-nagios-serveron-redhat-centos-7-and-8/ 

adding hosts: https://kifarunix.com/add-hosts-to-nagios-server-for-monitoring/ <-- you are here