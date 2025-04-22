## Configuration

| Hostname          | IP Address   | Component      |  Operating System           
|-------------------|--------------|----------------|-------------------|
| dhcp1-fortgoblins | 10.0.5.12/24 | DHCP Server 1  | Rocky Linux  


## Build Documentation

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




## Testing