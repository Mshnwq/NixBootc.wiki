Welcome to the NixBootc wiki!

## Pages

- [CI v2.0](CI-v2.0): how the image build went from about 8.5 minutes to under 4. It covers the profiling, every change and dead end, timings from repeated runs, the evidence that the image is unchanged, and how the caches invalidate and fall back.
- [CI v2.1](CI-v2.1): the follow-up. It covers four CI v2.0 defects and their fixes, sign-once, the background pull, cached repo metadata, a single SELinux policy rebuild and fewer changed layers per build. It has paired timings by runner CPU, the correctness evidence, and what keeps the slowest runners above 240s.
- [Boot time](Boot-time): how a boot of the laptop went from 22.1 s to 8.2 s (PRs #8–#39). It covers the analysis, every change by phase (userspace, initrd and the i915 problem, initramfs, GRUB, kernel, firmware), the dead ends and reverts, what lives on the machine outside the image, the trade-offs and what is still open.
- [Extra](Extra): side work on the laptop, one page per topic. So far: [Fingerprint](Fingerprint), the failed attempt at fingerprint login with the laptop's swipe sensor.
