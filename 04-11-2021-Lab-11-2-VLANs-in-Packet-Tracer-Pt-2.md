# **Brief Summary of Lab**
In this lab we Configured inter-VLAN routing on a multi-layer switch.

**What is required for devices on different VLANs to ping each other?**

follow the steps to connect the router.  

On 3rd Floor Switch Only:
Go to Config Tab Fast Ethernet0/4 and change to Trunk
Then click CLI tab
If not already in "config-interface" mode for Interface FastEthernet0/4 enter it by typing
config terminal
interface FastEthernet0/4
Then type the following
switchport trunk native vlan 10
switchport nonegotiate
exit
Connect FastEthernet0/0 on Router to FastEthernet0/4 on 3rd Floor Switch using a straight-through cable
then all PC's should now be able to ping