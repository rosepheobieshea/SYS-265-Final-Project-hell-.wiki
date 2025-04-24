## Configuration

| Hostname        | IP Address    | Component                 |  Operating System           
|-----------------|---------------|---------------------------|---------------------------|
| dfs2-fortgoblins | 10.0.5.52/24 | Dirstributed File Server 2| Windows Server 2016  


#### **Build Documentation**
* Initial Setup
  * Open `sconfig` 
    * Set IP address, default gateway, and DNS servers
    * Join domain and set hostname
  * Configure Server Role
    * On mgmt1, open server manager and add dfs2 server 
    * Click on newly added server and go to Add Roles and Features
    * Add DFS Replication role to server and make sure to include management tools

