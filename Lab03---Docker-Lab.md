====== Docker Lab ======

====== Ubuntu Networking Setup ======

Edit networking config in ''/etc/netplan/00-snapd-config.yaml''

<code>
network:
  ethernets:
    your_adapter_here:

      addresses: [your_ip_here]
      gateway4: gateway_here
      nameservers:
        addresses: [your_dns_ip]
        search: [your_domain_here]
  version: 2</code>

then run ''sudo netplan apply''

An example config file:

{{:sys265:netconf.png?400|}}

===== Install Docker on Centos 7=====
  - <code>wget https://download.docker.com/linux/centos/docker-ce.repo\
 -O /etc/yum.repos.d/docker.repo</code>
  - <code>sudo yum install docker-ce -y</code>
  - <code>sudo systemctl start docker && sudo systemctl enable docker</code>
===== Install Docker Compose =====
  - <code>sudo yum install epel-release</code>
  - <code>sudo yum install python-pip</code>
  - <code>sudo pip install docker-compose</code>


===== Useful docker commands=====

  - List all running containers:<code>docker container ls</code>
  - Stop all containers:<code>docker kill $(docker ps -q)</code>
  - reset ur stuff: <code>docker-compose rm -v</code>
  - Compose ''docker-compose.yaml'' in working directory in detached mode: <code>docker-compose up -d</code>