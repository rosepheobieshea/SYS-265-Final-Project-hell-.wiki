### Task Description:

Use Ansible to add a new Linux local user. Can be an SSH user or one with a password

🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿


### Test:

1. View inventory.txt and tasks.yml to display the machines affected and the tasks to be deployed
    * inventory.txt should show 3 hosts under [rocky]: util, dhcp1, and dhcp2 as well as 1 host under [ubuntu]: m2, both of which are called in this task
2. Re-run tasks.yml to show success messages for "Add local user to all Linux hosts"
    * `ansible playbook -i inventory.txt roles/tasks.yml --ask-pass`
3. Password login to new user (loc-fort-user) from m2
4. SSH login to new user (loc-fort-user) from m2
    * `ssh -i ~/.ssh/id_rsa loc-fort-user@m2-fortgoblins`
5. Password login to new user (loc-fort-user) from util to check under a different OS
6. Check to see if user exists under /etc/passwd on dhcp1 and dhcp2 for verification

🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿


### Video: 🎥