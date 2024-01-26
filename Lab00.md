




Start by opening FW01. No for VLANs setup now, proceed and when it gets to the page with page with options. Type 2 to setup IP interfaces. No for WAN interface via DCHP, WAN IP for IPv4 is 10.0.17.120, subnet count is 25, enter 10.0.17.2 for WAN Upstream Gateway, no for IPv6 WAN on DHCP6, enter nothing for new WAN IPv6, no for HTTP as Webconfig.

Open WKS01. To add a new local admin account go to lusrmgr.msc and add new user. Rename computer in settings, about, system info. Go back to users and add properties of WKS01-JACK\Administrators. Navigate to 10.0.5.2 and login, making sure to change the connections in vsphere to LAN over WAN. edit hostname to fw01-jack, domain to jack.local

Open ad01, changing the password. After that is completed, type sconfig in the command line, making sure to select the settings you need to change. Run commands Install-WindowsFeature AD-Domain-Services -IncludeManagementTools for ADDS tools, and Install-ADDSForest -DomainName jack.local for creating Forest and new domain.

Open mgmt01, making sure you change the cable to LAN and not WAN. Then go into the settings and making sure ethernet is setup with the correct IP and DNS addresses. Then go to my pc in files, properties and change domain to jack.local. Add new PTR and A records using DNS on AD01. 