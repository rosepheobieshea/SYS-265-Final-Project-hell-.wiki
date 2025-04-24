## Configuration

| Hostname        | IP Address    | Component                 |  Operating System           
|-----------------|---------------|---------------------------|---------------------------|
| dfs1-fortgoblins | 10.0.5.51/24 | Dirstributed File Server 1| Windows Server 2016  

#### **Build Documentation**
* Initial Setup
  * Open `sconfig` 
    * Set IP address, default gateway, and DNS servers
    * Join domain and set hostname
  * Configure Server Role
    * On mgmt1, open server manager and add dfs1 server 
    * Click on newly added server and go to Add Roles and Features
    * Add DFS Namespcae role to server and make sure to include management tools
  * Install Management Tools
    * On mgmt1 add the DFS management tools by going to Add Roles and Features>Features>Remote server admin tools>Role administration tools>File service tools>DFS management tools.

