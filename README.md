Secure Switched Network Lab: VLANs, DHCP Snooping, Port Security, ACLs & SSH

A Cisco Packet Tracer lab (Week 4) that builds a small segmented LAN and hardens it at both Layer 2 and Layer 3. Three VLANs are routed by a single router (router-on-a-stick), and the network is protected with DHCP snooping, port security, access control lists, and SSH-only management restricted to a dedicated management VLAN.

Table of Contents
Objectives
Topology
Addressing Plan
Security Features Implemented
Verification & Results
Skills Demonstrated
Repository Contents
How to Open the Lab
Possible Extensions
Author
Objectives
Segment the network into user (VLAN 10), server (VLAN 20) and management (VLAN 99) VLANs
Provide inter-VLAN routing with router-on-a-stick on R1
Protect VLAN 10 from rogue DHCP devices using DHCP snooping
Limit which devices can connect to access ports using port security
Control traffic between VLANs with standard and extended named ACLs
Replace Telnet with SSH and allow device management only from the management VLAN
Topology

Network topology

Device	Model	Role
R1	Cisco 2911	Inter-VLAN routing (sub-interfaces on Gi0/0), ACL enforcement, SSH
SW1	Catalyst 2960-24TT	Central switch; uplink to R1 on Fa0/1, links to SW2 (Fa0/2) and SW3 (Fa0/3)
SW2	Catalyst 2960-24TT	VLAN 10 access switch: DHCP client on Fa0/2, attacker laptop on Fa0/3; DHCP snooping and port security
SW3	Catalyst 2960-24TT	Access switch for the VLAN 20 server (Fa0/2) and the VLAN 99 admin PC (Fa0/3)
PC "vlan 10-DHCP"	PC-PT	Normal user receiving its address by DHCP
Laptop "attacker"	Laptop-PT	Untrusted/rogue device in VLAN 10
Server	Server-PT	Web server in VLAN 20 (192.168.20.10)
PC1 "99-admin"	PC-PT	Administrator workstation in VLAN 99
Addressing Plan
VLAN	Purpose	Subnet	Gateway / Key Hosts
10	Users	192.168.10.0/24	R1 Gi0/0.10 = 192.168.10.1
20	Servers	192.168.20.0/24	R1 Gi0/0.20 = 192.168.20.1, Web server = 192.168.20.10
99	Management	192.168.99.0/24	R1 = 192.168.99.1, SW1 = .2, SW2 = .3, SW3 = .4
Security Features Implemented
1. VLANs and inter-VLAN routing

R1's Gi0/0 is split into three sub-interfaces (.10, .20, .99), one per VLAN, all up/up. The unused Gi0/1 and Gi0/2 are administratively down.

2. DHCP snooping

Enabled on the VLAN 10 access switch (SW2). The snooping binding table records which MAC address received which IP on which port, so rogue DHCP responses from untrusted ports can be dropped.

MAC Address	IP Address	Type	VLAN	Interface
00:01:63:59:08:6C	192.168.10.11	dhcp-snooping	10	Fa0/2
3. Port security

Configured on SW2 access ports Fa0/2 and Fa0/3:

Maximum secure MAC addresses: 2
Violation action: Shutdown
4. Access control lists (on R1)
ACL	Type	Rules
10	Standard	Deny 192.168.10.0/24, permit any
USERS-IN	Extended	Permit DHCP (UDP bootpc to bootps); permit DNS (UDP 53), HTTP (TCP 80) and HTTPS (TCP 443) from 192.168.10.0/24 to the server 192.168.20.10; permit ICMP from 192.168.10.0/24 to any
MGMT-ONLY	Standard	Permit 192.168.99.0/24 only

Everything not explicitly permitted by USERS-IN is dropped by the implicit deny at the end of the list.

5. Secure remote management
SSH enabled with a local admin account
Login banner: "Authorized access only"
Telnet is rejected: the connection is closed immediately by the device
Management access is limited to the VLAN 99 range (MGMT-ONLY)
Verification & Results
#	Test	Expected	Result	Screenshot
1	VLAN 10 PC pings the server (192.168.20.10)	Allowed	3 of 4 replies, TTL 127 (first packet lost while ARP resolves)	view
2	VLAN 10 PC opens http://192.168.20.10	Allowed	Web page loads	view
3	VLAN 10 PC pings management range (192.168.99.100)	Blocked	"Destination host unreachable", 100% loss	view
4	VLAN 10 PC SSH to R1 (192.168.99.1)	Blocked	"Connection timed out; remote host not responding"	view
5	VLAN 99 admin PC SSH to R1	Allowed	Login succeeds	view
6	SSH onward to SW1 (.2), SW2 (.3), SW3 (.4)	Allowed	Login succeeds on each	SW1 / SW2 / SW3
7	VLAN 99 host ping and SSH to R1	Allowed	Ping 4/4, SSH login succeeds	view
8	Telnet to R1	Refused	"Connection closed by foreign host"	view
9	show ip dhcp snooping binding on SW2	Client binding present	1 binding (192.168.10.11, Fa0/2, VLAN 10)	view
10	show port-security on SW2	Fa0/2 and Fa0/3 secured	Max 2 addresses, action Shutdown	view
11	show access-lists on R1	ACLs present	10, USERS-IN, MGMT-ONLY	view
12	show ip interface brief on R1	Sub-interfaces up	Gi0/0.10, .20, .99 all up/up	view
Skills Demonstrated
VLAN design and 802.1Q router-on-a-stick inter-VLAN routing
DHCP snooping and binding table verification
Layer 2 hardening with port security
Writing and testing standard and extended named ACLs
SSH configuration, Telnet disablement, and management-plane restriction
Structured testing and troubleshooting with ping, ssh, telnet and show commands
Repository Contents
.
├── README.md
├── dhcp_snooping.pkz      # Cisco Packet Tracer lab file
└── screenshots/           # Topology and verification outputs
How to Open the Lab
Install Cisco Packet Tracer.
Open dhcp_snooping.pkz.
Use the tests in the Verification & Results table to reproduce each result.
Possible Extensions
Add Dynamic ARP Inspection and IP Source Guard using the DHCP snooping binding table
Rate-limit DHCP requests on untrusted ports
Use sticky MAC addresses with port security and test the shutdown violation with the attacker laptop
Author

Syed Ahmed Ali Gillani LinkedIn
