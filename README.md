# Arch Linux Installation Guide
A curated, opinionated Arch Linux guide containing full disk encryption, optimized with security, privacy, and dev workflows in mind.

### Target configuration 
- **Hardware**: AMD CPU/GPU, NVMe Drive (`/dev/nvme0n1`), Intel AX220 Wi-Fi
- **Encryption**: LUKS2 + LVM (Root, Home)
- **Swap**: Zram (compressed in-RAM; eliminates disk I/O and prevents sensitive memory pages from touching persistent storage)
- **Filesystem**: ext4
- **Bootloader**: systemd-boot (UEFI) + Secure Boot (UKI + sbctl)
- **Network**: iwd + dhcpcd + openresolv (Quad9 DNS)
- **Security**: opendoas, ufw, hardened sysctl rules

---

### 01. Verify UEFI boot mode:
```bash
ls /sys/firmware/efi/efivars
```
Note: If this directory does not exist, you are not booted in UEFI mode. Reboot and select UEFI boot from your motherboard menu.

### 02. Connect to the Wi-Fi:
```bash
iwctl
[iwd]# device list
[iwd]# station wlan0 scan
[iwd]# station wlan0 get-networks
[iwd]# station wlan0 connect YOUR_SSID
[iwd]# station wlan0 show
[iwd]# exit
```
Note: wlan0 may not be the standard interface name use device list to verify.

### 03. Update the system clock:
```bash
timedatectl set-ntp true
```

> [!WARNING]
> **Destructive Operation:** The following `fdisk` and `cryptsetup` commands will completely erase all data on `/dev/nvme0n1`. Verify your target drive carefully before proceeding.

### 04. Partition the disk using fdisk:
```bash
fdisk /dev/nvme0n1
```
Inside fdisk:
- Type `g` (Create a new empty GPT partition table)
- Type `n`, `1`, `Enter`, `+512M` (Create partition 1, 512M)
- Type `t`, `1`, `1` (Change partition 1 type to '1' = EFI System)
- Type `n`, `2`, `Enter`, `Enter` (Create partition 2, remaining space)
- Type `w` (Write changes and exit)

### 05. Format and open the LUKS2 encrypted partition:
```bash
cryptsetup luksFormat --type luks2 /dev/nvme0n1p2
cryptsetup open /dev/nvme0n1p2 cryptlvm
```
Note: cryptsetup automatically selects optimal, hardware-aware defaults for the cipher and PBKDF based on your CPU capabilities.

### 06. Initialize LVM on the decrypted container:
```bash
pvcreate /dev/mapper/cryptlvm
vgcreate vg0 /dev/mapper/cryptlvm
lvcreate -L 32G vg0 -n lv_root
lvcreate -l 100%FREE vg0 -n lv_home
```

### 07. Format the filesystems:
```bash
mkfs.fat -F32 /dev/nvme0n1p1
mkfs.ext4 /dev/vg0/lv_root
mkfs.ext4 /dev/vg0/lv_home
```

### 08. Mount the filesystems (using explicit, classic directory creation):
```bash
mount /dev/vg0/lv_root /mnt
mkdir -p /mnt/efi /mnt/home
mount /dev/vg0/lv_home /mnt/home
mount /dev/nvme0n1p1 /mnt/efi
```

### 09. Install the base system:
```bash
pacstrap -K /mnt base linux linux-firmware-amdgpu linux-firmware-intel lvm2 iwd dhcpcd openresolv chrony fwupd reflector nano opendoas ufw amd-ucode mesa vulkan-radeon bash-completion zram-generator sbctl systemd-ukify
```

