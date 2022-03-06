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

-
