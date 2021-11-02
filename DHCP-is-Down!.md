**First Install DHCP Server**

Open up Server Manager and click on add roles and features.

Click next on the before you begin page

Select Role Based or feature based

Select Destination Server ***This is where you select the FS01**

Select DHCP Server roles and click next

Select RSAT and associated tools

Select restart the destination server if required

Click Install> wait for installation to complete

**Next Configure DHCP Server**

Look for yellow notification is Server Manager Dashboard and click on that then click on "Complete DHCP Configuration"

Post Install Configuration Wizard - on description screen click next

On the authorization page use AD credentials if the server is joined to the domain.

Choose “Skip AD authorization” if the DHCP server is standalone and not joined to the domain.

CLick Commit>Close


***make sure DHCP Tools are installed on ad02 so dhcp can be configured.** 

***Use same specs as previous DHCP lab*** 

right click ipv4 to edit 





