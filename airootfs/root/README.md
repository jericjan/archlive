# How to install Arch linux
1. `fdisk -l` to find your drive
2. With `cfdisk /dev/XXX`, create a GPT table if drive is blank
3. Create a boot partition (0.5 or 1GiB), set type to `EFI System` (Skip if alr have GRUB partition)
4. Create a root partition of a size you'd like, set it to `Linux root (x86-64)`
5. `mkfs.ext4 /dev/XXX` on your root partition
6. `mkfs.fat -F 32 /dev/XXX` on your boot partition (Dependent on Step 2)
7. `mount /dev/YOUR_ROOT /mnt` 
8. `mount --mkdir /dev/YOUR_BOOT /mnt/boot` (Also depends on Step 2)
9. `pacstrap -K /mnt base linux linux-firmware grub efibootmgr sudo fastfetch neovim`
    - `networkmanager` if u need wifi
    - If you want a minimal GUI:
        - `ly xorg-server xorg-xinit i3-wm i3status i3lock`
        - A terminal like `kitty` or `alacritty`
        - `dmenu` for i3's default launcher
        - `fish` for the default shell
10. Generate the fstab: `genfstab -U /mnt >> /mnt/etc/fstab`
11. `arch-chroot /mnt` to enter the root partition
12. `passwd` to set root passwd
13. `useradd -m -G wheel -s /bin/fish your_username` (can leave out -S arg if u want the default bash)
14. `passwd your_username` to set user passwd
15. `EDITOR=nvim visudo` to edit sudoers and allow wheel users to sudo.
16. Uncomment `%wheel ALL=(ALL:ALL) ALL` and write and exit
17. `grub-install --target=x86_64-efi --efi-directory=/boot` (Depends on step 2)
18. `grub-mkconfig -o /boot/grub/grub.cfg` (Feel free to edit `/etc/default/grub` before this)
19. `systemctl mask dev-tpm0.device dev-tpmrm0.device tpm2.target` to disable TPM for boards that don't have TPM 
20. `exit` the chroot
21. `reboot` the OS
