# Arch-Linux Installation Documentation
## By Nicholas Kajiwara
## Introduction
The purpose of this page is to denote my installation process of Arch-Linux, going step-by-step through each action I specifically took to set up Arch-linux in a functional state within a VMWare VM, as well as including some post-installation changes.

For simplicity's sake in recovery to deal with errors, it is recommended to take a snapshot at least once after every major step if you can.

## Initial Steps
### Downloading ISO
Before getting started on the VM, the ISO image is needed for the VM setup. The process for getting the image can be found [HERE](https://archlinux.org/download/)

#### *My* roundabout experience downloading the ISO
The method I used to get the ISO was through a Direct Link, but I ran through a problem getting ```sq network wkd search pierre@archlinux.org --output release-key.pgp``` verification to work on my computer. 

This was my weird solution:

1. Use an already working VM and install the ISO inside it
2. Run the verification steps
3. Once verified, use ```scp``` to send the verified ISO file from the VM into my computer.

### VM Setup
- Open VMware Workstation
- Creating new VM for archlinux
    - Unless specified, leave as default
    - Select downloaded Archlinux ISO
    - Set Guest Operating System as Linux - Version “Other Linux 6.x kernel 64-bit”
    - Name VM
    - 20GB HDD storage
    - Customize hardware to give 2GB of Ram

### Booting VM and initial checks
- Open created Archlinux VM
- During boot, select Arch Linux Install Medium and press enter
- Once console appears, check and verify boot mode (want UEFI)
- **ISSUE:** System is not booted in UEFI
    - **SOLUTION:** turn off VM, then go to advanced options in VMware Workstation
    - Change firmware type to UEFI
    - Boot VM again
- Check if connected to internet 
    - ```ip link``` to look if your network interface is there
        - For ethernet (which is my case), look for link/ether
    - Ping to test internet with ```ping ping.archlinux.org```
- Check if clock is synchronized with ```timedatectl```

## Arch-Linux Installation process
### Partitioning and mounting
This step is needed to create the partitions of the machine's storage. 1GB will be partitioned for UEFI booting, and the remainder will be used for regular Arch-Linux use 
- ```fdisk /dev/sda``` (You can also use  ```cfdisk /dev/sda``` which is far easier to visualize, and repeat its version of these commands there)
    - Use ```g``` to create a new empty GPT partition table
    - Use ```n``` to create ```/dev/sda1``` partition (1GB). This will be the EFI partition
    - Use ```n``` to create ```/dev/sda2``` partition (remaining space). This will be the root partition. 
    - Use ```i``` to check each partition and confirm values
    - Use ```w``` to write partitions and exit
    - When done, it's a good idea to use ```fdisk -l``` to check the partitions 
- Format created partitions to the appropriate file system
    - ```mkfs.ext4 /dev/sda2``` (to format it as Ext4)
    - ```mkfs.fat -F 32 /dev/sda1``` (to format it as FAT32)
- Mount partitions
    - ```mount /dev/sda2 /mnt``` (This will be the root of the directories the user will have access to and will be the ```chroot``` point later)
    - ```mount --mkdir /dev/sda1 /mnt/boot``` (This will be the mount point for the EFI system)

### Installation Packages
Process to add essential Linux packages during installation process.
**NOTE:** packages installed here (such as nano) are for the system and installation process, but will not be *usable* inside the finished Arch-Linux due to it booting within ```chroot```. To use these packages, another method has to be used, such as reinstalling them within ```chroot```.
- ```pacstrap -K /mnt base linux linux-firmware```
    - this handles the kernel of choice and most other firmware
- ```pacman -Syu``` to refresh and update package list and dependencies
- ```pacman -S nano``` to install nano in EFI boot to simplify editing configs

There are other packages to consider later for the system. Some examples I considered at first but chose not to:
- CPU microcode updates (package: ```intel-ucode```)
- Filespace (wanted packages are already installed in iso)
- Personally, not planning on RAID or LVM

### Configuration
- ```genfstab -U /mnt >> /mnt/etc/fstab``` to generate fstab file, which serves to tell the OS how to automatically mount the partitions
- ```arch-chroot -S /mnt``` to use the /mnt folder as root  
(following items are to be done within the chroot)
- Setting time
    - ```ln -sf /usr/share/zoneinfo/Area/Location /etc/localtime``` to create (and force any previous link) link to Location 
    - ```hwclock --systohc``` to set hardware clock
- Localization
    - ```locale-gen``` (generates locales)
    - Check if you have network access working with ```ping ping.archlinux.org```
    - ```pacman -S nano``` (installing my terminal text editor of choice)
    - edit ```locale-gen``` with ```nano /etc/locale-gen```
    - Uncomment ```en_US.UTF-8 UTF-8``` within the ```locale-gen``` file.
- use ```echo LANG=en_US.UTF-8 > /etc/locale.conf``` to create locale.conf file and use english
- Set console keyboard layout with ```echo KEYMAP=us > /etc/vconsole.conf```
- Set a computer hostname with ```echo myhostname > etc/hostname``` (swap *hostname* with the name of your choice)
- ```mkinitcpio -P``` (only if you changed the keyboard layout from default) to  
- Set root user password with ```passwd```

### Setting up Bootloader (GRUB)
This is the boot mechanism that will be used by your Arch-Linux 

This example uses [GRUB](https://wiki.archlinux.org/title/GRUB). For additional information, check the arch page.

**IMPORTANT:** GRUB installation is to be done ***WITHIN*** the `chroot` environment.
- ```pacman -S grub``` to install the GRUB package 
- ```pacman -S efibootmgr``` (might be useful in the future for EFI boot changes)
- ```mkdir /boot/EFI``` (EFI will hold the GRUB ID)
- ```grub-install --target=86_64-efi --efi-directory=/boot --bootloader-id=GRUB```
    - This runs the primary installation of GRUB into the boot point 
- ```grub-mkconfig -o /boot/grub/grub.cfg``` (necessary to set configs after installation and not cause issues)
- ```exit``` to leave chroot
- ```reboot``` to boot with GRUB

## Installing a GUI Desktop Environment (GNOME)
A DE is necessary to make it easier for the user to interact with the machine without being purely reliant on console. 

This example uses [GNOME](https://wiki.archlinux.org/title/GNOME)


- ```pacman -S gnome``` (just keep pressing enter to accept defaults)
- **ISSUE:** ```pacman``` keeps giving fatal error while retrieving packages
    - **CAUSE:** NO INTERNET CONNECTION - ETHERNET STATE: DOWN
    - **SOLUTION:** installing and enabling dhcpcd package in installation mode
    - Remount ```/dev/sda2``` into ```/mnt``` then ```arch-chroot``` into ```/mnt```
    - ```pacman -S dhcpcd``` inside chroot (I also did ```pacman -S tree``` for testing)
    - ```exit``` chroot and ```reboot```
    - Relog onto user in Arch Linux and attempt ```tree``` on ```/``` folder to test if package working
    - ```systemctl enable dhcpcd.service``` (to make the service start on boot from now on) then ```systemctl start dhcpcd.service``` (to start it in this session)
    **SUCCESS:** ETHERNET CONNECTION BACK UP
- ```systemctl enable gdm.service``` then ```systemctl start gdm.service``` to enable and start display manager, giving access to the DE.
- Run ```xdg-user-dirs-update``` to create the 'default' folders of the user

## Post-installation changes/additions
### Create non-root users with sudo
- ```useradd -m username``` then passwd to give new users a password
- ```pacman -S sudo``` (to add sudo system on terminal)
Examples
- ```sudo usermod -aG wheel user1``` (I used *nicholas*)
- ```sudo usermod -aG wheel user2``` (I used *codi*)
- **ISSUE:** adding users to wheel still won’t permit them to do ```sudo``` operations, citing their absence within ```sudoers```
    - **SOLUTION:** alter ```/etc/sudoers``` file using ```visudo```
    - To first get ```visudo``` working, run ```EDITOR=nano visudo```
    - Add ```Defaults editor=/usr/bin/nano``` near the top (this way visudo will always run with nano)
- Uncomment ```%wheel ALL=(ALL:ALL) ALL``` (this makes it so all users in wheel group can run sudo commands if they use the root - password)
New users should be capable of using ```sudo``` now so long as they provide the needed password

### Install SSH
- ```pacman -S openssh``` to install ssh package
- ```systemctl enable sshd``` and ```systemctl start sshd``` (start on boot and now)

### Installing Zsh shell and setting it as default
This is to replace bash as the main shell with Zsh
- ```pacman -S zsh``` (this is the package for Zsh shell)
- Run ```zsh``` and finish the zsh-newuser-install setup that you are sent to. You can leave all options as default.
- **ISSUE:** terminal shows ```[\u@\h \W]\$```
    - **SOLUTION:** Add a PROMPT line to ```~/.zshrc``` (file should have been created in your user directory after ```zsh```):
        - ```PROMPT=’%F{green}%n@%m%f:%F{blue}%~%f %# ‘``` (This also adds colors to the prompt section in the terminal)
        - Update shell with ```source ~/.zshrc```
- ```chsh -s $(which zsh)``` to set Zsh as default shell 

#### Adding colors and aliases to terminal
- To add colors to ls listing and grep, add these lines to ```~/.zshrc```:
    - Add ```alias ls=’ls –color=auto’```
    - Add ```alias grep=’grep –color=auto’```
- Additional lines of aliases that can be added to simplify usage of the terminal
    - ```alias ..=’cd ..’```
    - ```alias ...=’cd ../../’```
    - ```alias ....=’cd ../../../’```
    - ```alias c=’clear’```
    - ```alias ll=’ls -la’```
