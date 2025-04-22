## Configuration

| Hostname       | IP Address   | Component            |  Operating System           
|----------------|--------------|----------------------|-------------------|
| m1-fortgoblins | 10.0.5.10/24 | Management Server 1  | Windows OS  

## Build Documentation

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



## Testing 