### 10. Generate the fstab file and configure volatile /tmp:
```bash
genfstab -U /mnt >> /mnt/etc/fstab

# Volatile /tmp: Limited to 2G to prevent RAM exhaustion.
echo 'tmpfs /tmp tmpfs rw,nosuid,nodev,relatime,size=2G,mode=1777 0 0' >> /mnt/etc/fstab

# volatile /var/crash: Core dumps write to the ram only and clears on reboot.
mkdir -p /mnt/var/crash
echo 'tmpfs /var/crash tmpfs rw,nosuid,nodev,noexec,size=512M,mode=0700 0 0' >> /mnt/etc/fstab
```

### 11. Enter the new system environment:
```bash
arch-chroot /mnt
```

### 12. Optimized Mirrors (Optional):
```bash
reflector --country CH,IS,NO,SE,DE --latest 10 --protocol https --sort rate --save /etc/pacman.d/mirrorlist
pacman -Syyu
```

### 13. Set Timezone and Hardware Clock:
```bash
ln -sf /usr/share/zoneinfo/Europe/London /etc/localtime
hwclock --systohc
```

### 14. Configure Locale and Keymap:
```bash
sed -i '/en_GB.UTF-8/s/^# //g' /etc/locale.gen
locale-gen
echo "LANG=en_GB.UTF-8" > /etc/locale.conf
echo "KEYMAP=uk" > /etc/vconsole.conf
```

### 15. Set the hostname and hosts file
```bash
echo "desktop" > /etc/hostname
cat <<EOF > /etc/hosts
127.0.0.1   localhost
::1         localhost
127.0.1.1   desktop.localdomain desktop
EOF
```

### 16. Configure mkinitcpio and Unified Kernel Images (UKI):
```bash
# Write kernel command line (this gets embedded directly into the UKI)
cat <<EOF > /etc/kernel/cmdline
cryptdevice=UUID=$(blkid -s UUID -o value /dev/nvme0n1p2):cryptlvm root=/dev/mapper/vg0-lv_root rw quiet amd_iommu=on iommu=pt init_on_alloc=1 init_on_free=1 slab_nomerge vsyscall=none random.trust_cpu=on lockdown=integrity
EOF

# Configure mkinitcpio hooks
sed -i 's/^MODULES=.*/MODULES=(amdgpu)/' /etc/mkinitcpio.conf
sed -i 's/^HOOKS=.*/HOOKS=(base udev autodetect microcode keyboard keymap modconf block encrypt lvm2 filesystems fsck)/' /etc/mkinitcpio.conf

# Create the UKI output directory (systemd-boot looks here by default)
mkdir -p /efi/EFI/Linux

# Configure the mkinitcpio preset to generate UKIs instead of separate initramfs files
sed -i 's|^#default_uki=.*|default_uki="/efi/EFI/Linux/arch-linux.efi"|' /etc/mkinitcpio.d/linux.preset
sed -i 's|^#fallback_uki=.*|fallback_uki="/efi/EFI/Linux/arch-linux-fallback.efi"|' /etc/mkinitcpio.d/linux.preset

# Generate the initramfs and UKIs
mkinitcpio -P
```

### 17. Set the root password:
```bash
passwd
```

### 18. Configure Network, DNS, and Prevent Resolver Conflicts:
```bash
# Disable iwd's internal DHCP client to prevent conflicts with dhcpcd
mkdir -p /etc/iwd
cat <<EOF > /etc/iwd/main.conf
[General]
EnableNetworkConfiguration=false
AddressRandomization=once
EOF

# Disable conflicting systemd networking services
systemctl disable systemd-timesyncd
systemctl disable systemd-resolved

# Configure openresolv to strictly prepend Quad9 (IPv4 & IPv6)
cat <<EOF > /etc/resolvconf.conf
name_servers="9.9.9.9 149.112.112.112 2620:fe::fe 2620:fe::9"
EOF

# Force dhcpcd to ignore DHCP-provided DNS and strictly use Quad9
echo "static domain_name_servers=9.9.9.9 149.112.112.112 2620:fe::fe 2620:fe::9" >> /etc/dhcpcd.conf
```

### 19. Enable required services to start on boot:
```bash
systemctl enable iwd dhcpcd chronyd fwupd ufw systemd-boot-update.service
```

