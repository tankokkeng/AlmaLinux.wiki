# Setting Static IP Address

* nmtui
* nmcli connection down ens160 && nmcli connection up ens160

# Update
yum clean all -y 
yum update -y 

# Expand Disk
lvextend -r -l +100%FREE /dev/mapper/almalinux-opt 

# Enable root login
* vi /etc/ssh/sshd_config
* Add a line in the Authentication section of the file that says PermitRootLogin yes.
* Save the updated /etc/ssh/sshd_config file
* service sshd restart

# Install and Configure Ansible on AlmaLinux
[Install Guide](https://www.liquidweb.com/blog/install-ansible-almalinux/)
