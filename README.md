# Linekomoso.github.io
Arch-linux 

## Introduction
The purpose of this page is to denote my installation process of Arch-Linux, going step-by-step through each action I specifically took to set up Arch-linux in a functional state within a VMWare VM, as well as including some post-installation changes.

## Initial Steps
### Downloading ISO
Before getting started on the VM, the ISO image is needed for the VM setup. The process for getting the image can be found [Here](https://archlinux.org/download/)

### VM Setup
- Open VMware Workstation
- Creating new VM for archlinux
    - Unless specified, leave as default
    - Select downloaded Archlinux ISO
    - Set Guest Operating System as Linux - Version “Other Linux 6.x kernel 64-bit”
    - Name VM
    - 20GB HDD storage
    - Customize hardware to give 2GB of Ram

### Booting VM
- Open created Archlinux VM
- During boot, select Arch Linux Install Medium and press enter
- Once console appears, verify boot mode (want UEFI)
- ISSUE:
- System is not booted in UEFI
- Fix: turn off VM, then go to advanced options in VMware Workstation
- Change firmware type to UEFI
- Boot again
- Check if connected to internet 
    - ip link to look if your network interface is there
        - For ethernet, look for link/ether
    - Ping to test internet with ping ping.archlinux.org
- Check if clock is synchronized with timedatectl



## Arch-Linux Installation process
### Initial checks


### Partitioning and mounting
- Can use cfdisk /dev/sda as well
- fdisk /dev/sda
    - Use g to create a new empty GPT partition table
    - Use n to create /dev/sda1 partition (1GB). This will be the EFI partition
    - Use n to create /dev/sda2 partition (remaining space). This will be the root partition. 
    - Use i to check each partition and confirm values
    - Use w to write partitions
- Format partitions
    - mkfs.ext4 /dev/sda2 (to format it as root)
    - mkfs.fat -F 32 /dev/sda1 (to format it as EFI)
- Mount partitions
    - mount /dev/sda2 /mnt (for root)
    - mount --mkdir /dev/sda1 /mnt/boot (mkdir to create /mnt/boot directory) (for EFI)



### Installation Packages
- pacstrap -K /mnt base linux linux-firmware
    - Handles kernel of choice and most other firmware
- pacman -Sy
- pacman -S nano
- Other packages to consider later
    - CPU microcode updates (package: intel-ucode)
    - Filespace (wanted packages are already installed in iso)
    - Not planning on RAID or LVM



### Configuration
- genfstab -U /mnt >> /mnt/etc/fstab
    - Generating fstab file
- arch-chroot -S /mnt (from / folder)  
(following items are in chroot)
    - Setting time
        - ln -sf /usr/share/zoneinfo/Area/Location /etc/localtime
        - hwclock --systohc
    - Localization
        - locale-gen (generates locales)
        - pacman -S nano
        - nano /etc/locale-gen
        - Uncomment en_US.UTF-8 UTF-8
    - use echo LANG=en_US.UTF-8 > /etc/locale.conf
    - Set console keyboard layout echo KEYMAP=us > /etc/vconsole.conf
    - Set a hostname with echo myhostname > etc/hostname (I used nicholashost)
    - Check if network is working with ping ping.archlinux.org  
    - mkinitcpio -P (if you changed keyboard layout only)
    - Set root user password with passwd (for now, SysAd3353)




### Setting up Bootloader (GRUB)
Using [GRUB](https://wiki.archlinux.org/title/GRUB)
- pacman -S grub
- pacman -S efibootmgr
- mkdir/boot/EFI
- grub-install --target=86_64-efi --efi-directory=/boot --bootloader-id=GRUB
- grub-mkconfig -o /boot/grub/grub.cfg
- exit to leave chroot
- reboot to boot with GRUB





## Installing a GUI Desktop Environment (GNOME)
- pacman -S gnome (just keep pressing enter to accept defaults)
- ERROR: pacman keeps giving fatal error while retrieving packages
- Cause: NO INTERNET CONNECTION - ETHERNET STATE: DOWN
- Solution: installing and enabling dhcpcd package in installation mode
    1. Remount /dev/sda2 into /mnt then arch-chroot into /mnt
    2. pacman -S dhcpcd inside chroot (also pacman -S tree for testing)
    3. Exit chroot and reboot
    4. Relog onto user in Arch Linux and attempt tree on / folder to test if pacman worked
    5. systemctl enable dhcpcd.service then systemctl start dhcpcd.service (one to set it for boot and other to start it in this session
    SUCCESS: ETHERNET CONNECTION BACK UP
- systemctl enable gdm.service then systemctl start gdm.service
- Run xdg-user-dirs-update




## Post-installation changes
### Create non-root users with sudo
- useradd -m for both then passwd to give new users a password
- pacman -S sudo (to add sudo system on terminal)
- sudo usermod -aG wheel nicholas
- sudo usermod -aG wheel codi
- Error: adding users to wheel still won’t permit them to do sudo
- Solution: alter sudoers file
- To first get visudo working, run EDITOR=nano visudo
- Add Defaults editor=/usr/bin/nano near the top (this way visudo will always run with nano)
- Uncomment %wheel ALL=(ALL:ALL) ALL (this makes it so all users in wheel group can run sudo commands if they use the root - password)



### Install SSH
- pacman -S openssh
- systemctl enable sshd and systemctl start sshd (start on boot and now)


### Installed Zsh
- pacman -S zsh
- Run zsh and finish zsh-newuser-install setup. Can leave all as default
- Error: terminal shows [\u@\h \W]\$
- Solution: add this to ~/.zshrc:
- PROMPT=’%F{green}%n@%m%f:%F{blue}%~%f %# ‘
- Update shell with source ~/.zshrc
- THIS ALSO ADDS COLORS TO PROMPT
- chsh -s $(which zsh) to set zsh as default shell 



#### Adding colors and aliases to terminal
- To add colors to ls listing and grep:
    - Add alias ls=’ls –color=auto’
    - Add alias grep=’grep –color=auto’
- Additional aliases
    - alias ..=’cd ..’
    - alias ...=’cd ../../’
    - alias ....=’cd ../../../’
    - alias c=’clear’
    - alias ll=’ls -la’



###

