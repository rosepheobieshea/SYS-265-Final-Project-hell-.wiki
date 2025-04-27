#### **IP Assignments:**
* fw-fortgoblins
  * WAN IP (synonymous with fw interface 1/em0): 10.0.17.100/24
  * LAN IP (synonymous with fw interface 2/em1): 10.0.5.2/24
  * Upstream Gateway: 10.0.17.2/24
* default gateway: 10.0.5.2/24
<br></br>
* w1-fortgoblins IP: 10.0.5.101/24
* w2-fortgoblins IP: 10.0.5.102/24
* mgmt1-fortgoblins IP: 10.0.5.10/24
* mgmt2-fortgoblins IP: 10.0.5.11/24
* dhcp1-fortgoblins IP: 10.0.5.12/24
* dhcp2-fortgoblins IP: 10.0.5.13/24
* dc1-fortgoblins IP: 10.0.5.5/24
* dc2-fortgoblins IP: 10.0.5.6/24
* docker-fortgoblins IP: 10.0.5.50/24
* dfs1-fortgoblins IP: 10.0.5.51/24
* dfs2-fortgoblins IP: 10.0.5.52/24
* util-fortgoblins IP: 10.0.5.14/24
****
#### **Networking Diagram**
!![image](https://github.com/user-attachments/assets/7ff3ee56-0497-4089-b832-9d5de7f28caf)
<br></br>
#### **RVTM Table**
| Component            | Hostname           | IP Address       | Operating System     | Services Provided                                  | Dependent Systems               |
|----------------------|--------------------|------------------|----------------------|---------------------------------------------------|--------------------------------|
| Firewall            | fw-fortgoblins     | WAN: 10.0.17.100/24 LAN: 10.0.5.2/24 | FreeBSD                  | Network security & traffic routing                 | All systems                     |
| Domain Controller 1   | dc1-fortgoblins    | 10.0.5.5/24      | Windows Server Core 2019  | Primary Active Directory Domain Services         | Workstations, Management Servers |
| Domain Controller 2   | dc2-fortgoblins    | 10.0.5.6/24      | Windows Server Core 2019  | Redundant Active Directory Domain Services       | Workstations, Management Servers |
| DHCP Server 1        | dhcp1-fortgoblins  | 10.0.5.12/24     | Rocky Linux  | Primary DHCP Role, Ansible Nodes                                | All systems                     |
| DHCP Server 2        | dhcp2-fortgoblins  | 10.0.5.13/24     | Rocky Linux  | Redundant DHCP Role, Ansible Node                             | All systems                     |
| Distributed File Server 1        | dfs1-fortgoblins   | 10.0.5.51/24     | Microsoft Windows Server 2016  | Primary File and Storage Services, Ansible deployment               | Workstations, Management Servers |
| Distributed File Server 2        | dfs2-fortgoblins   | 10.0.5.52/24     | Microsoft Windows Server 2016  | Secondary File and Storage Services, Ansible deployment             | Workstations, Management Servers |
| Utility Server     | util-fortgoblins   | 10.0.5.14/24     | CentOS               | Receives applications                | Workstations, Management Servers, Potentially other systems?              |
| Docker Host       | docker-fortgoblins | 10.0.5.50/24     | Ubuntu Linux              | Containerized Applications and Services         |   |
| Workstation 1       | w1-fortgoblins     | 10.0.5.101/24    | Windows OS           | End-user applications                          |  |
| Workstation 2       | w2-fortgoblins     | 10.0.5.102/24    | Windows OS           | End-user applications                          |  |
| Management Server | m1-fortgoblins  | 10.0.5.10/24     | Windows OS           | Windows Administrative tools                           | Workstations |
| Management Server | m2-fortgoblins  | 10.0.5.11/24     | Ubuntu Linux           | Linux Administrative tools, Ansible Controller                           | DHCP Servers, Other Linux Machines |

