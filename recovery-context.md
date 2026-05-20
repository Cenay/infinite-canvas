# Ubuntu Laptop Recovery — Context Handoff

> **Purpose:** Bring a fresh Claude Code session up to speed on a multi-session recovery effort for cenay's Ubuntu laptop. Earlier Claude sessions installed NVIDIA drivers to fix Zoom screen-tearing and broke the system progressively. This document captures everything discovered, attempted, and learned so subsequent work doesn't repeat dead ends or undo working fixes.

---

## 0. Immediate Emergency State (as of last update)

User just rebooted after a previous Claude Code session removed the NVIDIA blacklist. System is now **hung at the ASUS/Ubuntu splash screen with a frozen wheel** on kernel 6.17.0-23-generic. ACPI errors visible during boot (`\_TZ.THRM`, `\_SB.IETM._OSC` AE_NOT_FOUND) — these are **harmless firmware quirks**, not the cause.

**Recovery steps from this state (in order of preference):**

1. **Try TTY first** (no reboot needed): `Ctrl+Alt+F3` (then `F2`, `F4`, `F5`, `F6`). If any TTY responds, log in as `cenay`, re-create the blacklist, rebuild initramfs, and we're back to the known-good state.
2. **If no TTY**: hard power off (hold power 10 s) → boot → at GRUB → **Advanced options for Ubuntu** → **Ubuntu, with Linux 6.17.0-23-generic (recovery mode)** → blue recovery menu → **root** → drop to root shell.
3. **Restore known-good state from root shell:**
   ```bash
   mount -o remount,rw /
   cat > /etc/modprobe.d/blacklist-nvidia-temp.conf << 'EOF'
   blacklist nvidia
   blacklist nvidia_drm
   blacklist nvidia_uvm
   blacklist nvidia_modeset
   blacklist nouveau
   EOF
   update-initramfs -u -k 6.17.0-23-generic
   reboot
   ```
4. After reboot, expect: GRUB menu → auto-boots 6.17.0-23-generic → GUI partially loads but is broken → switch to TTY3 with `Ctrl+Alt+F3` → log in.

---

## 1. Hardware

| Component | Details |
|---|---|
| Laptop | ASUS (manufacturer logo: "IN SEARCH OF INCREDIBLE") |
| CPU | Intel Raptor Lake-P |
| iGPU | Intel Raptor Lake-P UHD Graphics (rev 04) — PCI `0000:00:02.0` |
| dGPU | NVIDIA AD106M [GeForce RTX 4070 Max-Q / Mobile] (rev a1) — PCI `0000:01:00.0` — Ada Lovelace architecture |
| OS Disk | WD Green SN350 2TB **NVMe** |
| Code Disk | Samsung Portable SSD T7 4TB, **USB-attached**, label "SSD", appears as `/dev/sda1` (ext4) |
| OS | Ubuntu 24.04.4 LTS |
| Username | `cenay` |

## 2. Installed Kernels

| Version | Status |
|---|---|
| `6.17.0-29-generic` | **Fails to boot** — drops to BusyBox initramfs (NVMe controller not detected) |
| `6.17.0-23-generic` | Boots; GUI is broken (GNOME Shell partially loads); **TTY works** |
| `6.17.0-22-generic` | Likely similar to 6.17.0-23, not extensively tested |

## 3. Problem Timeline

