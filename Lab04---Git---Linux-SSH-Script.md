# PART 1 : Git
## to install git - "sudo apt-get install git" on ubuntu or "sudo yum install git" on centos

## To pull a repository execute "git clone http://github.com/Derekbouvia/My-Tech-Journal"

## Created a directory structure mine was ~My-Tech-Journal/SYS265/docker01

## To create a file from text into a README, command is "echo "docker01 cnfiguration">> README.md

##To add files and changes to local repo and get them ready for committment use command "git status"

## to specify who i am use command "git config user.email<your_email>" and "git config user.name<your_name>"

## To commit changes to githun repo use command "git commit -m "chosen_message""

## To recover a file deleted locally, use command "git checkout"

repeated same process on mgmt and web01.

# Part 2 Hardening SSH

## To generate a RSA key pair use command "ssh-keygen -t rsa -C "sys265""

Do not set password on it and copy public key to the public keys directory but using command "cp~/.ssh/id_rsa.pub"

push to github using cammands in part 1

#Created scripts to allow passwordless sign in through ssh. To do this i created a directory /home/$user/.ssh 
#put public key in the authorized key file
#set proper permissions to enable passwordless sign in.

## Script that i wrote for reference can be found here https://github.com/Derekbouvia/My-Tech-Journal/blob/master/SYS265/linux/centos7/secure-ssh.sh

### Challenges 

## I had a lot of issues with this lab when it came to the script writing an being able to sign in with a different user without being prompted for a password.