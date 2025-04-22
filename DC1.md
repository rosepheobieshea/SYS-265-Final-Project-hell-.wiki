## Configuration

| Hostname        | IP Address  | Component          | Operating System           
|-----------------|-------------|--------------------|---------------------------
| dc1-fortgoblins | 10.0.5.5/24 | Domain Controller 1| Windows Server Core 2019  

***

## Build Documentation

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

