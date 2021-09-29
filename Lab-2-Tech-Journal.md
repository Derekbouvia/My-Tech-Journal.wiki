# **Brief Summary of Lab**
Located and opened virtual machine ad01 and made sure to adjust the network adapters to SYS255-02-LAN-derek.bouvia

Serever manager (desktop app) can be searched from start menu
to change IPv4 properties click network icon bottom right in task bar
IP address: 10.0.5.5
Netmask: 255.255.255.0
Gateway: 10.0.5.2
DNS: 10.0.5.2

Active Directory Domain Services -> Add features ->Active directory Domain services

# **Make sure hostname is set then promote server to domain controller**
Deployment configuration -> add new forest

DNS -> Manager ->click on name ex: derek.local then New Host (A or AAAA name) add reference then create PTR record
dont forget to add reverse lookup zone Reverse Lookup Zones -> New Zone -. Enter Network ID -> Update PTR record
*may need to refresh for updated reverse dns entries*

Create a Named Domain User
AD DS -> Users and Computers  ->Users -> New-> Users ...enter info -> Add to a group
object names ->Domain Admins


# **Commands**
## **IP Config Command**
### ipconfig 
The ipconfig command is a fast way of determining your computer's IP address and other information, such as the address of its default gateway—useful if you want to know the IP address of your router's web interface. 
## **Ping Command**
### ping "IPV4 Address" ex: ping "192.168.0.1"
The ping command is used to test connectivity to an internet destination.
