### Task Description:

Use Ansible to install an apt-package

🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿

### Test:
1. View inventory.txt and tasks.yml to display the machines affected and the tasks to be deployed
    * inventory.txt should show localhost as the receiving machine
2. Re-run tasks.yml to show success messages for task "Install apt package on Ubuntu host"
    * `ansible playbook -i inventory.txt roles/tasks.yml --ask-pass`
3. On m2 (Ubuntu host), run htop -h to test if the install was successful.
    * if successful, should return the htop help page

🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿

### Video: 🎥