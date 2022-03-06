### How to use Ansible to automate software installation and commands as well as configuring a windows VM for automation

## The 3 vms we used were

### controller-derek - 10.0.5.90
### ansible1-derek - 10.0.5.91
### ansible2-derek - 10.0.5.92

### NETWORKING

- added A and PTR records for machines

## Install Ansible on controller-derek

- sudo apt install ansible sshpass python3-paramiko

## Create sudo users on ansible1-derek and ansible2-derek

- Created this file "/etc/sudoers.d/sys265"
- in file add text "deployer ALL=(ALL) NOPASSWD:ALL" This lets deployer user elevate to root without password

## Create RSA keypair on controller-derek

- ssh-keygen -t rsa -C "sys265"

## Add public key to ansible1-derek and ansible2-derek

- ssh-copy-id -i ./id_rsa.pub deployer@ansible1-derek
- ssh-copy-id -i ./id_rsa.pub deployer@ansible2-derek

## Decrypt private key allowing for passwordless ssh

- eval $(ssh-agent)
- ssh-add -t <amount_of_seconds>

## Prepare Ansible

- In home directory of deployer on controller: mkdir -p ansible/roles
- cd ansible
- vi inventory.txt
- add "ansible1-derek" and "ansible2-derek" on the first and second line

## Test First run 

- run command "ansible all -m ping -i inventory.txt
- run command "ansible all -a hostname -i inventory.txt
- run command "andible all -a df -i inventory.txt

## Add roles to Ansible

- go to inventory.txt and enter role in brackets above each entry
ex.

[prometheus]

ansible1-derek

[webmin]

ansible2-derek

- to test execute command "ansible webmin -m ping -i inventory.txt"

## Downloadin scripts with Ansible Galaxy

- execute "ansible-galaxy install semuadmin.webmin -p roles/"

or

- "ansible-galaxy install ltr.prometheus -p roles/

- where "semuadmin" and "ltr" is the author of the script and "webmin" and prometheus" is the role of the script

## Create playbook

- in the roles directory, create file called webmin.yml

mine looked like this
   ---
  -      name: webmin SYS265
         hosts: webmin
         become: true
         vars:
           install_utilities: true
           firewalld_enable: true
         roles:
         - semuadmin.webmin


 ## Execute playbook
- run command "ansible-playbook -i inventory.txt roles/webmin.yml
- access the webmin webpage by browsing to the url "ansible2-derek.derek.local:10000"

## Assign different role to ansible2 - i used prometheus

my prometheus.yml file looked like this

---
18 lines (18 sloc)  555 Bytes
---
       - hosts: prometheus
         become: true
         vars:
           install_utilities: true
           firewalld_enable: true
           prometheus_group: prometheus
           prometheus_user: prometheus
           prometheus_path_install: /opt/prometheus
           prometheus_path_log: /var/log/prometheus
           prometheus_path_pid: /var/run/prometheus
           prometheus_path_data: /var/lib/prometheus
           prometheus_components: [prometheus]
           prometheus_version: 1.7.1
           prometheus_service_name: prometheus
           prometheus_listen_port: 9090
         roles:
           - lrk.prometheus

## Prepare Windows mgmt01-derek for Ansible
- Ensure OpenSSH is running and if not install using powershell prompt
- commands to execute
- Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
- Start-Service sshd
- Set-Service -Name sshd -StartupType 'Automatic'

## Set Powershell to be Default Shell for SSH
- commands to execue as admin in powershell
- Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true
- New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force

## SSH into mgmt01
- execute "ssh derek.bouvia-adm@derek.local@mgmt01-derek
- create a new role called windows for the windows machine being automated in the inventory.txt file

my inventory.txt file looked like this
---
     [prometheus]
     ansible1-derek
     [webmin]
     ansible2-derek
     [windows]
     mgmt01-derek
     [windows:vars]
     ansible_shell_type=powershell

## Software deployement using win_chocolatey
- Created windows_software.yml file in the roles directory
- mine looked like
---
     - name: install windows applications
       hosts: windows
       tasks:
         - name: Install Firefox and 7zip
           win_chocolatey:
             name:
             - firefox
             - 7zip
             state: present

## Execute the playbook 
- execute command " ansible-playbook -i inventory.txt roles/windows_software.yml --ask-pass

## Challenges i faced was making sure i had made to sure to  make sure the roles were installed from ansible galaxy to make sure they ran correctly and i also had to uninstall the chocolatey directory in C:\ProgramData\chocolately and then reinstalled and it worked after that.
     
