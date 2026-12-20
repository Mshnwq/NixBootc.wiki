# CI v2.1

This is the follow-up to [CI v2.0](CI-v2.0). It made the image CI faster and steadier, fixed four defects that CI v2.0 shipped with, and made consecutive images share more layers. It was merged into `main` with [PR #7](https://github.com/Mshnwq/NixBootc/pull/7) (merge commit `08d203b`).

**In production:**
- The first run after the merge took **344s**. It had to rebuild the greeter (92s, see §7) and landed on the slowest runner CPU, an EPYC 7763.
- Re-running it with warm caches took **222s** on an EPYC 9V74.
- The next push (`faee8e1`, warm, EPYC 9V74) took **223s**.
- All three numbers include signing.

Before v2.1, the median warm run in production was about 245s.

As with v2, all of the work happened in the shadow repository <https://github.com/Mshnwq/nixbootc-ci>. Production was touched only by the PR.

Dates: 2026-12-19.

---

## 0. The pipeline now

Steps are in run order. Blue boxes are Actions caches. Dashed steps run only on a cache miss.

```mermaid
flowchart TB
  A1["Checkout · image store in RAM"]
  A2["Start pulling the base image<br/><small>in the background, detached: the step takes 0s</small>"]
  A3["Install cosign<br/><small>runs while the pull does</small>"]
  A4["Preflight · build space · metadata · restore caches"]
  A5["Prepare RPM cache mounts<br/><small>waits for the pull; mounts on the base's empty /usr/games</small>"]
  A6["Build greeter artifacts · miss only<br/><small>stages one at a time; ~60-90s</small>"]
  A7["Build image · 80-140s<br/><small>one SELinux policy rebuild; initramfs checked from one unpack</small>"]
  A8["Check the image · ~1s<br/><small>/usr/games and dnf.conf compared with the base; checks can fail</small>"]
  A9["Rechunk, lint · 45-73s"]
  A10["Push · 12-21s<br/><small>3 layers / ~25 MiB when no unowned file changed; else 4 / ~166 MiB</small>"]
  A11["Sign the digest once · 3-4s"]
  A1 --> A2 --> A3 --> A4 --> A5 --> A6 --> A7 --> A8 --> A9 --> A10 --> A11

  C1[("Greeter artifacts<br/><small>ISO week + input hash</small>")]
  C2[("RPMs + repo metadata<br/><small>metadata revalidated against the metalink</small>")]
  C3[("Registry blob memory")]
  C1 -.-> A6
  C2 -.-> A7
  C3 -.-> A10
  classDef cache fill:#e3eefc,stroke:#1f6feb,stroke-width:2px,color:#000
  classDef sometimes stroke-dasharray:5 4
  class C1,C2,C3 cache
  class A6 sometimes
```

---

## 1. Goal and ground rules

**Goal:**
- the warm-run median must not get worse;
- normal warm runs should finish comfortably under 4 minutes, signing included;
- stretch goal: the worst warm run at or under 240s;
- cold runs are measured separately.

**Rules:** the same as for v2.
- Work only in the shadow repo, using the same `ubuntu-24.04` runners.
- Don't weaken or skip checks, and don't hide work in caches.
- Keep UIDs/GIDs and the published content unchanged unless the owner approves.
- Compare every candidate's content against the baseline.

The owner approved three content changes during the work:
- removing the leaked `/run/ci-dnf` (§3.1);
- the layer-churn fix (§4.2);
- the single SELinux rebuild (§4.1).

---

## 2. How it was measured

- **Branches in the shadow repo:**
  - `v2.1-baseline`: production main `847c478` plus one shadow-only commit.
  - `v2.1`: the CI changes.
  - `v2.1-churn` and `v2.1-selinux`: one content change each.
  - `v2.1-full`: everything, which is what was merged.
- **The shadow-only commit** (not ported):
  - a throwaway cosign key, so signing is part of every shadow number;
  - publishing from any branch;
  - one concurrency group per run;
  - unique tags per run, so runs started together don't move each other's tags;
  - CPU model, runner image, memory and disk printed in the log.
- **Paired runs:** each set started the three branches at the same moment. There were 12 sets, all on runner image `ubuntu24 20261129.29.1`.
- **Content comparison:** `tools/verify2.sh` on shadow branch `verify-2.1`. Both refs are built from the same base digest and the same greeter artifacts, then rechunked, then compared through `podman image mount`. That covers the real tree, including `/run`, which `podman run` hides behind a tmpfs.

---

## 3. Defects found in CI v2.0, all fixed

### 3.1 Every image since v2 ships an empty `/run/ci-dnf`

v2 mounted the RPM cache with buildah `--volume …:/run/ci-dnf`. buildah creates a missing mount target in the image and leaves it there, so every published image had an empty `/run/ci-dnf`. `bootc container lint` warned about it (`nonempty-run-tmp`) in every production log since v2.

The guard meant to catch this was blind for two reasons:
- `podman run` puts a fresh tmpfs on `/run`, so the check never saw the image's `/run`.
- It was written as `! test -e …`, and bash's `set -e` ignores a failing `!` command.

**Fix** (`9b58a5b`):
- The cache is mounted on `/usr/games`, which exists and is empty in the base.
- dnf's config is mounted as the single file `/etc/dnf/dnf.conf`, which also exists in the base.
- "Check the image" reads the image through `podman image mount`. It checks that `/run/ci-dnf` is gone, that `/usr/games` is empty with the base's mode and owner, and that `dnf.conf` is byte-identical to the base's.
- Every test is on its own line, so any failure stops the job.

Lint now reports 13 passed and 1 warning (`var-tmpfiles`, which was already there before v2) instead of 12 passed and 2 warnings.

### 3.2 The negated checks in "Check the image" could never fail

This is the same `set -e` blind spot as §3.1. It applied to `if ldd … | grep "not found"` style checks too. Fixed in the same commit.

### 3.3 Greeter stages raced on the shared dnf cache

v2 built the three greeter stages (tuigreet, SELinux module, GRUB fonts) in parallel. All three shared the RPM cache mount, so on a cold cache two dnf processes could write the same repo metadata at once. One shadow run failed with `Failed to load repository: primary data not present` (run 50399757865).

**Fix** (`9a9a71e`): `--jobs 1`. The cost is about 3s, the time the SELinux and font stages take.

### 3.4 `build-grub-fonts.sh` could exit 141

The script read each font's name with `tail -c +21 f | head -c len`. `head` exits as soon as it has `len` bytes. If `tail` is still writing at that moment, it dies of SIGPIPE, and under `pipefail` the script exits 141. This happened in shadow run 50402681224.

This had been in production since `0637940` and could hit any greeter rebuild.

**Fix** (`cb8eba8`): `head -c 20+len f | tail -c len`. It reads the same bytes with no early reader exit. The fonts and `names.txt` are unchanged, and the production and v2.1 images have identical sha256s for them.

---

## 4. Changes kept

| commit | change | effect |
|---|---|---|
| `65fde2c` | sign the pushed digest once instead of once per tag | sign 11-14s → 3-4s; cosign signs digests, so this covers every tag |
| `6e3d1c1` | pull the base image in the background during setup | the pull overlaps checkout, preflight, metadata and cache restore |
| `3feae79` | detach the background pull from the step's stdout/stderr | while the subshell held the step's output pipe, the runner kept that step open for 5s |
| `6feab9e` | install cosign while the pull runs | "Prepare RPM cache mounts" waits for the pull anyway |
| `9b58a5b` | RPM cache on `/usr/games`, guards that can fail | §3.1, §3.2 |
| `fdc27c9` | keep repo metadata in the RPM cache | the first dnf transaction fetches only the metalink (~20 KiB) instead of ~40 MiB; about 5s |
| `9a9a71e` | greeter stages one at a time | §3.3 |
| `cb8eba8` | GRUB font name read without SIGPIPE | §3.4 |
| `1dc917e` | unpack the new initramfs once for its checks | 5 `lsinitrd` calls (~4s) → 1 unpack (~1s); same checks |
| `a2909dc` | `max_parallel_downloads=10` in the CI-only dnf.conf | cold cache: the 66-package transaction downloads at 9.8 MiB/s instead of ~4 MiB/s; ~7s |
| `49c9d83` | one SELinux policy rebuild (§4.1) | `10-packages.sh` 45s → 34-39s on the same CPU |
| `50ace9d` | reproducible fontconfig caches, no `countme` (§4.2) | 3 changed layers / 25 MiB per push instead of 4 / 166 MiB |

### 4.1 One SELinux policy rebuild

Each `*-selinux` package's `%post` runs `semodule -i`, a full policy rebuild of about 5s. It then runs `varrun-convert.sh`, which can rebuild again. waydroid-, greetd- and flatpak-selinux made five rebuilds in a row.

While `10-packages.sh` runs, `/usr/sbin/semodule` is replaced by a stand-in (`build_files/semodule-defer.sh`):
- It accepts exactly the two call shapes the scriptlets use. Module installs are queued; the varrun call is a no-op, because it runs once at the end.
- Any other call is recorded, and the build fails at the end. Scriptlets swallow `semodule` errors with `|| :`, so failing inside the stand-in would go unnoticed.
- At the end, the real binary is put back and checked against `rpm -V policycoreutils`. The queued modules are installed in one transaction, and `varrun-convert.sh` runs once on the result.

What changes in the image (verify run 50403192307):
- **Unchanged:** packages, capabilities, UIDs/GIDs and accounts. The compiled policy is also byte-identical, so nothing is allowed or denied differently.
- **`active/commit_num`** is lower: it counts commits, and there are fewer.
- **`extra_varrun`** gains `(filecon "/run/greetd.run" file … xdm_var_run_t …)`, and `file_contexts` and `file_contexts.bin` change with it.

Why `extra_varrun` changed:
- `varrun-convert.sh` is meant to rebuild `extra_varrun` from scratch, but the scriptlet's `rm` of the old copy under `/var/lib/selinux` does nothing, because this image keeps the policy store in `/etc/selinux`.
- So production's `extra_varrun` came from whichever intermediate policy was current at the last conversion. The deferred version is converted from the final policy.

The labels on real files don't change. `/run/greetd.run` already got `xdm_var_run_t` through the `/run/greetd\.run` rule, and `matchpathcon` confirms this (probe run 50412348970).

One side effect: the new rule's dot is unescaped, so it also matches names like `/run/greetdXrun`. Nothing creates such a file. It's still worth reporting to the Fedora policy packages, whose scriptlet removes the wrong path.

### 4.2 Fewer changed layers per build

rpm-ostree packs every file that no RPM owns into one catch-all layer of about 140 MiB. That layer is mostly the initramfs, and dracut already builds the initramfs reproducibly. Production re-uploaded this layer on every build, and every machine downloaded it again on every `bootc upgrade`. The layer differed only because of:
- eight fontconfig `*-le64.cache-12` files, which record each font directory's mtime from build time;
- dnf's two `countme` files, a weekly counter.

`build_files/48-reproducible.sh`:
- pins the font directories' mtimes to epoch 1 and sets `SOURCE_DATE_EPOCH=1`;
- rebuilds the caches, and fails if the set of cache files changes;
- deletes `countme`, which dnf recreates.

`SOURCE_DATE_EPOCH` alone makes `fc-cache` write nothing at all, because it treats directories newer than the epoch as unstable. That's why the mtimes are pinned too. ostree stores no mtimes, so the pinned times don't ship.

Results, comparing two consecutive pushes:

| | before | after |
|---|---|---|
| changed layers | 4 (positions 0, 8, 38, 63) | 3 (positions 0, 8, 38) |
| MiB pushed and downloaded per update (same unowned files) | ~166 | ~25 |
| push, median | 22.5s | 17s |

The three remaining layers are the ostree commit, the rpmdb and dnf's history database. They legitimately change on every build.

The script costs 1.2s per build. The first update after the merge downloads the catch-all layer one last time.

**Limit.** This removes the churn that came from the build itself. The catch-all layer still changes, with all 140 MiB of it, whenever any file that no RPM owns changes. That includes everything in `system_files/` and anything the build scripts write outside packages. Most commits to this repo touch those files.

For example, `08d203b` → `faee8e1` changed only `grub-theme` and `60-custom.just`, and it still pushed 4 layers / 166 MiB. The saving applies to rebuilds where those files didn't change: package-only or CI-only changes, re-runs, and updates of the base image.

rpm-ostree 2026.3 recognises a `user.component` xattr, which can give chosen files a layer of their own. Giving the initramfs its own layer would make a `system_files` edit cost only a small layer. That changes the layer layout, so every machine would download the whole image once. It needs the owner's approval and hasn't been tried.

---

## 5. Results

### 5.1 Warm runs, 12 paired sets (signing included)

| | p50 | p90 | worst | best |
|---|---|---|---|---|
| production main (v2) | 265s | 308s | 314s | 223s |
| CI changes only | 228s | 276s | 282s | 191s |
| **merged (v2.1-full)** | **219s** | **251s** | **260s** | **182s** |

### 5.2 Runner CPU

The runner's CPU explains most of the spread. GitHub assigns one of five CPU models at random. The table shows the median wall time on each CPU:

| CPU | v2 | v2.1 CI only | v2.1 merged |
|---|---|---|---|
| Xeon 6975P-C | 231s | 197s | 183s |
| EPYC 9V45 | 234s | 211s | 211s |
| EPYC 9V74 | 271s | 237s | 219s |
| Xeon Platinum 8573C | 281s | - | 220s |
| EPYC 7763 | 302s | 274s | 252s |

On the same CPU, the merged version is 23-61s faster than v2. Most CPUs have only 1-3 samples, so read single cells loosely. On a 7763 the build takes about 125-140s and the rechunk about 72s. On a 6975P they take 82-96s and 46s.

### 5.3 Cold runs

There were too few samples on matching CPUs to give percentiles. In a paired run with every cache empty (greeter, RPMs, blob memory), all three on an EPYC 7763:

| | wall time |
|---|---|
| v2 | 438s |
| v2.1 CI only | 411s |

The merged version ran 279s with all caches empty, on a Xeon 6975P.

In production, the first run after the merge took 344s with a greeter cache miss on an EPYC 7763.

### 5.4 Where the time goes now (warm)

| part | fast CPU | slow CPU |
|---|---|---|
| setup, checkout, metadata, cache restore | ~12s | ~14s |
| waiting for the base pull | ~5s | ~8-14s |
| `10-packages.sh` (23 dnf transactions) | ~34s | ~47s |
| `50-initramfs.sh` (dracut ~18s, of which zstd 7s) | ~25s | ~34s |
| other build scripts | ~13s | ~17s |
| buildah start and commits | ~11s | ~15s |
| rechunk (`rpm-ostree compose build-chunked-oci`) | ~46s | ~72s |
| login + push | ~15-20s | ~15-20s |
| sign | 3-4s | 3-4s |

---

## 6. Correctness evidence

Final verify runs: 50409703930 (CI changes against the baseline) and 50403192307 (SELinux).
- **Identical:** `rpm -qa` (789), file capabilities (9), UID/GID sets (120), passwd/group/shadow entries (243).
- **SELinux store:** identical for the CI changes. For §4.1, only the files listed there differ.
- **File manifest and content:** besides §3.1 and §4.2, the only differences are the files that differ between any two production builds: fontconfig caches (before §4.2), the rpmdb, dnf history and `countme`.
- **Artifacts:** the GRUB fonts, `initramfs.img` and `greetd_kmscon.pp` have identical sha256s in the production and v2.1 images. tuigreet is rebuilt weekly and isn't bit-reproducible across toolchain weeks, which was already true in v2.
- **Published layers:** a v2.1 push shares 61 of 65 blobs with the production image it followed. That's the same as any production rebuild. Layers are still `tar+gzip` with the same compression, so installed machines download only what changed.

---

## 7. Status against the target

- **The warm median didn't get worse:** it went from 265s to 219s.
- **Normal warm runs are under 4 minutes, signing included,** on every CPU except the EPYC 7763, where the median is 252s.
- **Stretch goal: not met.** The worst run was 260s across all 12 sets, and 239s in the last four.

What's left on a slow runner is CPU time:

| part | time |
|---|---|
| build | ~125s |
| rechunk | ~72s |
| push | ~20s |
| base pull | ~15-20s |
| setup and signing | ~15s |
| **total** | **~250s** |

None of that can go without one of these:
- changing what is published: compression, layer layout, or package freshness through a prebaked weekly layer;
- caching work so that stale Fedora updates get published;
- choosing faster runners.

`rpm-ostree compose build-chunked-oci` (2026.3) runs on one core and has no compression or parallelism options.

**Cold greeter runs.** The greeter cache key is the ISO week plus a hash of the greeter inputs. The workflow runs only on pushes to `main`, so the first push of each week, or any push that changes the `Containerfile` or the greeter scripts, rebuilds the greeter. That adds 60-90s. In the post-merge run:

| part | time |
|---|---|
| cargo compiling tuigreet: dependencies | ~38s |
| cargo compiling tuigreet: its own crates | ~30s |
| Rust toolchain install | ~18s, ~12s of which was repo metadata, because the restored RPM cache predated §4 and had none |
| SELinux and font stages | 3s |

A cargo build cache keyed on the rustc version and the tuigreet source could take 40-60s off most weekly rebuilds. It wasn't pursued.

---

## 8. Rejected or not done

- **One dnf transaction:** shifts system UIDs. See [CI v2.0 §6.3](CI-v2.0).
- **`--noscripts`, or skipping scriptlets:** not done. §4.1 replaces only `semodule`, with a stand-in that is checked.
- **buildah layer caching keyed on inputs:** the build's real input includes the Fedora repos' state, so a cache hit would publish a stale image.
- **A weekly prebaked package layer:** freezes package versions for up to a week. It changes what gets published and needs a second pipeline.
- **Caching dracut's output:** its inputs are the whole tree.
- **zstd, other compression levels, OCI-directory push, `--max-layers`, `--previous-build`:** each changes published digests or the layer layout, which would make every machine download the whole image again.
- **Greeter stages in parallel:** §3.3.
- **`buildah --squash`:** 20s against 3s.
- **Starting the pull before checkout:** about 3s, but it needs the base image's name without the `Containerfile`.
- **Running "Check the image" during the rechunk:** about 1s. Not worth the complexity.

---

## 9. Caches: what changed since v2

- **RPM cache:**
  - it now also keeps the repo metadata;
  - each run marks all files as dated 1970, so dnf checks the metadata against the metalink and refetches whatever is out of date;
  - "Prune RPM cache" keeps the metadata and saves a new cache when packages or repos were added;
  - the stray-file check accepts only `<repo>-<16 hex>` directories.
- **Greeter artifacts:** same key as v2. The hash covers `build-grub-fonts.sh`, so §3.4 forced one rebuild.
- **Registry blob memory:** unchanged.
