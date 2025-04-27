# **Introduction:**

Welcome to the SYS-265 Final Project Wiki! This project was done by Rose Davis, Nydia Lane, Emilie Resca, and Rune Seregina in the Spring of 2025 for their Sysadmin & Net Services II class taught by Joe Eastman. 

### Project Overview:

For this project, our team built a medium-sized enterprise from scratch for a client over a period of some weeks. Our team demonstrated
integration efforts to a client manager as part of user acceptance testing in a series of milestones. Through various GitHub features we organized and managed our documentation in a way that is digestible to the average eye.

🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿


![Minions](https://github.com/user-attachments/assets/e76b3d48-6595-41a8-83c0-1d82c15f5ab0)

🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿

# Final Project VMs:

| Name |  LAN IP   | Description
| :-----------: | :-----------: | ------------- |
| [fw-fortgoblins](https://github.com/rosepheobieshea/SYS-265-Final-Project-hell-/wiki/FW)  | 10.0.5.2/24 | PFsense Firewall |
| [dc1-fortgoblins](https://github.com/rosepheobieshea/SYS-265-Final-Project-hell-/wiki/DC1) | 10.0.5.5/24 | Primary Active Directory Domain Services |
| [dc2-fortgoblins](https://github.com/rosepheobieshea/SYS-265-Final-Project-hell-/wiki/DC2) | 10.0.5.6/24 | Redundant Active Directory Domain Services |
| [dhcp1-fortgoblins](https://github.com/rosepheobieshea/SYS-265-Final-Project-hell-/wiki/DHCP1) | 10.0.5.12/24 | Primary DHCP Role |
| [dhcp2-fortgoblins](https://github.com/rosepheobieshea/SYS-265-Final-Project-hell-/wiki/DHCP2)| 10.0.5.13/24 |  Redundant DHCP Role |
| [dfs1-fortgoblins](https://github.com/rosepheobieshea/SYS-265-Final-Project-hell-/wiki/DFS1)  | 10.0.5.51/24 | Primary File and Storage Services
| [dfs2-fortgoblins](https://github.com/rosepheobieshea/SYS-265-Final-Project-hell-/wiki/DFS2)  | 10.0.5.52/24 | Secondary File and Storage Services |
| [util-fortgoblins](https://github.com/rosepheobieshea/SYS-265-Final-Project-hell-/wiki/UTIL)  | 10.0.5.14/24 | Receives applications |
| [docker-fortgoblins](https://github.com/rosepheobieshea/SYS-265-Final-Project-hell-/wiki/DOCKER) | 10.0.5.50/24 | Containerized Applications and Services, Blog Website Server |
| [w1-fortgolbins](https://github.com/rosepheobieshea/SYS-265-Final-Project-hell-/wiki/W1) | 10.0.5.101/24  | Windows Workstation |
| [w2-fortgolbins](https://github.com/rosepheobieshea/SYS-265-Final-Project-hell-/wiki/W2) | 10.0.5.102/24 | Windows Workstation  |
| [mgmt1-fortgoblins](https://github.com/rosepheobieshea/SYS-265-Final-Project-hell-/wiki/MGMT1)  | 10.0.5.10/24   | Windows Server Management GUI |
| [mgmt2-fortgoblins](https://github.com/rosepheobieshea/SYS-265-Final-Project-hell-/wiki/MGMT2)  | 10.0.5.11/24   | Linux Administrative tools, Ansible Controller  |


🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿

# **Milestones**
**[Milestone 1](https://github.com/rosepheobieshea/SYS-265-Final-Project-hell-/wiki/Milestone01-%E2%80%90-Documentation)**
* Incorporating the following GitHub features: Wiki, Issues, Labels, Milestones, Boards
* Routing works (systems can talk to one another and route to the internet)
* Domain Users are created
* Domain Joined ws1, ws2
* Redundant ADDS (this means that either can be down and that domain services are still provided)
* Documentation Updated

<br></br>

**[Milestone 2](https://github.com/rosepheobieshea/SYS-265-Final-Project-hell-/wiki/Milestone02-%E2%80%90-Documentation)**
* Incorporating the following GitHub features: Wiki, Issues, Labels, Milestones, Boards
* Redundant Linux DHCP works
* Ansible Controller and nodes are configured
* Util is domain joined
* MGMT02 configured
* Documentation Updated

<br></br>

**[Milestone 3](https://github.com/rosepheobieshea/SYS-265-Final-Project-hell-/wiki/Milestone03-%E2%80%90-Documentation)**
* Incorporating the following GitHub features: Wiki, Issues, Labels, Milestones, Boards
* Docker service is deployed
* DFS based profiles
* Ansible Services
* Ansible Users
* Group Policy completed
* Final Documentation Complete
***





























































