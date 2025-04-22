## Configuration

| Hostname        | IP Address  | Component          | Operating System           
|-----------------|-------------|--------------------|---------------------------|
| dc2-fortgoblins | 10.0.5.6/24 | Domain Controller 2| Windows Server Core 2019  


## Build Documentation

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


Join the domain:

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

