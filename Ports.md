### Port 21:
FTP

### Port 23:
Telnet - Non-secure version of SSH

### Port 22:
SSH

### Port 445:

SMB vs Samba
SMB is a network file sharing protocol, primarily used by Windows, while Samba is an open-source implementation of SMB for Linux/Unix systems, enabling them to interact with Windows networks and access SMB resources

CIFS vs SMB
CIFS (Common Internet File System) is an older, now less common, implementation of the SMB (Server Message Block) protocol, while SMB is the newer, more robust protocol used for network file sharing, especially in Windows environments. (CIFS was rebranded version of SMB but less common)

Used for:
File Sharing, Printer Sharing, Network Browsing, etc


### Port: 53
DNS



### ARP 
ARP helps obtain the Ethernet Address (MAC) from IP Address. (Protocol Address = IP Address)
arp -a
![image](https://github.com/user-attachments/assets/ca677d2a-ca7f-416f-98f3-9c77e1ce517c)
![image](https://github.com/user-attachments/assets/fcefef9a-b6a9-4ea3-92e0-0e016eb6a5a7)




### DHCP
This assigns IP address to a computer when it connects to a network. 
DHCP is a client/server connectionless protocol using UDP port 68 for the client and 67 for the server.

### SNMP
Simple Network Management Protocol (SNMP) is an internet standard protocol used to monitor and manage network devices connected over an IP. SNMP is used for communication between routers, switches, firewalls, load balancers, servers, CCTV cameras, and wireless devices.

### LDAP


### NAT
How NAT Works:

* NAT allows multiple devices on a private network to share a single public IP address.
* When a device on a private network wants to communicate with a device on the internet, the NAT device (usually a router) translates the private IP address of the originating device to its own public IP address.
* The NAT device keeps a record of these translations, so when the response comes back from the internet, it knows which device on the private network to send it to.