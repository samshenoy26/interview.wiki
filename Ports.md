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
1. You type the domain name: You enter "[www.example.com](https://www.example.com/)" into your web browser's address bar.
2. Your computer asks a recursive DNS server: Your computer sends a request to a DNS server (usually provided by your internet service provider or a public DNS server like Google's 8.8.8.8) asking, "What is the IP address for [www.example.com](https://www.example.com/)?"
3. The recursive DNS server checks its cache: The recursive DNS server first checks if it already knows the IP address for "[www.example.com](https://www.example.com/)" from a previous request. If it does, it sends the IP address back to your computer.
4. If the IP address is not cached, the recursive DNS server starts querying:
* It first asks a root server, "Where can I find information about .com domains?"
* The root server responds with the address of a .com top-level domain (TLD) server.
* The recursive DNS server then asks the .com TLD server, "Where can I find information about example.com?"
* The .com TLD server replies with the address of the authoritative DNS server for "example.com".
* Finally, the recursive DNS server asks the authoritative DNS server for "example.com", "What is the IP address for [www.example.com](https://www.example.com/)?"
* The authoritative DNS server responds with the correct IP address (e.g., 93.184.216.34).
5. The recursive DNS server sends the IP address to your computer: The recursive DNS server sends the IP address (93.184.216.34) back to your computer.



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