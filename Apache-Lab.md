-Hard wire

-set up centos

*Remember hostname web01-derek

Add user
root@localhost   etc#useradd_derek

passwd derek

enter new password

add user to wheel 

usermod -a -G wheel derek        <-- Added to group wheel as sudo

Make sure to turn ssh off with  /etc/ssh/sshd_config


once done make sure to restart -> (run sudo if necessary)    systemctl restart sshd

change #Permitlogin from yes to no and remove #(comment out sign)

to configure  

-> windows server core is sconfig

-> Linux  is nmtui
