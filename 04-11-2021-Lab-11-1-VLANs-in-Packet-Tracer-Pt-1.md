# **Brief Summary of Lab**
In this lab we learned about VLANs uses and limitations and simple configuration of routing between VLANs
**How do you create a VLAN on a switch?**

 To create a VLAN on a switch On specific Switch, Go to Config/VLAN Database and add the VLANs the switch will support example:
VLAN Number: 10 Name: ENG
VLAN Number: 20 Name: MKT
VLAN Number: 30 Name: ACT


**H0w do you configure an access port on a switch?**

To configure which ports are in which VLAN from Config tab by changing the VLAN number for the Access Port configuration per interface example:
FastEthernet 0/1 can be VLAN 10 (ENG)
FastEthernet 0/2 can be VLAN 20 (MKT)
FastEthernet 0/3 can be VLAN 30 (ACT)

**How do you configure a trunk port on a switch?**
GigabitEthernet 0/1 change to Trunk and add specified VLANs example: 10, 20, and 30 (leaving the other default VLANs checked is fine)
Repeat 1-3 on 2nd Floor and 3rd Floor switches
example: On 2nd Floor switch, you will need to configure both GigabitEthernet 0/1 and Gigabit/Ethernet 0/2 as Trunk ports (step 3) as it connects to two switches