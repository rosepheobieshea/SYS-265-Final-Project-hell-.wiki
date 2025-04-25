## Configuration

| Hostname       | IP Address   | Component            |  Operating System           
|----------------|--------------|----------------------|-------------------|
| m2-fortgoblins | 10.0.5.11/24 | Management Server 2  | Windows OS  

## Build Documentation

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

Join domain
  * `sudo apt-get update`
  * `sudo apt install realmd samba`
  * `sudo realm discover fortgoblins.local`
  * `install necessary packages`
  * `sudo realm join fortgoblins.local`

Install Ansible:
 * `sudo apt install ansible sshpass python3-paramiko`
  * directory structure and testing moment
  * ![image](https://github.com/user-attachments/assets/f1ba3af1-3e9b-4e0d-9c8d-ad931a06db1b)

All other Ansible Documentation:

[Link](https://docs.google.com/document/d/1uE2R41eBoOpCpqhcpoA57caw3cxr2KUFkR0BBkmaAkA/edit?usp=sharing) <---------------------


## Testing

**m2 is set up as Ansible controller**
* create the "deployer" account on m2, dhcp1, and dhcp2 (ansible controller and 2 nodes)
  * `sudo adduser deployer`
  * `user passwd deployer` (if not automatically prompted for pw)
    * pw: [redacted]
  * `usermod -aG wheel/sudo deployer` (different on ubuntu vs rocky...)
  * testing
    * `groups deployer`
    * `sudo su - deployer`
    * `sudo -i` as deployer