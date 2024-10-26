# Setting Static IP Address

* nmtui
* nmcli connection down enp1s0 && nmcli connection up enp1s0

# Update
yum clean all -y 
yum update -y 

# Expand Disk
lvextend -r -l +100%FREE /dev/mapper/almalinux-opt 

# Configure Linux Firewall
* # firewall-cmd --permanent --add-port=3000/tcp
* success
* # firewall-cmd --reload
* success

# Enable root login
* vi /etc/ssh/sshd_config
* Add a line in the Authentication section of the file that says PermitRootLogin yes.
* Save the updated /etc/ssh/sshd_config file
* service sshd restart

# Install and Configure Ansible on AlmaLinux
1. * [Install Guide](https://www.liquidweb.com/blog/install-ansible-almalinux/)
1. * [Install Semaphore, Ansible GUI](https://centlinux.com/install-ansible-semaphore/#install-ansible-semaphore)

