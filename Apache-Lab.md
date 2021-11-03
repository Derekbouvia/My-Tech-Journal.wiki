# -Hard wire

# -to configure  


-> windows server core command is `sconfig`

-> Linux command is `nmtui`

# -set up centos

*Remember hostname web01-derek

Add user
root@localhost   `etc#useradd_derek`

passwd derek

enter new password

add user to wheel 

usermod -a -G wheel derek        <-- Added to group wheel as sudo

Make sure to turn ssh off with  /etc/ssh/sshd_config

type `nano /etc/ssh/sshd_config`  that will get me into the file to edit

change #PermitRootlogin from yes to no and remove #(comment out sign)

control x to exit out of editing

once done make sure to restart -> (run sudo if necessary)    `systemctl restart sshd`

# Make sure to update DNS

Get IP address of web01

go into AD > Server Manager > DNS > Derek.local > add host enter host name and IP

`# firewall-cmd --zone=public --permanent --add-service=http --add-service=https`    adding ports for http and https

# ** DO NOT FORGET TO RUN** `systemctl restart httpd`

# to write a file in sudo 

command is  --> `sudo nano "file".php`

nano file starts with  >     <?php

nano file ends with    >      ?>
