#### **Configuration**


| Hostname           | IP Address   | Component    |  Operating System           
|--------------------|--------------|--------------|-------------------|
| docker-fortgoblins | 10.0.5.50/24 | Docker Host  | Ubuntu Linux  


#### **Build Documentation**
* **Prerequisites**
  * Ensure you have a named user account with sudo privileges
  * Install Docker and Docker Compose
```
#Install Docker GPG Key:
sudo apt update
sudo apt install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources:
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt update

#Install Docker and Plugins
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```
  Test the install:
```
sudo docker run hello-world
```
  If succesful, output should look like this:
![image](https://github.com/user-attachments/assets/692954f5-1fd4-44d5-9550-7aec22a0e6b6)

  * Enable the firewall and check status
```
sudo ufw enable
sudo ufw status
```
  * Allow port 80 though firewall
```
sudo ufw allow 80
```

* **Setting up Grav CMS**
  * Create directory for docker project in home directory \
  `mkdir docker`
  * In the docker directory, create a file called docker-compose.yml \
  `vi docker-compose.yml`
  * Copy the following configuration into the file and save.
```
services:
  grav:
    image: lscr.io/linuxserver/grav:latest
    container_name: grav
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Etc/UTC
    volumes:
      - /home/champuser/docker:/config
    ports:
      - 80:80
    restart: unless-stopped
```
  Note: Make sure your PUID and GUID match that of the sudo user you have previously created \
  Note: Make sure that you replace `/home/champuser/docker` with the path to your own docker directory
  * Start Grav with: \
`sudo docker compose up -d`
  * In a web browser enter the IP address of the server that Grav is hosted on. You should end up on a page that looks like this:
![Screenshot from 2025-04-22 17-25-59](https://github.com/user-attachments/assets/c8336837-fa50-4c5a-b503-4c7be9280c43)
  * Enter the appropriate values for your admin account and click create user. In this case the values are as follows:
```
Uname: grav-fortgoblins
Email: rose.davis@mymail.champlain.edu
Pw: W3ar3f0rtnit3!
Fname: Rose Davis
Title: Admin
```
  * From here you should be able to create new pages and publish them to the website.




#### **Testing**

1. Log onto one of the Windows workstations (W1 or W2)

2. Open browser

3. Browse to the site

     > http://10.0.5.50


