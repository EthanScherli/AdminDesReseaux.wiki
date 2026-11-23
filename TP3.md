Group : 21  
Names : Ethan Scherlippens, Léo Lelievre  
Date : 22/11/2026
# TP3: Active Directory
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

# Cluster Storage Setup

<img width="2558" height="908" alt="image" src="https://github.com/user-attachments/assets/05cc6821-211d-4c92-bd00-1b4866bae484" />  

### Confirms the creation of the identical mount point

<img width="2551" height="918" alt="image" src="https://github.com/user-attachments/assets/775366ee-3e46-442d-b330-b5dd0cfbef7a" />  

### Cluster Storage Overview

<img width="453" height="583" alt="image" src="https://github.com/user-attachments/assets/2337915c-d70e-4af3-a540-3cebb61d93ca" />  


<img width="2556" height="691" alt="image" src="https://github.com/user-attachments/assets/a6dd2a66-1605-4e05-9b83-d6aa5b66585b" />  

# pfSense Interfaces and Virtual Machines Configs
<img width="1773" height="777" alt="image" src="https://github.com/user-attachments/assets/723297ba-d05d-4b91-9d9a-f67ccdb96554" />

<img width="1725" height="714" alt="image" src="https://github.com/user-attachments/assets/4b916b72-f978-4943-bf47-34a26c8d6afa" />


<img width="1687" height="777" alt="image" src="https://github.com/user-attachments/assets/393c9039-0df9-45fb-85f9-cb016050d51c" />

# Windows Server 2025 Installation and Preparation


1. Install Windows Server 2025 on your VM.
2. Set the server name.
3. Set the timezone to Brussels.
4. Assign a static IP: 10.21.0.101.
5. Set the DNS address.


<img width="1095" height="852" alt="image" src="https://github.com/user-attachments/assets/0a0ef8ae-2241-4c24-8393-f23c1ce33a31" />


<img width="594" height="675" alt="image" src="https://github.com/user-attachments/assets/ce7ba5fa-b1bd-478b-8118-4962e4f5f70b" />


<img width="1852" height="737" alt="image" src="https://github.com/user-attachments/assets/9721b2c5-f7c2-40c6-a4c0-c07c2cbb0814" />


<img width="836" height="633" alt="image" src="https://github.com/user-attachments/assets/923c404e-5b6d-429e-b1c9-420e2f42fc3d" />


<img width="869" height="531" alt="image" src="https://github.com/user-attachments/assets/76c4292a-877d-4a12-a40f-0c43cf888477" />

<img width="1169" height="723" alt="image" src="https://github.com/user-attachments/assets/d12eb83a-2c6e-495d-b81f-f9f871965300" />

<img width="827" height="438" alt="image" src="https://github.com/user-attachments/assets/e29c625a-9205-4d3c-ad48-5c03f31d51af" />

