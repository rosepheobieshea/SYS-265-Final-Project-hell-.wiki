**configuring remote desktop gpo for w01 and w02**
-------
### **setting up ou and gpo**
* made sure w01 and w02 were in an ou called “computers” using aduc
* opened group policy management from server manager > tools
* created a new gpo under the “computers” ou called “wks remote desktop”
* set security filtering to include the right users and computers
### **enabling rdp**
* edited the gpo
 * went to computer config > policies > admin templates > windows components > remote desktop services > remote desktop session host > connections
* enabled “allow users to connect remotely using remote desktop services”
### **setting who can log in with rdp**
* in the same gpo went to computer config > policies > windows settings > security settings > local policies > user rights assignment
*  enabled “allow log on through remote desktop services”
*  added domain users from fotnitegoblins.local
### **adding firewall rules for rdp**
* still in the same gpo went to computer config > policies > windows settings > security settings > windows defender firewall with advanced security > inbound rules
*  added 3 rules: allow icmpv4 ping, allow tcp 3389, allow udp 3389
*  set rules to allow connection if secure
*  limited access to w01 and w02 only
*  restricted to users in domain users group
### **adding users to local remote desktop group**
* went to computer config > policies > windows settings > security settings > restricted groups
*  added fortnitegoblins.local domain users to local remote desktop users group
### **testing rdp**
* logged into w01 as domain admin
*  opened remote desktop connection and connected to w02
*  connection worked

## **setting up wallpaper gpo**
-----
### **creating a network share**
* on mgmt01 opened server manager > file and storage services > shares
* right clicked > new share
* chose smb share quick
* picked dc01 as server
* named share “wallpaper-gpo01”
* left defaults and clicked create
* added wallpaper.jpg to the new share
### **organizing users and computers**
* used aduc to create ou called “fortnitegoblins gpo”
*  moved target users and workstations into it
### **creating the gpo**
* opened group policy management
*  right clicked the fortnitegoblins gpo ou > created new gpo and linked it
*  named it “wallpaper”
*  edited the gpo
### **configuring wallpaper setting**
* went to user config > policies > admin templates > desktop > desktop
*  opened “desktop wallpaper”
*  set to enabled
*  Set path to wherever wallpaper is stored
*  set style to center
*  applied and saved
### **testing**
* on mgmt01 ran gpupdate /force
*  logged out and back in
*  wallpaper applied
*  if not working tried restarting the machine

