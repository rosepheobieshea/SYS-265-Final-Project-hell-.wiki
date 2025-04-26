### Task Description:

Util will be a system that you can provision with a new application via MGMT2 and Ansible. It can also be used to assist in meeting other requirements. Deploy an application that has not been covered in class to util, using an Ansible playbook

🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿


### Test:

1. View inventory.txt and cowsay.yml to display the machines affected and the tasks to be deployed
    * inventory.txt should include util-fortgoblins as a host under rocky, but we call it by hostname since we are only deploying on the one machine
2. Re-run cowsay.yml to show success messages for all tasks. There is a "test cowsay" task so make sure there is a green output!
    * `ansible playbook -i inventory.txt roles/cowsay.yml`
3. SSH from m2 to util, run `cowsay "hello!"` to double check

🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿🌿

### Video: 🎥