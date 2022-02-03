# Enable SNMP Services on pfSense
## Log in to web interface for pfSense - SNMP settings can be accessed by going to the top right menu > Services > SNMP
### 1.) make sure enable box is checked for SNMP Daemon and its controls
### 2.) Polling Port
### 3.) System Location, contact
### 4.) Read Community String
### 5.) Check all modules
### 6.) Interface binding LAN
# Install SNMP Client 
## sudo yum install net-snmp-utils

## to allow SNMP through web01's firewall using port 161 use command.. 
# firewall-cmd --zone=public --add-port=161/udp --permanent
## Make sure to reload using command... 
# firewall-cmd --reload

# To Install snmp feature to AD01
### 1.)Go to Server Manager
### 2.)Right click on Server
### 3.)Add Roles and Features
### 4.) Check SNMP Service and Install
# To Install SNMP Remote Administration Tools on MGMT01
### 1.)Right click on server
### 2.)Add Roles and Features
### 3.)Remote Server Administration Tools
### 4.)Feature Administration Tools
### 5.)Check SNMP Tools

# Enable Remote Management on AD01 through Powershell
### 1.)Right Click on AD in Server Pool and click Windows Powershell
### 2.) Change firewall rules on AD to allow Remote Management using command... Set-NetFirewallRule -DisplayGroup "Remote Event Log Management" -Enabled True
### 3.) Right click on AD01 and select Computer Management
### 4.) Go to services and Applications > Services > SNMP
### 5.) Add SYS265 as a community string and nmon01 system to the hosts 

# Once configurations have been made SNMP should be up and running. Systems should be able to be queried for information.
### 1.)one command to do so is.. snmpwalk -Os -c SYS265 -v2c ad01-derek system
### 2.)This example is querying info about ad01-derek from nmon01-derek. The command specifies i want the OS info and System name


