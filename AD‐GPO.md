**how to find the path of objects, ou, etc in ad users and computers**
* go to ad users and computers, and right click and go to to view and advanced features
* then find the thing's path you are looking for, right click and go to properties and go to attribute viewer, and find the distinguished name

**create new ou in powershell**
* powershell into, right click ad01 and open a powershell window
* run, New-ADOrganizationalUnit -Name "name of new ou"

**delete OU**
* run, Remove-ADOrganizationalUnit -Identity "path of ou"

**move things into ou**
* run command, Move AD-Object -Identity "location of what thing you are trying to move" -TargetPath "location where you are trying to move stuff to"



**finding unmapped shared drive in network**
* after creating the new share in mgmt and adding what you want to that drive
* go to wks01 and search in the top bar, \\mgmt01-jack or wherever you created that share in server manager

**find specific log in event viewer on wks01**
* go to event viewer and go to in this case, system and search PuTTY
* find the event id from the specified search and filter current log and in all event ids, add the one id

**find specific log in event viewer in powershell**
* open a powershell session on wks01
* run command, Get-EventLog -LogName System -InstanceId whatever systemid number the log in the event viewer said