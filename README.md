# Jukekeryx

> *A live-hybrid USB that boots anywhere, preserves your work, and outlives NAND.*

---
<p align="center">
  <img src="Jukekeryx-logo.png" alt="Jukekeryx-logo" width="420">
</p>

<p align="center">
  <img alt="License" src="https://img.shields.io/badge/License-GPLv3-blue.svg?style=for-the-badge">
  <img alt="Language" src="https://img.shields.io/badge/Language-Free%20Pascal-blue.svg?style=for-the-badge">
  <img alt="Platform" src="https://img.shields.io/badge/Platform-Linux%20%7C%20Windows%20%7C%20macOS-lightgrey.svg?style=for-the-badge">
  <img alt="Status" src="https://img.shields.io/badge/Status-WIP-orange.svg?style=for-the-badge">
</p>

---

## What

Jukekeryx is a live-hybrid USB architecture. The base system is a read-only squashfs from a standard distro ISO. Your changes — packages, configs, data — live on an overlay persistence partition. The firmware sees what it expects. You get a portable system that works on MBR legacy, UEFI pure, and everything between.

- **Boots anywhere** — MBR legacy, pure UEFI, CSM, BIOS, whatever the client has.
- **Remembers everything** — configs, packages, data, dotfiles survive across ISO rebirths.
- **Outlives NAND** — squashfs is read-only. Only the persistence partition takes writes.
- **No fragile automation** — no hooks, no scripts that break on `apt upgrade`, no castles of cards.

> **What is persistence?** The ISO's squashfs (read-only) is overlaid with a read-write partition. Your changes survive reboots. The base ISO remains untouched. Think of it as a transparency sheet over a printed page.

---

## The Hard Truth

You want three things. You get two.

| Want | Live-hybrid ISO | "Real" install on USB |
|------|----------------|----------------------|
| Boot everywhere (MBR + UEFI) | ✅ Native | ❌ Firmware-dependent |
| `apt upgrade` for kernels | ❌ Frozen in squashfs | ✅ Native |
| NAND longevity | ✅ Read-only base | ⚠️ Needs tmpfs, noatime, tuning |

**Jukekeryx picks the first and third.** The kernel is the price of admission.

The firmware is the enemy. A 2011 BIOS does not speak GPT. A 2023 UEFI pure may refuse DOS/MBR. `grub-install` saying "Installation finished. No error reported." means nothing when the machine stares back like a brick. The ISO hybrid format — ISO 9660 with El Torito, ISOLINUX, and GRUB EFI — is not a partition table. It is a 20-year-old trick that firmwares learned to read. It works because it does not fight the firmware. It speaks its language.

---

## The Catch — Kernel Upgrades

You cannot `apt upgrade` the kernel and expect it to boot. The new `linux-image` lands in your overlay's `/boot`, but GRUB/ISOLINUX inside the ISO is hardcoded to the kernel inside the read-only squashfs. It will never look at the new one.

**What `apt upgrade` DOES work for:** Firefox, libraries, tools, drivers (except kernel modules), your entire userland. Everything except the kernel.

**What does NOT work:** Kernel security patches do NOT apply live. The running kernel stays the original until you burn a new ISO. Plan accordingly.

---

## The Compromise

Every 6–12 months, burn a fresh ISO. Before you do:

```bash
# Save your state
dpkg --get-selections > ~/paquetes-instalados.txt   # Debian/Ubuntu family
rpm -qa > ~/paquetes-instalados.txt                 # Fedora/SUSE family
tar czf ~/home-backup.tar.gz ~/                     # Your data
cp -r /etc ~/etc-backup                             # System configs

# Download fresh ISO, verify
curl -O <distro>.iso
sha256sum -c <distro>.sha256

# Burn
dd if=<distro>.iso of=/dev/sdX bs=4M status=progress && sync

# Recreate persistence partition (see distro-specific steps below)
# Restore
apt-get dselect-upgrade    # Debian family
dnf install $(cat ~/paquetes-instalados.txt)  # Fedora family
```

15 minutes. Zero debugging at 3 AM on a client's machine because the firmware threw a tantrum over GPT.

> **Warning:** The persistence overlay is not a journaling filesystem. Always shut down cleanly (`shutdown -h now`). Yanking the USB live corrupts the overlay. Backup `/home` and `/etc` periodically — not optional.

> **Maintenance:** The overlay grows with every package installed. Run `apt autoremove && apt autoclean` regularly, or the overlay bloats like a 90s hard drive.

---

## What This Is For

