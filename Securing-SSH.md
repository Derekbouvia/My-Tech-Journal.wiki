#SSH


To secure SSH from remote access on Centos

In Powershell-

type ===> ssh derek@dhcp01-derek

then login from prompt

*any time need to elevate priveleges for root use   ==> sudosu     that will put user in root

once in root use command  --> vim /etc/ssh/sshd_config

search for line "PermitRootLogin and change from yes to no

Make sure to save changes by restarting using cmd 

systemctl restart sshd

vim is the text editor

vim   /etc/ssh/sshd_config

/ = when in menu to search for something in file

i = enter edit mode

cmd --> id    gives user id

esc = get out of edit mode

cmd :x       in menu mode will save and quit

location of ssh file

cmd ==> vim /etc/ssh/sshd_config

*always remember to restart