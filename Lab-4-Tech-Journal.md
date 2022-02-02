DHCP / Linux File Permissions

To create groups. users etc use sudo command to elevate permissions to root to execute

Command =  sudo -i

print working directory = pwd

to add group = groupadd "group name"

to add user = useradd "name"

to create an empty file = touch "filename".txt

to remove a file = rm "filebeingremoved"

to remove a directory = rm -r "directorybeingremoved"

mkdir "/nameofdirectory"

to change directory = cd

to go back a directory = cd ..

to add a user account to a group = usermod -a -G "Groupname" "Username"

to print the contents of a file = cat "sample".txt

to change ownership of file = chown user:group

to change permissions = chmod "u" "g" "o" - or + "r" "w" "x"


#To save and quit in vim 

Press escape to enter command then -->:wq

After creating or changing service file be sure to restart service!

systemctl restart dhcpd.service

--> Configure firewall (Dont forget the permanent flag(--) so changes dont get lost!

 # firewall-cmd --permanent --zone=public --add-port="specified port"

3 Items related to DHCP and related wireshark packets

release and renew

small lease times

