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

