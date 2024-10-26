# Setting Static IP Address

nmtui

# Update
yum clean all -y 
yum update -y 

# Expand Disk
lvextend -r -l +100%FREE /dev/mapper/almalinux-opt 
