<!-- Generated from https://wiki.nixos.org/wikidump.xml.zst. Do not edit by hand. -->

<!-- Source page: Installing from Linux -->

## Why?

For 'normal' NixOS installations, you'd use the instructions from <https://nixos.org/manual/nixos/stable/index.html#sec-installation>

However, you can install 'directly from Linux' if:

- You already have a running linux distro
- You don't want to waste a CD-R (and can't boot from USB)
- You have a spare partition where to install NixOS ready (optional).

One method is described in the manual at <https://nixos.org/manual/nixos/stable/#sec-installing-from-other-distro>. For an alternative method, see below.

## How?

To simplify, we will be using these abbreviations:

/dev/sda1  
your boot partition, containing already working grub

<!-- -->

/dev/sda2  
your linux root partition, containing your currently working OS (/dev/sda1 and /dev/sda2 \*can\* be the same partition!)

<!-- -->

/dev/sda3  
your spare partition to where you will install NixOS

<!-- -->

/boot  
the boot directory, where grub is installed

<!-- -->

~/inst  
directory where the ISO is (loop) mounted

The following sections outline two installation methods. Choose the one that suits you best.

## Installing through a chroot

In this section we will install NixOS by unpacking the ISO and then chrooting into its contents to start the final install.

Note that this may not work on all distributions (eg. older versions of debian stable).

### Preparations

Get a NixOS ISO and unpack the squashfs filesystem containing the nix store. A tool from squashfs-tools is required, so install that package first.

The following commands create two directories in your home directory, one for the ISO mountpoint and one for the host system. Then the ISO is downloaded (substitute as you please), mounted and the nix store extracted.

``` console
# cd ~
# mkdir -p inst host/nix
# wget https://channels.nixos.org/nixos-21.11/latest-nixos-minimal-x86_64-linux.iso
# modprobe loop
# mount -o loop latest-nixos-minimal-x86_64-linux.iso inst
# unsquashfs -d host/nix/store inst/nix-store.squashfs '*'
```

To have a working network connection, copy /etc/resolv.conf to host/nix/etc. For a working chroot, you also need to bind /dev, /proc and /sys directories to the target system.

``` console
# cd host
# mkdir -p etc dev proc sys
# cp /etc/resolv.conf etc
# for fn in dev proc sys; do mount --bind "/${fn}" "${fn}"; done
```

### Circumventing regular init sequence

To properly chroot into the host system you must locate the packages named nixos and bash. The following commands may prove helpful:

``` console
# INIT=$(find . -type f -path '*nixos*/init')
# echo $INIT
./nix/store/abwlkvzyjd2i39b1l1wfv7v9ilx88fwi-nixos-0.1pre34067-34077/init
# BASH=$(find . -type f -path '*/bin/bash' | tail -n 1)
# echo $BASH
./nix/store/bmgq2jrn6719r6j55gs4rzfp0azcbazy-bash-4.2-p24/bin/bash
```

**Replace further mentions of these files with your own results! Note the missing prefix in some uses.**

Next we have to edit the target system init script to start a bash session instead of systemd. As that is the last thing the script does, adding an interactive program does not pose a problem.

``` console
# sed -i "s,exec /.*systemd,exec /$BASH," $INIT
```

### Starting the install

Now we are able to chroot into the NixOS system used for installation. *You may get several warnings and errors, but you can safely ignore them unless they are fatal.* If you're installing from Arch, you may need to remove the mount call that tries to make / private in the same init script.

Using chroot:

``` console
# chroot . /$INIT
```

Using pivot_root:

``` console
# mkdir old_root
# mount --make-rprivate /
# pivot_root . old_root
# $INIT
```

**Further commands to be executed in the chrooted environment will be prefixed with "# (chroot)"**.

