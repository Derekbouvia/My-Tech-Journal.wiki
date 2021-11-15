Derek Bouvia 		
Linux Assessment PREP

Linux Assessment Research and Rehearsal Notes

💡We are telling you exactly what this assessment will look like. With proper research and rehearsal, there is no reason to not do decisively well on this assessment.  Properly rehearsed, this assessment can take approximately 30 minutes.



When you come in next week, web02 will be gone and will be replaced by blog02.  
Your job will be to configure a new server and install blogging or content management software of your choice on it.
 
 
 
 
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

Command >  sudo adduser derek     OR    sudo useradd derek

*Add to named group  
 
cmd is usermod -aG wheel derek


#4 Secure SSH

Cd /etc/ssh/ look for sshd_config or something like it

sudo nano then whatever file name is 

*CONFIG CHANGE*

Permitrootlogin change to no /etc/ssh

Cmd >  SYSTEMCTL RESTART SSH if service not found sshd

#5 Join AD domain

Run command “sudo yum install realmd samba samba-common odd job oddjob-mkdir sssd”

Run Command “realm join --user=derek.bouvia-adm@derek.local derek.local”


#6 Adjust DNS





#7 Install a blog and a HTTP server

Wordpress - 

Run commands to add required repositories 

sudo yum install epel-release yum-utils

sudo yum install http://rpms.remirepo.net/enterprise/remi-release-7.rpm

sudo yum-config-manager --enable remi-php73

sudo yum install php php-common php-opcache php-mcrypt php-cli php-gd php-curl php-mysqlnd

Sudo setenforce Permissive

Sudo yum install httpd

Systemctl start httpd

Systemctl enable httpd

***CHANGE FIREWALL**

*Make sure to use sudo first

firewall-cmd --permanent --zone=public --add-port=80/tcp

firewall-cmd --reload

sudo yum install mariadb-server mariadb

sudo systemctl start mariadb

sudo systemctl enable mariadb

sudo mysql_secure_installation

*Set password here

Select yes to all same pw as ive been using

MYSQL PROCESS

mysql -u root -p

CREATE DATABASE wordpress;

CREATE USER wordpressuser IDENTIFIED BY 'password';

GRANT ALL PRIVILEGES ON wordpress.* TO wordpressuser IDENTIFIED BY 'password';

FLUSH PRIVILEGES;

exit


Wordpress

Type pwd to find out where im at /home/derek

Make sure logged in to /home/derek

$ sudo yum install wget

cd ~ 

sudo wget http://wordpress.org/latest.tar.gz

tar xzvf latest.tar.gz

sudo yum install rsync

sudo rsync -avP ~/wordpress/ /var/www/html/

mkdir /var/www/html/wp-content/uploads

sudo chown -R apache:apache /var/www/html/*

cd /var/www/html

cp wp-config-sample.php wp-config.php

sudo yum install nano

nano wp-config.php

// ** MySQL settings - You can get this info from your web host ** //

/** The name of the database for WordPress */

define('DB_NAME', 'wordpress');

/** MySQL database username */

define('DB_USER', 'wordpressuser');

/** MySQL database password */

define('DB_PASSWORD', 'password');

Control x will get me out of file 

Systemctl restart httpd 

Go into workstation or ad vm web browser and input new ip

http://10.0.5.50



#8 Adjust firewall to allow blog traffic 

***CHANGE FIREWALL**

*Make sure to use sudo first

firewall-cmd --permanent --zone=public --add-port=80/tcp

firewall-cmd --reload


View above

#9 Demonstrate a working blog

Left column create blog post
