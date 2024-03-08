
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
