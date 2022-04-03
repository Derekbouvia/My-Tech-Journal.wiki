# How to create an Organizational Unit via Powershell
- New-ADOrganizationalUnit -Name "name of OU to create" -Path "DC=derek,DC=local"

# How to delete an Organizational Unit via Powershell
* Note* The Organizational Unit may be protected from accidental deletion so double check and confirm with 
- SetADOrganizationalUnit -Identity "OU=OU to be deleted,DC=derek,DC=local" -ProtectedFromAccidentalDeletion:$false

# Delete the Organizational Unit
- Remove-ADOrganizationalUnit -Identity "OU=OU to be deleted,DC=derek,DC=local" -Confirm:$false

# Move User from one Organizational Unit to another
- Get-ADUser "nameofuser" | Move-ADObject -TargetPath "OU=Name of OU,DC=derek,DC=local"

# Move Computer from one Organizational Unit to another
- Get-ADComputer "nameofcomputer" | Move-ADObject -TargetPath "OU=Name of OU,DC=derek,DC=local"

# Searching Event log via Powershell
- Get-EventLog -LogName System -Message *PuTTY*