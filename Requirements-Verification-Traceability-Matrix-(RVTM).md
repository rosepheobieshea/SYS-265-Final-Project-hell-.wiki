| Requirement   |  Devices 🖥️   | Description  | Test | Completion ❌✅
| :-----------: | :-----------: | ------------- | :-----------: | :-----------: |
| 1		| [DC1](https://github.com/rosepheobieshea/SYS-265-Final-Project-hell-/wiki/DC1), [DC2](https://github.com/rosepheobieshea/SYS-265-Final-Project-hell-/wiki/DC2), [W1](https://github.com/rosepheobieshea/SYS-265-Final-Project-hell-/wiki/W1), [W2](https://github.com/rosepheobieshea/SYS-265-Final-Project-hell-/wiki/W2), [MGMT1](https://github.com/rosepheobieshea/SYS-265-Final-Project-hell-/wiki/MGMT1)  | Redundant AD infrastructure using DC1 + DC2. One should be able to turn off DC1 or DC2, and still be able to manage AD and login via W1 + W2 + MGMT1 | [1](https://github.com/rosepheobieshea/SYS-265-Final-Project-hell-/wiki/Test-1) - [2](https://github.com/rosepheobieshea/SYS-265-Final-Project-hell-/wiki/Test-1#test-2)| ❌
| 🌿🌿🌿🌿 | 🌿🌿🌿 | 🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿 | 🌿 | 🌿🌿🌿 |
| 2	        | [DHCP1](https://github.com/rosepheobieshea/SYS-265-Final-Project-hell-/wiki/DHCP1), [DHCP2](https://github.com/rosepheobieshea/SYS-265-Final-Project-hell-/wiki/DHCP2), [W1](https://github.com/rosepheobieshea/SYS-265-Final-Project-hell-/wiki/W1)  | DHCP1 and DHCP2 should provide DHCP services to your LAN. They should also be redundant. Turn off DHCP1 or 2 and ipconfig/release and /renew from W1  | [1](https://github.com/rosepheobieshea/SYS-265-Final-Project-hell-/wiki/Test-2)| ❌
| 🌿🌿🌿🌿 | 🌿🌿🌿 | 🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿 | 🌿 | 🌿🌿🌿 |
| 3		| [MGMT2](https://github.com/rosepheobieshea/SYS-265-Final-Project-hell-/wiki/MGMT2)  | MGMT2 will be an Ansible controller system that can control your entire domain, with the exception of Windows workstations and the firewall. You should be able to run interactive commands against all these systems  | [1](https://github.com/rosepheobieshea/SYS-265-Final-Project-hell-/wiki/Test-3) | ❌
| 🌿🌿🌿🌿 | 🌿🌿🌿 | 🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿 | 🌿 | 🌿🌿🌿 |
| 4		| [UTIL](https://github.com/rosepheobieshea/SYS-265-Final-Project-hell-/wiki/UTIL), [MGMT2](https://github.com/rosepheobieshea/SYS-265-Final-Project-hell-/wiki/MGMT2)   | Util will be a system that you can provision with a new application via MGMT2 and Ansible.  It can also be used to assist in meeting other requirements.  Deploy an application that has not been covered in class to util, using an Ansible playbook  | [1](https://github.com/rosepheobieshea/SYS-265-Final-Project-hell-/wiki/Test-4) | ❌
| 🌿🌿🌿🌿 | 🌿🌿🌿 | 🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿 | 🌿 | 🌿🌿🌿 |
| 5		|[W1](https://github.com/rosepheobieshea/SYS-265-Final-Project-hell-/wiki/W1), [W2](https://github.com/rosepheobieshea/SYS-265-Final-Project-hell-/wiki/W2), [MGMT1](https://github.com/rosepheobieshea/SYS-265-Final-Project-hell-/wiki/MGMT1), [MGMT2](https://github.com/rosepheobieshea/SYS-265-Final-Project-hell-/wiki/MGMT2)   | MGMT1, DC1, DC2, DFS1, DFS2 and your workstations represent your Active Directory Infrastructure.  Your domain should be your groupname.local.  Join all Windows systems to the domain and at least one of your Linux systems(MGMT2)  | [1](https://github.com/rosepheobieshea/SYS-265-Final-Project-hell-/wiki/Test-5) -  [2](https://github.com/rosepheobieshea/SYS-265-Final-Project-hell-/wiki/Test-5#test-2) | ❌
| 🌿🌿🌿🌿 | 🌿🌿🌿 | 🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿 | 🌿 | 🌿🌿🌿 |
| 6		| [MGMT2](https://github.com/rosepheobieshea/SYS-265-Final-Project-hell-/wiki/MGMT2)   | Create an AD security group called linux-admins.  Members of this group should be able to sudo to root on one of your Linux systems (MGMT2) (this has some implied sub-requirements)  | 1 -  2 | ❌
| 🌿🌿🌿🌿 | 🌿🌿🌿 | 🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿 | 🌿 | 🌿🌿🌿 |
| 7		| [DOCKER](https://github.com/rosepheobieshea/SYS-265-Final-Project-hell-/wiki/DOCKER)| Install docker and a wiki/application of your choice on docker (NOT WORDPRESS!)  | 1 | ❌
| 🌿🌿🌿🌿 | 🌿🌿🌿 | 🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿 | 🌿 | 🌿🌿🌿 |
| 8		| [W1](https://github.com/rosepheobieshea/SYS-265-Final-Project-hell-/wiki/W1), [W2](https://github.com/rosepheobieshea/SYS-265-Final-Project-hell-/wiki/W2), [MGMT1](https://github.com/rosepheobieshea/SYS-265-Final-Project-hell-/wiki/MGMT1)  | Create a Domain Group Policy that allows W1 + W2 to remote desktop between one another  | 1 -  2  | ❌
| 🌿🌿🌿🌿 | 🌿🌿🌿 | 🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿 | 🌿 | 🌿🌿🌿 |
| 9		| [W1](https://github.com/rosepheobieshea/SYS-265-Final-Project-hell-/wiki/W1), [W2](https://github.com/rosepheobieshea/SYS-265-Final-Project-hell-/wiki/W2), [MGMT1](https://github.com/rosepheobieshea/SYS-265-Final-Project-hell-/wiki/MGMT1)  | Create a Domain Group Policy that applies corporate wallpaper to W1 + W2 + MGMT1  | 1 -  2 | ❌
| 🌿🌿🌿🌿 | 🌿🌿🌿 | 🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿 | 🌿 | 🌿🌿🌿 |
| 10		| [W1](https://github.com/rosepheobieshea/SYS-265-Final-Project-hell-/wiki/W1), [W2](https://github.com/rosepheobieshea/SYS-265-Final-Project-hell-/wiki/W2), [MGMT1](https://github.com/rosepheobieshea/SYS-265-Final-Project-hell-/wiki/MGMT1), [DFS1](https://github.com/rosepheobieshea/SYS-265-Final-Project-hell-/wiki/DFS1)  | Create a Domain group policy that moves W1 and W2 user profiles and home directories to a DFS share (DFS1)  | 1 -  2 | ❌
| 🌿🌿🌿🌿 | 🌿🌿🌿 | 🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿 | 🌿 | 🌿🌿🌿 |
| 11		| [MGMT2](https://github.com/rosepheobieshea/SYS-265-Final-Project-hell-/wiki/MGMT2)  | Use Ansible to install an apt-package  | 1 | ❌
| 🌿🌿🌿🌿 | 🌿🌿🌿 | 🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿 | 🌿 | 🌿🌿🌿 |
| 12		| [MGMT2](https://github.com/rosepheobieshea/SYS-265-Final-Project-hell-/wiki/MGMT2) | Use Ansible to install a yum package  | 1 | ❌
| 🌿🌿🌿🌿 | 🌿🌿🌿 | 🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿 | 🌿 | 🌿🌿🌿 |
| 13		| [MGMT2](https://github.com/rosepheobieshea/SYS-265-Final-Project-hell-/wiki/MGMT2) | Use Ansible to add a new Linux local user can be an SSH user or one with a password  | 1 | ❌
| 🌿🌿🌿🌿 | 🌿🌿🌿 | 🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿 | 🌿 | 🌿🌿🌿 |
| 14		| [MGMT2](https://github.com/rosepheobieshea/SYS-265-Final-Project-hell-/wiki/MGMT2), [W1](https://github.com/rosepheobieshea/SYS-265-Final-Project-hell-/wiki/W1)  | Use Ansible to add a new Windows domain user  | 1 -  2 | ❌
| 🌿🌿🌿🌿 | 🌿🌿🌿 | 🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿 | 🌿 | 🌿🌿🌿 |
