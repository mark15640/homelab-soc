# Home Lab-Soc
Home lab on Proxmox. Currently running OPNsense, Domain Controller on Windows 2025 server, Splunk SIEM, and W11 endpoints

# Creating the network infrastructure
For this homelab I wanted to do my best to simulate a real work environment for Windows 11 end points, and what would happen to the network if it were attacked by external/internal threat actors. This meant creating an environment with a firewall, domain controller, SIEM, and active end points.

Building the Network
   -
   1) Starting the build in Proxmox I needed to build the firewall, which in this case was OPNsense. The primary issue was making sure that the homelab would be able to communicate with the internet, but prevent it from reaching any other part of the home network. Simulating attacks meant that I wanted to keep the lab as segmented as possible, so the firewall acted as a bridge between the WAN (home network) and the LAN (lab network). Communicating between bridge 0 (vmbr0) meant that the OPNsense firewall could communicate with the router to send and receive traffic from the internet. Communicating over bridge 1 (vmbr1) meant that the OPNsense firewall was collecting all traffic coming from inside the lab. Like any good build issues popped up immediately! I had originally planned on giving the lab network a private IP address, but that private address was already taken by certain devices on my home network, so the plan deviated into creating a new set of IP addresses for both the Native VLAN (which would host all of the servers and admin stations) and the workstation VLAN.

      a) Creating LAN rules: The LAN rules refer to any of the native VLAN traffic. Communication between the DC, admin workstation, and splunk over vmbr1. All traffic filtering through the firewall on the native VLAN is also logged onto splunk. Created rules...
      Image of rule set on OPNsense

      b) Creating VLAN20 rules: Create strong segmentation to prevent any north to south or east to west traffic
      image of VLAN20 workstation

   2) Adding DC, Splunk, Admin Workstation, and user Workstations: After adding the firewall it was time to build a mini work enviornment. For this work enviornment I decided on Windows Server 2025 to host my DC. All workstations (admin and users) are running Windows 11, and Splunk's Universal Forwarder installed onto every host. Not much to add here other than I created two users via Active Directory under JDOE and JSMITH as test dummy user accounts and ADMIN for my admin work station. 
      
      
Network Topology
   -
<img width="1540" height="802" alt="Homelab Network Topology drawio (2)" src="https://github.com/user-attachments/assets/8e392d27-fa8a-4013-b96b-d3243078505c" />

Firewall Hardening
-

User Hardening
-

Splunk (SPL)
-

