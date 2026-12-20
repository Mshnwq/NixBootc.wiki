# CI v2.0

This page tells the full story of the CI optimization that became **CI v2.0**, merged into `main` with [PR #6](https://github.com/Mshnwq/NixBootc/pull/6).

> Followed by [CI v2.1](CI-v2.1). Several things on this page changed there: the RPM cache mount point, metadata caching, signing, and the greeter's parallel stages.

**In production:** on `main`, the first run after the merge took **290s**, with every cache empty. The next run, with warm caches, took **228s**, signing included. The workflow it replaced took 8m00s to 8m39s.

This records everything done to speed up the image CI. That covers what was measured, what was tried, what was kept, what was thrown away and why, and where it stands now. All of the work happened in a shadow repository. Nothing in this repository, its CI, its branches or the running system was changed. The only exceptions are a push-only git remote (`ci`) and this file.

Dates: 2026-12-17 to 2026-12-18.

---

## 0. The pipeline before and after

### Before: production at `4010836` (runs took 8m00s to 8m39s)

The red steps copy the image between podman's rootless and root stores, about 88s per run.

```mermaid
flowchart TB
  subgraph lint["Job: lint"]
    L1["Checkout, preflight<br/><small>7–13s, mostly runner startup</small>"]
  end
  subgraph build["Job: build_push"]
    B1["Checkout and setup<br/><small>starts only after lint passes</small>"]
    B2["Maximize build space · 54–86s<br/><small>deletes toolchains to free ~30 GB; peak use is ~10 GB</small>"]
    B3["Build image, rootless buildah · 155–200s<br/><small>compiles tuigreet + SELinux, downloads every RPM</small>"]
    B4["Copy to root's store · 54s<br/><small>podman save → sudo podman load</small>"]
    B5["Rechunk with rpm-ostree, lint · ~57s<br/><small>pulls the base image a second time</small>"]
    B6["Copy back to rootless store · 34s<br/><small>sudo podman save → podman load</small>"]
    B7["Push to GHCR, once per tag · 20–31s<br/><small>no memory of which layers GHCR has</small>"]
    B8["Sign with cosign · 13–16s"]
    B1 --> B2 --> B3 --> B4 --> B5 --> B6 --> B7 --> B8
  end
  lint -- needs --> build
  classDef waste fill:#fde8e8,stroke:#c62828,stroke-width:2px,color:#000
  class B4,B6 waste
```

### After: shadow `opt` at `4c07d4d` (paired runs took 193s to 262s, median 205s)

One job. The image stays in a single root store in RAM from build to push. Three Actions caches, shown in blue, skip work that repeats between runs. Dashed steps run only on a cache miss, or only in production.

```mermaid
flowchart TB
  A1["Checkout, then preflight<br/><small>lint job folded in; nothing is built if it fails</small>"]
  A2["Check build space<br/><small>cleanup only when / has &lt; 40 GB free</small>"]
  A3["Mount image store in RAM<br/><small>tmpfs 15 GB when RAM ≥ 14 GB</small>"]
  A4["Restore caches"]
  subgraph store["Root image store, in RAM"]
    A5["Pull base, prepare RPM mounts · ~16s<br/><small>base dnf.conf + keepcache; cache bind mount</small>"]
    A6["Build greeter artifacts · miss only<br/><small>tuigreet + SELinux in parallel, ~+90s</small>"]
    A7["Build image, root buildah · 80–110s<br/><small>greeter from cache; RPMs from cache</small>"]
    A8["Check the image · ~3s<br/><small>greeter runs; no CI mount left; dnf.conf unchanged</small>"]
    A9["Rechunk with rpm-ostree, lint · 44–59s<br/><small>reads the build output in place, no copies</small>"]
    A10["Push once, copy tags in GHCR · 20–29s<br/><small>only changed layers upload; all tags = one digest</small>"]
    A5 --> A6 --> A7 --> A8 --> A9 --> A10
  end
  A11["Save caches · 0–5s<br/><small>only what changed; failure = warning</small>"]
  A12["Sign with cosign · ~15s<br/><small>production only</small>"]
  A1 --> A2 --> A3 --> A4 --> A5
  A10 --> A11 --> A12

  C1[("Greeter artifacts<br/><small>key: ISO week + input hash</small>")]
  C2[("RPM packages<br/><small>key: ISO week; metadata never cached</small>")]
  C3[("Registry blob memory<br/><small>which layers GHCR already has</small>")]
  C1 -. ARTIFACTS image .-> A7
  C2 -. bind mount .-> A7
  C3 -. skip known layers .-> A10

  classDef cache fill:#e3eefc,stroke:#1f6feb,stroke-width:2px,color:#000
  classDef sometimes stroke-dasharray:5 4
  class C1,C2,C3 cache
  class A6,A12 sometimes
```

---

## 1. Goal and ground rules

**Goal:** a normal successful CI run in under 4 minutes of wall-clock time. The run at the start averaged 7–8 minutes in production.

**Rules held throughout:**

- Work only in a shadow copy, created from the `HEAD` commit only. The staged and uncommitted changes in this repo were never committed or pushed.
- No change to production CI, the production branch or the running system.
- Do not weaken correctness, skip checks or hide work. Do not assume faster hardware.
- Report median and worst runs, not single lucky runs.

**Rules added by the owner along the way:**

- **Skip signing in the shadow.** The shadow repo has no `SIGNING_SECRET`, and production's key can't be read back. Cosign install plus signing costs about 13–16s in production, so add that to every shadow number when comparing against the 4-minute target.
- **The shadow repo is public**, so it gets the same runner class as production and costs no Actions minutes.
- **Published layer digests must not change.** See §6.6 for why.

---

## 2. Setup

### 2.1 Shadow repository

- **Repo:** <https://github.com/Mshnwq/nixbootc-ci>, public.
- **Created from:** `HEAD` = `4010836` ("Greeter: run tuigreet as greetd, and drop builddir and auto-cpufreq"). The staged and working-tree changes were not included. The index fingerprint (`git write-tree` = `2533e3b…`) and the working-tree diff hash were checked before and after the push and did not change.
- **Image package:** `ghcr.io/mshnwq/nixbootc-ci`. The package name follows the repository name, as the workflow intends.

### 2.2 Push-only remote in this repo

```
remote.ci.url          no-fetch://push-only                       # fetch deliberately broken
remote.ci.pushurl      git@github.com:Mshnwq/nixbootc-ci.git
remote.ci.skipfetchall true                                       # git fetch --all ignores it
remote.ci.tagopt       --no-tags
```

Only one push was ever made through it:

```
git push --no-follow-tags ci 4010836cca7f43f682a7d4d11a9578e4d63e444c:refs/heads/main
```

All later work happened in a separate clone of the shadow repo in a scratch directory. Nothing was pushed to `origin`.

### 2.3 Credentials, and what blocked me

- **gh token scope.** The `gh` token has `repo` scope but not `workflow`. GitHub refuses pushes that touch `.github/workflows/` over HTTPS without that scope, so HTTPS pushing was not used.
- **SSH key.** `~/.ssh/github` is passphrase-protected and no agent was reachable from the session. The owner started an agent at `$XDG_RUNTIME_DIR/claude-ci.sock` and loaded the key. Every push ran with `SSH_AUTH_SOCK` set to that socket. The socket disappeared once mid-way and the owner restarted it.
- **Commit signing.** The owner's global git config signs commits with GPG, and the pinentry prompt blocked a non-interactive commit. Signing was turned off only in the scratch clone (`git config --local commit.gpgsign false`), so commits in the shadow repo are unsigned. Global config was not touched.
- **Scratch directory.** It was wiped once mid-way. Nothing was lost, because everything was already pushed; the clone and helper scripts were recreated.

### 2.4 Shadow-only adjustment (`baseline` branch, `37aaff7`)

`4010836` cannot complete in the shadow, because the sign step fails without the secret. The first run of unmodified `main` confirmed this: it failed only at "Sign container image" after 661s. So the `baseline` branch adds one shadow-only commit:

- Cosign install and sign set to `if: false`, because the secret doesn't exist in the shadow repo.
- Publish steps (rechunk, login, push) run on any branch except PRs, not only the default branch, so experiment branches exercise the whole pipeline.
- Push trigger on `'**'` instead of `main`.
- `.github/dependabot.yml` removed, so Dependabot PRs don't compete for runners. It had already opened five PRs on the shadow `main` before this commit existed.

Build, rechunk and push are otherwise production's, byte for byte. `baseline-2` and `baseline-3` point at the same commit, so baseline runs could be dispatched in parallel. They have their own concurrency group because the ref differs.

**Note on triggers.** Pushing three new branches in one `git push` produced no workflow runs. GitHub does not always create push events for brand-new branches pushed together. From then on, runs were started with `gh workflow run build.yml --ref <branch>` (`workflow_dispatch`).

### 2.5 Runners

All runs used `ubuntu-24.04` hosted runners for public repositories: 4 vCPU, 16 GB RAM, about 145 GB root disk with about 89 GB free, and 4 GB swap. The CPU model varied between runs:

- AMD EPYC 7763, EPYC 9V45 and EPYC 9V74
- Intel Xeon Platinum 8573C and Xeon 6975P-C

Tooling on the image: buildah 1.33.7, podman 4.9.3, skopeo 1.13.3. Runner image version `20261129.29.1`.

**Runners vary a lot.** The same work took 105s on one runner and 180s on another, and Fedora mirror speed changes over the day. For that reason, final comparisons use **paired runs**: an optimized run and a baseline run dispatched at the same moment, so both face the same conditions.

### 2.6 Cost

The shadow repo is public. Its Actions minutes appear in the billing page as gross usage, but they are 100% discounted as free public-repo usage, as are public GHCR packages. Actions cache storage has a 10 GB per-repo limit with eviction and is not billed. The billing page showed $5.51 gross and $5.51 discount, so $0 net.

---

## 3. Measuring the baseline

### 3.1 Production, same commit

Per-step times from production runs of this commit and the two before it:

| Run | Wall | Maximize space | Build | Rechunk | Push | Cosign + sign |
|---|---|---|---|---|---|---|
| 50015108721 (`4010836`) | 8m00s | 82s | 184s | 150s | 22s | 13s |
| 49990942504 | 8m31s | 54s | 200s | 193s | 31s | 14s |
| 48448471062 | 8m39s | 86s | 155s | 212s | 20s | 16s |

The lint job ran in parallel with the build job and gated it. It took 7–13s, mostly runner startup; the preflight check itself takes about 1s.

### 3.2 Profile of the production log (run 50015108721)

The full log was downloaded and the gaps between timestamped lines were analysed.

**Maximize build space (54–86s, sometimes up to 180s).** It deletes preinstalled toolchains to free about 30 GB, taking `/` from 89 GB free to 118 GB free. This build never needs that much: the measured peak, including all tarballs, was about 10 GB.

**Build Image (155–200s):**

| Phase | Time |
|---|---|
| Base pull | ~15s |
| tuigreet stage (dnf install of cargo/rust/gcc, then `cargo build`) | ~62s |
| SELinux stage (dnf install of checkpolicy/policycoreutils, compile) | ~9s |
| `10-packages.sh` (about 25 separate `dnf_install` transactions) | ~72s |
| `15-desktop-base.sh` | ~5s |
| `20-system-files.sh` (mostly `semodule`) | ~5s |
| Strip, slim and other stages | ~10s |
| Commit | ~5s |

Inside `10-packages.sh`, two transactions stalled for about 10s each at "Prepare transaction". These turned out to be SELinux policy-module scriptlets (greetd-selinux, flatpak-selinux, waydroid-selinux), each of which rebuilds the policy store.

**Rechunk (150–212s).** Building with buildah's rootless store forces several copies:

| Phase | Time |
|---|---|
| `podman save` of the rootless image to a tarball | 16s |
| `sudo podman load` into root's store | 38s |
| Pulling the fedora-bootc tool image again, now into root's store | ~9s |
| `rpm-ostree compose build-chunked-oci`: "Generating commit" | 10s |
| `rpm-ostree compose build-chunked-oci`: "Generating container image" | 38s |
| `bootc container lint` | 0.6s |
| `sudo podman save` | 12s |
| `podman load` back into the rootless store for the push action | 22s |

About 100s of the rechunk step is copying the same image between stores.

**Storage driver.** The rootless store reported "Storage driver is not 'overlay'", so it was not using native overlay.

### 3.3 Shadow baseline runs

| Set | Runs (wall clock) |
|---|---|
| First unmodified `main` run (`4010836`) | 661s, which failed only at signing as expected |
| First `baseline` dispatch set | 586s, 694s, 809s |
| Paired set 1 (vs `aab156e`) | 652s, 636s, 613s, 547s, 533s |
| Paired set 2 (vs `4c07d4d`) | 459s, 683s, 604s, 466s, 552s |

The ten paired baseline runs have a **median of 578s and a worst of 683s**. The shadow baseline was slower than production's recent runs, because runners and mirrors were slower during those hours. That is why the final comparison is paired.

---

## 4. Ideas considered

The profile pointed at five things:

1. Remove the second job (lint), which costs 10–15s of runner startup for a 1s check.
2. Stop freeing disk space that isn't needed.
3. Stop copying the image between rootless and root stores.
4. Don't recompile tuigreet and the SELinux module on every run.
5. Reduce dnf overhead.

These were considered and **rejected without being tried:**

- **buildah `--layers` with a registry layer cache.** buildah 1.33 does not include the contents of `RUN --mount=type=bind,from=ctx` in its layer cache key. A change to `build_files/` could therefore reuse a stale layer. That is a correctness risk.
- **Matrix reduction.** The matrix has one entry, so there is nothing to reduce.
- **Skipping rechunk, lint, preflight or the greeter checks.** That would hide work and weaken correctness.
- **Faster or larger runners.** That would assume hardware the target doesn't have.

---

## 5. Changes kept (branch `opt`)

Each change is a separate commit so it can be reviewed and measured on its own.

### 5.1 `e6c9760`: preflight is the first step of the build job

Before, `lint` was its own job and `build_push` declared `needs: lint`. Now `./tools/preflight.sh` is the first step after checkout in the build job. A failure stops the job before anything is built, so the guarantee is the same: nothing is published over a red lint. **Saves 10–15s** of second-runner startup and job handoff.

### 5.2 `df02cc1`: free disk space only when needed

A "Check build space" step reads free space on `/`. `ublue-os/remove-unwanted-software` now runs only when there is less than 40 GB free. The peak disk use measured on disk storage was about 10 GB, with 80 GB still free. A future runner image with less disk still gets the cleanup automatically. **Saves 30–180s.**

### 5.3 `e08c849`: one root image store from build to push

- The build runs as `sudo buildah build --format oci …` instead of `redhat-actions/buildah-build`. It uses the same arguments: `--format oci`, the metadata action's tags and labels, and `SOURCE_SUFFIX`.
- Rechunk reads the image directly from root's store, which already holds the fedora-bootc base it was built from, so the tool image needs no second pull. The save/load round trips are gone.
- The push runs `sudo podman push` with the login action's auth file. The first tag is pushed, and the other tags are pointed at the same digest inside the registry with `skopeo copy --preserve-digests`, instead of being pushed once per tag.
- A new check fails the job unless every tag resolves to the pushed digest.
- The push step still outputs `digest`, as before.

Root's store uses native overlay, where the rootless store didn't. **Rechunk went from 150–212s to about 55–85s.**

### 5.4 `3cfa38f`: log disk use at its peak

`df -h /` runs after the rechunk, so the 40 GB threshold in §5.2 is backed by data from every run.

### 5.5 `8d6c440` + `a58ace4`: compile the greeter artifacts once, then reuse them

**Containerfile changes:**

- A new `artifacts-build` stage (`FROM scratch`) collects `/out` from `tuigreet-build` and `selinux-build`.
- `ARG ARTIFACTS=artifacts-build` is declared at the top. The final stage copies `/tuigreet/tuigreet`, `/tuigreet/LICENSE` and `/selinux/greetd_kmscon.pp` with `COPY --from=${ARTIFACTS}`.
- **Plain local builds are unchanged.** The default `ARTIFACTS` points at the in-file stage, so both compile stages run as before.

**CI:**

1. Compute the key: `greeter-artifacts-<ISO week>-<hashFiles(Containerfile, build-tuigreet.sh, tuigreet-wallpaper.patch, build-selinux.sh, selinux/**)>`.
2. Use `actions/cache` with that key on `greeter-artifacts.tar`. There are no `restore-keys`, so only an exact match is ever used.
3. On a miss, build `--target artifacts-build` with `--jobs 2`, so tuigreet and SELinux compile in parallel, and save the result as an OCI archive.
4. Run `podman load` on the archive, then build with `--build-arg ARTIFACTS=localhost/greeter-artifacts:ci`. buildah skips stages nothing uses, so neither compile stage runs.
5. **Check the image:** in the built image, `ldd /usr/bin/tuigreet` must show no "not found" libraries, and `tuigreet --version` must run. This proves a binary compiled against an earlier base still works on the current one.

**Invalidation:** any change to the hashed files, or a new ISO week, compiles from scratch. The weekly expiry keeps compiler and toolchain updates at most a week behind. A pull request cannot write cache entries that `main` reads, because of GitHub's cache scoping.

**Why `a58ace4` exists.** The first version used an alias stage, `FROM ${ARTIFACTS} AS artifacts`. One run (50238847993) failed after `buildah build` had already tagged all three tags, with `Error: identifier is not an image` and exit code 125. That matches buildah's cleanup of stage images, and is close to the known issue containers/buildah#5491, where a base image is removed during cleanup. The investigation:

| Variant | Description | Result |
|---|---|---|
| A | `podman load` plus alias stage, as in `8d6c440` | 30/30 passed in isolation |
| G | `buildah pull oci-archive:` plus alias stage | 30/30 passed |
| D | A with `--rm=false` | 6/6 failed, dropped |
| H | `COPY --from=${ARTIFACTS}` with no alias stage | 25/25 passed |

In variant H, with the override set, the builds showed `compiled=0`, meaning both compile stages were skipped. The shipped `/usr/bin/tuigreet` sha256 equalled the cached binary in every job. With no override, the build compiled from the stages (196 "Compiling" lines). Separate cargo builds produce different hashes, which was already true before this change. The failure rate was about 1 in 60, so 25/25 is strong but not conclusive. Variant H removes the construct that matches the known bug.

**Saves about 80–100s** on a cache hit. A miss is about as slow as before, with the two compile stages now running in parallel.

### 5.6 `d24c610` + `8872eeb` + `f33b320`: persist podman's registry blob memory

**Problem.** After §5.3, the push took 40–90s. podman stores layers uncompressed. On a fresh runner it has no record of which compressed blob in the registry corresponds to which local layer, so it recompresses and uploads every layer, about 900 MiB. The probe (§6.1) showed that pushing the same image a second time takes 3–4s, because podman then knows.

**Layer reproducibility.** Manifests of the published images were compared. Between any two builds, 61 of 65 layers are byte-identical, and only about 4 layers (about 162 MiB) differ. Between the baseline image and the new root-built image, 5 layers (175 MiB) differ. Rechunking is therefore highly reproducible, and only the changed layers need uploading.

**Fix.** Root's `/var/lib/containers/cache/blob-info-cache-v1.sqlite`, together with its WAL and SHM files, is restored from `actions/cache` before the push and saved afterwards:

- The key is `blobinfo-<run_id>` with `restore-keys: blobinfo-`, so each run restores the newest entry and saves its own.
- **Same push command, same digests.** The file only decides whether a layer is re-sent. Before reusing a blob, podman checks with a HEAD request that it really exists in the registry.
- A missing or stale file just means a full push, as before.

**The fix took three commits, because the first two were broken:**

1. **`d24c610`.** The seed step was gated on `steps.blobinfo.outputs.cache-matched-key`, but the combined `actions/cache` action only outputs `cache-hit`, so the gate was always false and the file was never seeded. It also saved only the `.sqlite` file without its WAL, so the saved entry was 21 KB instead of about 217 KB.
2. **`8872eeb`.** Switched to `actions/cache/restore` and `actions/cache/save`, and copied `blob-info-cache-v1.sqlite*`. But the `*` was expanded by the unprivileged shell, which cannot read root's `0700` cache directory, so `cp` received the literal pattern. All six runs failed after a successful push, at the save step. The push in those runs already took 20–25s, which shows the restore worked.
3. **`f33b320`.** The glob is now expanded as root (`sudo sh -c 'cp …sqlite* …'`). A failed save is now a `::warning::` rather than a red run, because it only makes the next push slower.

A "layers already in the registry: N of 65" counter was added and then removed again: podman prints no "skipped" lines without a TTY, so it always showed 0.

**Push: 50–76s down to 20–27s.**

### 5.7 `aab156e`: keep root's image store in RAM

When the runner has at least 14 GB of RAM, `/var/lib/containers` is mounted as `tmpfs` with `size=15G,mode=0700`. A containers.conf drop-in sets `image_copy_tmp_dir` to `/var/lib/containers/tmp`. Runners with less RAM keep the store on disk and log a notice. The step also prints `lscpu` and `df` for the record.

The probe (§6.1) showed that on the same Xeon 6975P CPU the rechunk took 53s on disk and 44s on tmpfs. On the slower-disk AMD runners it took 79s on disk and 52s on tmpfs. Pull and commit also got faster.

Peak tmpfs use was 8.4 GB, including a cold greeter build. The lowest free memory seen during a run was 5.9 GB, and tmpfs pages can also swap. **Rechunk went from 69–94s to 44–59s.**

This is checkpoint `checkpoint-1` (`aab156e`): median 243s, worst 276s (§7).

### 5.8 `4c07d4d`: keep downloaded RPMs between runs, with no Containerfile change

**Why.** dnf downloads about 185 MiB from Fedora mirrors on every build. Mirror speed was the largest source of variance seen:

- One run's build step took **2132s** on curl timeouts and 404s from mirrors (run 50232934882).
- Several builds took about 300s instead of about 110s because firmware packages arrived at 340–500 KiB/s.

**How it works.** Only CI behaves differently; `buildah build` receives two bind mounts that exist only while each `RUN` executes:

- `--volume $PWD/rpm-cache:/run/ci-dnf:rw` holds the package cache.
- `--volume $PWD/dnf-ci.conf:/etc/dnf/dnf.conf:ro` is the base image's own `dnf.conf`, with `keepcache=True` and `system_cachedir=/run/ci-dnf` inserted under `[main]`. It is mounted read-only over the existing file, so nothing new is created in the image.

No build script writes `dnf.conf` (checked with `rg`), so the read-only mount cannot break the build.

**Freshness is unchanged.** Before saving, everything except `<repo>/packages/` is deleted. Repository metadata is therefore downloaded fresh on every build, exactly as before. dnf only uses a cached RPM whose checksum matches the current metadata.

**Invalidation:**

- The key is `rpms-<ISO week>-<run_id>` with `restore-keys: rpms-<ISO week>-`, so a new week starts with an empty cache and it cannot grow without bound.
- A run saves only when it downloaded new RPMs.
- A missing cache just means downloading again.

**Guard.** "Check the image" runs on every build and fails it unless:

- `/run/ci-dnf` does not exist in the final image, and
- the final image's `/etc/dnf/dnf.conf` is byte-identical to the base image's.

**Measured.** The cold run (which fills the cache) took 249s. On the warm run, every transaction showed "Need to download 0 B" and 276 packages showed "Already downloaded"; the build step took 107s instead of 133s, and the whole run 221s.

Pre-pulling the base for the `dnf.conf` read takes about 16s, but that time was already being spent in the build step.

---

## 6. Experiments, probes and dead ends

### 6.1 Storage and rechunk probe (`probe` branch, run 50137343972)

A 2×2 matrix, disk vs. tmpfs and two repeats each, ran the full build, two rechunk variants, and several push variants with per-phase timings, CPU breakdown from `vmstat`, and peak disk and memory use:

| | disk (Xeon 6975P) | disk (EPYC 9V74) | tmpfs (EPYC 9V45) | tmpfs (Xeon 6975P) |
|---|---|---|---|---|
| Pull | 14s | 25s | 13s | 11s |
| Rechunk to containers-storage | 53s | 79s | 52s | 44s |
| Rechunk to OCI dir | 42s | 62s | 46s | 41s |
| First push from containers-storage | 86s | 41s | 37s | 52s |
| Second push, same image | 3s | 4s | 3s | 3s |
| First push of OCI dir | 149s | 76s | 162s | 167s |
| Second push of OCI dir | 5s | 8s | 7s | 7s |
| Load OCI dir into store (for lint) | 7s | 10s | 7s | 7s |

The CPU sat 80–99% idle during pushes, so upload speed is set by GHCR and the network, not the runner.

### 6.2 Rejected: pushing rpm-ostree's OCI directory output

An OCI-directory output from the rechunk would make the push cheap with no state to persist, because the compressed digests are known up front. However, rpm-ostree compresses differently from podman. All 64 non-empty layer digests changed (873 MiB with the new compression against 895 MiB with podman's). That would make every installed machine download the entire image once on its next `bootc upgrade`. The owner judged that unacceptable, and §5.6 was done instead.

### 6.3 Reverted: one dnf transaction per stage (`5049136`, reverted by `4861787`)

`dnf_install` was changed to collect package names and install them in one transaction at the end of each script. It was measured to save about 30s.

The content comparison (§8) found that this **moved system UIDs/GIDs**, because the order in which packages create users changed:

| Account | Baseline | Merged |
|---|---|---|
| greetd | 973 | 971 |
| dnsmasq | 974 | 977 |
| unbound | 975 | 978 |
| pipewire | 977 | 974 |
| rtkit | 978 | 975 |
| flatpak | 971 | 972 |
| power (group) | 972 | 973 |

On an installed bootc system, `/var/lib/greetd` and similar directories keep their old owners, so an upgrade would break those services. The change was reverted. After the revert, all 45 accounts are identical to baseline.

**Lesson for later.** Transaction boundaries and order in `10-packages.sh` and `15-desktop-base.sh` decide system UIDs. Adding or reordering packages there can shift IDs the same way. The ID assignment is fragile in itself, independent of CI.

### 6.4 The intermittent buildah failure

See §5.5 for the full investigation.

### 6.5 The `countme` question

The verify harness (§8) twice reported `/var/lib/dnf/repos/*/countme` missing from the RPM-cache build. The probe `probe3` tested:

- a plain `podman run` with and without the CI mounts;
- six `buildah build` variants: no mounts; mounts with an empty cache; mounts with a packages-only cache; and each of those with the Containerfile's own `/var/cache` cache mount.

`countme` was present in every case. It is also present in the **published** images built by real CI: `37aaff7` (baseline), `aab156e` and `4c07d4d` (RPM cache, warm). The difference appears only in the verify harness, which builds twice in a row on one runner. The exact mechanism there is unexplained, but the shipped image is correct.

### 6.6 Fedora mirror variance

Mirror variance is outside CI's control. The RPM cache (§5.8) removes most of it on warm runs. Cold-cache runs, and the first metadata fetch of every run, are still exposed.

---

## 7. Results

### 7.1 Every configuration measured

Wall clock is from run start to the end of the last job. Shadow runs exclude signing.

| Configuration | Runs | Wall clock |
|---|---|---|
| Production `4010836` | 3 | 480s, 511s, 519s |
| Shadow baseline `37aaff7` | 3 + 10 paired | 586, 694, 809; paired 652, 636, 613, 547, 533, 459, 683, 604, 466, 552 |
| `3cfa38f` (§5.1–5.4, dnf merge still in) | 1 | 357 |
| `8d6c440`, greeter cache miss | 1 | 368 |
| `8d6c440`, greeter cache hit | 3 | 245, 303, 239 |
| `d24c610` (blob memory not working) | 4 | 2285 (mirror stall), 228, 225, 1 buildah failure |
| `a58ace4` (dnf merge still in) | 5 | 385 (greeter miss), 282, 274, 250, 261 |
| `4861787` (dnf merge reverted) | 5 | 247, 331, 251, 350, 263 |
| `8872eeb` | 6 | all failed at the save step after a successful push (199–436s) |
| `f33b320` | 7 | 308, 288, 288, 268, 281, 267, 296 |
| **`aab156e` = `checkpoint-1`** | 1 + 5 paired | 259; paired 265, 276, 234, 201, 243 |
| **`4c07d4d` (current)** | 2 + 5 paired | 249 (RPM cache cold), 221; paired 196, 193, 205, 238, 262 |

### 7.2 Headline: paired runs

| | Median | Worst | Under 240s (shadow) | Estimated with signing (+15s) |
|---|---|---|---|---|
| Baseline (10 runs) | 578s | 683s | 0/10 | ~593s / ~698s |
| `aab156e` (5 runs) | 243s | 276s | 2/5 | ~258s / ~291s |
| **`4c07d4d` (5 runs)** | **205s** | **262s** | **4/5** | **~220s / ~277s** |

CPUs behind the `aab156e` paired runs, in order: EPYC 7763, EPYC 7763, Xeon Platinum 8573C, Xeon 6975P-C, EPYC 9V45. The `4c07d4d` runs drew from the same pool.

### 7.3 Where the time goes now (typical warm run, about 205s)

| Phase | Time | What's left |
|---|---|---|
| Setup, checkout, preflight, metadata, cache restores | ~15s | |
| Base pull and reading `dnf.conf` | ~16s | |
| Build | 80–110s | dnf installs and scriptlets, including about 20s of SELinux policy rebuilds that are inherent to the packages; system files and `semodule` about 5s; strip and slim about 10s; commit |
| Image checks | ~3s | |
| Rechunk | 44–59s | `rpm-ostree` is single-threaded and already on RAM storage |
| Push | 20–29s | about 4 changed layers (about 160 MiB) per build |
| Saving caches | 0–5s | |

---

## 8. Correctness evidence

### 8.1 Content comparison (`verify` branch, `tools/verify.sh`)

`verify.sh` builds both versions in one job, from the same base digest and the same Fedora repos within minutes:

- **baseline** the way production does it: a rootless build, then save/load into root's store;
- **`opt`** the new way: a root build. Since §5.8, `opt` is built twice with the CI RPM-cache mounts and metadata pruned in between, so the measured build installs every package from cache.

Each image is rechunked, and then the job compares:

- `bootc container lint`;
- `rpm -qa` (NEVRA);
- a full file manifest (path, mode, uid, gid, type, size, link target), with ostree object files and podman-injected `/etc/hosts`, `/etc/hostname` and `/etc/resolv.conf` excluded;
- sha256 of every file in `/usr` and `/etc`;
- `getcap -r`;
- content diffs of `passwd`, `group`, `shadow`, `gshadow` and their `-` backups, `subuid`, `subgid` and the SELinux `extra_varrun` module;
- the UID/GID set.

Final run, 50296443813 (`opt` at `4c07d4d`, warm cache: 296 packages from cache, 25 of 25 transactions downloaded nothing):

| Check | Result |
|---|---|
| `bootc container lint` | both pass |
| Packages (NEVRA) | **identical**, 779/779 |
| File capabilities | **identical** |
| `passwd`, `group`, `shadow`, `gshadow` and backups, `subuid`, `subgid` | **identical** |
| UID/GID set | **identical**, 45 accounts |
| SELinux store (`extra_varrun`, `file_contexts`) | **identical** |
| Remaining byte differences | Files that change with every build: `/usr/bin/tuigreet` (cargo output isn't reproducible), fontconfig caches (they embed timestamps), `rpmdb.sqlite`, libdnf5 transaction history, dnf `countme` sizes |
| Structural differences | Empty `/var/cache` and `/var/log` directories (mode 1755) exist only in the root build; they are the Containerfile's cache-mount targets. bootc only uses image `/var` content on first install, and lint passes. The verify-only `countme` absence is explained in §6.5 |

Earlier verify runs:

- **50256275034:** the script stopped partway because of a `pipefail` problem.
- **50258129453:** found the UID shift from §6.3.
- **50260031787:** after the revert, accounts and SELinux were identical.
- **50288680765 and 50296443813:** RPM-cache builds.

### 8.2 Guards in every CI run

1. `tools/preflight.sh`, unchanged, now the first step.
2. `RUN bootc container lint` inside the Containerfile, unchanged.
3. The cached greeter must have resolvable libraries and `tuigreet --version` must run on the new base.
4. The RPM-cache mounts must leave no trace: no `/run/ci-dnf`, and `dnf.conf` identical to the base's.
5. `bootc container lint` on the rechunked image, unchanged.
6. Every pushed tag must resolve to the pushed digest.

None of the original checks was removed or relaxed. The rechunk still has no silent fallback: if it fails, nothing is published.

---

## 9. Caches: keys, invalidation and fallback

| Cache | Key | Invalidated by | On a miss or failure |
|---|---|---|---|
| Greeter artifacts (`greeter-artifacts.tar`) | `greeter-artifacts-<ISO week>-<hash of Containerfile, build-tuigreet.sh, patch, build-selinux.sh, selinux/**>` | Any change to those files, or a new week. Exact match only | Compiles both stages in this run, in parallel (about +80–100s) |
| Registry blob memory (`blob-info-cache-v1.sqlite*`) | `blobinfo-<run_id>`, restore newest `blobinfo-*` | Replaced every run | Full push with recompression (about 40–90s). A failed save is a warning, never a failure |
| RPMs (`rpm-cache/<repo>/packages`) | `rpms-<ISO week>-<run_id>`, restore newest of the week | A new week. Metadata is never cached | Downloads from mirrors as before. Saved only when new RPMs arrived |

The image store (§5.7) is not a cache. It falls back to disk when RAM is short. Disk cleanup (§5.2) only runs below 40 GB free.

---

## 10. Status against the target

- **Median: met.** 205s paired, about 220s with signing.
- **Worst case: not met.** 262s, about 277s with signing; one of five paired runs.
- **Cold paths are slower.** A greeter-cache miss adds about 90s (once a week, or when those inputs change). A cold RPM cache adds about 28s.

Getting the worst case under 4 minutes would need cuts to work that belongs to the image itself:

- about 20s of SELinux policy rebuilds in package scriptlets;
- single-threaded `rpm-ostree` rechunking;
- registry upload throughput;
- a slower CPU on some runners.

None of these can be removed without weakening checks or assuming faster hardware.

---

## 11. Repository and artifact state

**Shadow repo branches:**

| Branch | Contents |
|---|---|
| `main` | `4010836` only, untouched since the first push. Still has `dependabot.yml`, and five Dependabot PRs are open against it |
| `baseline`, `baseline-2`, `baseline-3` | `37aaff7`, the shadow-only adjustment from §2.4 |
| `opt` | **current work, at `4c07d4d`** |
| `opt-b`, `opt-c` | intermediate points of `opt` used for early measurements |
| `checkpoint-1` | `aab156e` |
| `verify` | the content-comparison workflow and `tools/verify.sh` |
| `probe`, `probe2`, `probe3` | one-off experiments |

**GHCR (`ghcr.io/mshnwq/nixbootc-ci`):** `latest`, date tags, short-SHA tags, and `probe-*`/`probe-oci-*` tags from §6.1.

**Shadow Actions caches:** `greeter-artifacts-2026W51-*`, `blobinfo-*` and `rpms-2026W51-*`.

**This repo:** the `ci` remote (§2.2) and this file. Staged changes were untouched, and the index and working tree were otherwise unchanged.

**Proposed cleanup, which needs the owner's OK:**

- delete `probe`, `probe2`, `probe3`, `baseline-3`, `opt-b` and `opt-c`;
- delete the `probe-*` GHCR tags;
- close the five Dependabot PRs in the shadow repo.

---

## 12. Porting to production

**Done, as CI v2.0.** [PR #6](https://github.com/Mshnwq/NixBootc/pull/6) (branch `ci-v2`) replays `opt` onto `main` at `4010836`, as twelve commits. They were later GPG-signed in place, so on `main` they are `cb8da37` through `0ea5af3`, merged by `554d593`:

- **Left out:** the shadow-only commit `37aaff7`.
- **Left out:** the dnf merge (`5049136`) and its revert, which cancel each other out.
- **Added:** `c87cb11`, which gives the blob-memory steps the same condition as the push (default branch, not a PR).

The commits have new SHAs, so no commit on `main` is `4c07d4d` itself. Production results after the merge:

| Run on `main` | Wall clock |
|---|---|
| First run after the merge (every cache cold) | 290s |
| Second run (caches warm) | 228s, signing included |

The port was done like this, taking `opt` without the shadow-only commit `37aaff7`:

- re-enable the cosign install and sign steps;
- restore `branches: [main]` and the default-branch conditions on rechunk, login and push;
- keep `dependabot.yml`.

Everything else in `opt` is meant for production as is:

- the Containerfile `ARTIFACTS` change, which leaves plain local builds unchanged;
- the workflow steps.

The staged changes in this repo touch `10-packages.sh`, `30-services.sh`, `44-strip-base.sh`, a new `50-initramfs.sh`, Plymouth files and kargs. None of the kept CI changes edit `build_files/`, so there is no textual conflict. The `dnf.conf` guard and the RPM cache are unaffected by those scripts, as long as they don't write `/etc/dnf/dnf.conf`.

**Before merging:**

- **Verify the combined result.** Run `tools/verify.sh` (or its logic) against the combination, because `50-initramfs.sh` adds new work to the build that hasn't been measured.
- **Check that UIDs didn't move.** The package changes in `10-packages.sh` can shift UIDs (§6.3), with or without CI changes. Compare the UID/GID set against the currently published image.
