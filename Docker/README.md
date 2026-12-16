# Docker Compose Lab Documentation
## Introduction
The purpose of this page is to document my steps taken in the process of creating, testing, backing up, and recovering a functional container inside a Proxmox VM that can only be accessed through SSH.

### Pre-docker Snapshot
Before anything, take a snapshot of your VM that has no changes for docker installation yet. This is to be able to recover from the start. Just in case.
All of this will be done inside the VM using SSH connection from my main machine rather than the VM’s own console.

## 1. Install Docker Engine (Ubuntu)
### Preparation
- Run `sudo apt update && sudo apt install -y ca-certificates curl` to refresh system’s package list then install the `ca-certificates` and `curl` packages

- `sudo install -m 0755 -d /etc/apt/keyrings` will create a folder for the keyrings that are repository security keys for docker

- `sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc` downloads official GPG key from Docker.com into the new keyrings folder
- `echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo $VERSION_CODENAME) stable" | sudo tee /etc/apt/sources.list.d/docker.list` Ubuntu's Docker repository added into apt to allow updating and installation

### Installation
- `sudo apt update` to update package list
- `sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin` to install the docker packages

## 2. Post-Install Checks

- `sudo systemctl enable --now docker` Starts Docker, and also makes it so it will now start on boot.
- `systemctl is-enabled docker` to check with certainty. Should print enabled

- `sudo docker run --rm hello-world` attempt to see if its functioning

- `docker compose version` to check current version

I recommend taking a proxmox snapshot at this point

## 3. Adding application to docker (Uptime Kuma)
Originally attempted to install Example Voting App, but it constantly failed health checks, so I pivoted to Uptime Kuma.

Uptime Kuma is a tool for monitoring multiple different services’ uptime at once, and it is capable of sending you warnings when it detects a server is down. It can be very useful to monitor your own active website’s uptime and receive notifications in case of problems.

### Getting compose.yml image
- `mkdir uptime-kuma` to create the directory that will be holding the image, data, backups, and backup script
- change into the directory with `cd uptime-kuma`
All that you need at the start is the `compose.yml file`. There are two methods that you can use to get it. Either:
1. copy the file’s contents from Github and recreate them with nano or another editor
2. Download the file directly from github (what I did)
    - `curl -o compose.yaml https://raw.githubusercontent.com/louislam/uptime-kuma/master/compose.yaml` to directly copy the github repo’s `compose.yml` file into the directory
    - `nano compose.yml` to double-check its contents

<img width="463" height="259" alt="Screenshot 2026-12-15 043353" src="https://github.com/user-attachments/assets/ab120b4a-2ff9-4df8-8c67-d50e03ae599e" />

### Starting Uptime Kuma container
- `sudo docker compose up -d` to start (in detached mode to not keep viewing logs)
- Check active containers and state with `sudo docker compose ps` 
<img width="1525" height="91" alt="Screenshot 2026-12-16 071320" src="https://github.com/user-attachments/assets/0ef8f116-4599-464d-a325-9752ea08f0c1" />



- Once creation and initialization is done, if everything is correctly working with no health check failures, in your browser go to `http://VM_IP_HERE:3001` to see your running Uptime Kuma site

<img width="766" height="494" alt="Screenshot 2026-12-15 044150" src="https://github.com/user-attachments/assets/7bbe7a2d-f434-4ee9-97f4-3cf1120541ce" />


- Choosing to use SQLite database for simplicity 

<img width="1126" height="700" alt="Screenshot 2026-12-15 044807" src="https://github.com/user-attachments/assets/08cf5fcc-4baa-40ad-8e06-3fcd9707badf" />


- Added a new monitor to the Uptime Kuma site: youtube.com

<img width="2000" height="800" alt="Screenshot 2026-12-15 045100" src="https://github.com/user-attachments/assets/c2bd70fe-c5c1-412a-8359-a0c99db86d29" />

### Reboot survival check
- Now, to check for ability to survive a reboot: `sudo reboot`

If the site came back automatically after reboot was complete then it successfully survives reboot.
- Doublecheck container state with `sudo docker compose ps`

## 4. Securing VM using SSH
### Setting up SSH
**If done improperly, there is a risk you might accidentally lock yourself out of the VM, so do these steps carefully.**

