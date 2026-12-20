# Fingerprint

Part of [Extra](Extra).

This page records the attempt to get fingerprint login working on the laptop, and why it was removed again. Everything happened on 2026-12-18, in three commits.

**Outcome:** no fingerprint login. The reader works with Linux in principle, but this one is a swipe sensor, and the driver failed most scans on it. It was removed rather than kept half-working.

---

## The reader

| | |
|---|---|
| USB ID | ELAN `04f3:0c03` |
| type | **swipe** sensor ("ElanTech Fingerprint Sensor (swipe)"), not a press sensor |
| driver | libfprint's `elan` driver; the ID is on libfprint's supported list |
| stack | `fprintd` (the daemon), `fprintd-pam` (the PAM module `pam_fprintd.so`), authselect's `with-fingerprint` feature |

It started with a log line, not a plan. The laptop's `/etc/authselect` already had `with-fingerprint` turned on, so `pam_fprintd.so` was in `system-auth`, but the image had no fprintd. Every `sudo` and every login logged:

```
unable to dlopen pam_fprintd.so
```

## Attempt 1: install the software (`04041ea`)

`10-packages.sh` installed `fprintd` and `fprintd-pam`, and `44-strip-base.sh` added both to the packages the build requires, so a later strip couldn't remove them by accident. With the PAM line already there, that was enough on the laptop: a print was enrolled, and the greeter and `sudo` asked for a finger.

## Attempt 2: make it work on any install (`b7e4edc`)

Installing the image in a VM showed that it only worked on the laptop. `authselect enable-feature with-fingerprint` had been run on that machine by hand, which changes only its own `/etc`. A fresh install had fprintd but no `pam_fprintd` in its PAM stack, so no fingerprint prompt.

The build now enabled the feature itself and checked that the PAM line was there. A machine with its own `/etc/authselect` kept its own choice through bootc's `/etc` merge.

## Why it failed

In daily use at the greeter, a scan took several attempts before tuigreet gave up and fell back to the password. fprintd's journal showed why:

```
Calibration failed!
protocol error with the device
```

- The `elan` driver calibrates the sensor at the start of **every** scan, and on this unit the calibration failed most of the time. There is no setting to tune.
- Re-enrolling the print changed nothing: the failure happens before any matching.

## Removal (`847c478`)

- `fprintd`, `fprintd-pam` and the `with-fingerprint` step came out of the build, and out of the strip guard's list.
- A note in `build_files/10-packages.sh` records why, so it isn't added back without a different sensor.
- On the laptop, the feature was turned off by hand, since its `/etc/authselect` is its own:

  ```bash
  sudo authselect disable-feature with-fingerprint
  ```

  Without that, every `sudo` would log the `dlopen` failure again. **Any machine that once enabled the feature needs the same command.**
- The one enrolled print is still in `/var/lib/fprint`. `sudo fprintd-delete <user>` would remove it, but with fprintd gone from the image it does nothing and can stay.

## If you want to try again

- Check the sensor first: `lsusb` gives the ID, and the device name fprintd reports says whether it's a swipe sensor, as this one's did ("ElanTech Fingerprint Sensor (swipe)").
- Install `fprintd fprintd-pam` in `10-packages.sh`, add them to the guard in `44-strip-base.sh`, and enable `with-fingerprint` in the build as `b7e4edc` did.
- Enroll with `fprintd-enroll`, and test with `fprintd-verify` a dozen times before trusting it at the greeter. A sensor that fails one scan in three makes the login worse, not better.
