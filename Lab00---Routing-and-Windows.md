# **Brief Summary of Lab**
Built a realistic server environment consisting of a routed network LAN and WAN
Lab Architecture

My network assignment 10.0.17.105
-Logged into vcenter and edited settings on vm
-Changed network adapters on fw-01 1 = WAN AND 2=LAN
Passwords
pfSense	admin	pfsense
IPV4 Properties
Right click network icon -> Scroll to bottom, change adapter options -> Ethernet o right click properties, Double click IPV4
MGMT01 - SYS-265-01
IP 10.0.5.10
Subnet 255.255.255.0
Default Gateway 10.0.5.2
Preferred DNS Server 10.0.5.5 (Set to IP of ad01)
BE SURE TO JOIN TO derek.local

**Be sure to remember to add ad01**
# **Commands**
## **query the active directory for three windows computers**
### Get-ADComputer -Filter * 
The Get-ADComputer command is a fast way of determining your specified computers informationand list them  with host name, computer name etc
## **Get DNS Client Server Address**
### Get-DnsClientServerAddress"
This command produces the DNS client server address
## **DNS Server Resource Records**
### Get-DnsServerResourceRecord -ZoneName "derek.local" -ComputerName "ad01-derek" -RRType "A"
The Get DNS server resource record command supplies the A record for each computer 