The next steps are the same as with classical installation methods. Create a suitable NixOS [configuration](http://nixos.org/nixos/manual/#ch-configuration) and start the build.

``` console
# (chroot) mount /dev/sda3 /mnt
# (chroot) nixos-generate-config --root /mnt
# (chroot) nano /mnt/etc/nixos/configuration.nix
```

Before executing nixos-install you might want to run nixos-checkout to obtain the most recent version of packages to be installed into your NixOS system. You might need to copy /etc/resolv.conf from the host to the target system.

``` console
# (chroot) NIX_PATH="nixpkgs=channel:nixos-21.11" nixos-install
```

Now your system should be set up. Be sure to change the root password to be able to login and double check that /mnt/boot/grub/menu.lst is present and looks sensible.

``` console
# (chroot) passwd
```

Finally, if you instructed nix not to overwrite your existing boot loader, manually copy the menu.lst entries into your existing system's GRUB menu.lst.

Once you're done tweaking, exit the chroot (exit or ctrl-d will) and reboot. With any luck, you will have new choices in the GRUB menu to choose from.

## Running the LiveCD installer from disk

In this section we will install NixOS by transfering the installer from the ISO to a bootable partition and then running it.

**WARNING**

This approach relies on merging the LiveCD image with the contents of your working partition, so several limitations apply:

- the target partition needs to have enough free space for both the working partition (/dev/sda2) and the uncompressed nix store from the LiveCD
- /etc will be merged, so your current settings can interfere with the final installation steps

### Unpacking the ISO image

``` console
# wget https://channels.nixos.org/nixos-24.05/latest-nixos-minimal-x86_64-linux.iso # get the latest iso (URL might change!)
# modprobe loop
# mount -o loop latest-nixos-minimal-x86_64-linux.iso ~/inst
# # mount /dev/sda1 # mount the /boot partition if you have it
# cp ~/inst/boot/bzImage /boot/nixos-livecd-bzImage
# cp ~/inst/boot/initrd /boot/nixos-livecd-initrd
# cp ~/inst/nix-store.squashfs /nix-store.squashfs
```

### Modifying your bootloader's config

Look at some_dir/boot/grub/grub.cfg. This is Grub-2 main config file of the ISO. Locate the NixOS menuentry section:

    menuentry "NixOS Installer / Rescue" {
      linux /boot/bzImage init=/nix/store/p5n72ay1c1wx4wry90zabr8jnljpdzgx-nixos-0.2pre4601_1def5ba-48a4e91/init root=LABEL=NIXOS_0.2pre4601_1def5ba-48a4e91
      initrd /boot/initrd
    }

The goal is to tell your bootloader to boot /nixos-livecd-bzImage with correct init argument.

#### GRUB 1

To setup grub-1, edit your /boot/grub/menu.lst (or equivalent). Add following lines to the config:

    title NixOS LiveCD
    kernel /nixos-livecd-bzImage init=/nix/store/p5n72ay1c1wx4wry90zabr8jnljpdzgx-nixos-0.2pre4601_1def5ba-48a4e91/init root=/dev/sda2 splash=verbose vga=0x317
    initrd /nixos-livecd-initrd

Note, that hash should match with what you have seen in some_dir/grub/grub.cfg

Go to the reboot section

#### GRUB 2

A grub entry for ubuntu might look like this:

    menuentry "NixOS Installer / Rescue" {
      linux /nixos-livecd-bzImage init=/nix/store/p5n72ay1c1wx4wry90zabr8jnljpdzgx-nixos-0.2pre4601_1def5ba-48a4e91/init root=/dev/sda2
      initrd /nixos-lived-initrd
    }

#### Other bootloaders

Should also work. Please add instructions here.

### Booting into LiveCD

Reboot. Select "NixOS LiveCD" from the bootloader menu. If everything is OK, you will see Login prompt asking you to login as root with empty password. ''DO NOT TRUST IT BLINDLY. You probably have your /etc mounted from /dev/sda2 so it contains your old passwd (as well as LiveCD stuff merged into by the means of UnionFS). So if empty password is not working, try your old root password.

Thats it. Now follow the manual (Alt-F8), mount /dev/sda3 as /mnt, do nixos-option and so on.

## Installing from another distribution, on the same partition, with no installation medium

*Not recommanded for NixOS beginners but not super risky either*

With this method, you can install NixOS on the same partition as another distribution and boot into it either via kexec or via dual boot.

There is no installation device involved, NixOS gets installed directly from Nix.

The host OS lives in / while NixOS lives in /nix and /nixos. Both OSs can continue being used in parallel indefinitely, sharing the same /nix/store and possibly other mounts (/home, etc.).

This can be used on a local computer or on a VPS (including those which have very little RAM).

This method is intended to provide an alternative to NIXOS_LUSTRATE, a deprecated feature of NixOS.

For the sake of this demonstration, we will assume the host OS is Debian and it boots using GRUB (as is the case for Vultr VPSs) but this should work with other combos.

#### Setting up Nix (in /nix)

Can be done the usual way with the curl \| bash installer (we prefer multi-users here) but since we're on Debian:

``` bash
apt-get install nix-bin kexec-tools
```

We also set up the relevant channel:

``` bash
NIX_CHANNEL="nixos-26.11"
nix-channel --remove nixpkgs
nix-channel --add "https://nixos.org/channels/$NIX_CHANNEL" nixos
nix-channel --update
```

#### Setting up NixOS (in /nixos)

``` bash
nix-shell \
  -I nixpkgs=$HOME/.nix-defexpr/channels/nixos \
  -p nixos-install-tools \
  --command "nixos-generate-config --root /nixos"

touch /nixos/etc/NIXOS
```

Setup your NixOS configuration as you normally would, in /nixos/etc/nixos. If this is a VPS, don't forget SSH, firewall, your public key, etc.

###### SSH server key sharing

If you're feeling adventurous, you can share SSH server keys between the two distros in order to avoid MITM warnings (Of course the symlinks will appear invalid when inspected from the Debian side):

``` bash
mkdir -p /nixos/etc/ssh
for f in /etc/ssh/ssh_host_* ; do ln -vsf /host-root$f /nixos$f ; done
```

##### Filesystems config

The key part that's specific to this method is the filesystem setup:

``` nixos
let
  efiPartition = "/dev/disk/by-uuid/...blah...";
  rootPartition = "/dev/disk/by-uuid/...blah...";
in
{
  fileSystems."/" = {
    device = rootPartition;
    fsType = "ext4";
    options = [ "X-mount.subdir=/nixos" ];
  };

  fileSystems."/nix" = {
    device = rootPartition;
    fsType = "ext4";
    options = [ "X-mount.subdir=/nix" ];
    neededForBoot = true;
  };

  fileSystems."/host-root" = {
    device = rootPartition;
    fsType = "ext4";
  };

  fileSystems."/boot/efi" = {
    device = efiPartition;
    fsType = "vfat";
    options = [
      "fmask=0077"
      "dmask=0077"
    ];
  };
}
```

This is how /nixos becomes / on nixos, but /nix remains /nix, and the old / becomes /host-root (so both OSs can see each other). Physically, /nixos /nix and /host-root are all on the same ext4 partition.

##### Bootloader config

Also important is the bootloader setup (unless you are going to stick to kexec). Since Debian is using GRUB here:

``` nixos
  boot.loader.grub.fsIdentifier = "provided"; # So that we can run switch-to-configuration boot from the host distro
  boot.loader.grub.storePath = "/nix/nix/store"; # Little hack because grub doesn't know about subdir
  boot.loader.grub.enable = true;
  boot.loader.grub.devices = [ "nodev" ];
  boot.loader.efi.canTouchEfiVariables = true;  # Not sure if this matters
  boot.loader.efi.efiSysMountPoint = "/boot/efi";
```

##### Build it

Then you materialise the NixOS system like so:

``` bash
SYSTEM=$(nix-build \
  -I nixpkgs=$HOME/.nix-defexpr/channels/nixos \
  -I nixos-config=/nixos/etc/nixos/configuration.nix \
  '<nixpkgs/nixos>' \
  -A system)

nix-env --set $SYSTEM -p /nix/var/nix/profiles/system
```

#### Booting into NixOS

##### Kexec

The least risky way to do it is via kexec:

``` bash
SYSTEM=$(readlink -f /nix/var/nix/profiles/system)
kexec -l $SYSTEM/kernel --initrd=$SYSTEM/initrd --command-line="init=$SYSTEM/init $(cat $SYSTEM/kernel-params)"
sync && systemctl kexec
```

You can iterate by editing the config and rerunning the above commands rather risklessly.

##### Dual boot

To setup dual boot you can run this from the Debian side:

``` bash
mount --bind /nix /nixos/nix  # Needed for nixos-enter
nix-shell -I nixpkgs=/root/.nix-defexpr/channels/nixos -p nixos-install-tools \
    --command 'nixos-enter --root /nixos --command "NIXOS_INSTALL_BOOTLOADER=0 /nix/var/nix/profiles/system/bin/switch-to-configuration boot"'

cat >/etc/grub.d/11_nixos << EOF
#!/bin/sh
echo 'source (\$root)/nixos/boot/grub/grub.cfg'
EOF
chmod 755 /etc/grub.d/11_nixos
update-grub
```

Or if you're feeling lucky you can boot on NixOS by default:

``` bash
mv -v /etc/grub.d/11_nixos /etc/grub.d/09_nixos && update-grub
```

Rebooting, you should see something like: ![NixOS/Debian dual booting on the same partition](NixOS_vs_Debian.png "NixOS/Debian dual booting on the same partition")

##### Troubleshooting

If you run until issues in the early stages of booting, you'll want to be able to drop into a shell in the initrd. For this you'll need to turn on

``` nixos
  boot.initrd.systemd.emergencyAccess = true;
```

For instance, nixos-generate-config sometimes fails to detect the correct list of kernel modules to load in the initrd. You might have to specifically those by hand in hardware-configuration.nix. Specifically, when trying this procedure on Ubuntu/Arch/Fedora VPS on Vultr, these 2 modules are sometimes missing:

``` nixos
boot.initrd.availableKernelModules = [ "ahci" "xhci_pci" "virtio_pci" /* These two are sometimes missing: */ "sr_mod" "virtio_blk" ];
```

Also, if you have a LUKS-encrypted home your setup will require some extra care.

#### Fully scripted install

Available at [<https://github.com/obadz/nixos-invade>](https://github.com/obadz/nixos-invade/tree/master).

#### Dropping one distro

##### Deleting NixOS

Changed your mind about running NixOS on this system? From Debian:

``` bash
rm -rf /nixos /etc/grub.d/*_nixos
update-grub
```

##### Deleting the host OS

From NixOS:

``` bash
cd /host-root
rm -rf !(boot|nix|nixos)

# Cleanup boot, careful with that one
# First edit /boot/efi/EFI/YOUR_HOST_DISTRO/grub.cfg to look for /nixos/boot/grub.cfg instead of /boot/grub.cfg
# then:
rm -rf /host-root/boot                                                                                                                                                                                                                                                             
```

You will need to carve out/move SSH server keys if they were shared and also be careful if you were sharing a swap file. Clean up inside the /boot is possible but requires care.

#### Notes on tested combos

- Debian on Vultr works in 12/2026 out of the box
- Ubuntu on Vultr works in 12/2026 with the added caveat that you must manually add sr_mod & virtio_blk to boot.initrd.availableKernelModules
- ArchLinux on Vultr works in 12/2026 with the added caveats that you must manually add virtio_blk to boot.initrd.availableKernelModules and update-grub is replaced by grub-mkconfig -o /boot/grub/grub.cfg. Also for some reason pacman -S nix didn't work so had to install with curl\|bash.
- Fedora on Vultr works in 12/2026 with the added caveats that you must manually add sr_mod & virtio_blk to boot.initrd.availableKernelModulesboot and update-grub is replaced by grub2-mkconfig -o /boot/grub2/grub.cfg. Also, the whole grub setup in Fedora seems to have an impedance mismatch with NixOS in the grub cfg you can't source the NixOS grub.cfg due to font issues. Instead you must use menuentry "NixOS" --id nixos { configfile (\$root)/nixos/boot/grub/grub.cfg } and, if you want to boot on NixOS by default: grub2-set-default nixos
- Alphine Linux on Vultr worked fine in 12/2026 in dual boot but had no Kexec and couldn't share SSH keys with NixOS for some reason

<a href="Category:Tutorial" class="wikilink" title="Category:Tutorial">Category:Tutorial</a>
