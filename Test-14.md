### Task Description:

Use Ansible to add a new Windows domain user

🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿


### Test:

1. View inventory.txt and tasks.yml to display the machines affected and the tasks to be deployed
    * inventory.txt should show 2 hosts under [windows]: dc1 and dc2
2. Re-run tasks.yml to show success messages for "Add windows domain user via domain controller"
    * `ansible playbook -i inventory.txt roles/tasks.yml --ask-pass`
3. Via Server Manager on m1, check AD Users and Computers for dc1 > Users > look for "domain-fort-user"
4. Via Server Manager on m1, check AD Users and Computers for dc2 > Users > look for "domain-fort-user"
5. On w1 (or any Windows computer), log in using "domain-fort-user" credentials


🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿


### Video: 🎥

