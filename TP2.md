Group : 21  
Names : Ethan Scherlippens, Léo Lelievre  

# TP2: Clustering et SAN
## Topology
* We have 2 Proxmox hypervisors
* StuMgm : Administrator access
* StuMig : VM migration traffic
* StuSan : network to connect storage and servers
* VMStuNet : VM network

| Machine| IP |
| --- | --- |
| hyps2101 | 172.31.80.21 |
| hyps2102 | 172.31.80.121 |
| fwns2101 | 172.31.80.221 |
| jmps0001 | 172.31.80.151 |

| Machine | IP |
| --- | --- |
| hyps2101| 10.250.1.21|
| hyps2102| 10.250.1.121|


<img width="1700" height="500" alt="topologie_admin" src="https://github.com/user-attachments/assets/e6a90d8c-3291-4215-9602-dedc47001f25" />

## Cluster
In the first hypervisor go to Datacenter → cluster → create cluster.  
Named `cluster-21`.  
Retrieve the informations to join the Datacenter : cluster → join information.  
Use the informations to join the second Datacenter hypervisor : cluster → join cluster  

### Configure cluster for network migration
Datacenter → Options → Migration settings :  
set type secure and network 10.250.1.0/24  

## Configuring the SAN
### Create a new iSCSI
Datacenter → Storage → Add → iSCSI  
Portal : 10.250.0.205  
Node set to All
### Create a new LVM
Datacenter → Storage → Add → LVM  
* set iSCSI disk as base storage
* option : shared
* node set to All