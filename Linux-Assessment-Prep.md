Rehearsal tasks:
Practice and document installing blogging or content management software on web01, or in your own virtual environment. 
Achtung: WEB01 will go away the morning of your assessment!
You will need to network your system with an IP of your choice

#1  Hardwire 

 VSPHERE CHANGE NETWORK TO  SYS25502-LAN-derek.bouvia

#2 CONFIGURE THE IP

Command > Nmtui   
 -Set ip  10.0.5.50 put /24 after address
DNS 10.0.5.6
Gateway 10.0.5.2

#3 Create a named sudo user

Command > adduser derek or useradd derek
*Add to named group   
cmd is usermod -aG wheel derek


#4 Secure SSH
Cd /etc/ssh/ look for sshd_config or something like it
sudo nano then whatever file name is 

*CONFIG CHANGE*
Permitrootlogin change to no /etc/ssh
Cmd >  SYSTEMCTL RESTART SSH if service not found sshd

#5 Join AD domain
Run command “sudo yum install realmd samba samna-common odd job oddjob-mkdir sssd”
Run Command “realm join --user=derek.bouvia-adm@derek.local derek.local”

#6 Adjust DNS

#7 Install a blog and a HTTP server

#8 Adjust firewall to allow blog traffic 

#9 Demonstrate a working blog
