#### **Objectives**
Milestone 01 exercises requirement 1 and most of requirement 5. \
GitHub repo must include:
* Wiki
* Issues
* Milestones
* Boards 
\
Build documentation for each system involved:
* fw
* w1 and w2
* m1 and m2
* dc1 and dc2
\
Build RVTM that is in progress for each system
* https://github.com/rosepheobieshea/SYS-265-Final-Project-hell-/wiki/Networking#rvtm-table
\
Build Network Diagram with relevant details and design via PlantText
* IPs, Hostnames, OS's, Services (some servers might have 2+ services, so include them as well)
* https://github.com/rosepheobieshea/SYS-265-Final-Project-hell-/wiki/Networking#rvtm-table
\
Quick Video proving:
* Routing works (system to system, system to internet)
* WKS1 and WKS2 are AD Domain joined
* ADDS is redundant
* Reference Network Diagram
* All Team Members present on their GitHub repo portions referencing their features listed above
***
#### **Build Documentation**
fw, w1, w2, and dc1 all have a snapshot after basic config but before domain creation \
m1 has a snapshot after ADDS and domain connectivity was confirmed

**Initial Configuration:** \
fw: 
* Added a new Network adapter 
  * Net adapter 1: Connected to the WAN 
    * 10.0.17.100 
    * upstream: 10.0.17.2 
  * Net adapter 2: Connected to the LAN 
    * 10.0.5.2 
![image](https://github.com/user-attachments/assets/ee146d70-da3d-433b-9aa6-ea11ccc98ab3) \
![image](https://github.com/user-attachments/assets/a250c5df-fd80-4e65-9291-dc132456fcda)

w1: 
* On the LAN 
* Hostname: w1-fortgoblins (fortnitegoblins was too long ☹️) 
  * File Explorer > This PC > Properties > Change Settings > To rename this PC… > w1-fortgoblins 
* Named local admin: fortgoblins-loc 
* Search: lusrmgr.msc > Users > New User 
  * User name: fortgoblins-loc 
  * Full name: Local FortGoblin Adm 
  * Password: [redacted] 
  * Member of: Administrators 
  * ![image](https://github.com/user-attachments/assets/699ae2ee-a468-44c7-8090-906e3f0eb1a6)
* Restarted PC 
* Logged in: fortgoblins-loc 
* IP Address: 10.0.5.101 
  * subnet: 255.255.255.0 
  * gateway: 10.0.5.2 
  * preferred DNS server: 10.0.5.5, secondary DNS server 10.0.5.6 
  * ![image](https://github.com/user-attachments/assets/0ecfa301-ca57-469f-b784-de658e0f7caa)

fw pfSense Config: 
* Accessed pfSense via https://10.0.5.2 on w1 
* hostname: fw-fortgoblins 
* domain: fortgoblins.local 
* DNS: 8.8.8.8, 1.1.1.1 
* Unchecked block private networks from entering WAN 
* New admin password: [redacted] (never expires) 
* ![image](https://github.com/user-attachments/assets/b420eb81-6bf0-40e6-9602-f33bed8925e5)
* ![image](https://github.com/user-attachments/assets/bf5883a2-9c48-4362-bdbb-882849a5b158)

w2: 
* On the LAN 
* Hostname: w2-fortgoblins 
  * File Explorer > This PC > Properties > Change Settings > To rename this PC… > w2-fortgoblins 
* Named local admin: fortgoblins-loc 
  * Search: lusrmgr.msc > Users > New User 
    * User name: fortgoblins-loc 
    * Full name: forgoblins local admin (sorry for inconsistency) 
    * Password: [redacted] (never expires) 
    * Member of: Administrators 
* Restarted PC 
* Logged in: fortgoblins-loc 
* IP Address: 10.0.5.102 
  * subnet: 255.255.255.0 
  * gateway: 10.0.5.2 
  * preferred DNS server: 10.0.5.5, secondary DNS server 10.0.5.6 
  * ![image](https://github.com/user-attachments/assets/a5891604-d8a8-4928-927b-08d109aa1632)

**AD DS Services:** <br></br>
dc1: 
* On the LAN 
* Local administrator pw:  [redacted] 
* sconfig 
  * Change network configuration: 8) network settings > 1) select available network adapters > 1) set adapter network address > set IP, netmask, default gateway. Select 2) Set DNS servers to add DNS 
    * Network Settings 
      * IP:  10.0.5.5 
        * Netmask: 255.255.255.0 
        * Gateway: 10.0.5.2 
        * Preferred DNS: 10.0.5.2 
        * Computer Name:  dc1-fortgoblins 
        * Manual Windows Update 
        * ![image](https://github.com/user-attachments/assets/b30e8a82-7c0c-4938-9f8e-95b480ffd7fa)
* Enter powershell 
```
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
Install-ADDSForest -DomainName fortgoblins.local
```

dc2: 
* On the LAN 
* Local administrator pw:  [redacted] 
* sconfig 
  * Change network configuration: 8) network settings > 1) select available network adapters > 1) set adapter network address > set IP, netmask, default gateway. Select 2) Set DNS servers to add DNS 