### 20. Install and configure systemd-boot:
```bash
bootctl install

# Create the loader configuration
cat <<EOF > /efi/loader/loader.conf
timeout 10
default arch-linux.efi
editor no
EOF
```
> [!NOTE]
> **UEFI Entry Management:** `efibootmgr` is intentionally omitted. `bootctl` natively handles all UEFI NVRAM boot entry creation and management. If you ever need to manually delete a rogue UEFI entry, temporarily install `efibootmgr` or use your motherboard's BIOS interface.

> [!WARNING]
> **editor no** is a critical security setting. It prevents users from editing kernel parameters at the boot menu, which would otherwise bypass Secure Boot's command-line verification.

### 21. Setup Secure Boot with sbctl:
```bash
# Create your custom Platform Keys
sbctl create-keys

# Sign the systemd-boot binary.
sbctl sign -s -o /usr/lib/systemd/boot/efi/systemd-bootx64.efi.signed /usr/lib/systemd/boot/efi/systemd-bootx64.efi

# Sign the generated UKIs (the -s flag saves the entries for automatic re-signing during kernel updates) 
sbctl sign -s /efi/EFI/Linux/arch-linux.efi
sbctl sign -s /efi/EFI/Linux/arch-linux-fallback.efi

# Sign fwupd (Required for firmware updates to function)
sbctl sign -s /usr/lib/fwupd/efi/fwupdx64.efi

# Verify the files are signed
sbctl verify
```
> [!WARNING]
> DO NOT run **sbctl enroll-keys** yet. You must first reboot into your BIOS/UEFI firmware settings and manually enable "Setup Mode" (or "Clear Secure Boot Keys" / "Delete all Secure Boot variables"). After enabling Setup Mode, boot back into Arch Linux and run `doas sbctl enroll-keys`. **Do not use the --microsoft flag** unless your motherboard firmware updates strictly require it, as it expands your trust boundary.

### 22. Configure opendoas
```bash
# 'persist' caches authentication for 5 minutes for UX. 
echo "permit persist :wheel" > /etc/doas.conf
```

### 23. Configure ufw (Uncomplicated Firewall) defaults:
```bash
ufw default deny incoming
ufw default allow outgoing
ufw enable
```

### 24. Create a user
```bash
useradd -m -G video,audio,input,wheel -s /bin/bash anon
passwd anon
```

### 25. Exit the chroot, unmount, and reboot:
```bash
exit
umount -R /mnt
reboot
```
(Remove the installation media upon reboot).

### Post-Installation
#### 1. Enroll Secure Boot Keys (After First Boot)
- 1 Reboot into your BIOS/UEFI settings.
- 2. Navigate to the Secure Boot settings.
- 3. Clear all Secure Boot keys / Enter "Setup Mode".
- 4. Save and reboot into Arch Linux.
- 5. Enroll your custom keys:
```bash
doas sbctl enroll-keys
```
- 6. Verify Secure Boot is active:
```bash
sbctl status
```

#### 2. Connect to Wi-Fi
```bash
iwctl
[iwd]# station wlan0 connect YOUR_SSID
[iwd]# exit

doas resolvconf -u
```

### Post-Installation Hardening (Developer-Friendly)
#### 1. Configure systemd-coredump for volatile, size-limited storage
```bash
# 1. Symlink the default coredump directory to the volatile /var/crash tmpfs
doas rm -rf /var/lib/systemd/coredump
doas ln -s /var/crash /var/lib/systemd/coredump

# 2. Configure systemd-coredump limits
doas mkdir -p /etc/systemd/coredump.conf.d
cat <<EOF | doas tee /etc/systemd/coredump.conf.d/10-secure.conf
[Coredump]
Storage=external
ProcessSizeMax=512M
MaxUse=512M
EOF

# 3. Reload systemd to apply the new coredump config
doas systemctl daemon-reload
```

