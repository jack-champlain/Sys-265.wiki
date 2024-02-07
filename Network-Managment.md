Starting on web01, using the nmtui command you change the ip, dns, gateway and hostname. Next exit and run command passwd root, changing the password. You then create a new user using useradd (new user). You change the password using passwd username. You then add it to the admin group using usermod -aG wheel (username). Make sure to add ptr records in mgmt dns manager. 

on wks01, open a new browser and navigating to the fw01 ip address. go to services and snmp. Enable snmp daemon and change contact name to first and last name. 


nmon01. Set up using nmtui and add new user and change password, the difference in nmtui is that you edit search domain to be jack.local. 

back on mgm01 add a new host for web and nmon01 in dns reverse and forward lookup zones then install snmp. copy the config file for snmp to a different directory and then create a new one, deleting the old one. after it is configured and installed allow the firewall to use port 161/udp. 

Back on Ad01 and mgmt go to tools and installed snmp service on ad01 and snmp tools on mgmt01, and then remote management on ad01. remote into ad01 and change the firewall rules and then go back to mgmt to run remote management. Go to snmp service properties on ad01 anf add sys265 to community names .

