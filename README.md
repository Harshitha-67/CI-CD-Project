AIM – To create a Virtual LAN with two subnets (Public and Private) in Cisco Packet Tracer.

Procedure:

Step 1:
Open Cisco Packet Tracer
Launch Cisco Packet Tracer on your system.
Create a new project.

Step 2: Add Network Devices
From the device list, drag:
1 Router (e.g., 2911)
1 Switch for Public Subnet
1 Switch for Private Subnet
2 PCs (PC1 for Public subnet, PC2 for Private subnet)

Step 3: Connect the Devices
Use Copper Straight-Through cables:
Router Gig0/0 → Public Switch (Fa0/1)
Router Gig0/1 → Private Switch (Fa0/1)
Public Switch Fa0/2 → PC1
Private Switch Fa0/2 → PC2

Step 4: Configure IP Addressing
Assign IP addresses for each subnet.
Public Subnet (e.g., 192.168.1.0/24)
Router Gig0/0 → 192.168.1.1
PC1 →
IP: 192.168.1.10
Subnet Mask: 255.255.255.0
Default Gateway: 192.168.1.1
Private Subnet (e.g., 192.168.2.0/24)
Router Gig0/1 → 192.168.2.1
PC2 →
IP: 192.168.2.10
Subnet Mask: 255.255.255.0
Default Gateway: 192.168.2.1

Step 5: Configure Router Interfaces
Click the Router → CLI.
Enter the configuration:
enable
configure terminal
interface gig0/0
ip address 192.168.1.1 255.255.255.0
no shutdown
interface gig0/1
ip address 192.168.2.1 255.255.255.0
no shutdown
exit

Step 6: Test Connectivity
Ping within Public Subnet
From PC1 → ping 192.168.1.1 (Router interface)
PC1 to PC2 → Will not work (different subnet)
Ping within Private Subnet
From PC2 → ping 192.168.2.1
Ping between Subnets
PC1 → ping 192.168.2.10
Should work because router allows inter-VLAN routing. 

Step 7: Verify Network Behavior
Public and Private subnets are separate Layer-2 domains.
Router provides communication between subnets (Layer-3 routing).
Network behaves like a Virtual LAN environment with isolated segments.# CI-CD-Project
Create a vitual LAN with two subnets ( Public and Private ) 


YOUTUBE LINK:https://youtu.be/8d-3U81VD1I