#### 2. Unified sysctl rules (IPv6 Privacy, Network Hardening)
```bash
cat <<EOF | doas tee /etc/sysctl.d/99-security.conf
# Memory & Exploit Mitigations
vm.mmap_rnd_bits = 32               # Maximize 64-bit ASLR (crucial for memory corruption mitigation)
vm.swappiness = 80                  # Aggressively utilize zram swap before triggering the OOM killer
fs.suid_dumpable = 0                # Prevent setuid binaries from leaking sensitive memory via core dumps

# Filesystem Protections (Prevents /tmp and /var/tmp hijacking)
fs.protected_symlinks = 1           # Block symlink following in world-writable sticky dirs
fs.protected_hardlinks = 1          # Block hardlink creation to files you don't own
fs.protected_fifos = 2              # Block FIFO creation in world-writable sticky dirs by non-owners
fs.protected_regular = 2            # Block regular file creation in world-writable sticky dirs by non-owners

# Kernel Info Leak Prevention
kernel.kptr_restrict = 2            # Completely hide kernel pointers from non-root users
kernel.dmesg_restrict = 1           # Prevent unprivileged users from reading kernel logs (stops info leaks)
kernel.yama.ptrace_scope = 1        # Restrict ptrace to descendant processes only (stops process injection)

# Network Hardening (IPv4)
net.ipv4.conf.all.rp_filter = 1
net.ipv4.conf.default.rp_filter = 1 # Enable Strict Reverse Path Forwarding (prevents IP spoofing)
net.ipv4.conf.all.accept_redirects = 0
net.ipv4.conf.default.accept_redirects = 0
net.ipv4.conf.all.send_redirects = 0
net.ipv4.conf.default.send_redirects = 0
net.ipv4.conf.all.accept_source_route = 0
net.ipv4.conf.default.accept_source_route = 0
net.ipv4.icmp_echo_ignore_broadcasts = 1
net.ipv4.tcp_syncookies = 1         # Mitigate SYN flood attacks (zero impact on normal dev traffic)

# Network Privacy (IPv6)
net.ipv6.conf.all.use_tempaddr = 2
net.ipv6.conf.default.use_tempaddr = 2 # Use temporary IPv6 addresses for outgoing connections (prevents tracking)
EOF

doas sysctl --system
```

#### 3. Configure Zram for Secure, High-Performance Memory Management
Zram keeps swapped data exclusively in volatile RAM. This prevents sensitive memory pages (e.g., decryption keys, credentials) from ever touching persistent storage and eliminates swap-induced NVMe I/O thrashing.

```bash
# Create the zram-generator configuration
doas mkdir -p /etc/systemd/zram-generator.conf.d
cat <<EOF | doas tee /etc/systemd/zram-generator.conf.d/10-zram.conf
[zram0]
# Cap zram size to prevent OOM in edge cases. 
# Due to zstd compression (typically 2:1 to 3:1), an 8GB zram device can safely hold 16-24GB of swapped pages.
zram-size = min(ram, 8192)
compression-algorithm = zstd
EOF

# Reload systemd to process the new generator configuration
doas systemctl daemon-reload

# Activate the zram swap immediately (the generator automatically handles boot persistence)
doas systemctl start dev-zram0.swap

# Verify it is active and check compression statistics
doas swapon --show
doas zramctl
```
> [!NOTE]
> **Hibernation & TRIM Trade-offs:** 
> - **Hibernation:** Because zram is volatile, hibernation (suspend-to-disk) is not supported. This is intentional, as hibernation writes the entirety of RAM (including active decryption keys) to disk, which directly contradicts this guide's hardened security posture.
> - **TRIM:** This guide intentionally omits LUKS `allow-discards`. While enabling TRIM can marginally improve NVMe wear-leveling, it leaks filesystem usage metadata (revealing when large files are deleted). Privacy is prioritized over this specific metadata leak.
