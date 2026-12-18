# SNMP Monitoring with LibreNMS
Group 21  
Names: Scherlippens Ethan, Lelievre Léo  
## 1. Infrastructure

<img width="1700" height="500" alt="topologie_admin" src="https://github.com/user-attachments/assets/e6a90d8c-3291-4215-9602-dedc47001f25" />  


| Host | IP | Role |
| :--- | :--- | :--- |
| hyps2101 | 172.31.80.21 | Proxmox VE 7.0.2-6 hypervisor |
| hyps2102 | 172.31.80.121 | Proxmox VE 7.0.2-6 hypervisor |
| librenms | 10.21.0.110 / 172.31.80.221:8000 | LibreNMS server |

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

*HYPS2102*
| Machine| Mac Address |
| --- | --- |
|StuMgm | BC:24:11:F0:B6:EE |
| stuVmNet | BC:24:11:D0:D5:93 |
| stuMig | BC:24:11:8F:44:9C |
| stuSan | BC:24:11:9B:C6:69 |

### pfSense NAT & Firewall

* Port Forward (MGM): TCP * -> MGM address:8000 to 10.21.0.110:8000
* Firewall Rules (MGM): IPv4 * from MGM subnets to * and IPv4 TCP to 10.21.0.110:8000

## 2. LibreNMS Server Installation

LibreNMS is installed on librenms (10.21.0.110) using Docker and Docker Compose in /opt/librenms.

Contents of /opt/librenms: compose.yml, .env, librenms.env (CACHE_DRIVER=redis, SESSION_DRIVER=redis, REDIS_HOST=redis, LIBRENMS_WEATHERMAP=false), msmtpd.env

```bash
cd /opt/librenms
docker compose up -d
docker compose ps
```

7 Running containers : librenms (8000/tcp), librenms_dispatcher, librenms_snmptrapd (162/tcp, 162/udp), librenms_syslogng (514/tcp, 514/udp), librenms_db (mariadb:12), librenms_redis (redis:7.2-alpine), librenms_msmtpd

Complete the installation at http://172.31.80.221:8000.

## 3. SNMPv3 Configuration (hyps2101 & hyps2102)

SNMPv3 settings: user librenms_snmp Auth SHA-256 PASSWORD Priv AES PASSWORD2

```bash
apt install -y snmpd snmp
systemctl stop snmpd

cat << EOF > /etc/snmp/snmpd.conf
agentaddress udp:161
rouser librenms_snmp priv
syslocation Cluster-21
syscontact admin@home.arpa
EOF

touch /var/lib/snmp/snmpd.conf
sed -i "/usmUser/d" /var/lib/snmp/snmpd.conf
sed -i "/createUser/d" /var/lib/snmp/snmpd.conf
echo "createUser librenms_snmp SHA-256 PASSWORD AES PASSWORD2" >> /var/lib/snmp/snmpd.conf
chown Debian-snmp:Debian-snmp /var/lib/snmp/snmpd.conf
chmod 600 /var/lib/snmp/snmpd.conf
systemctl enable --now snmpd
```

To verify if it worked we do these commands:

```bash
systemctl is-active snmpd
grep -c usmUser /var/lib/snmp/snmpd.conf
snmpwalk -v3 -l authPriv -u librenms_snmp -a SHA-256 -A PASSWORD -x AES -X PASSWORD2 172.31.80.21 1.3.6.1.2.1.1
```

## 4. Adding Hosts in LibreNMS

Go to http://172.31.80.221:8000/ → Devices → Add Device
Add 172.31.80.21: SNMP v3, UDP 161, authPriv, SHA-256, AES, with secret Proxmox-SNMPv3
Add 172.31.80.121: Use Existing Secret (Proxmox-SNMPv3)

The devices are now Up.

<img width="2556" height="1243" alt="image" src="https://github.com/user-attachments/assets/03f5e5fe-294b-4680-8a8a-c21a909a2e6f" />

<img width="759" height="1129" alt="librenms" src="https://github.com/user-attachments/assets/61497283-44c5-44bf-b13e-c73ec14a829b" />

<img width="2471" height="346" alt="librenms2" src="https://github.com/user-attachments/assets/ae57e51b-c0ec-4eb0-8ff3-17a84bf9ff0d" />

## 5. Wireshark Capture

We could not complete the Wireshark analysis because transferring the `.pcap` capture file from the Proxmox node to a local machine running Wireshark failed with Connection closed. As the hypervisors have no graphical interface, Wireshark could not be used directly on them.

## 6. Important SNMP terms

* OID & MIB : OID is a unique number id for a data (1.3.6.1.2.1.1) MIB is the mapping of OIDs to names
* Community : Passwords (public) which are transmitted in clear text over UDP 161
* SNMPv3 benefits : Authentication SHA-256, Integrity and Encryption AES / encryptedPDU using USM
* SNMP Traps : Asynchronous messages from the host to the monitoring server on UDP 162

## 7. Management

To manage the infrastructure you can use  
docker compose : ps, restart, pull, upp -d.
systemctl : status, restart snmpd.

## 8. Sources

LibreNMS Docs : https://docs.librenms.org/Installation/Docker/  
LibreNMS Repo : https://github.com/librenms/docker  
Net-SNMP snmpd.conf : http://www.net-snmp.org/docs/man/snmpd.conf.html  
RFC 3414 (SNMPv3 USM) : https://datatracker.ietf.org/doc/html/rfc3414  
RFC 3418 (SNMP MIB) : https://datatracker.ietf.org/doc/html/rfc3418  
pfSense Port Forwards : https://docs.netgate.com/pfsense/en/latest/nat/port-forwards.html  
We used Gemini to help us find some commands that we couldn't find anywhere and to debug sometimes  