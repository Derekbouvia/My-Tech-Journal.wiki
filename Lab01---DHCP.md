# To install DHCP follow Steps

## 1.) Open Server Manager

## 2.) Add Roles and Features -> Next -> Select Role Based 
## 3.) Click Server to install DHCP on -> Click Next -> Select DHCP in Server Roles -> Add Features
## 4.) On Features screen click next
## 5.) On DHCP Server click next
## 6.) Confirmation page -> Select Automatically Restart Service if required -> Click Install

# Configure DHCP 
## 1.) In Server Manager Dashboard click yellow notificaton on top 
## 2.) Click on Complete DHCP Configuration
## 3.) Post Install Configuration wizard
## 4.) Description screen -> Click Next
## 5.) Authorization page -> Use AD credentials since joined to Domain
## 6.) In Summary page -> Click Close

# Use DHCP Management Console to configure DHCP Scopes and other Options
## 1.) Click Start -> Administrative Tools -> DHCP
## 2.) DHCP Management Console
## 3.) Configure Scope, Mask, Router, and DNS options.