# Boot time

This page tells the full story of the boot-time work on the laptop that runs this image. It took a boot from **22.1 s to 8.2 s**, in PRs [#8](https://github.com/Mshnwq/NixBootc/pull/8) to [#39](https://github.com/Mshnwq/NixBootc/pull/39).

**Where it stands:** the latest cold boot, on the PR #39 image (2026-12-20 18:52, CPU at 55 °C):

```
Startup finished in 3.419s (firmware) + 944ms (loader) + 705ms (kernel) + 961ms (initrd) + 2.175s (userspace) = 8.207s
```

The boot that started it, on 2026-12-19:

```
Startup finished in 3.721s (firmware) + 5.998s (loader) + 965ms (kernel) + 3.371s (initrd) + 8.049s (userspace) = 22.107s
graphical.target reached after 7.658s in userspace.
```

This page covers what was measured, every change, every dead end and why it was dropped, and what the laptop needs beyond the image. It also covers the trade-offs this setup makes, and what is still open.

Dates: 2026-12-19 to 2026-12-20. The detailed analysis notes are in `.claude/BOOT.md` in the repository (local, not published).

---

## What systemd-analyze's phases mean

`systemd-analyze` splits a boot into five phases at four handovers. Each phase ends where the next program takes over.

```mermaid
flowchart LR
  P(["Power on"]) --> F["<b>firmware</b><br/><small>UEFI: power-on self test,<br/>memory, devices, Acer logo,<br/>picks a boot entry</small>"]
  F -- "starts the boot loader" --> L["<b>loader</b><br/><small>GRUB: its config,<br/>the wallpaper, reads the<br/>kernel and initramfs</small>"]
  L -- "ExitBootServices:<br/>the kernel runs" --> K["<b>kernel</b><br/><small>CPU, memory, drivers,<br/>disks, unpacks<br/>the initramfs</small>"]
  K -- "runs /init" --> I["<b>initrd</b><br/><small>systemd from RAM: udev,<br/>i915, mounts the root,<br/>composefs</small>"]
  I -- "switch-root" --> U["<b>userspace</b><br/><small>systemd on the real root:<br/>mounts, services,<br/>login screen</small>"]
  U --> D(["Startup finished"])
  classDef out fill:#eeeeee,stroke:#888,color:#000
  class F out
```

| phase | starts when | ends when | what runs | on this laptop | in the image's reach? |
|---|---|---|---|---|---|
| **firmware** | power on | the firmware starts the boot loader | the UEFI firmware (the "BIOS") | hardware init, the Acer logo, the boot entry list | no: BIOS settings only (§9) |
| **loader** | the boot loader starts | the loader calls `ExitBootServices` and jumps into the kernel | shim (skipped now) and GRUB | `grub.cfg` and `custom.cfg`, the wallpaper, reading the kernel and initramfs from `/boot` through the firmware | yes: GRUB's config, what it reads, its size (§7) |
| **kernel** | the kernel starts | the kernel runs `/init` from the initramfs | Linux | built-in drivers and their initcalls, disk probing, unpacking the initramfs into RAM | partly: kernel arguments, initramfs size (§8) |
| **initrd** | systemd starts in the initramfs | the switch to the real root | systemd and udev from RAM | loading drivers (i915), finding the btrfs root, mounting `/sysroot`, ostree's composefs | yes: dracut config, units, kernel arguments (§5, §6) |
| **userspace** | systemd starts on the real root | the default target is reached **and** every start job queued at boot is done | systemd and services | SELinux policy, generators, mounts, services, greetd | yes (§4) |

Where the timestamps come from:

- **firmware** and **loader**: the firmware's own record (ACPI FPDT), since GRUB doesn't report its times the way systemd-boot does. They're measured backwards from the kernel's start.
- **kernel**, **initrd**, **userspace**: PID 1's monotonic timestamps (`systemctl show -p *TimestampMonotonic`).
- `graphical.target reached after …` is printed separately: when the login screen's target was reached. "userspace" counts until every start job is done, so it can be later. This page quotes both.

Both boots drawn to scale, one character per 0.25 s (F firmware, L loader, K kernel, I initrd, U userspace); each `|` marks where a phase starts:

```
start, 22.1 s
FFFFFFFFFFFFFFFLLLLLLLLLLLLLLLLLLLLLLLLKKKKIIIIIIIIIIIIIUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUU
|firmware 3.7  |loader 6.0             |K  |initrd 3.4  |userspace 8.0 (update boot)    |

now, 8.2 s
FFFFFFFFFFFFFFLLLLKKKIIIIUUUUUUUUU
|firmware 3.4 |L  |K |I  |user 2.2|
```

---

## 0. Before and after

| phase | start (update boot) | start (ordinary reboot) | checkpoint 1 (after #15) | checkpoint 2 (after #21) | **now (#39, cold)** |
|---|---|---|---|---|---|
| firmware | 3.72 s | | 3.67 s | 3.69 s | **3.42 s** |
| loader (GRUB) | 6.00 s | | 3.19 s | 2.56 s | **0.94 s** |
| kernel | 0.97 s | 1.14 s | 0.94 s | 0.93 s | **0.71 s** |
| initrd | 3.37 s | 3.41 s | 2.05 s | 1.66 s | **0.96 s** |
| userspace | 8.05 s | 5.21 s | 3.98 s | 2.21 s | **2.18 s** |
| **total** | **22.11 s** | | **13.82 s** | **11.06 s** | **8.21 s** |

- The **update boot** is the first boot of a new deployment: `atomic-update-ca-trust` (~2.2 s) and `ldconfig` run then, and only then. It is not comparable with an ordinary reboot. The start figure was an update boot; the ordinary reboot before it had 5.2 s of userspace.
- **Targets set during the work** were initrd < 1 s, loader < 1 s and userspace < 2 s. The first two are met. `graphical.target` is reached at 1.86–2.34 s in userspace, and the "userspace" figure, which counts until every start job is done, is 1.88–2.7 s. It varies with temperature (§1.4).
- **What is left is mostly the firmware.** 3.4–3.7 s of the 8.2 s happen before GRUB, and the image can't reach them (§9).
- **The image got smaller too.** When this work began, the published image was **945 MB** (compressed, as stored in the registry, at commit `faee8e1`). It is **860 MB** now, 85 MB less. Nearly all of that is the initramfs, 114 → 31 MiB (§6): it is already zstd-compressed, so every MiB taken out of it comes off the download as well.

Every phase, and what moved it:

| phase | from → to | what did it |
|---|---|---|
| loader | 6.0 → 0.94 s | no GRUB menu (2–3 s); the firmware no longer hashes everything GRUB reads into the TPM (~1 s); shim skipped (~0.3 s); initramfs 114 → 31 MiB (§6, §7) |
| initrd | 3.4 → 0.96 s | systemd's mount rate limit raised (~0.4 s); i915's module load from 1.1 s to 0.17 s, by removing its ftrace record list; no plymouth splash, so nothing waits for the panel's 1.1 s modeset (§5) |
| userspace | 5.2 (8.0) → 2.2 s | greetd off NetworkManager; no `daemon-reload` at boot; a dozen `Type=dbus` or skipped units off the critical chain; no root user manager for the greeter; disks known across the switch; journal headroom (§4) |
| kernel | 0.97 → 0.71 s | smaller initramfs to unpack, microcode for one CPU, SATA links up 200 ms sooner (§8) |
| firmware | 3.7 → 3.4–3.65 s | BIOS settings (§9) |

---

## 1. Method and ground rules

### 1.1 The machine

- Acer A515-54G, Intel i7-10510U (Comet Lake; family 6, model 0x8e, stepping 0x0c), Intel UHD (i915, Comet Lake GT2), 1920x1080 eDP panel.
- SSD `sdb`: ESP on `sdb2` (vfat), `/boot` on `sdb3` (ext4), and a btrfs root across `sdb6` and `sdb1`. HDD `sda` (NTFS, mounted by hand only).
- Fedora 45 bootc image, kernel 7.3.9-300.fc45, systemd 262, GRUB 2.12-83.fc45, dracut 111, bootupd. Secure Boot is off. No LUKS.
- Greeter: greetd → kmscon → patched tuigreet (no display server). Desktop: Hyprland.

### 1.2 What was measured, and how

| source | what it gives | caveats |
|---|---|---|
| `systemd-analyze` / "Startup finished" in the journal | the five phases | firmware and loader come from ACPI FPDT, as reported by the firmware |
| `systemctl show -p *TimestampMonotonic` | PID 1's exact phase times (generators, unit load) | |
| `journalctl -o short-monotonic` | every event, in seconds since the kernel started | stamps are when journald *received* the line: wrong before the initrd's journald starts, and across the switch-root gap, where everything is stamped at once |
| `systemd-analyze critical-chain` | the chain `graphical.target` waited on | only follows direct `After=`, and misses waits that come through skipped units (§4.6) |
| `systemd-analyze blame` | how long each unit took | `.device` lines are times to *appear*, not work; filter them out |
| `/sys/firmware/acpi/fpdt/boot/*` | firmware's own boot timings | |
| debug boots | `rd.systemd.log_level=debug`, `systemd.log_level=debug`, `rd.udev.log_level=debug`, `initcall_debug`, `drm.debug=0x1e`, `plymouth.debug`, `log_buf_len=16M` | debug logging changes timing: journal flushes look like stalls |
| runtime experiments | `modprobe` of the `xe` module (it can't bind this GPU, so it loads and unloads freely), sampled `/proc/PID/stack`, ftrace `function_graph` on `load_module` | |

### 1.3 Workflow

- One branch per change, from the latest `main`. CI builds and publishes `ghcr.io/mshnwq/nixbootc:latest`; then `sudo bootc upgrade` and **two reboots**: the first is an update boot, the second is the one measured.
- Live tests first where possible, without a new image: kernel arguments with `rpm-ostree kargs`, files in `/etc`, `systemctl mask`. Then the change goes into the image.
- A change that made things worse was reverted with a PR, never force-pushed away. Rolling back meant booting the previous GRUB entry or `bootc rollback`, then upgrading again once the revert was on `main`.
- No packages were removed. Taking a package out of the dnf transaction changes the order system users are created in, and so their UIDs. Unwanted services are masked or disabled instead (plymouth stays installed, masked).
- `50-initramfs.sh` has a guard that fails the build when the initramfs loses something it needs, or gains something removed on purpose. Every initramfs change extends it.

### 1.4 Noise

- **Temperature.** The laptop runs hot (85–93 °C during the work). Hot boots were consistently slower: initrd ~1.15 s against ~0.92 s cold, userspace up to +0.5 s. The headline figures are cold boots.
- **Boots spent in the GRUB menu** show minutes of loader time. They're excluded.

---

## 2. The starting point (analysis of 2026-12-19)

The first analysis read three boots and found seven problems.

| # | finding | phase | cost | when |
|---|---|---|---|---|
| U1 | greetd waited for NetworkManager, through the NFS client targets | userspace | ~1.0 s | every boot |
| U2 | the Nix installer's `ensure-symlinked-units-resolve` ran a `daemon-reload` partway through boot | userspace | 0.4–0.8 s reload, ~1 s to `local-fs.target` | every boot |
| U3 | `systemd-hwdb-update` rebuilt the 13 MiB hwdb before udevd could start | userspace | 0.82 s | update boots |
| U4 | `atomic-update-ca-trust`: 7 `trust extract` runs in a row | userspace | 2.2 s | update boots |
| I1 | `plymouth-switch-root` stuck behind the simpledrm → i915 handover | initrd | 0–1.3 s, a race | some boots |
| I2 | a silent stall between `systemd-fsck-root` and the `/sysroot` mount | initrd | 0.35–0.56 s | every boot |
| I3 | a 114 MiB initramfs (179 MiB unpacked) | loader + initrd | not measured then | every boot |

The 22.1 s figure was an update boot (U3 + U4: 3 s). Its 3.4 s initrd had lost the I1 race; the boot before took 1.84 s.

**What was in the initramfs** (`sudo lsinitrd`):

| MiB | what | needed? |
|---|---|---|
| 27.5 | network stack: NetworkManager, nftables, curl, krb5, 147 ethernet drivers | no: only clevis's tang pin needs it |
| 23.5 | other kernel modules, 9.4 of them server storage and filesystems (SCSI HBAs, InfiniBand, md, xfs, f2fs, smb, ceph) | mostly no |
| 16.3 | microcode for every Intel CPU, **uncompressed** | this CPU's four files, 0.5 MB |
| 15.5 | crypto, including OpenSSL's 4.8 MB `fips.so` | `fips.so` no |
| 8.5 | LUKS unlock: clevis, tpm2-tss, fido2, pkcs11 | no LUKS on this machine |
| 5.3 | every keymap and console font | only `us` |
| 5.3 | server NIC firmware | no |
| 5.5 | plymouth | at the time, yes |

`hostonly=yes` can't be used: the image is built in CI, not on the laptop. The trimming was done by hand instead (§6).

---

## 3. Timeline

| PRs | ordinary boot | notes |
|---|---|---|
| start | 22.1 s (update), ~5.2 s userspace ordinary | analysis |
| #8–#15 | **13.82 s** | nfs-client off, hwdb, initramfs 122 → 71 MiB, mount rate limit, vconsole, Nix units |
| #16–#21 | **11.06 s** | services on demand, `Type=exec`, greeter class, udev db, measured-boot units |
| #22, #23 |  | i915-early: initrd 3.0 s, reverted |
| #24–#26 |  | libata nodbdelay; TPM probe skip (45 s hang), reverted |
| #27–#31 |  | chronyd; the i915 ftrace fix; no splash; initrd < 1 s reached |
| #32–#33 | **9.82 s** (cold) | utmp, journal headroom, authselect; microcode for one CPU |
| #34–#36 | 8.66 s (hot, 83 °C) | sssd, thermald, wpa_supplicant; initramfs trim; shim skipped; GRUB TPM measurement off |
| #37–#39 | **8.21 s** (cold) | GRUB wallpaper, rtkit on demand |

---

## 4. Userspace: 5.2 s → 2.2 s

The pattern behind most of these: something on the critical chain to `graphical.target` that the laptop never uses, or doesn't need *before* the login screen.

### 4.1 greetd off NetworkManager (PR #8, U1, ~1.0 s)

`systemd-user-sessions` (and so greetd) was not ordered after `network.target` directly; an earlier change had already removed that. A second chain was still open, every link checked with `systemctl show -p After`:

```
NetworkManager.service            (1.03 s to start)
  → network.target
  → gssproxy.service              After=network.target, wanted by nfs-client.target
  → nfs-client.target             Before=remote-fs-pre.target
  → remote-fs-pre.target → remote-fs.target
  → systemd-pcrphase.service      After=remote-fs.target (skipped, but its ordering still applies)
  → systemd-user-sessions.service After=systemd-pcrphase.service
  → greetd → graphical.target
```

Nothing uses NFS. `30-services.sh` disables `nfs-client.target` (the preset enables it). An NFS mount added later still works: `mount.nfs` starts what it needs.

### 4.2 No `daemon-reload` at boot (PR #15, U2, 0.26–0.82 s)

The Determinate Nix installer links `nix-daemon.{service,socket}` from `/etc/systemd/system` into `/nix`. `/nix` isn't mounted when systemd first loads units, so the links point at nothing, and the installer adds `ensure-symlinked-units-resolve.service`, which runs a full `systemctl daemon-reload` once `/nix` is up. PID 1 starts no jobs while it reloads (255–824 ms across boots), and `/boot`, `/boot/efi` and `local-fs.target` waited behind it (`/boot` 937 ms after its fsck was done).

The fix ships the units in the image, under `/usr/lib/systemd/system`, with `ExecStart` through `/nix/var/nix/profiles/default/bin/nix-daemon` instead of a store path that GC would remove. They already carry `RequiresMountsFor=/nix/store` and `ConditionPathIsReadWrite=`. `ujust nix-units-from-image` removes the installer's `/etc` links (only links into `/nix`) and disables the reload unit; `install-nix` runs it afterwards.

### 4.3 hwdb in `/usr` (PR #8, U3, 0.82 s on update boots)

The base image shipped `hwdb.bin` only in `/usr/etc/udev`, which becomes `/etc/udev/hwdb.bin`, and none in `/usr/lib/udev`. Both trigger conditions of `systemd-hwdb-update` held, so every update boot rebuilt 13 MiB before udevd could start. `47-hwdb.sh` runs `systemd-hwdb update --usr --strict` and removes the `/etc` copy; the output is byte-identical between builds. On the laptop, the locally rebuilt `/etc/udev/hwdb.bin` had to be deleted once (it turned out to be gone already).

dracut's `hwdb` module installs `/usr/lib/udev/hwdb.bin` when it exists, which would have added 13 MiB to the initramfs. It's omitted.

### 4.4 vconsole-setup rerun (PR #14, 0.2–0.4 s)

systemd's `90-vconsole.rules` restarts `systemd-vconsole-setup` whenever a vtcon device appears. That happened when plymouth quit and fbcon took over the console, just before greetd, and greetd is ordered after `systemd-vconsole-setup` for its NumLock setting. An empty `/etc/udev/rules.d/90-vconsole.rules` masks the rule. `KEYMAP=us` is the kernel's built-in map anyway, and text VTs are kmscon, which draws its own font. Only a bare emergency shell loses `FONT=eurlatgr`.

### 4.5 Services on demand, and `Type=exec` (PRs #16, #17, #27, #34, #38)

About 20 services started together after `basic.target`, and `graphical.target` waited for each.

| unit | was | change | why it's safe |
|---|---|---|---|
| accounts-daemon | 1.06 s | disabled; D-Bus activation | tuigreet doesn't use AccountsService |
| udisks2 | 0.88 s | disabled; D-Bus activation | nothing automounts |
| bootloader-update (`bootupctl update`) | 0.94 s, every boot | a timer, 2 minutes after boot | only has work after an update brings a new bootloader |
| NetworkManager | 1.25 s to its bus name | `Type=exec` | D-Bus clients still wait for the name through dbus-broker; only sshd orders after `network.target` |
| upower | 0.94 s | `Type=exec` | still starts at boot, so `CriticalPowerAction=HybridSleep` works |
| chronyd | 0.38 s to `READY=1` | `Type=exec` | ready only means started, not synchronised; that's `time-sync.target` |
| thermald | ~0.27 s | `Type=exec` | nothing orders after it |
| wpa_supplicant | +418 ms | not enabled; D-Bus activation | NetworkManager starts it, as on stock Fedora |
| rtkit-daemon | +238 ms | disabled; D-Bus activation | only PipeWire uses it, after login |

**Lesson:** a `Type=dbus` unit enabled into `multi-user.target` makes `graphical.target` wait for its bus name. `Type=exec`, or D-Bus activation, takes it off without changing what the daemon does. #17 mostly changed systemd-analyze's figure, not when the login screen appears; the others moved the greeter.

### 4.6 Units that are skipped still wait (PRs #21, #31, #32, #34)

A unit whose `Condition…=` fails is skipped, but only once its `After=` dependencies are done, and whatever is ordered after it waits for that. This hid several waits:

- **Measured-boot units (#21).** The 9 `systemd-pcr*` and `systemd-tpm2-setup*` units run only with `ConditionSecurity=measured-os`, which a GRUB boot never meets. They're `After=tpm2.target`, which waits for udev to find `/dev/tpm0` during coldplug. Once the disks stopped holding `local-fs.target` back (#19), that was the boot path: `basic.target` right after `tpm2.target`, greetd behind `systemd-pcrphase`. They're masked; the build fails if one stops being measured-boot only.
- **systemd-homed (#31):** 0.06–0.23 s before greetd, with no homed users and no `pam_systemd_home`. Masked.
- **authselect-apply-changes (#31, #32):** 0.07–0.38 s, before logind and greetd, every boot. A drop-in runs it only when the checksum of the profiles and the selection changed since its last run. With `DefaultDependencies=no` it's also no longer `After=basic.target`, which kept even the skipped check (125 ms) ahead of `nss-user-lookup`, logind and greetd.
- **sssd (#34):** not used (profile `local`, no `sssd.conf`), skipped every boot, but its default dependencies put that check after `basic.target`, and logind and greetd waited 0.12 s for it. Masked; the build fails if `/etc/sssd/sssd.conf` exists.

### 4.7 The greeter's root user manager (PR #18, ~1 s)

greetd opens the greeter's session as root with class `greeter`, and logind starts `user@0.service` for it. The greeter never uses it, but `session-c1.scope`, the greeter itself, started only once user@0 was up: 0.57–0.70 s, and the last job of every boot. `/etc/pam.d/greetd-greeter` is now built from the RPM's file with one `pam_env` line before `pam_systemd` that sets `XDG_SESSION_CLASS=user-early-light` (systemd ≥ 258: a root session without `user@.service`). The build fails unless `pam_systemd` appears exactly once in the RPM's file.

**Linger** (machine setting): `loginctl disable-linger` took `user@1000` out of the boot. It costs ~0.4 s at login instead. It had been turned on by a tool's setup, not on purpose.

### 4.8 Disks known across the switch (PR #19, ~0.7 s to `local-fs.target`)

`initrd-udevadm-cleanup-db` deletes udev's database before the switch, so the real root's udevd had to find the root disk again before `/var` could mount: 0.35 s after udevd started, with fsck and `/boot` behind it. A rule, `70-mshnwq-db-persist.rules`, gives block devices with a btrfs, ext4, vfat or xfs filesystem `OPTIONS+="db_persist"`, as Fedora's own rules do for device-mapper and RAID. `local-fs.target`: 4.82 → 4.12 s.

### 4.9 Smaller ones

- **systemd-update-utmp (#32), +125 ms** before `sysinit.target`: masked. `last reboot` gets no new records; `who` and logins go through logind.
- **Journal headroom (#32).** With the journal at its 100M cap, journald rotated and deleted files during the boot's flush: `systemd-journal-flush` took 1048 ms with 900K free, 27 ms after a vacuum. `journal-headroom.service` vacuums to 80M at shutdown, so every boot starts with ~20 MB free.
- **Generators (#20):** 10 generators with nothing to do on this image are masked (zram, nfs, kdump-dep, clonesetup, integritysetup, veritysetup, factory-reset, bless-boot…). No measurable gain: switch → units loaded stayed 0.85–1.03 s. Kept, since it costs nothing.
- **atomic-update-ca-trust (U4): left alone.** 2.2 s, update boots only. Skipping it when there are no local trust sources would be wrong here: it has already run, so `/etc/pki/ca-trust/extracted` counts as locally modified, and the 3-way merge would keep stale files on every later update.

### 4.10 Userspace now

```
graphical.target @2.341s
└─multi-user.target @2.340s
  └─NetworkManager.service @2.151s +181ms
    └─basic.target @2.150s
      └─dbus-broker.service @2.114s +35ms
        └─sysinit.target @2.106s
          └─systemd-tmpfiles-setup.service @1.968s +135ms
            └─systemd-journal-flush.service @1.075s +829ms
              └─var.mount @1.036s +9ms
                └─local-fs-pre.target @1.035s
```

That's the boot after the cold one (66 °C). On the cold boot greetd started at +1.97 s after the switch. The ~0.85 s before `local-fs-pre.target` is PID 1 itself: SELinux policy load, re-exec, generators, unit load.

---

## 5. initrd: 3.4 s → 0.96 s, and the i915 problem

Most of the initrd work was one problem seen from different sides: **the Intel GPU driver**, and the plymouth splash that used it.

### 5.1 Two facts about i915 on this laptop

**1. Its first modeset is a full one, ~1.13 s, every boot.** The firmware drives the eDP PLL with spread-spectrum clocking on (`dpll ctrl1 0x13`); i915 computes it off (`0x3`). The state check fails, so i915 can't take over the firmware's mode ("fastset"), and does a full modeset: the panel powers off and on (VBT T12 ~0.5 s, power-up 0.2 s, backlight 0.2 s). `i915.panel_use_ssc=1` changes nothing, and the BIOS has no SSC setting. Whatever touches the display first waits for it. On screen it's one black flash (§10). This is an upstream i915 behaviour; it can't be fixed in the image.

**2. Its module load took ~1.1 s, almost all CPU.** udev loaded i915 during coldplug, and the switch to the real root waits for udevd to stop, which waits for its worker still inside `modprobe i915`. Everything else in the initrd was done ~0.87 s in, yet it took 1.66–2.07 s.

### 5.2 The plymouth race (I1), and the first attempts (PRs #9, #10, #12, #13)

Plymouth drew its splash on **simpledrm**, the firmware framebuffer, from 1.71 s. When i915 registered, simpledrm went away and plymouthd had to reopen its renderer on the new card. `plymouth-switch-root` is an IPC call to plymouthd: if it arrived just after i915 registered, it waited 1.3 s; just before, 35 ms. Two of four boots lost.

- **#9: i915 out of the initramfs.** Initrd 1.55–1.60 s, but the stall moved to `plymouth-read-write` in the real root, before `sysinit.target`, every boot: greetd 5.56 → 6.95 s. Reverted in #10.
- **#10: `UseSimpledrmNoLuks=0`.** plymouthd ignores simpledrm and waits for i915, so there is no handover. #12 removed it again when debug boots showed the real cost was the modeset, not the handover (boots with the option still stalled 1.24–1.32 s).
- **#13: put back.** With the mount fix (#11), plymouth switched root before i915 finished, and the setting mattered: the default gave 2 bad boots in 4 (logind 0.8 s late, greetd +0.4–0.7 s), the setting 0 in 2.

### 5.3 The silent stall before `/sysroot` (I2, PR #11, ~0.4 s)

Between `systemd-fsck-root` finishing and `sysroot.mount` starting, nothing was logged for 0.35–0.62 s, on every boot (9 checked). Then two unrelated mounts started in the same millisecond. i915 was the suspect; a `rd.systemd.log_level=debug` boot showed both mounts starting right after:

```
Event source (mount-monitor-dispatch) left rate limit state.
```

PID 1 pauses its mount-table watcher after **5 changes in one second**, and holds back every `.mount` unit until that second is over. The initrd's first services use those 5 at once. systemd 262 reads `SYSTEMD_DEFAULT_MOUNT_RATE_LIMIT_BURST` from PID 1's environment, and the kernel passes `NAME=value` command-line entries to PID 1 as environment, in the initrd and again after the switch.

`kargs.d/30-mount-ratelimit.toml` sets it. The value was narrowed with debug boots: 20 was crossed once (after `/sysroot` was mounted, harmless), 25, 30 and 35 never. It's 30. fsck-root done → `Mounting sysroot`: ~400 ms → 4 ms.

Side effect: the switch then waited longer for udevd's i915 load, so part of the gain was absorbed until §5.5.

### 5.4 Loading i915 earlier, or elsewhere (PRs #22, #23, #28, #29): failed

The idea: take the 1.1 s load out of udevd, so stopping udevd doesn't wait.

- **#22, `i915-early.service`.** A blacklist inside the initramfs only, so udev's coldplug skips i915, and a service that runs `modprobe i915` at the start of the initrd, with `IgnoreOnIsolate=yes` so it can finish after the switch. **Initrd 1.66 → 3.0 s.** i915's load is CPU-bound (1.29 s CPU in 1.37 s wall), unlike xe. `ostree-prepare-root`, which needs the erofs module, waited behind it, and the modeset landed on `plymouth-switch-root` again. Reverted in #23.
- **#28, the same, later and without the splash** (after `ostree-prepare-root`). The initrd was now fast enough that the switch's SIGTERM reached modprobe 0.12 s in, inside i915's probe. The probe failed with -12 on 2 of 2 boots, the module stayed loaded but unbound, and the real root's udev didn't retry: **the desktop ran on simpledrm, with no GPU acceleration.**
- **#29, `async_probe=1`.** modprobe returns once the driver is registered and the probe runs in a kernel thread, which the signal can't reach. It fixed the GPU, but the approach was dropped once §5.5 made the load short.

### 5.5 The fix: i915's ftrace record list (PR #30, 1.1 s → 0.17 s)

`modprobe xe` (same size class, can't bind this GPU, so it can be loaded and unloaded freely) took 1.39–1.77 s of wall time. Decompression was ruled out (`xz -dc` of i915: 55 ms). Sampling the kernel stacks of modprobe, then an ftrace `function_graph` trace of the load, found it:

At load, ftrace processes the module's `__mcount_loc` section: one record per traceable function call site. **i915 has 6,895 of them**, and for each, ftrace calls `kallsyms_lookup()`, which walks all **24,045** of the module's symbols. That's ~0.9 s of CPU.

`build_files/elf-mcount.py` renames the section in the i915 module the initramfs uses, so ftrace finds no records:

| | load time |
|---|---|
| xe, as shipped | 1.02–1.07 s |
| xe, section renamed (same script) | **0.09–0.10 s** |
| i915 in the initrd, after | **0.17 s** |

- The rename breaks the module's signature, so the signature is removed: the kernel loads it with a taint warning. **Secure Boot would refuse the unsigned module** (README).
- i915 is also stored uncompressed: the kernel's single-threaded xz decompression cost ~0.15 s of CPU per load.
- Only function tracing of i915 is lost.
- The build checks the initramfs copy: present, unpacked, stripped.

### 5.6 No splash (PRs #28, #30, #31)

With plymouth back and the fast i915 (#30), i915 loaded in 0.17 s, but plymouth took it over and `plymouth-switch-root` waited 1.26 s for the panel's modeset: initrd 2.41 s. With the splash, `plymouth-read-write` also held `sysinit.target` for 0.57 s. The splash cost ~1.2 s wherever it ran.

#31 removes it: `rhgb` leaves the kernel command line, the plymouth and drm dracut modules leave the initramfs, plymouth's units are masked. i915 stays in the initramfs through a small dracut module (`90mshnwq-i915`: `instmods i915` and its firmware), and udev loads it from coldplug. Nothing waits for the modeset any more: the kernel's fbdev does it in the background.

**Initrd ~0.9–1.0 s from here on.** The picture during boot is now GRUB's (§7.5).

### 5.7 Other initrd items

- **Skipping the kernel's TPM probe (#25, reverted in #26).** `crb_acpi_driver_init` takes 115 ms of the kernel phase. With `initcall_blacklist=crb_acpi_driver_init` and the TPM still on in the BIOS (turning it off made the firmware 0.2–0.3 s slower), the ACPI TPM2 table is still there, so systemd expects `/dev/tpm0`, which never appears: **the initrd waited 45 s** for `dev-tpm0.device` to time out.
- **Boot text instead of a splash.** `systemd.show_status=1 rd.systemd.show_status=1 loglevel=7` was tried live to see the boot messages over the wallpaper. **Initrd +1.2 s** (0.95 → 2.1–2.24 s), and fbcon took over at 0.94 s on simpledrm, so its black console replaced the picture rather than writing over it. Reverted.

---

## 6. The initramfs: 114 MiB → 31 MiB

GRUB reads the whole initramfs before the kernel starts, and the kernel unpacks it.

| step | PR | size |
|---|---|---|
| start | | 114 MiB (179 MiB unpacked, 3,207 files) |
| no network stack, no fips/keymaps/hwdb, filesystems and fsck tools limited to what a bootc root uses, no SAN/RAID HBAs, InfiniBand, targets, QAT, ISH | #8 | 71 MiB in CI (78 in a local build; 418 kernel modules fewer) |
| no plymouth, no drm module set | #31 | |
| early microcode for this CPU only (154 files, 17 MB → 0.5 MB) | #33 | ~51 MB |
| no device-mapper/RAID targets beyond LUKS's, SD/MMC/UFS, watchdogs, network block devices, Wi-Fi, exotic USB storage, other platforms' USB-C, extra codepages, game pads; i915 firmware for this GPU generation only (`kbl_*`) | #35 | 40.7 MiB |
| no tpm2-tss, clevis and its pins, systemd-pcrextend; no `fips.so` (4.8 MB) | #36 | **31.2 MiB** |

How the parts were removed:

- `system_files/usr/lib/dracut/dracut.conf.d/61-slim.conf`: `omit_dracutmodules`, `omit_drivers`, a short `filesystems` and `fscks` list.
- Microcode, other GPUs' firmware and `fips.so` can't be left out by configuration under `--no-hostonly`. `50-initramfs.sh` moves them aside while dracut runs and puts them back with an exit trap, so the image's own files stay complete. The build fails if they weren't put back.
- `i18n_install_all="no"` does nothing without hostonly (dracut's i18n module ignores it), so the `i18n` module is omitted instead; the initrd uses the kernel's US keymap.
- The guard checks both directions: the drivers the root needs (nvme, ahci path, virtio_scsi, usb-storage, uas, dm-crypt, xfs, erofs, overlay, hid-multitouch, i2c-hid-acpi, i915) are present, and one of each removed group is absent.

**Still supported:** LUKS with a passphrase, a FIDO2 key or a smart card (crypt, systemd-cryptsetup, fido2, pkcs11 stay). **Not any more:** network-bound unlock (tang) and TPM-bound unlock; another Intel CPU boots without its early microcode update.

---

## 7. Loader (GRUB): 6.0 s → 0.94 s

### 7.1 Where the time went

| step | loader |
|---|---|
| start: 3 s menu, 114 MiB initramfs | 6.0 s |
| 2 s themed menu, 71 MiB | 2.56–3.19 s |
| no menu (`timeout=0`), 73 MB | 2.2 s |
| + initramfs trim (#35) | 2.11 s |
| + `rmmod tpm` at the end of `custom.cfg` | 1.49 s |
| + shim skipped | 1.22 s |
| + `rmmod tpm` first in the ESP's `grub.cfg` | 1.06 s |
| + initramfs 31 MiB (#36) | **0.91–0.99 s** |

The first guess was disk reading, at ~25–30 MB/s. It was wrong: after the TPM change, reading costs only ~8 ms per MB. **The cost was the TPM.**

### 7.2 GRUB's TPM measurements (PR #36, ~1 s)

Fedora's GRUB has the firmware hash every command it runs and every file it reads (kernel, 60 MB of initramfs, configs) into the TPM's PCRs 8 and 9, one firmware round trip each. `rmmod tpm` turns that off. In `custom.cfg` (sourced last) it saved 0.6 s; as the **first line of the ESP's `grub.cfg`** it stops measurement from the very start.

`ujust grub-no-tpm [on|off|status]` adds or removes the line (backup `grub.cfg.orig`) and remembers the choice in `/etc/mshnwq-os/grub-no-tpm`. bootupd may rewrite that file, so `bootloader-update.service` puts the line back after `bootupctl update`.

**Trade-off:** nothing sealed to PCRs 8 and 9 can be unsealed (LUKS TPM unlock bound to them, BitLocker). None is in use.

### 7.3 Skipping shim (PR #35, ~0.3 s)

With Secure Boot off, shim only loads `grubx64.efi`. `ujust boot-skip-shim` adds a firmware entry "Fedora (GRUB)" for `\EFI\fedora\grubx64.efi`, first in BootOrder; the shim entries stay behind it as the fallback, and bootupd updates `grubx64.efi` in place. It refuses to run with Secure Boot on. `ujust boot-via-shim` removes it.

The Acer firmware ignored the order set by `efibootmgr` and kept its own. The entry had to be moved to the top in the BIOS's boot priority list (it showed there as an empty entry).

### 7.4 No menu, and Esc

- `timeout_style=hidden` + `timeout=0`: the default entry boots at once. In the hidden style, GRUB still checks the keyboard once, and **tapping Esc** from the firmware logo shows the menu (confirmed on the laptop). Fedora's own `grub.cfg` notes that the *menu* style with `timeout=0` skips that check, so the style matters.
- **Holding Shift doesn't work:** `keystatus --shift` needs the firmware to report modifier keys, and this one doesn't.
- `timeout=-1` waits forever; a one-shot `menu_next` variable in `grubenv` was considered and not wanted.
- **Recovery** from a broken image is Esc → previous deployment. Nothing rolls back by itself: there is no boot counter (greenboot) in the image.

### 7.5 The wallpaper instead of a splash (PRs #28, #37, #39)

With no splash, the screen shows whatever was drawn last until i915 takes over, and the kernel leaves it alone (`quiet`, and fbcon's deferred takeover: fbcon only takes the screen when text is printed). So GRUB draws the picture:

```
set timeout_style=hidden
set timeout=0
if [ -f "${prefix}/wallpaper.jpg" ]; then
  if insmod gfxterm_background; then
    insmod efi_gop
    insmod gfxterm
    insmod jpeg
    set gfxmode=1920x1080,auto
    set gfxpayload=keep
    if terminal_output gfxterm; then
      background_image -m normal "${prefix}/wallpaper.jpg"
    fi
  fi
fi
```

What it took to get there:

- **`gfxmode=keep` is not valid**: GRUB stayed in text mode. Only `gfxpayload=keep` (for the kernel) takes `keep`.
- **`background_image` showed nothing.** It's the `gfxterm_background` module, and Fedora's signed `grubx64.efi` doesn't have it built in. There is no modules directory in `/boot`, so the `insmod` failed silently. The PR #28 boot logo had never displayed for this reason; the earlier GRUB theme worked because `gfxmenu` *is* built in.
- With Secure Boot off, GRUB loads extra modules from `/boot/grub2/x86_64-efi`. `build_files/46-grub-modules.sh` takes `gfxterm_background` and the four it loads (`video_colors`, `extcmd`, `bufio`, `bitmap_scale`) out of `grub2-efi-x64-modules` at the exact version of the GRUB in the image. `grub-wallpaper` copies them to `/boot` only while that is the GRUB bootupd installs, and removes them otherwise: a module from another GRUB build is refused, or worse.
- **JPEG, not PNG or TGA:** a baseline 4:2:0 JPEG (~80 KB) decodes in GRUB with no measurable loader cost. The dotfiles' wal hook writes it (`/var/lib/greetd-pywal/grub.jpg`); `grub-wallpaper` checks its header (baseline, 8 bits, three components, size, end marker) and copies it byte for byte.
- **The theme was dropped (#39).** The themed menu (pywal palette, JetBrains Mono, box images) loaded three fonts every boot and was only seen when the menu was shown. Esc now shows GRUB's own menu over the wallpaper.

`ujust grub-wallpaper [apply|off|status]`; `grub-wallpaper.path` copies the wallpaper again after every wal run.

### 7.6 systemd-boot

Considered, not pursued. Its support for ostree and bootc is weak, and the gain would be small:

- **ostree's layout doesn't fit it.** ostree writes Boot Loader Spec entries, which systemd-boot reads, but it keeps the kernels and initramfs on `/boot`, ext4 here. systemd-boot only reads the ESP or an XBOOTLDR partition through the firmware's own drivers, which in practice means FAT. `/boot` would have to be reformatted or moved.
- **No updates for it.** bootupd, which installs and updates the bootloader on bootc systems, handles GRUB and shim only. bootc's systemd-boot support is experimental (its composefs backend, with UKIs), not what this image uses.
- **Not what Fedora Atomic ships**, so every base-image update to the boot path would be ours to follow.
- **Features this setup relies on would go:** no background image, so no wallpaper (§7.5); no GRUB-side boot counting that greenboot could use later.
- **Secure Boot** would need our own signed systemd-boot and kernels.
- **The gain is small now.** With no menu, no TPM measurement and a 31 MiB initramfs, GRUB's own share is under 1 s, and most of that is reading the kernel and initramfs through the firmware, which systemd-boot has to do too.

---

## 8. Kernel: 0.97 s → 0.71 s

`initcall_debug` and the kernel log showed:

- **SATA link debounce (#24).** `libata.force=nodbdelay`: ahci start → link up 309 → 110 ms, SSD partitions 214 ms earlier. `Run /init` moved only 0.869 → 0.847 s, because the kernel waits for every disk's async probe and the HDD is now the last. The HDD can't be skipped cheaply: a port disabled at boot can't be brought back at runtime, and it's needed sometimes.
- **The TPM driver**, 115 ms: skipping it hangs the initrd (§5.7). Stays.
- **Less to unpack:** the initramfs and microcode reductions (§6) shortened the kernel's unpack.

---

## 9. Firmware: 3.7 s → 3.4–3.65 s

The firmware phase is the BIOS, before GRUB. Changed in the BIOS:

- D2D Recovery: off.
- Lid open resume: off.
- The SATA mode setting in the hidden menu: a small gain.
- Fast Boot was already on.
- **TPM stays on.** Turning it off made the firmware 0.2–0.3 s *slower*; with it on, the kernel must keep its TPM probe (§5.7). Clearing the TPM wouldn't help.

That's the floor the image can't move: 3.4–3.65 s, about 40% of the boot now.

---

## 10. What the screen shows

```
firmware   Acer logo
GRUB       wallpaper (no menu; Esc for the menu)
kernel,    wallpaper stays: the kernel leaves GRUB's picture, nothing prints
initrd
~1.45 s    i915's full modeset (SSC mismatch): one black flash, then the wallpaper again
userspace  wallpaper
~3.9 s     greetd clears tty1: fbcon takes the console, a moment of text
           kmscon draws the login screen
```

- The black flash is §5.1's modeset. Unavoidable without an i915 fix.
- The text before the login screen comes from greetd writing to tty1, which makes fbcon take over. `fbcon=vc:1-62` would keep fbcon off tty1; it wasn't applied, by choice.

---

## 11. Dead ends and reverts

| what | PR | result | why |
|---|---|---|---|
| i915 out of the initramfs | #9 → #10 | worse | the handover stall moved to `plymouth-read-write`, before `sysinit.target` |
| `UseSimpledrmNoLuks=0` off, then on | #12 → #13 | on is better | mattered only once #11 changed the timing |
| masking generators | #20 | no gain | kept, harmless |
| i915 from its own early service | #22 → #23 | initrd 3.0 s | CPU-bound load delayed erofs; modeset hit switch-root |
| skip the kernel's TPM probe | #25 → #26 | 45 s hang | systemd waits for `/dev/tpm0` while ACPI lists a TPM |
| i915-early again, without splash | #28 | GPU without a driver | switch-root's SIGTERM killed the probe |
| `async_probe=1` | #29 | fixed, then dropped | the load became short (§5.5) |
| back to plymouth with the fast i915 | #30 → #31 | initrd 2.41 s | `plymouth-switch-root` waited 1.26 s for the modeset |
| turning the TPM off in the BIOS | | firmware +0.2–0.3 s | turned back on |
| `i915.panel_use_ssc=1` | | no change | |
| boot text over the wallpaper | | initrd +1.2 s | fbcon replaced the picture |
| `keystatus --shift` | | not seen | firmware doesn't report modifiers |
| `gfxmode=keep`, `background_image` without its module | | black screen | invalid value; module not in Fedora's GRUB |
| `systemd-hostnamed` at sysinit | | not worth it | NetworkManager is no longer on the greeter's path |

---

## 12. Machine state outside the image

None of this comes with `bootc upgrade`. A fresh install needs it again.

| what | how | why |
|---|---|---|
| no GRUB TPM measurement | `ujust grub-no-tpm` (first line of `/boot/efi/EFI/fedora/grub.cfg`) | ~1 s of loader |
| GRUB started without shim | `ujust boot-skip-shim`, then "Fedora (GRUB)" moved to the top in the BIOS | ~0.3 s |
| wallpaper, no menu | `ujust grub-wallpaper` (`/boot/grub2/custom.cfg`, `wallpaper.jpg`, modules) | `/boot` is outside the image |
| Nix units from the image | `ujust nix-units-from-image` | no `daemon-reload` at boot |
| linger off | `loginctl disable-linger` | `user@1000` out of the boot |
| BIOS settings | §9 | |
| `/boot` read-write | the laptop's `/etc/fstab` | a fresh bootc install mounts it read-only |

---

## 13. Trade-offs

- **Secure Boot can't be turned on as is.** The i915 module in the initramfs is unsigned (§5.5), the shim is skipped, and GRUB loads modules from `/boot`. Undo all three first.
- **No measured boot:** GRUB doesn't measure, and the `systemd-pcr*` units are masked. A move to a signed UKI with measured boot has to unmask them.
- **Encryption:** LUKS with a passphrase, FIDO2 or a smart card works; tang and TPM unlock would need modules back in the initramfs.
- **No splash.** The wallpaper stands in for it.
- **No automatic rollback.** Esc and the previous entry are the recovery.
- **Microcode for this CPU only** in the early archive. Another Intel CPU boots, without its early update.
- **No new wtmp records** (`last reboot`).
- **i915 function tracing** is unavailable.

---

## 14. Open items

- **`systemd-journal-flush` took 0.83 s on the latest boot**, with 15.8 MB free, so not the full-journal case of §4.9. It's the largest item on the chain now. To check across several boots.
- **NetworkManager is the last link** of `graphical.target` again (+181 ms after `basic.target`), despite `Type=exec`.
- **Hot boots run slower.** Not in software's reach, but it decides most of the run-to-run spread.
- **The i915 SSC mismatch** is worth an upstream report: it costs every boot a full modeset and a black flash.
- **`atomic-update-ca-trust`**, 2.2 s on update boots, belongs to the base image.
- **`grub-wallpaper apply --auto` waits 2 s** for the wal hook even when it runs from `bootloader-update` (2 minutes after boot, so not on the boot path).
- **Side finding:** the btrfs options in `/etc/fstab` for `/var` and `/var/home` (`compress-force=zstd:1`…) have no effect, because btrfs applies filesystem-wide options only at the first mount, the initrd's `/sysroot`. They would have to go in `rootflags=`.

---

## Appendix A: commands

```sh
# Totals of the last boots, with CPU temperature and whether it was an update boot
for b in $(journalctl --list-boots --no-pager | awk '{print $1}' | tail -4); do
  t=$(journalctl -b $b -k -o cat | grep -m1 -oE 'TZ01\] \([0-9]+ C\)' | grep -oE '[0-9]+')
  u=$(journalctl -b $b -o cat _PID=1 | grep -cE 'Finished (atomic-update-ca-trust|ldconfig)')
  echo "$b ${t}C update=$u $(journalctl -b $b -o cat _PID=1 | grep -m1 'Startup finished.*firmware')"
done

# The chain, and what took time (without device appearance times)
systemd-analyze critical-chain
systemd-analyze blame | grep -v '\.device$'

# Firmware's own timings
for f in /sys/firmware/acpi/fpdt/boot/*; do echo "$(basename $f)=$(cat $f)"; done

# Milestones
journalctl -b -o short-monotonic _PID=1 | grep -E 'Switching root|Reached target (local-fs|sysinit|basic|graphical)|Started greetd'

# Why did unit X start when it did? (critical-chain only follows direct After=)
for u in $(systemctl show X -p After --value); do
  systemctl show "$u" -p ActiveEnterTimestampMonotonic --value | awk -v u="$u" '{printf "%8.3f %s\n",$1/1e6,u}'
done | sort -n | tail

# Was the mount rate limit hit? (needs rd.systemd.log_level=debug)
journalctl -b -o short-monotonic | grep 'rate limit state'

# GRUB pieces
ujust grub-wallpaper status
ujust grub-no-tpm status
efibootmgr
```

## Appendix B: PR index

| PR | change |
|---|---|
| [#8](https://github.com/Mshnwq/NixBootc/pull/8) | greeter off NetworkManager (nfs-client), hwdb in `/usr`, initramfs 122 → 78 MiB |
| [#9](https://github.com/Mshnwq/NixBootc/pull/9) | i915 out of the initramfs (reverted by #10) |
| [#10](https://github.com/Mshnwq/NixBootc/pull/10) | plymouth waits for i915 (`UseSimpledrmNoLuks=0`) |
| [#11](https://github.com/Mshnwq/NixBootc/pull/11) | mount event rate limit raised |
| [#12](https://github.com/Mshnwq/NixBootc/pull/12) | revert `plymouthd.conf` |
| [#13](https://github.com/Mshnwq/NixBootc/pull/13) | reapply it; burst 50 → 30 |
| [#14](https://github.com/Mshnwq/NixBootc/pull/14) | no vconsole-setup rerun before greetd |
| [#15](https://github.com/Mshnwq/NixBootc/pull/15) | nix-daemon units in the image, no `daemon-reload` |
| [#16](https://github.com/Mshnwq/NixBootc/pull/16) | accounts-daemon, udisks2 on demand; bootloader-update on a timer |
| [#17](https://github.com/Mshnwq/NixBootc/pull/17) | NetworkManager, upower `Type=exec` |
| [#18](https://github.com/Mshnwq/NixBootc/pull/18) | greeter without a root user manager |
| [#19](https://github.com/Mshnwq/NixBootc/pull/19) | disks' udev records kept across the switch |
| [#20](https://github.com/Mshnwq/NixBootc/pull/20) | idle generators masked |
| [#21](https://github.com/Mshnwq/NixBootc/pull/21) | measured-boot units masked |
| [#22](https://github.com/Mshnwq/NixBootc/pull/22) / [#23](https://github.com/Mshnwq/NixBootc/pull/23) | i915-early service, reverted |
| [#24](https://github.com/Mshnwq/NixBootc/pull/24) | `libata.force=nodbdelay` |
| [#25](https://github.com/Mshnwq/NixBootc/pull/25) / [#26](https://github.com/Mshnwq/NixBootc/pull/26) | skip the TPM probe, reverted |
| [#27](https://github.com/Mshnwq/NixBootc/pull/27) | chronyd `Type=exec` |
| [#28](https://github.com/Mshnwq/NixBootc/pull/28) | no splash, i915 in the background, GRUB logo |
| [#29](https://github.com/Mshnwq/NixBootc/pull/29) | i915 `async_probe` |
| [#30](https://github.com/Mshnwq/NixBootc/pull/30) | back to plymouth; i915 uncompressed and without ftrace records |
| [#31](https://github.com/Mshnwq/NixBootc/pull/31) | no splash with the fast i915; homed, authselect off the path |
| [#32](https://github.com/Mshnwq/NixBootc/pull/32) | utmp masked, journal headroom, authselect before `basic.target` |
| [#33](https://github.com/Mshnwq/NixBootc/pull/33) | early microcode for this CPU only |
| [#34](https://github.com/Mshnwq/NixBootc/pull/34) | sssd masked; thermald, wpa_supplicant off the wait |
| [#35](https://github.com/Mshnwq/NixBootc/pull/35) | initramfs trim; `ujust boot-skip-shim` |
| [#36](https://github.com/Mshnwq/NixBootc/pull/36) | `ujust grub-no-tpm`; no TPM unlock stack or `fips.so` in the initramfs |
| [#37](https://github.com/Mshnwq/NixBootc/pull/37) | GRUB: JPEG wallpaper, no menu, modules from the image |
| [#38](https://github.com/Mshnwq/NixBootc/pull/38) | rtkit-daemon on demand |
| [#39](https://github.com/Mshnwq/NixBootc/pull/39) | GRUB: wallpaper only, no theme |
