Group : 21  
Names : Ethan Scherlippens, Léo Lelievre  
Date : 8/11/2026
# TP2: Clustering et SAN
## Topology
* We have 2 Proxmox hypervisors
* StuMgm : Administrator access
* StuMig : VM migration traffic
* StuSan : network to connect storage and servers
* VMStuNet : VM network


<img width="1700" height="500" alt="topologie_admin" src="https://github.com/user-attachments/assets/e6a90d8c-3291-4215-9602-dedc47001f25" />

#
*StuMgm*
| Machine| IP |
| --- | --- |
| hyps2101 | 172.31.80.21 |
| hyps2102 | 172.31.80.121 |
| fwns2101 | 172.31.80.221 |
| jmps0001 | 172.31.80.151 |

*StuMig*
| Machine | IP |
| --- | --- |
| hyps2101| 10.250.1.21|
| hyps2102| 10.250.1.121|

*StuSan*
| Machine | IP |
| --- | --- |
| hyps2101| 10.250.0.21|
| hyps2102| 10.250.0.121|
| San |10.250.0.205|
#
*HYPS2101*
| Machine| Mac Address |
| --- | --- |
|StuMgm | BC:24:11:19:D5:D1 |
| stuVmNet | BC:24:11:70:19:BF |
| stuMig | BC:24:11:A5:28:1D |
| stuSan | BC:24:11:D8:C1:E5 |




<img width="1652" height="582" alt="image" src="https://github.com/user-attachments/assets/cc08b0aa-290a-464d-a740-bf1f0e73359e" />

#

*HYPS2102*
| Machine| Mac Address |
| --- | --- |
|StuMgm | BC:24:11:F0:B6:EE |
| stuVmNet | BC:24:11:D0:D5:93 |
| stuMig | BC:24:11:8F:44:9C |
| stuSan | BC:24:11:9B:C6:69 |

<img width="1632" height="521" alt="image" src="https://github.com/user-attachments/assets/c9b49f19-a13a-447e-98c6-b4d44fd7668e" />


## Cluster
In the first hypervisor go to Datacenter → cluster → create cluster.  
Named `cluster-21`.  
Retrieve the informations to join the Datacenter : cluster → join information.  
Use the informations to join the second Datacenter hypervisor : cluster → join cluster

<img width="1411" height="370" alt="image" src="https://github.com/user-attachments/assets/54a2b174-7110-42cf-a89d-8e20a618f974" />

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

After the migration completed I try to ping the vm from one hypervisor to the other  
<img width="2432" height="500" alt="image" src="https://github.com/user-attachments/assets/ab0642c9-404d-4e8f-a1bf-9c6343546202" />
