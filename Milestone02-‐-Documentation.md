#### **Objectives**
Milestone 01 exercises requirement 1 and most of requirement 5. \
GitHub repo must include:
* Wiki
* Issues
* Milestones
* Boards 

<br></br>
Build documentation for each system involved:
<br></br>
* fw
* w1 and w2
* m1 and m2
* dc1 and dc2

<br></br>
[new]
<br></br>
* dhcp1 and dhcp2
* m2
* util

<br></br>
Update RVTM that is in progress for each system
<br></br>
* https://github.com/rosepheobieshea/SYS-265-Final-Project-hell-/wiki/Networking#rvtm-table

<br></br>
Update Network Diagram with relevant details and design via https://www.planttext.com/
<br></br>
* IPs, Hostnames, OS's, Services (some servers might have 2+ services, so include them as well)
* https://github.com/rosepheobieshea/SYS-265-Final-Project-hell-/wiki/Networking#rvtm-table

<br></br>
Quick Video proving:
<br></br>
* Redundant Linux DHCP works
* Ansible Controller and nodes are configured
* Util is domain joined
* MGMT02 configured
* Reference Updated Network Diagram, different from Milestone 01
* All Team Members present on their GitHub repo portions referencing their features listed above
***
#### **Build Documentation**
* dhcp1 and dhcp2
  * stuff goes here
* m2
  * ip, user, and hostname setup
  * `sudo vi /etc/netplan/00-installer-config.yaml`
  * `sudo netplan apply to apply config`
    * ![image](https://github.com/user-attachments/assets/134abe0a-868f-4caa-9a63-eed109cc641a)
  * `hostnamectl set-hostname m2-fortgoblins`
  * `sudo vi /etc/hosts`
    * ![image](https://github.com/user-attachments/assets/7b8b4818-4160-4e13-8744-b89b4f184c98)
  * sudo vi /etc/cloud/cloud.cfg
    * ![image](https://github.com/user-attachments/assets/e3830eb2-4a92-4f4d-913d-401c96499fa6)
  * `sudo adduser fortnitegoblins-adm`
  * `sudo usermod -aG sudo fortnitegoblins-adm`
  * join domain
  * `sudo apt-get update`
  * `sudo apt install realmd samba`
  * `sudo realm discover fortgoblins.local`
  * `install necessary packages`
  * `sudo realm join fortgoblins.local`
* util
  * nmtui
  * ![image](https://github.com/user-attachments/assets/2257e631-fd7d-412f-ac83-7d19efee2644)
  * ![image](https://github.com/user-attachments/assets/814979d6-35b9-4792-9d9d-c2460203dc86)
  * adduser fortnitegoblins-adm
  * passwd fortnitegoblins-adm
  * usermod -aG wheel fortnitegoblins-adm