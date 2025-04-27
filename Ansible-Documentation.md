[File Folder](https://github.com/rosepheobieshea/SYS-265-Final-Project-hell-/tree/main/ansible)

#### Setup: m2
* Milestone02 included setting up m2 as an ansible controller. The deployer account exists and an SSH key was shared with dhcp1 and dhcp2.
* In order to get all of the requirements, m2, util, dc1, and dc2 needed to also be able to recieve ansible tasks.
* [inventory.txt](https://github.com/rosepheobieshea/SYS-265-Final-Project-hell-/blob/main/inventory.txt) was updated to include Ubuntu (m2/localhost, for apt-package), Rocky (util/dhcp2/dhcp2, for yum package), and windows (dc1/dc2, for new Windows domain user).

#### Git on m2!
* `sudo apt-get install git`
* `git –version`
* `git clone https://github.com/rosepheobieshea/SYS-265-Final-Project-hell-`
* `git config user.email rune.seregina@mymail.champlain.edu`
* `git config user.name rune`
* `sudo apt install gh`
* `gh auth login`
  * use personal access token
* now can git push!
* I will use this to transfer [tasks.yml](https://github.com/rosepheobieshea/SYS-265-Final-Project-hell-/blob/main/tasks.yml), [inventory.txt](https://github.com/rosepheobieshea/SYS-265-Final-Project-hell-/blob/main/inventory.txt), and my [RSA public key](https://github.com/rosepheobieshea/SYS-265-Final-Project-hell-/blob/main/id_rsa.pub) to GitHub

#### Setup: util
* Already networked and domain joined
* needs deployer account and SSH keys
  * `sudo adduser deployer`
  * `sudo passwd deployer`
  * `sudo usermod -aG wheel deployer`
* on m2
  * `eval $(ssh-agent)`
  * `ssh-add -t 14400`
  * `ssh-copy-id deployer@util-fortgoblins`
* harden ssh on util
  * `sudo nano /etc/ssh/sshd_config`
  * disable PasswordAuthentication → no
  * `AllowUsers deployer`
  * `sudo systemctl restart sshd`
  * ![image](https://github.com/user-attachments/assets/686b9cb1-2cf8-49a3-8b24-1d2f37a20679)
#### Setup: dc1 and dc2
* `Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0`
* `Start-Service sshd`
* `Set-Service -Name sshd -StartupType 'Automatic'`
* `Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true`
* `New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force`
* `ssh rose.davis-adm@fortgoblins.local@m2-fortgoblins`
* ![image](https://github.com/user-attachments/assets/364e1c60-5692-47c6-81a8-679c64505986)
* I will be using rose.davis-adm instead of deployer on my Windows machines, so I specify this in my config and use the `--ask-pass` flag when connecting to these machines. 
  * ![image](https://github.com/user-attachments/assets/4626035d-963f-4bff-8077-8dd085625031)
### Some Initial Testing
* Linux pings
  * ![image](https://github.com/user-attachments/assets/3cd869af-8d2d-4e65-ac16-03d094f1f328)
  * had to figure out how to avoid SSHing to my own machine by using localhost
  * ![image](https://github.com/user-attachments/assets/beba0f74-3e6e-4a27-ab2c-856a0161f94a)
* Windows pings
 * ![image](https://github.com/user-attachments/assets/abb86f10-0953-46c7-813c-43fabab390dc)
### Running the playbook (tasks.yml)
* [tasks.yml](https://github.com/rosepheobieshea/SYS-265-Final-Project-hell-/blob/main/tasks.yml)
* Ran it twice because I forgot to specify the `--ask-pass` flag necessary for Windows to work
  * ![image](https://github.com/user-attachments/assets/bd945178-5244-4d01-8e60-40570c1daf2f)
* Req 1: Use Ansible to install an apt-package.
  * ![image](https://github.com/user-attachments/assets/1102a7bb-d5a3-4ae8-adec-4d3108b4bd30)
  * Installed htop on Ubuntu (m2/localhost)
  * Verification:
    * ![image](https://github.com/user-attachments/assets/bee3c978-7411-4391-a779-81773061515e)
* Req 2: Use Ansible to install a yum package.
  * ![image](https://github.com/user-attachments/assets/bc79b8f4-26f5-4661-bf79-18f17b0dce7b)
  * Installed vim on util, dhcp1, and dhcp2
  * Verification:
    * dhcp1:
      * ![image](https://github.com/user-attachments/assets/1cd81f0e-a4d7-400a-b34d-2266f5608172)
    * dhcp2: 
      * ![image](https://github.com/user-attachments/assets/a6a8641a-6e4d-4ba5-a31c-18de5e250a27)
    * util
      * ![image](https://github.com/user-attachments/assets/2ae72ff7-4374-46d4-819f-3d8fca9643e5)
* Req 3: Use Ansible to add a new Linux local user can be an SSH user or one with a password.
  * ![image](https://github.com/user-attachments/assets/a380fe60-0b73-48d6-b1f0-005f356c371b)
  * On dhcp1, dhcp2, util, and localhost
  * Verification:
    * Password Login via m2:
      * ![image](https://github.com/user-attachments/assets/70de2d04-fa7a-4db2-9043-8a27c65ce553)
    * SSH Login via m2:
      * ![image](https://github.com/user-attachments/assets/544dcd13-4936-47cb-965b-847dbffd0aa1)
    * Viewed the /etc/passwd file to see that the user exists on dhcp1, dhcp2, and util
      * ![image](https://github.com/user-attachments/assets/768d01c6-1937-4d43-894e-023af463f067)
      * ![image](https://github.com/user-attachments/assets/55f4f20c-731c-44f1-843b-20090ce081f8)
      * ![image](https://github.com/user-attachments/assets/244d6b3f-e457-4cac-93bc-0aa3df96a436)
* Everything on Linux was successful :)
  * ![image](https://github.com/user-attachments/assets/ce79f977-414c-4dca-92f0-8ed18350d4fb)
* Req 4: Use Ansible to add a new Windows domain user
  * ![image](https://github.com/user-attachments/assets/ef43a095-05ac-4a7d-a943-d8c167f16bdb)
  * Creates a new domain user on both Domain Controllers (ADDS controllers, dc1 and dc2)
  * Verification
    * DC1 Active Directory Users and Computers
      * ![image](https://github.com/user-attachments/assets/0f69c9e0-6b8a-4396-b2df-c90f96ed935a)
    * DC2 Active Directory Users and Computers
      * ![image](https://github.com/user-attachments/assets/041c7a61-7198-4110-8718-a82fe84e7020)
* Req 5: Util will be a system that you can provision with a new application via MGMT2 and Ansible.  It can also be used to assist in meeting other requirements.  Deploy an application that has not been covered in class to util, using an Ansible playbook.
  * ![image](https://github.com/user-attachments/assets/b0ddcb4c-ba15-41b9-920c-4a9a86e4bc02)
  * Installs cowsay on util
  * Verifies within the playbook, but here's another example!
    * ![image](https://github.com/user-attachments/assets/7d17f151-8108-4aab-b22e-6d6a8362bfd5)
  * [cowsay playbook](https://github.com/rosepheobieshea/SYS-265-Final-Project-hell-/blob/main/cowsay.yml)