Inside your own computer (or the computer you'll be using to access the VM):
- `ssh-keygen  -t ed25519` to generate a key pair on your computer. Using a passphrase is optional.
- `ssh-copy-id VM_USER_ID_HERE@VM_IP_HERE` to copy that key into vm
- On a second terminal on your computer, try `ssh VM_USER_ID_HERE@VM_IP_HERE` to try and log in. If the keys have been properly copied, you should have been able to log into the VM without using its password (or using the key passphrase if you added one)

 ***REMINDER: IF YOU DISABLE PASSWORD AUTHENTICATION BEFORE ENSURING YOUR SSH WORKS, YOU MAY LOSE ACCESS TO YOUR VM*** 
- Editing `/etc/ssh/sshd_config` to disable password authentication
    - You can try to change `sshd_config` with `sudo nano /etc/ssh/sshd_config` to find and uncomment `PasswordAuthentication yes` within the file and change it to `PasswordAuthentication no`, but it is overridden by the .conf file in `/etc/ssh/sshd_config.d`
 
      <img width="576" height="61" alt="Screenshot 2026-12-16 071927" src="https://github.com/user-attachments/assets/bcfbc925-1a53-4bdb-b14b-e070e3186b79" />

    - `sudo nano /etc/ssh/sshd_config.d/50-cloud-init.conf` (Change `PasswordAuthentication yes` to `PasswordAuthentication no`)
  
      <img width="555" height="61" alt="Screenshot 2026-12-16 071801" src="https://github.com/user-attachments/assets/43f5f790-7c3e-4f28-9cc7-2792a6a91969" />

    - `sudo systemctl reload ssh` to reload ssh, applying config file changes
  
NOTE: 
- SSH is the service for initiating connections. 
- SSHD is the service for listening and accepting SSH connections.

From this point onwards, all your work should be done from your own computer through SSH into the VM

### Test SSH by simulating not having key
- `ssh -o PubkeyAuthentication=no  VM_USER_ID_HERE@VM_IP_HERE` will attempt to connect to the VM without using the keys
- You should be denied access without the key and received the output `Permission denied (publickey)`
  
### Setup firewall using ufw
**Similarly to ssh setup where you remove password authentication, you need to be careful when adding ufw firewall rules as failing to allow ssh connections with port 22 will lock you out.**
- Check current ufw rules with `sudo ufw status`
OUTPUT SHOULD BE:
```
Status: inactive
```

- Set rules to allow SSH connection (SSH uses port 22) with `sudo ufw allow 22/tcp`
- Set rules to allow Uptime Kuma (Kuma uses port 3001) with `sudo ufw allow 3001/tcp`

- ONLY after setting these rules, enable ufw with `sudo ufw enable`
- Check current ufw rules with `sudo ufw status`

OUTPUT SHOULD BE:
```
Status: active

To                         Action      From
--                         ------      ----
22/tcp                     ALLOW       Anywhere
3001/tcp                   ALLOW       Anywhere
22/tcp (v6)                ALLOW       Anywhere (v6)
3001/tcp (v6)              ALLOW       Anywhere (v6)
```

### Setting up automatic security updates
- `sudo apt install -y unattended-upgrades` to install package
- `sudo dpkg-reconfigure unnatended-packages` to set the package settings
- Allow it to automatically download and install stable upgrades

By default, upgrades are attempted daily, but the days interval can be changed in the settings of `/etc/apt/apt.conf.d/20auto-upgrades` by increasing the number values from 1 to higher. Setting it a 0 will disable the described feature.
- `APT::Periodic::Update-Package-Lists "1";` (equivalent of running apt update)
- `APT::Periodic::Unattended-Upgrade "1";` (equivalent of running upgrade)
<img width="506" height="69" alt="Screenshot 2026-12-16 071539" src="https://github.com/user-attachments/assets/762445d8-289f-4a7f-b9dc-f32c2b484d61" />


## 5. Creating backups
The data of the containers is what needs to be backed up, and only the 7 most recent backups are to be kept per project specifications.

### backup.sh script
- `echo > backup.sh` to create an empty executable script inside the the `/uptime-kuma` directory
- `nano backup.sh` to edit the backup script

INSIDE THE SCRIPT:
```
#!/bin/bash

set -e ## script will stop if a commands returns an error during execution, preventing faulty backup process

## Local variables
backup_path="$HOME/uptime-kuma/backups" ## Where backups are stored
mkdir -p "$backup_path" ## autocreates a directory for the backups if it doesn't exist
timestamp=$(date +"%Y-%m-%d_%H-%M-%S") ## When backup was made
data_path="$HOME/uptime-kuma/data" ## Where container data is stored

## Containers must be turned off before tar to avoid files changing during archiving
sudo docker compose  -f "$HOME/uptime-kuma/compose.yaml" down ## stops container
sudo tar -czf "$backup_path/uptime-kuma-${timestamp}.tar.gz" -C "$data_path" ./ ## create, gzip compress, filename, target directory to archive from and directory that has target
sudo docker compose -f "$HOME/uptime-kuma/compose.yaml" up -d ## starts container again

## Only keeps 7 newest archives, deletes the rest
ls -1t "$backup_path"/uptime-kuma-*.tar.gz | tail +8 | xargs -r rm -f
```

- Make script executable with `chmod +x backup.sh`

### Testing script
It is highly recommended to take a snapshot at this point.
- Run backup script with `./backup.sh` at least 8 times to make sure archiving and older file deletion works properly. If after the 8th attempt the first archive is deleted, then everything is working.
  
<img width="731" height="170" alt="Screenshot 2026-12-16 082844" src="https://github.com/user-attachments/assets/1bd68973-fdf3-4541-b28c-dbadd6b91a34" />

## 6. Backup and Restore Drill
To get extra  data for Uptime Kuma that will easily let me test if the backup works, I added new tracked websites
<img width="2000" height="800" alt="Screenshot 2026-12-16 065256" src="https://github.com/user-attachments/assets/876c03b7-bd8d-4ced-b19a-c8981c2b6f16" />

**At this point, make a proxmox VM backup as well**
The purpose of the backup is to not lose all your data in case the container fails
 
- Running `./backup.sh` again to have a backup including the new tracked websites
- `nano compose.yaml` in the `/uptime-kuma` directory and check what volume is specified by the image
    - `./data:/app/data` in my case, meaning the volume is attached to the `data` directory inside the same directory as the `compose.yaml`, which is `/uptime-kuma/data`
        - (This particular implementation uses a bind type volume, which can be corroborated using `sudo docker inspect CONTAINER_NAME`. This means my data is attached directly to the `/data` directory in the `/uptime-kuma` directory.
- `sudo docker compose down` to stop the container before deleting data
- `sudo rm -r data` to delete all of the data
- `sudo docker compose up -d` to start the container again, now with all of the held data removed
The `/data` directory should have been recreated by the container now. Back in the Uptime Kuma site, your information should be gone as if you’d just started.

- `sudo docker compose down` to turn docker off again and prevent issues with the extraction back into data
- `sudo tar -xzf backups/uptime-kuma-2026-12-16_12-55-05.tar.gz -C data` to extract the latest back up files into data
- `sudo docker compose up -d` to boot container back on

Uptime Kuma's data should be successfully restored to the point of the previous backup now.
<br>
<img width="2540" height="600" alt="Screenshot 2026-12-16 070657" src="https://github.com/user-attachments/assets/f20df4f8-69a9-4264-83ff-0402e784dd6a" />
<br>
<br>
Final easier to see confirmation screenshots:
<br>
<img width="2000" height="400" alt="Screenshot 2026-12-16 071132" src="https://github.com/user-attachments/assets/f819207e-f78f-41c5-9b8e-1047ca06c1ce" />
<img width="2000" height="400" alt="Screenshot 2026-12-16 071151" src="https://github.com/user-attachments/assets/82cd5b85-6618-44b5-8d90-6163707a3911" />
<img width="800" height="400" alt="Screenshot 2026-12-16 083608" src="https://github.com/user-attachments/assets/ba395504-4eb0-406c-90f1-d8fc0c91d9bb" />
<br>
### Sources:
[Uptime Kuma's GitHub Repo](https://github.com/louislam/uptime-kuma)

Information on the `unnatended-upgrades` package: [Ubuntu - automatic updates](https://ubuntu.com/server/docs/how-to/software/automatic-updates/)



Helpful for docker volumes and data storage information: <br>
[Geeks For Geeks - Backing up a docker container](https://www.geeksforgeeks.org/devops/backing-up-a-docker-container/) <br>
[Official Docker site - Volumes](https://docs.docker.com/engine/storage/volumes/) 



Backup script help: <br>
[Stack Overflow LS entry deletion](https://stackoverflow.com/questions/34902992/how-to-use-ls-command-output-in-rm-for-a-particular-directory) - Deleting old archives <br>
[Geeks for Geeks - Tar](https://www.geeksforgeeks.org/linux-unix/tar-command-linux-examples/) - Tar help <br>
[Geeks for Geeks Linux - Timestamp](https://www.geeksforgeeks.org/linux-unix/create-timestamp-variable-in-bash-script/) - Timestamp