### Origin
- User had screen tearing in Zoom on dual-monitor setup; system felt sluggish.
- Asked Claude for help; previous session installed "new NVIDIA driver."
- Over ~6 prior sessions, many files changed (user didn't follow all changes); second monitor lost, system got worse.
- Final prior session promised "you'll be on Intel with both monitors after reboot."
- Reboot dropped user to **BusyBox initramfs** prompt.

### Phone-based Recovery (this conversation)
- User contacted Claude from phone, sent photos of BusyBox prompt.
- Diagnosed: `cat /proc/cmdline` showed root UUID `b28ecdfa-00c8-4648-98da-bb7f3765c8a0`; `blkid` only showed `/dev/sda1` (USB SSD). NVMe disk invisible to kernel.
- Firmware boot picker **did** see "Ubuntu (WD Green SN350 2TB)" — so hardware/firmware fine.
- Booted 6.17.0-23 (non-recovery): hung at splash.
- Booted 6.17.0-23 (**recovery mode → root shell**): got working shell.
- Applied initial fix (see §5).

### After Initial Recovery
- 6.17.0-29-generic: still drops to BusyBox.
- 6.17.0-23-generic: boots to desktop background and dock, but GNOME Shell Activities/terminal/launcher don't open. **TTY3 works.**

### New Claude Code Session on Laptop (most recent)
- User installed Claude Code on the laptop and started a fresh session.
- That session: iterated through display settings, concluded the blacklist was blocking the second monitor, made "a couple of changes to make it more stable," then **removed `/etc/modprobe.d/blacklist-nvidia-temp.conf`**.
- Rebooted → hung at ASUS/Ubuntu splash (current state).

---

## 4. Diagnostic Findings

### 4a. Why 6.17.0-29 drops to BusyBox

From inside the BusyBox initramfs:

- `cat /proc/cmdline` → `BOOT_IMAGE=/boot/vmlinuz-6.17.0-29-generic root=UUID=b28ecdfa-... ro quiet splash` (clean, nothing suspicious)
- `blkid` → only `/dev/sda1` (the USB SSD). **NVMe drive completely absent.**
- `find /lib/modules -name "nvme*"` → all expected files present (`nvme.ko.zst`, `nvme-core.ko.zst`, `nvme-fc.ko.zst`, `nvme-fabrics.ko.zst`, `nvme-keyring.ko.zst`, `nvme-auth.ko.zst`, plus `nvmet*` targets).
- `modprobe nvme_core && modprobe nvme` → **no errors**.
- `cat /proc/modules | grep nvme` after modprobe → all four modules show `Live` (`nvme`, `nvme_core`, `nvme_keyring`, `nvme_auth`).
- `ls /dev/nvme*` → **still "no such file or directory."**
- `dmesg | tail -30` after manual load → **zero nvme controller activity**. No `nvme nvme0: pci function …` lines.
- `echo 1 > /sys/bus/pci/rescan` → no new dmesg lines, no device appears.

**Conclusion:** The nvme driver is present and loadable, but the kernel never enumerates the NVMe controller on the PCI bus during early boot. Manually loading the module after the fact doesn't recover this because the PCI binding window has closed. Possibilities:
- Driver loads *after* PCI device is enumerated and not bound on subsequent rescans
- Some upstream module dependency missing from initramfs early-load order
- A kernel parameter or modprobe option silently disabling it
- Initramfs `MODULES=most` setting suggests config is fine, but actual auto-load timing is wrong

### 4b. Why 6.17.0-23 hangs at splash without the blacklist

NVIDIA module loads on boot, fails to initialize cleanly with this hardware/driver combination, and hangs early userspace. We never got a clean dmesg/journal of the hang because the system is unresponsive at that point. Adding the blacklist (preventing the nvidia kernel module from loading entirely) **bypasses** the crash but also disables the second monitor (which is wired through the dGPU on this laptop).

### 4c. NVIDIA package state

`prime-select query` → `intel` (changed from `on-demand` during recovery)

`dkms status`:
```
nvidia/580.142, 6.17.0-22-generic, x86_64: installed
nvidia/580.142, 6.17.0-23-generic, x86_64: installed
v4l2loopback/0.12.7, 6.17.0-22-generic, x86_64: installed
v4l2loopback/0.12.7, 6.17.0-23-generic, x86_64: installed
```

**Notably missing:** no `nvidia/580.142, 6.17.0-29-generic` DKMS build. However, `linux-modules-nvidia-580-open-6.17.0-29-generic` **is** installed as a prebuilt package (verified via `dpkg -l`). Whether the prebuilt actually works is unverified.

`dpkg -l | grep -i nvidia` shows (truncated highlights):
- `nvidia-driver-580-open` family installed (the open kernel module variant)
- `nvidia-dkms-580-open`, `nvidia-kernel-source-580-open`, `xserver-xorg-video-nvidia-580`
- Many `rc` (config remnants) entries for old `nvidia-*-570` packages — leftover from a previous purge of 570 series
- `linux-modules-nvidia-580-open-{6.14.0-29, 6.17.0-29}-generic` installed
- `linux-modules-nvidia-570-open-*` for many kernels in `rc` state

**Important:** RTX 4070 Mobile (Ada Lovelace, AD106M) **is** supported by the `-open` kernel module variant. The driver variant is correct for the hardware. Something else is making it crash.

### 4d. Initramfs config (was unchanged from default)

```
/etc/initramfs-tools/initramfs.conf — non-comment lines:
  MODULES=most
  BUSYBOX=auto
  COMPRESS=zstd
  DEVICE=
  NFSROOT=auto
  RUNSIZE=10%
  FSTYPE=auto
```

`MODULES=most` should include nvme. So initramfs config isn't the blocker for nvme presence — only for *early load order*.

### 4e. GRUB state (before & after our changes)

**Before this conversation:**
```
GRUB_DEFAULT=0
GRUB_TIMEOUT_STYLE=hidden
GRUB_TIMEOUT=0
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash"
GRUB_CMDLINE_LINUX=""
```

**After (currently):**
```
GRUB_DEFAULT="Advanced options for Ubuntu>Ubuntu, with Linux 6.17.0-23-generic"
GRUB_TIMEOUT_STYLE=menu
GRUB_TIMEOUT=5
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash"
GRUB_CMDLINE_LINUX=""
```

`update-grub` ran cleanly; all three kernels enumerated; backup saved to `/etc/default/grub.bak`.

---

## 5. What Was Tried — Working

| Action | Result |
|---|---|
| Booted 6.17.0-23 recovery mode → root shell | ✅ working shell, sudo not needed |
| `mount -o remount,rw /` | ✅ filesystem writable |
| `prime-select intel` | ✅ switched from `on-demand` to `intel` |
| Created `/etc/modprobe.d/blacklist-nvidia-temp.conf` blacklisting `nvidia, nvidia_drm, nvidia_uvm, nvidia_modeset, nouveau` | ✅ effective until the laptop Claude session removed it |
| `update-initramfs -u -k all` | ✅ rebuilt all initramfs; let 6.17.0-23 reach GUI/TTY (with blacklist) |
| `update-grub` | ✅ no errors; menu now visible 5s |
| Pinning GRUB default to 6.17.0-23-generic | ✅ confirmed via `grep TIMEOUT /etc/default/grub` |
| `Ctrl+Alt+F3` to reach TTY | ✅ works when GUI is broken-but-running |
| Logging in as `cenay` on TTY | ✅ |
| `lspci`, `dkms status`, `uname -r`, etc. | ✅ all reporting expected values |

## 6. What Was Tried — Failed / Didn't Help

| Action | Why it didn't work |
|---|---|
| `modprobe nvme` in BusyBox after boot | Module loads but no `/dev/nvme*` ever appears — PCI binding window is gone |
| `echo 1 > /sys/bus/pci/rescan` | No new devices appear in `dmesg` or `/dev` |
| `update-initramfs -u -k all` (hoping to add missing nvme module) | Modules were already present; problem is load-order/timing, not absence |
| Booting 6.17.0-29 after all our fixes | Still drops to BusyBox |
| Removing the blacklist (done by laptop Claude session, NOT by phone session) | Re-introduced the splash hang on 6.17.0-23 |
| Booting non-recovery 6.17.0-23 *before* blacklist was applied | Hung at splash same as now |

## 7. Constraints — DO NOT

1. **DO NOT** change `GRUB_DEFAULT` away from `"Advanced options for Ubuntu>Ubuntu, with Linux 6.17.0-23-generic"` until 6.17.0-29 is verified to boot cleanly end-to-end.
2. **DO NOT** set `GRUB_TIMEOUT=0` or `GRUB_TIMEOUT_STYLE=hidden`. We need a visible menu so the user can recover.
3. **DO NOT** delete `/etc/default/grub.bak`.
4. **DO NOT** remove `/etc/modprobe.d/blacklist-nvidia-temp.conf` until the underlying NVIDIA crash is actually fixed and verified. (The previous Claude Code session removed it prematurely; that is what's causing the current hang.)
5. **DO NOT** run `update-initramfs -u -k all` casually — it rebuilds all kernels' initramfs and can mask which kernel needs targeted intervention. Prefer `-u -k 6.17.0-XX-generic`.
6. **DO NOT** purge NVIDIA packages without dry-running first (`apt --simulate purge ...`) and confirming dependencies don't drag in things you need.
7. **DO NOT** assume a fix worked until you can both (a) reach a TTY and (b) inspect `journalctl -b 0` after the new boot. "It booted" ≠ "it boots cleanly."
8. **DO NOT** experiment with display/Xorg/GDM changes without confirming you can fall back to a working TTY first.

## 8. Lessons Learned

1. **The blacklist is a symptom suppressor.** It hides the fact that the NVIDIA driver crashes on load. Removing it without first fixing the crash will hang the system again. **Fix the crash first, then remove the blacklist.**
2. **The nvme initramfs issue and the NVIDIA hang are separate problems** — one is about 6.17.0-29 (storage driver not binding to PCI controller in time), one is about graphics (the dGPU driver crashing on init). Don't conflate them.
3. **Ada Lovelace is supported by `-open`**, so the driver variant isn't the culprit. The issue is execution, not selection.
4. **DKMS didn't build for 6.17.0-29-generic**, but the prebuilt module is installed. Either the prebuilt is broken, or some other component (firmware, configuration) is missing for that kernel specifically.
5. **GRUB pinning + visible menu = the single most important safety net.** With it, the user can always recover via the menu. Without it, they're back to BusyBox.
6. **TTY (Ctrl+Alt+F3) is your best friend** when GNOME Shell is broken. The system can be fully functional underneath a broken GUI.
7. **Six iterations of incremental fixes on a graphics driver without a working rollback path is how you end up at BusyBox.** Always know the rollback before you "fix" anything.

## 9. Suggested Next Steps (Priority Order)

### 9.1 Recover from current splash hang (immediate)
See §0 above — TTY first, then recovery mode if needed, then restore blacklist.

### 9.2 Diagnose *why* NVIDIA crashes (before removing the blacklist again)

```bash
# After a failed boot, from a recovered TTY or recovery shell:
journalctl -b -1 --no-pager -p err > /tmp/last-boot-errs.log
journalctl -b -1 --no-pager | grep -iE "nvidia|nouveau|drm|gdm" > /tmp/last-boot-nvidia.log
cat /var/log/Xorg.0.log 2>/dev/null | grep -iE "nvidia|error|warn"
dmesg -T | grep -iE "nvidia|firmware" 

# Secure boot status (signed-module mismatch is a common cause)
mokutil --sb-state

# Try loading nvidia manually in safe state and watch:
sudo rmmod nvidia_drm nvidia_modeset nvidia_uvm nvidia 2>/dev/null
sudo modprobe nvidia
dmesg -T | tail -50
# If it errors here, the dmesg will tell you exactly why
```

Common root causes for "module loads but display crashes":
- Secure Boot rejecting unsigned DKMS-built module
- Missing firmware in `/lib/firmware/nvidia/580.*/`
- Wrong `nvidia-drm.modeset` setting (try both `modeset=1` and `modeset=0`)
- xorg.conf left over from previous session forcing wrong driver
- Kernel parameter `nomodeset` somewhere

### 9.3 Diagnose 6.17.0-29 NVMe initramfs issue
```bash
# Compare working initramfs vs broken one:
lsinitramfs /boot/initrd.img-6.17.0-23-generic | grep -E "nvme|pci"
lsinitramfs /boot/initrd.img-6.17.0-29-generic | grep -E "nvme|pci"

# If nvme is in 6.17.0-23 but not 6.17.0-29, force-include it:
echo "nvme" | sudo tee -a /etc/initramfs-tools/modules
echo "nvme_core" | sudo tee -a /etc/initramfs-tools/modules
sudo update-initramfs -u -k 6.17.0-29-generic
# Then test boot. DO NOT change GRUB default until it works.
```

### 9.4 Clean up residual packages

```bash
# See what's leftover from prior installs/purges:
dpkg -l | grep ^rc
# If safe to remove (read the list first), then:
sudo apt purge $(dpkg -l | grep ^rc | awk '{print $2}')
sudo apt autoremove
```

### 9.5 Stretch: consider proprietary driver instead of -open

Open-kernel-module on hybrid laptops has more edge cases than the proprietary blob. If 580-open keeps crashing, consider:
```bash
sudo apt purge nvidia-driver-580-open nvidia-dkms-580-open nvidia-kernel-source-580-open \
  linux-modules-nvidia-580-open-*
sudo apt install nvidia-driver-580   # the non-open variant
```
Doing this requires (a) confirming purge won't take down what you need, (b) having the blacklist in place during the switch, (c) reboot test.

### 9.6 Fix GNOME Shell (separate problem, low priority until graphics are sane)
The desktop wallpaper and dock appear but Activities/launcher don't open. Likely a broken extension or dconf state. Test with a fresh user:
```bash
sudo adduser testfix
# Log out, log in as testfix from GDM, see if GUI works for fresh user
```
If yes → reset cenay's user config (`~/.config/dconf/user`, `~/.local/share/gnome-shell/`).
If no → system-level GNOME Shell issue.

### 9.7 Actually solve the original problem (Zoom screen tearing)
Once the system is stable:
- Try Intel-only with `i915.enable_psr=0` and `intel_iommu=on` in `GRUB_CMDLINE_LINUX_DEFAULT`
- Or try NVIDIA-on-demand with proper VAAPI offload for Zoom
- Or look at Zoom's hardware acceleration settings directly

## 10. Useful Commands for Investigation

```bash
# What was installed/removed/upgraded over time
less /var/log/apt/history.log         # Read interactively
grep -E "Start-Date|Install|Remove|Purge|Upgrade" /var/log/apt/history.log | tail -200

# Modprobe configs (where the blacklist lives)
ls -la /etc/modprobe.d/
grep -r nvidia /etc/modprobe.d/ 2>/dev/null

# Initramfs configs
ls -la /etc/initramfs-tools/conf.d/
cat /etc/initramfs-tools/modules
cat /etc/initramfs-tools/initramfs.conf

# X / display
ls /etc/X11/xorg.conf.d/ 2>/dev/null
cat /etc/X11/xorg.conf 2>/dev/null
ls /etc/gdm3/
cat /etc/default/grub | grep -v '^#'

# NVIDIA-specific
ls /etc/udev/rules.d/ | grep -i nvidia
ls /lib/firmware/nvidia/ 2>/dev/null
nvidia-smi 2>&1 | head -20             # Will fail if module unloaded but tells you why

# Boot logs
journalctl -k -b 0                     # Current boot kernel messages
journalctl -b -1 --no-pager | tail    # Previous boot
dmesg -T

# Module state
lsmod | grep -iE "nvidia|nouveau|nvme"
cat /proc/modules | grep -iE "nvidia|nvme"

# Package state
dpkg -l | grep -i nvidia
dpkg -l | grep -E "^rc"                # Removed-config-remaining
dkms status
prime-select query

# Verify package files aren't damaged
sudo dpkg --verify linux-modules-6.17.0-29-generic
sudo dpkg --verify linux-modules-nvidia-580-open-6.17.0-29-generic
```

## 11. Current State Summary

| Component | State |
|---|---|
| 6.17.0-29 kernel | ❌ Drops to BusyBox (nvme not bound) |
| 6.17.0-23 kernel | ⚠️ Currently hung at splash (post-blacklist-removal); previously booted with blacklist applied |
| 6.17.0-23 TTY | ✅ Worked previously; may still work via Ctrl+Alt+F3 |
| GNOME Shell | ❌ Activities/terminal/launcher don't open from GUI |
| Second monitor | ❌ Not coming up |
| NVIDIA driver | 580-open installed; DKMS missing for 6.17.0-29 |
| `prime-select` | `intel` |
| GRUB | ✅ pinned, 5 s timeout, menu visible, backup saved |
| Original issue (Zoom tearing) | ❌ Never actually addressed |

---

*End of handoff document.*
