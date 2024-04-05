**setup DFS Systems**
* run sconfig
* change network settings 
* set DNS server to 10.0.5.5 and default gateway at 10.0.5.2
* and change hostname to hostname

**add records to dns **
* go to server manager and dns
* go to add new ptr record in forward lookup zone for both vms

**join dfs to domain**
* back in sconfig go to domain
* add jack.local and jack.clark-adm as the domain user

**add servers to server manager**
* right click on servers and add new server, enter and then add dfs01 and 02 as active directory

**install file system role**
* right click on dfs01 and 02 and add roles and features and add file and iscsi in roles

**create shares**
* right click on dfs01 and 02 and go to computer management
* add new share and name it dfs1 and dfs2
* add permission so domain admins have full control and everyone has read only

**access and add files to those new shares**
* go to wks01 and run, dir \\\dfs01-jack\dfs1\
* run then, echo "testfile ds1" > \\\dfs01-jack\dfs1\dfs1.txt
* then run, dir \\\dfs01-jack\dfs2\
* run then, echo "testfile ds2" > \\\dfs02-jack\dfs2\dfs2.txt

**Create new namespace in DFS Management**
* after adding dfs management tools and dfs replication and dfs namespace to mgmt and replication to dfs01 and 02 go to tools and DFS Management on mgmt01
*create new namespace with server being mgmt01-jack
* name the namespace dfsshare and edit settings, giving all users read and write
* finish creating the namespace

**Create folder in DFS Namespace**
* go to DFS Management
* go to the dfsshare and click create new folder
* name it SYS265 and add \\dfs01-jack\dfs1 and \\dfs02-jack\dfs2
* yes create a replication group
* make sure that the folder name is SYS265 and the group name is jack.local\dfsshare\SYS265
* add both dfs01 and 02
* make the primary member DFS01-jack and full mesh, everything should be green
