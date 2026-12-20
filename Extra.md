# Extra

Side work on the laptop that runs this image: things tried beyond the image's main line, what came of them, and why. Each topic has its own page.

| page | topic | outcome |
|---|---|---|
| [Fingerprint](Fingerprint) | fingerprint login with the laptop's ELAN `04f3:0c03` swipe sensor | **removed:** the `elan` driver failed most scans ("Calibration failed!") |

Larger pieces of work have their own top-level pages instead:

- [Boot time](Boot-time): the splash, the smaller initramfs, the GRUB wallpaper and everything else that took a boot from 22.1 s to 8.2 s.
- [CI v2.0](CI-v2.0) and [CI v2.1](CI-v2.1): the image build, from 8.5 minutes to under 4.
