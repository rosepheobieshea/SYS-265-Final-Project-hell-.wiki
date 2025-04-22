## Configuration

| Hostname       | IP Address          | Component    |  Operating System           
|----------------|---------------------|--------------|-------------------|
| fw-fortgoblins | WAN: 10.0.17.100/24 | Firewall     | FreeBSD  
|----------------| LAN: 10.0.5.2/24    |--------------|-------------------|

## Build Documentation

* Added a new Network adapter 
  * Net adapter 1: Connected to the WAN 
    * 10.0.17.100 
    * upstream: 10.0.17.2 
  * Net adapter 2: Connected to the LAN 
    * 10.0.5.2 
![image](https://github.com/user-attachments/assets/ee146d70-da3d-433b-9aa6-ea11ccc98ab3) \
![image](https://github.com/user-attachments/assets/a250c5df-fd80-4e65-9291-dc132456fcda)


pfSense Config: 
* Accessed pfSense via https://10.0.5.2 on w1 
* hostname: fw-fortgoblins 
* domain: fortgoblins.local 
* DNS: 8.8.8.8, 1.1.1.1 
* Unchecked block private networks from entering WAN 
* New admin password: [redacted] (never expires) 
* ![image](https://github.com/user-attachments/assets/b420eb81-6bf0-40e6-9602-f33bed8925e5)
* ![image](https://github.com/user-attachments/assets/bf5883a2-9c48-4362-bdbb-882849a5b158)



## Testing

