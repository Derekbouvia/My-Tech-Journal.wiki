-Hard wire

-set up centos

*Remember hostname web01-derek

Add user
root@localhost   etc#useradd_derek

passwd derek

enter new password

add user to wheel 

usermod -a -G wheel derek

once done make sure to restart -> (run sudo if necessary)    systemctl restart sshd

to configure  

-> windows server core is sconfig

-> Linux  is nmtui
