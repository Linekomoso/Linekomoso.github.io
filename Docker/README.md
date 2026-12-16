# Docker Compose Lab Documentation

### Pre-docker Snapshot
Before anything, take a snapshot of your VM that has no changes for docker installation yet. This is to be able to recover from the start. Just in case.
All of this will be done inside the VM using SSH connection from my main machine rather than the VM’s own console.

## 1. Install Docker Engine (Ubuntu)
### Preparation
- Run  sudo apt update && sudo apt install -y ca-certificates curl` to refresh system’s package list then install the ca-certificates and curl packages

- `sudo install -m 0755 -d /etc/apt/keyrings` will create a folder for the keyrings

- `sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc`
- `echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo $VERSION_CODENAME) stable" | sudo tee /etc/apt/sources.list.d/docker.list`

- `sudo apt update`
### Installation
- `sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin`

## 2. Post-Install Checks

- `sudo systemctl enable --now docker` Starts Docker, and also makes it so it will now start on boot.
- `systemctl is-enabled docker` to check with certainty. Should print enabled

- `sudo docker run --rm hello-world` attempt to see if its functioning

- `docker compose version` to check current version

I recommend taking a proxmox snapshot at this point

## 3. Adding application to docker (Uptime Kuma)
Originally attempted to install Example Voting App, but it constantly failed health checks, so I pivoted to Uptime Kuma.

Uptime Kuma is a tool for monitoring multiple different services’ uptime at once, and it is capable of sending you warnings when it detects a server is down. It can be very useful to monitor your own active website’s uptime and receive notifications in case of problems.

- `mkdir uptime-kuma` to create the directory that will be holding the image, data, backups, and backup script
- change into the directory with `cd uptime-kuma`
All that you need at the start is the compose.yml file. There are two methods that you can use to get it. Either:
1. copy the file’s contents from Github and recreate them with nano or another editor
2. Download the file directly from github (what I did)
- curl -o compose.yaml https://raw.githubusercontent.com/louislam/uptime-kuma/master/compose.yaml to directly copy the github repo’s compose.yml file into the directory
nano compose.yml to double-check its contents

sudo docker compose up -d to start (in detached mode)
Check active containers and state with sudo docker compose ps 

Once creation and initialization is done, if everything is correctly working with no health check failures, check in your browser http://VM_IP_HERE:3001 to see running site

Added a new monitor to the Uptime Kuma site: youtube.com

Now, to check for ability to survive a reboot: sudo reboot
Site came back automatically after reboot was complete -> SURVIVES REBOOT
Check within terminal sudo docker compose ps

4. Securing VM using SSH
If done improperly, there is a risk you might accidentally lock yourself out of the VM

ssh-keygen  -t ed25519 to generate key on your computer. Using a passphrase is optional.
ssh-copy-id VM_USER_ID_HERE@VM_IP_HERE to copy that key into vm

On a second terminal on your computer, try ssh VM_USER_ID_HERE@VM_IP_HERE to try and log in. If the keys have been properly copied, you should have been able to log into the VM without a password inside it (or using the key passphrase if you added one)

Editing /etc/ssh/sshd_config to disable password authentication
You can try to change sshd_config with sudo nano /etc/ssh/sshd_config to find and uncomment ‘PasswordAuthentication yes’ and change it to ‘PasswordAuthentication no’, but it is overridden by the .conf file in /etc/ssh/sshd_config.d
sudo nano /etc/ssh/sshd_config.d/50-cloud-init.conf (Change ‘PasswordAuthentication yes’ to ‘PasswordAuthentication no’)
sudo systemctl reload ssh to reload ssh, applying config file changes
NOTE: 
SSH is the service for initiating connections. 
SSHD is the service for listening and accepting SSH connections.
Test with an ssh simulating having no key by not using it
ssh -o PubkeyAuthentication=no  VM_USER_ID_HERE@VM_IP_HERE
You should be denied access without the key [Permission denied (publickey)]
Setup firewall using ufw
Similarly to ssh setup where you remove password authentication, you need to be careful when adding ufw firewall rules as failing to allow ssh connections with port 22 will lock you out.
Check current ufw rules with sudo ufw status
Should be inactive due to not being setup yet

Set rules to allow SSH connection (SSH uses port 22) with sudo ufw allow 22/tcp
Set rules to allow Uptime Kuma (Kuma uses port 3001) with sudo ufw allow 3001/tcp

ONLY after setting these rules, enable ufw with sudo ufw enable
Check current ufw rules with sudo ufw status






Setting up automatic security updates
sudo apt install -y unattended-upgrades
sudo dpkg-reconfigure unnatended-packages
Allow it to automatically download and install stable upgrades
By default, upgrades are attempted daily, but the days interval can be changed in the settings of /etc/apt/apt.conf.d/20auto-upgrades by increasing the number values from 1 to higher. Setting it a 0 will disable the noted feature.

APT::Periodic::Update-Package-Lists "1"; (equivalent of running apt update)
APT::Periodic::Unattended-Upgrade "1"; (equivalent of running upgrade)

Creating backups
The data of the containers is what needs to be backed up, and only the 7 most recent backups are to be kept.
echo > backup.sh to create an empty executable script inside the the uptime-kuma directory
nano backup.sh to add the backup script
Script
#!/bin/bash

set -e ##script will stop if a commands returns an error during execution, preventing faulty backup process

backup_path="$HOME/uptime-kuma/backups"
mkdir -p "$backup_path"
timestamp=$(date +"%Y-%m-%d_%H-%M-%S") ##it's always good practice to have a timestamp for identifying backups
data_path="$HOME/uptime-kuma/data"
## Containers must be turned off before tar to avoid files changing during archiving
sudo docker compose  -f "$HOME/uptime-kuma/compose.yaml" down ## stops container
sudo tar -czf "HOME/uptime-kuma/backups/uptime-kuma-{timestamp}.tar.gz" "$data_path" #create, gzip compress, filename, target directory to archive from
sudo docker compose -f "$HOME/uptime-kuma/compose.yaml" up -d ## enables container again
## Only keeps 7 newest archives, deletes the rest
ls -1t "$backup_path"/uptime-kuma-*.tar.gz | tail +8 | xargs -r rm -f

Make script executable with chmod +x backup.sh
Highly suggested to make a snapshot now.
Run backup script with ./backup.sh at least 8 times to make sure archiving and older file deletion works properly
Backup and Restore Drill
To get new data for Uptime Kuma that will easily let me test if the backup works, I added new tracked websites
 
./backup.sh
nano compose.yaml in the uptime-kuma directory and check what volume is specified
./data:/app/data in my case, meaning the volume is attached to the data file in the same directory as the compose.yaml, which is uptime-kuma/data
(My situation uses a bind type volume, so my data is attached directly to the data folder in the uptime-kuma directory.
sudo docker compose down
sudo rm -r data
sudo docker compose up -d
The data directory should have been recreated now. Back in the uptime-kuma site, your information should be gone as if you’d just started.


sudo docker compose down to turn docker off again and prevent issues with the extraction back into data
sudo tar -xzf backups/uptime-kuma-2026-12-16_12-55-05.tar.gz -C data to extract the latest back up files into data
sudo docker compose up -d to boot container back on




