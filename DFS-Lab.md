** setup DFS Systems **
* run sconfig
* change network settings 
* set DNS server to 10.0.5.5 and default gateway at 10.0.5.2
* and change hostname to hostname
** add records to dns **
* go to server manager and dns
* go to add new ptr record in forward lookup zone for both vms
** join dfs to domain **
* back in sconfig go to domain
* add jack.local and jack.clark-adm as the domain user
