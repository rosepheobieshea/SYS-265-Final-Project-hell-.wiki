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

### Some Initial Testing
* Linux pings
  * ![image](https://github.com/user-attachments/assets/3cd869af-8d2d-4e65-ac16-03d094f1f328)
  * had to figure out how to avoid SSHing to my own machine by using localhost
  * ![image](https://github.com/user-attachments/assets/beba0f74-3e6e-4a27-ab2c-856a0161f94a)
* Windows pings
 * ![image](https://github.com/user-attachments/assets/abb86f10-0953-46c7-813c-43fabab390dc)