Network Settings 
    * IP:  10.0.5.6 
      * Netmask: 255.255.255.0 
      * Gateway: 10.0.5.2 
      * Preferred DNS: 10.0.5.5 
      * Computer Name:  dc2-fortgoblins 
      * Manual Windows Update 
      * ![image](https://github.com/user-attachments/assets/5a7cb94b-25b6-4b52-a5e6-764fefbcde76)

m1: 
* Hostname: m1-fortgoblins 
* On the LAN 
* Administrator pw: [redacted] 
* Network Settings: 
  * IP: 10.0.5.10 
  * Netmask: 255.255.255.0 
  * Gateway: 10.0.5.2 
  * DNS: 10.0.5.5, secondary DNS 10.0.5.6 
  * ![image](https://github.com/user-attachments/assets/421464eb-976b-4c9a-8761-42a5a2aa2bcd)
* Join to fortgoblins.local domain 
  * Control Panel > System & Security > System > Change settings under Computer name, domain, and workgroup settings
Change domain > fortgoblins.local
  * Type in FORTGOBLINS\Administrator credentials
  * Restart computer
* Add Servers: 
  * Search by DNS: 10.0.5.5 and 10.0.5.6 
  * Let that shit refresh 
* Manage as: 
  * User: FORTGOBLINS\Administrator 
  * Pass: [redacted] 
* Install management tools: DNS server tools and AD DS tools 
  * ![image](https://github.com/user-attachments/assets/f888cb7d-29ac-4226-b5db-635518797997)
* Create admin account in domain. sign out and back in. 

dc2 round 2 
* Join the domain 
```
Add-Computer -DomainName "fortgoblins.local"
```
* Authenticate with new domain admin account 
* Restart 
* On m1 go to Add Roles and Features> Select dc2> Install AD DS Services 
  * In deployment configuration select the following options: 
    * Check Add a domain to an existing domain (fortgoblins.local) 
    * Check DNS server and Global Catalog. Assign a DSRM password 
    * Ignore DNS warning 
    * Replicate from dc1-fortgoblins.fortgoblins.local 
    * Run prerequisite check and install 

* w1 and w2 on the domain! 
  * change DNS via ethernet adapter settings to 10.0.5.5 (dc1), alternative dns 10.0.5.6 (dc2! we are so good and redundant) \
  * File Explorer > This PC > Properties > Change domain settings > Enter FORTGOBLINS\Administrator creds
  * Welcome to the domain :) 
* Restart computer 

**DNS Configuration:** 
Created forward and reverse lookup zones via DNS Manager on mgmt1 for: \
* DC1 (10.0.5.5) 
* DC2 (10.0.5.6) 
* FW (10.0.5.2) 
* MGMT (10.0.5.10) 
  * Accidentally renamed it and it messed up a lot of things so we changed it back. We are unable to ping w1 and w2 but were able to ping everything else 
* W1 (10.0.5.101) 
* W2 (10.0.5.102) 
* ![image](https://github.com/user-attachments/assets/9550fe1e-b514-49ae-806f-7d47d36811f1)
\
** !! FOR WINDOWS MACHINES TO BE ABLE TO PING!!
* Enable these settings on inbound and outbound rules on the Windows Firewall (with admin perms)
* ![image](https://github.com/user-attachments/assets/ffc68a58-b84f-4b01-bc36-4f2cf6edb016)
