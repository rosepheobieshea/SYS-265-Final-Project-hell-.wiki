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
  * Network Configuration
    * assign ip addresses:
      * DHCP1: 10.0.5.12
      * DHCP2: 10.0.5.13
    * DNS: 10.0.5.5 and 10.0.5.6
    * Default Gateway: 10.0.5.2
    * hostnames:
      * DHCP1: dhcp1-forgoblins
      * DHCP2: dhcp2-forgoblins

  * Kea DHCP server and dependencies install
    * Install isc official repo \
`curl -1sLf 'https://dl.cloudsmith.io/public/isc/kea-2-6/setup.rpm.sh' | sudo -E bash`

    * Install and enable EPEL \
`dnf config-manager --set-enabled powertools` \
`dnf install epel-release` \
`crb enable`

    * Install Kea \
`dnf install isc-kea`

  * Kea configuration
    * Allow necessary ports through firewall \
`firewall-cmd --allow-port=67/udp --permanent` \
`firewall-cmd --allow-port=8000/tcp --permanent`

    * Import configuration file from github \
`git clone https://github.com/rosepheobieshea/SYS-265-Final-Project-hell-.git` 

    * Copy "SYS-265 dhcp1 server conf" to /etc/kea and rename it "kea-dhcp4.conf" \
    * **Note**: For DHCP2 make sure to change the following line(46): \
`"this-server-name": "dhcp1-fortgoblins",` \
    to \
`"this-server-name": "dhcp2-fortgoblins",` 

    * Enable and start Kea \
`systemctl enable kea-dhcp4` \
`systemctl start kea-dhcp4` \ 
`systemctl status kea-dhcp4` 

  * If HA setup is succesful, servers should be able to send heartbeats to one another. See example log example below:
![image](https://github.com/user-attachments/assets/327d2e89-e483-449b-8486-5390a5e2f1d2)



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
#### **Test Documentation** 
* **Redundant DHCP sevrices** 
    * On ws1 show autmatic ip configuration, release dhcp lease, and then renew 
      ```
      ipconfig /all
      ipconfig /release
      ipconfig /renew
      ipconfig /all
      ```
    * Then shutdown either DHCP1 or DHCP2. On the surviving server show logs showing heartbeat signal is lost \
    `systemctl status kea-dhcp4.service` 
    * On ws1 release current ip address and renew 
      ```
      ipconfig /release
      ipconfig /renew
      ipconfig /all
      ```
    * On the surviving DHCP server show the logs to show the dhcp request and continual lack of hearbeats \
    `systemctl status kea-dhcp4.service` 
    * Bring back up the other DHCP server and then show logs to show them resyncing databases \
    `systemctl status kea-dhcp4.service` 

* **Util is domain joined** 
    * Show user to be used in Active Directory user manager 
    * Log into util with displayed domain user

* **m2 is set up as Ansible controller**
* create the "deployer" account on m2, dhcp1, and dhcp2 (ansible controller and 2 nodes)
  * `sudo adduser deployer`
  * `user passwd deployer` (if not automatically prompted for pw)
    * pw: [redacted]
  * `usermod -aG wheel/sudo deployer` (different on ubuntu vs rocky...)
  * testing
    * `groups deployer`
    * `sudo su - deployer`
    * `sudo -i` as deployer
* passwordless ssh & elevation
  * on all 3 machines (m2, dhcp1 & 2) ...
    * `cd /etc/sudoer.d`
    * `sudo vi fortgoblins`
    * ![image](https://github.com/user-attachments/assets/c53e99d0-f548-4a1f-becf-8e31e390a662)
  * on m2
    * `ssh-keygen -t rsa -C sys265`
      * No passphrase
    * `eval $(ssh-agent)`
    * `ssh-add -t 14400`
    * `ssh-copy-id deployer@dhcp2-fortgoblins && ssh-copy-id deployer@dhcp1-fortgoblins`
  * Test:
    * ssh deployer@dhcp1-fortgoblins
    * ssh deployer@dhcp2-fortgoblins
* Install Ansible
  * `sudo apt install ansible sshpass python3-paramiko`
  * directory structure and testing moment
  * ![image](https://github.com/user-attachments/assets/f1ba3af1-3e9b-4e0d-9c8d-ad931a06db1b)