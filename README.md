# network-security-protfolio
Company Network Security Project

Project Overview

This project demonstrates the design, configuration, and security of a small company network using Cisco Packet Tracer.

The network includes multiple VLANs, internal servers, a DMZ, Internet connectivity, and security configurations to control and monitor network traffic.

Network Topology

The network consists of:

- One main router (R1).
- One switch (SW1).
- Four client PCs.
- One internal server (Server0).
- One Syslog server.
- One Web server in the DMZ.
- One ISP router.
- One external Internet server.

VLAN Configuration

VLAN| Name| Network| Purpose
10| Staff| 192.168.10.0/24| Employee devices
20| Guest| 192.168.20.0/24| Guest devices
30| Servers| 192.168.30.0/24| Internal servers
99| Management| 192.168.99.0/24| Network management
999| UNUSED| -| Unused switch ports

IP Addressing

Device| IP Address| Description
R1 G0/0.10| 192.168.10.1| Staff Gateway
R1 G0/0.20| 192.168.20.1| Guest Gateway
R1 G0/0.30| 192.168.30.1| Servers Gateway
R1 G0/0.99| 192.168.99.1| Management Gateway
Server0| 192.168.30.10| Internal Server
Syslog-Server| 192.168.30.20| Logging Server
Web-Server| 172.16.50.10| DMZ Web Server
Internet-Server| 198.51.100.10| External Server

Network Configuration

1. VLANs and Inter-VLAN Routing

- Created VLANs for Staff, Guest, Servers, and Management.
- Configured access ports on the switch.
- Configured trunking between the switch and router.
- Implemented Router-on-a-Stick.
- Configured DHCP for client devices.

2. Network Security

- Configured Port Security with sticky MAC addresses.
- Enabled PortFast and BPDU Guard on access ports.
- Disabled unused switch ports.
- Configured SSH version 2 for secure remote management.
- Used ACLs to restrict unauthorized network access.

3. NAT and Internet Connectivity

- Configured PAT to allow Staff and Guest networks to share one public IP address.
- Configured Static NAT for the DMZ Web Server.
- Connected the company router to an ISP router.
- Tested Internet connectivity.

4. DMZ Configuration

- Created a separate DMZ network.
- Configured a Web Server with HTTP enabled.
- Tested external access to the Web Server through Static NAT.

5. Access Control Lists (ACLs)

Configured ACL rules to:

- Prevent Guest devices from accessing Staff devices.
- Prevent Guest devices from accessing internal servers.
- Allow permitted Internet traffic.
- Restrict SSH management access to VLAN 99.
- Restrict Guest access to the DMZ Web Server using an additional ACL.

6. Logging and Monitoring

- Configured a Syslog server.
- Enabled SYSLOG service.
- Configured the router to send logging messages to the Syslog server.
- Observed logging messages during network testing.

7. Cloud Security Simulation

Simulated a cloud security access policy using an extended ACL.

The "CLOUD-SECURITY" ACL:

- Allows Staff devices to access the Web Server.
- Blocks Guest devices from accessing the Web Server.
- Blocks other sources from accessing the Web Server.
- Allows other network traffic not destined for the protected Web Server.

This simulation demonstrates the basic concept of cloud Security Groups. It does not represent an actual AWS or Azure deployment.

Testing and Verification

The following tests were performed:

Test| Expected Result| Result
Staff to Web Server| Allowed| Successful
Guest to Staff| Blocked| Successful
Guest to Internal Servers| Blocked| Successful
Guest to Internet| Allowed| Successful
Internet to Web Server| Allowed through Static NAT| Successful
Staff to Cloud Security Simulation| Allowed| Successful
Guest to Cloud Security Simulation| Blocked| Successful

Tools Used

- Cisco Packet Tracer
- Cisco IOS CLI
- Networking and security configuration commands

Learning Outcomes

Through this project, I practiced:

- VLAN segmentation.
- Inter-VLAN routing.
- DHCP configuration.
- NAT and PAT.
- DMZ implementation.
- ACL configuration.
- Port Security.
- SSH configuration.
- Syslog monitoring.
- Basic Cloud Security concepts.


Project File

"Company_Network_Task2.pkt"

Conclusion

1-Network Topology

<img width="1047" height="867" alt="Screenshot 2026-12-10 132712" src="https://github.com/user-attachments/assets/a66dc15c-cc77-48ae-98bb-7a38e0d4d2dc" />

NAT and PAT

<img width="662" height="295" alt="Screenshot 2026-12-10 131737" src="https://github.com/user-attachments/assets/be3b650e-8bae-407d-b405-5bb7ce1a2619" />

ACL Testing

<img width="560" height="466" alt="Screenshot 2026-12-10 132151" src="https://github.com/user-attachments/assets/ddadde5b-9daf-47d7-ad70-46c44b92aad3" />

Cloud Security Simulation

Staff Access Allowed

<img width="897" height="872" alt="Screenshot 2026-12-10 132444" src="https://github.com/user-attachments/assets/b6c1f04c-bb76-409e-81d1-bc0d87a45976" />

Guest Access Blocked

<img width="530" height="642" alt="Screenshot 2026-12-10 132628" src="https://github.com/user-attachments/assets/b134bcde-299c-4d04-b147-d4c24e251bcf" />


This project demonstrates practical networking and security skills through the design and implementation of a segmented company network with controlled access, Internet connectivity, server isolation, and basic security monitoring.
