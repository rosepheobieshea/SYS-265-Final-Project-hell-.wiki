### Task Description:

Use Ansible to install a yum package

🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿

### Test:

1. View inventory.txt and tasks.yml to display the machines affected and the tasks to be deployed
    * inventory.txt should show 3 hosts under [rocky]: util, dhcp1, and dhcp2
2. Re-run tasks.yml to show success messages for "Install yum package on Rocky/CentOS hosts"
    * `ansible playbook -i inventory.txt roles/tasks.yml --ask-pass`
3. SSH from m2 to util, dhcp1, and dhcp2 run `vim -h` to check if install deployed correctly
    * if successful, should return the vim help page

🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿

### Video: 🎥