Setting up users, network configuration, etc
* Using adduser, create a new account
* using usermod -aG sudo (username) give that new user sudo privileges
* opening the netplan configuration file, edit the configuration file to go to static ip, and add DNS records
* using hostnamectl set-hostname (new hostname) change the hostname to docker01-jack
* using sudo ip route delete default, delete the current default gateway and create new one using sudo ip route add default via 10.0.5.2 dev ens160

Docker Install
* using mgmt01, ssh into admin account in powershell and ping champlain.edu
* sudo apt update, updates packages
* sudo apt install apt-transport-https ca-certificates curl software-properties-common, installs prereq packages
* curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -, adds gpg key to docker repo
* sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable", adds docker repo to apt
* sudo apt install docker-ce, installs docker
* sudo usermod -aG docker ${USER}, adds user name to docker group

Installing Docker-Compose
* sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose,  * downloads docker-compose and saves the executable file
* sudo chmod +x /usr/local/bin/docker-compose, sets permissions that allows for docker-compose to be executable

Install Firewall-cmd and configure
* sudo apt install firewalld
* sudo firewall-cmd --permanent --add-port=49153/tcp
* sudo firewall-cmd --reload

Docker web application
* start training/webapp by running sudo docker run -d -P training/webapp
*open firewall with the port that shows up



Docker Wordpress Install
* Create a new directory named wordpress
* next cd into that directory and create a new file named, docker-compose.yml
* look up documentation, (have a screenshot of the file)
* make sure to use docker run -d -P wordpress
* navigate to hostname and port to setup wordpress


Common Docker commands
* docker run -d -P (program), used to run a program in a docker container, using -d to run it in the background, and -P to publish a port for that program to run on
* docker ps, shows what docker images are running
* docker image, shows what images are installed

