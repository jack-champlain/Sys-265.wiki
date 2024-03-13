
**Install Git**
* Install Git using sudo apt-get install git
**Insert Github Directory**
* run git clone https://github.com/jack-champlain/Sys-265
* After this is done copy using cp command to cp config files into the Sys-265 directory

**Add to github directory**

* create personal access token in developer settings in github with all permissions
* create README.me in Sys-265 add "docker01 configuration"
* run user.config jack-champlain
* run user.email jack.clark@mymail.champlain.edu
* git remote -v
* run git remote set-url origin https:/username:token@github.com/username/repo
* run git add . : and git status
* git commit -m "added a readme"
* git push

**Git on mgmt01**

* download git on windows using git-scm.com
* git clone https://github.com/jack-champlain/Sys-265
* run user config so that the commentor on mgmt01 folder shows
* cd into that Sys-265 directory and create a README.md that has hostname in it
* git add .
* git commit -m "added a readme"
* git push
* change the README.md to change to display the actual hostname
* recomment using git add, commit oops instead of added a readme and push

**Git on web01**

* install using yum -y install git
* git clone https://github.com/jack-champlain/Sys-265
* git pull
* create new directories in Sys-265 using: mkdir -p linux/{public-keys,centos7}
* nano centos7/secure-ssh.sh and add code
```
#secure-ssh.sh
#author jack-champlain
#creates a new ssh user using $1 parameter
#adds a public key from the local repo or curled from the remote repo
#removes a roots ability to ssh in
echo "ALL YOUR CODE GOES HERE"
```
* save and change permission using chmod +x centos7/secure-ssh.sh
* run git config user.name and user.email
* change url using above command and token
* git add, commit and push
* cd into public-keys
* generate keys using: ssh-keygen -t rsa -C "sys265"
* save in default
* cd into that saved key directory and cp the id_rsa.pub to the public-keys directory
* add, commit, push

**Docker01 passwordless login**
* back on docker01. git pull for the new changes
* run sudo useradd -m -d /home/sys265 -s /bin/bash sys265
* sudo mkdir /home/sys265/.ssh
* sudo cp Sys-265/linux/public-keys/id_rsa.pub /home/sys265/.ssh/authorized_keys
* sudo chmod 700 /home/sys265/.ssh/authorized_keys
* sudo chmod 600 /home/sys265/.ssh/authorized_keys
* sudo chown -R sys265:sys265 /home/sys265/.ssh
* go to web01 and ssh using sys265
**Run a script doing the same thing**
* cd home and create a directory called in this case SYS265
* nano into Sys-265/linux/centos7/secure-ssh.sh
* add this:
```
sudo useradd -m -d /home/SYS265 -s /bin/bash testinguser
sudo mkdir /home/SYS265/.ssh
sudo cp  /home/admin/Sys-265/linux/public-keys/id_rsa.pub /home/SYS265/.ssh/authorized_keys
sudo chmod 700 /home/sys265/.ssh/authorized_keys
sudo chown -R testinguser:testinguser /home/SYS265/.ssh
```
* run this using sudo bash secure-ssh.sh
* go back into web01 and ssh using testinguser(the user created) 