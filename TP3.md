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

## Domain configuration 

<img width="869" height="531" alt="image" src="https://github.com/user-attachments/assets/76c4292a-877d-4a12-a40f-0c43cf888477" />

<img width="1169" height="723" alt="image" src="https://github.com/user-attachments/assets/d12eb83a-2c6e-495d-b81f-f9f871965300" />

<img width="827" height="438" alt="image" src="https://github.com/user-attachments/assets/e29c625a-9205-4d3c-ad48-5c03f31d51af" />

OU user creation  

<img width="504" height="412" alt="image" src="https://github.com/user-attachments/assets/f14b23f8-03cf-4d14-8580-36fb90cdace5" />


<img width="1020" height="925" alt="image" src="https://github.com/user-attachments/assets/7d9a5307-a761-44f0-8e29-e79fc3f360f5" />


<img width="1047" height="581" alt="image" src="https://github.com/user-attachments/assets/1949de16-baca-45d9-a260-f829377d1ed8" />


<img width="1137" height="721" alt="image" src="https://github.com/user-attachments/assets/fce7feee-aada-4cda-81af-0356f2f93ed3" />


<img width="780" height="454" alt="image" src="https://github.com/user-attachments/assets/7ffd0ed9-a3f3-45c2-98c8-b596f8aa1be4" />


<img width="636" height="639" alt="image" src="https://github.com/user-attachments/assets/152940fc-4d09-474d-a095-b60f97414aed" />


<img width="2224" height="934" alt="image" src="https://github.com/user-attachments/assets/7203b725-3ec6-42d8-9a37-dc7d304e0c6d" />

## Questions
1. What does the acronym "fsmo" stand for in this course? Briefly explain the
associated concept.  
FSMO stands for Flexible Single Master Operations. Active Directory works on multi-master mode. That means that changes can be made on any Domain Controller and are automatically replicated to all the other Domain Controllers. If 2 domain controllers modify the same object at the same time conflicts are resolved using version numbers and timestamps. But some operations are too risky for conflicts so FSMO has 5 unique roles : 
- Schema Master : manages updates to the AD schema
- Domain naming master : controls adding, removing, or renaming domains
- RID master : Distributes pools of unique Relative ID (RID) to each DC so that every user, computer or group gets a unique security ID (SID)
- PDC emulator : Acts as the central point for password changes, handles GPO.
- Infrastructure master : Updates references when objects in its own domain are linked to objects in another domain.  
2. What is a GPO? What is it for?  
A GPO is a Group Policy Object. It allows administrators to centrally configure and enforce rules across the domain like setting password expiration policies for users. they are stored in the SYSVOL shared folder which is replicated between all domain controllers in the same domain. 
3. In User Groups, what is the difference between a Security Group and a Distribution
Group? What are the possible scopes of a Security Group and what does each
scope mean?  
Security Group is used to grant access rights and permissions on network ressources like shared folders.  
Distribution Group is used when an email server is installed. It has an email address so that any message sent to the group is delivered to all its members and it cannot be used to give permmissions.  
The scopes of the security group are : 
- Domain-local Group : it is for users and groups from any domain. It can only be given permissions on resources in its owm domain like access to a shared folder
- Global group : it is for users and groups from their own domain. Can be granted permissions on resources in any domain. It is used to group users that share the same role or function.  
- Universal group : it is for users and groups from any domain with no limits. Can be given access to resources across every domain. But its use should be limited because it is widely replicated and increases network traffic