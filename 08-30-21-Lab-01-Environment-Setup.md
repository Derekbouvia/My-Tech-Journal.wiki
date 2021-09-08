# **Brief Summary of Lab/Notes**
URL for vSphere once on champlain network - https://vcenter01.cyber.local
URL for remote access https://viewportal.champlain.edu
personal network assignment 10.0.17.105
-Logged into vcenter and edited settings on a vm
-adjusted network adapters on fw01 1 =WAN 2=LAN
-default username for pfsense is admin/pfsense
wks01 Network Setup
IPV4 Properties - right click network icon, scroll to bottom -> change adapter options -> Ethernet O -> right click properties double click IPV4
WKS01 
IP 10.0.5.100
Subnet 255.255.255.0
Default Gateway 10.0.5.2
Preferred DNS Server 10.0.5.2
Successfully ping from router
Option 8 for shell exit to leave
# **Commands**
## **IP Config Command**
### ipconfig 
The ipconfig command is a fast way of determining your computer's IP address and other information, such as the address of its default gateway—useful if you want to know the IP address of your router's web interface. 
## **Ping Command**
### ping "IPV4 Address" ex: ping "192.168.0.1"
The ping command is used to test connectivity to an internet destination.
## **Tracert Command**
### tracert "website" ex: tracert "www.google.com"
Traceroute is used to track in real-time a pathway taken by a packet on an IP network from source to destination it also reports the IP addresses of all the routers it pinged in between. It also records the time taken for each hop that the packet makes during its route to the destination.