| Use case | Why it fits |
|----------|-------------|
| **Audit / Purple Team on client site** | Your toolkit in persistence. Something breaks: reboot, base system is pristine. Zero footprint on client hardware. |
| **DFIR / incident response** | Read-only base does not contaminate evidence. Persistence stores only what you decide. Cleaner than touching the compromised disk with a live system. |
| **Standardized corporate image** | Master ISO, N identical USBs. One breaks: re-burn, 5 minutes, next. "Works on my machine" disappears from vocabulary. |
| **Borrowed or suspect hardware** | Your environment, your keys, your tools. Host sees nothing. You touch nothing on their disk. Zero footprint. Like you were never there. |
| **Destructive testing** | Fuzzing, aggressive configs, unaudited tools. If it blows up: reboot. The ISO base is your implicit snapshot, no hypervisor, no drama. |
| **Training / classroom** | Same ISO on 30 heterogeneous machines. Done: reset. No VMs, no licenses, no "my Windows won't let me install X". |

The pattern is always the same: **immutability is not the price you pay. It is the feature you want.** When you need a known, repeatable, clean environment that does not accumulate technical debt, the fixed kernel stops being a problem. It becomes the requirement.

---

## What This Is NOT For

- You need kernel 6.15+ for new hardware (WiFi, GPU drivers not in the ISO's kernel).
- You compile DKMS modules (VirtualBox, NVIDIA proprietary).
- You require full journaling filesystem guarantees.

For those cases: remaster the ISO, or use a standard full USB install. Jukekeryx makes no apologies.

- Remastering: [Debian Live Manual](https://live-team.pages.debian.net/live-manual/) or [live-build](https://salsa.debian.org/live-team/live-build)
- ISO loading without persistence: [Ventoy](https://ventoy.net)
- Full USB install: your distro's standard installer

---

## Solutions That Do Not Work

| Attempt | Why it fails |
|---------|--------------|
| Hook post-apt copying kernel to FAT32 partition | GRUB in the ISO has hardcoded the squashfs kernel path. Copying a new kernel elsewhere does not move the bootloader pointer. System always boots the old kernel. |
| Regenerating initramfs in the overlay | `update-initramfs` is disabled in live-boot: "running on read-only media". |
| kexec from initramfs | Fragile. Depends on firmware leaving hardware in a usable state. It does not. |
| Chainloading, rEFInd, magic scripts | Every layer is a failure point. On unknown hardware, it is suicide. |

Even copying the new kernel to a separate FAT32 partition fails: the ISO's initramfs has hardcoded live medium detection (LABEL=ISOIMAGE) and loads the kernel from the squashfs. Redirecting it requires rewriting the ISO's initramfs — which is remastering.

---

## Why This Architecture Wins

| Aspect | ISO Live + persistence | "Real" install on USB |
|--------|------------------------|----------------------|
| Years of maturity | 15+ (Debian Live since 2006) | Always a hack |
| Hardware tested | Everything that boots Linux | Whatever the firmware decides |
| Maintenance | Zero. Base is read-only. | Every kernel update is drama |
| Recovery | Re-burn ISO, keep your data | Reinstall from scratch, pray |
| NAND longevity | Squashfs never written. Persistence only for data. | Entire system is read-write. Needs tmpfs, noatime, and more prayers. |

Ventoy does the same with multiple ISOs: not magic, the same ISO hybrid trick. The difference: Ventoy loads generic ISOs. Jukekeryx is **your** customized system.

---

## Workflow

This project is in **manual validation phase**. No automation, no GUI, no promises.

### Phase 1 — Manual validation per distro

For each target distro:
1. Document step-by-step procedure
2. Create shell scripts for each critical operation
3. Define explicit **success criteria**: boots MBR ✅, boots UEFI ✅, persistence survives reboot ✅, backup/restore cycle ✅
4. Document failure modes

**Target order:** LMDE 7 → Debian → MX Linux → Kali → Fedora → openSUSE → Arch

### Phase 2 — Scripts and documentation

For each validated distro:
- `burn-iso.sh` — ISO verification and burn
- `create-persistence.sh` — Persistence partition setup
- `backup-state.sh` — Package list, home, configs
- `restore-state.sh` — Restore to fresh ISO
- `README.<distro>.md` — Distro-specific quirks and notes

### Phase 3 — Automation (future)

Only if Phase 1 validates across ≥3 distro families (e.g. Debian + Fedora + Arch).
- GUI tool in **Lazarus** (Free Pascal)
- Linux first. Windows second.
- No GUI committed until manual procedures are solid and documented.

---

## Contributing

This project is currently **single-maintainer analysis**.

- **Issues welcome:** Procedure corrections, distro validation reports, documentation improvements.
- **No PRs for automation scripts** until Phase 1 is complete.
- **No GUI discussions** until Phase 2 is complete.

---

## License

GPL v3 — as free as the soul it carries.
