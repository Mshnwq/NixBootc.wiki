Welcome to the NixBootc wiki!

## Pages

- [CI v2](CI-v2): how the image build went from about 8.5 minutes to under 4. It covers the profiling, every change and dead end, timings from repeated runs, the evidence that the image is unchanged, and how the caches invalidate and fall back.
- [CI v2.1](CI-v2.1): the follow-up. It covers four CI v2 defects and their fixes, sign-once, the background pull, cached repo metadata, a single SELinux policy rebuild and fewer changed layers per build. It has paired timings by runner CPU, the correctness evidence, and what keeps the slowest runners above 240s.
