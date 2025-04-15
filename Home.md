#### **Project Overview**
Your team is going to build a medium-sized enterprise from scratch for a client over a period of some weeks. Your team will demonstrate your integration efforts to a client manager as part of user acceptance testing in a series of milestones.  
***
#### **Milestones**
**Milestone 1:**
* Incorporating the following GitHub features: Wiki, Issues, Labels, Milestones, Boards
* Routing works (systems can talk to one another and route to the internet)
* Domain Users are created
* Domain Joined ws1, ws2
* Redundant ADDS (this means that either can be down and that domain services are still provided)
* Documentation Updated

<br></br>

**Milestone 2:**
* Incorporating the following GitHub features: Wiki, Issues, Labels, Milestones, Boards
* Redundant Linux DHCP works
* Ansible Controller and nodes are configured
* Util is domain joined
* MGMT02 configured
* Documentation Updated

<br></br>

**Final Project (Milestone 03):**
* Incorporating the following GitHub features: Wiki, Issues, Labels, Milestones, Boards
* Docker service is deployed
* DFS based profiles
* Ansible Services
* Ansible Users
* Group Policy completed
* Final Documentation Complete
***
#### Table of Contents:
* [Networking](https://github.com/rosepheobieshea/SYS-265-Final-Project-hell-/wiki/Networking)
  * [IP Assignments](https://github.com/rosepheobieshea/SYS-265-Final-Project-hell-/wiki/Networking#ip-assignments)
  * [Networking Diagram](https://github.com/rosepheobieshea/SYS-265-Final-Project-hell-/wiki/Networking#ip-assignments)
  * [System Table](https://github.com/rosepheobieshea/SYS-265-Final-Project-hell-/wiki/Networking#rvtm-table)

#### **Networking Diagram**
WIP WIP WIP WIP
![image](https://github.com/user-attachments/assets/0b411a9a-a10c-4527-bd0c-ed89018a0971)
<br></br>
#### **RVTM Table**
| Component            | Hostname           | IP Address       | Operating System     | Services Provided                                  | Dependent Systems               |
|----------------------|--------------------|------------------|----------------------|---------------------------------------------------|--------------------------------|
| Firewall            | fw-fortgoblins     | WAN: 10.0.17.100/24 LAN: 10.0.5.2/24 | FreeBSD                  | Network security & traffic routing                 | All systems                     |
| Domain Controller 1   | dc1-fortgoblins    | 10.0.5.5/24      | Windows Server Core 2019  | Primary Active Directory Domain Services         | Workstations, Management Servers |
| Domain Controller 2   | dc2-fortgoblins    | 10.0.5.6/24      | Windows Server Core 2019  | Redundant Active Directory Domain Services       | Workstations, Management Servers |
| DHCP Server 1        | dhcp1-fortgoblins  | 10.0.5.12/24     | Rocky Linux  | Primary DHCP Role                                | All systems                     |
| DHCP Server 2        | dhcp2-fortgoblins  | 10.0.5.13/24     | Rocky Linux  | Redundant DHCP Role                             | All systems                     |
| Distributed File Server 1        | dfs1-fortgoblins   | 10.0.5.51/24     | Microsoft Windows Server 2016  | Primary File and Storage Services, Ansible deployment               | Workstations, Management Servers |
| Distributed File Server 2        | dfs2-fortgoblins   | 10.0.5.52/24     | Microsoft Windows Server 2016  | Secondary File and Storage Services, Ansible deployment             | Workstations, Management Servers |
| Utility Server     | util-fortgoblins   | 10.0.5.14/24     | CentOS               | ???                | Workstations, Management Servers, Potentially other systems?              |
| Docker Host       | docker-fortgoblins | 10.0.5.50/24     | Ubuntu Linux              | Containerized Applications and Services         |   |
| Workstation 1       | w1-fortgoblins     | 10.0.5.101/24    | Windows OS           | End-user applications                          |  |
| Workstation 2       | w2-fortgoblins     | 10.0.5.102/24    | Windows OS           | End-user applications                          |  |
| Management Server | m1-fortgoblins  | 10.0.5.10/24     | Windows OS           | Windows Administrative tools                           | Workstations |
| Management Server | m2-fortgoblins  | 10.0.5.11/24     | Ubuntu Linux           | Linux Administrative tools, Ansible Controller                           | Workstations |


































































