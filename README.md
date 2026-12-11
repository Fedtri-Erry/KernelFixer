<div align="center">

# KernelFixer

**Fix a Linux system that won't boot, in one command, from a live USB.**

[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
![Shell: Bash](https://img.shields.io/badge/shell-bash-4EAA25.svg)
![Status: beta](https://img.shields.io/badge/status-beta-orange.svg)
[![Sponsor](https://img.shields.io/badge/sponsor-%E2%9D%A4-ea4aaa.svg)](https://github.com/sponsors/Fedtri-Erry)

</div>

<!-- TODO: put a demo GIF here, e.g. docs/demo.gif recorded with asciinema + agg -->

Your PC shows `grub rescue>`. Or `Kernel panic - not syncing: VFS: Unable to mount root fs`.
Or it drops you into an emergency shell, or just says *No bootable device*.

KernelFixer finds what's broken and fixes it. No forum threads. No typing 20 chroot commands by hand.

```text
:: Checking Debian GNU/Linux 12 (bookworm)
   Boot mode: UEFI   Family: debian   Bootloader: grub   EFI partition: /boot/efi
 [ !! ] fstab: / points to UUID=1111-dead-beef, which doesn't exist
 [ !! ] Kernel vmlinuz-6.1.0-18-amd64 has no initramfs
 [ !! ] GRUB config points to an old/different root disk

   Found 3 problems. Choose 'Repair everything' to fix them.
```

## See it work



https://github.com/user-attachments/assets/ecea07c8-1178-442b-a9c7-193542b9e26e




A Debian VM boots into `Kernel panic - not syncing: VFS: Unable to mount root fs`. KernelFixer runs from a live USB, finds the missing initramfs and rebuilds it, and the PC boots again. It's one uncut screen recording.

New to this? Read the **[step-by-step tutorial](TUTORIAL.pdf)**.

## Quick start

1. Boot **any** Linux live USB (Ubuntu, Mint, Fedora, Arch ISO and so on).
   If your system uses UEFI, boot the USB in **UEFI mode** too.
2. Connect to the internet (only needed to reinstall a kernel).
3. Download **[KernelFixer-v0.1.0.zip](https://github.com/Fedtri-Erry/KernelFixer/releases/download/v0.1.0/KernelFixer-v0.1.0.zip)**, unzip it, open a terminal in the folder and run:

```bash
sudo ./kernelfixer
```

Or download it straight from the terminal:

```bash
curl -LO https://raw.githubusercontent.com/Fedtri-Erry/KernelFixer/main/kernelfixer
chmod +x kernelfixer
sudo ./kernelfixer
```

KernelFixer finds your installed system, checks it, and shows a menu. Pick **2) Repair everything**, then reboot.

## What it fixes

| Symptom | What KernelFixer does |
|---|---|
| `grub rescue>` / `grub>` prompt / `error: no such device` | Reinstalls GRUB and rebuilds its menu |
| *No bootable device* / Linux missing from the boot menu | Reinstalls the bootloader and its UEFI boot entry |
| `Kernel panic - VFS: Unable to mount root fs` | Rebuilds the missing or broken initramfs |
| Emergency shell / `A start job is running for /dev/disk/by-uuid/...` | Fixes `/etc/fstab` entries that point to disks that no longer exist |
| Update was interrupted (power cut, closed terminal) | Finishes package setup (`dpkg --configure -a`), clears pacman's stale lock and reinstalls the kernel |
| Filesystem errors | Runs `e2fsck` / `xfs_repair` before mounting |
| EFI partition missing from fstab | Finds it, mounts it and adds it back |

It also warns you about a full `/boot` and about booting the USB in the wrong mode (BIOS vs UEFI).

## Supported

**Distros:** Debian, Ubuntu, Linux Mint, Pop!_OS, Arch, Manjaro, EndeavourOS, Fedora, RHEL/Alma/Rocky, openSUSE, Void, Alpine, Gentoo (partial) and most distros based on these.

**Bootloaders:** GRUB (BIOS + UEFI, including Fedora/openSUSE Secure Boot shim), systemd-boot, Limine.

**Storage:** ext4, btrfs (`@`, `root` subvolumes), xfs, LVM, software RAID and LUKS encryption (it asks for your password and unlocks it).

## Tested

**Test 1: kernel panic.** We deleted the initramfs from a Debian 12 VM, which then booted into a real `Kernel panic - VFS: Unable to mount root fs`. We ran `kernelfixer` from a live USB and chose *Repair everything*. The VM booted normally again. This is the run in the video.

**Test 2: everything broken at once.** Also on the official **Debian 12 VM image** (GPT disk with BIOS + EFI partitions). We broke it with all of these at once:

- GRUB boot code and core image wiped, so the PC said *"Booting from Hard Disk..."* and hung
- `/boot/grub` deleted
- initramfs deleted
- fstab root and swap pointing at disks that don't exist

KernelFixer ran from a second "live USB" disk with `--auto`, found all 4 problems and fixed all 4. The VM then booted straight to the login prompt as fast as before it was broken.

Want to help? Test it on your distro in a VM and [report how it went](https://github.com/Fedtri-Erry/KernelFixer/issues).

## Options

```text
sudo ./kernelfixer [options]

  -r, --root DEV       the broken system's root partition (e.g. /dev/sda2)
  -d, --root-dir DIR   use a system you already mounted at DIR
  -a, --auto           repair everything without asking
  -y, --yes            answer yes to every question
  -n, --dry-run        show what would be done, change nothing
      --diagnose       only look for problems, then quit
      --no-fsck        skip the filesystem check
```

Not sure? Start with a dry run. It mounts your disk read-only and only *shows* what it would do:

```bash
sudo ./kernelfixer --dry-run
```

## Is it safe?

- It **never formats or deletes partitions**.
- `/etc/fstab` is backed up before any change (`fstab.kernelfixer-DATE`).
- It won't overwrite another OS's fallback bootloader (for example Windows's `EFI/BOOT/BOOTX64.EFI`).
- It won't install a BIOS bootloader onto a UEFI system by accident.
- Everything it runs is printed on screen and saved to `/tmp/kernelfixer.log`.
- When it's done, it unmounts everything cleanly.

Still, it's beta software working on a broken system. **If you have important files, copy them off first.** You can do that from the same live USB.

## Requirements

None. It's a single Bash script, and every Linux live USB already has what it needs (`util-linux`, `coreutils`).

## FAQ

**Windows disappeared from GRUB after the fix.**
New GRUB versions turn off `os-prober` by default. Add `GRUB_DISABLE_OS_PROBER=false` to `/etc/default/grub` using menu option 8 (shell), then run option 6.

**It says the live USB is in BIOS mode.**
Reboot and pick the USB entry that starts with **UEFI:** in your PC's boot menu (usually F12, F11, F8 or Esc).

**My problem isn't fixed.**
Open an [issue](https://github.com/Fedtri-Erry/KernelFixer/issues) and attach `/tmp/kernelfixer.log`. Every new case helps make KernelFixer better.

## Contributing

Bug reports, distro testing and pull requests are very welcome. Please run `shellcheck kernelfixer` before you send a pull request.

Testing on real hardware is the most useful thing you can do: break a VM, run KernelFixer, and tell us what happened.

## Support the project

KernelFixer is free and always will be. If it saved your system (or your weekend), you can help keep it going:

- ❤️ [Sponsor on GitHub](https://github.com/sponsors/Fedtri-Erry)
- ⭐ Star the repo. It helps other people find it.

## License

[MIT](LICENSE) © Fedtri-Erry
