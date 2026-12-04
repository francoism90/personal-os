# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

This is a [BlueBuild](https://blue-build.org/) recipe repository, not an application. It declaratively
describes a custom Fedora CoreOS OCI image (headless uCore; the Aurora and COSMIC desktop images were removed in favour of
running stock Bazzite on the desktop) — there is no app code to run, build, or unit test
locally. "Building" means BlueBuild's tooling interprets the recipe/module YAML and produces a container
image; that only happens in CI (or manually via the `bluebuild` CLI, which is not installed in this repo).

## Secrets and personal data — never commit them or put them in files

Both the repo and the built images on `ghcr.io` are public, and anything under `files/` is baked into
every image that includes it. Never write any of the following into a file in this repo (even an
untracked or gitignored one), never add a file that contains it, and never commit it:

- Passwords, password hashes, API tokens, private keys (SSH, GPG, cosign, TLS), Wi-Fi PSKs, VPN/WireGuard
  configs with keys, or `.env`-style credential files.
- Personal data: email addresses, phone numbers, home/real names beyond the existing `francoism90` handle,
  hostnames, internal IPs/MACs, ZFS pool or disk serial numbers, Tailscale/Syncthing device IDs.

If a change needs a secret, use a GitHub Actions secret (like `SIGNING_SECRET`) or have it set on the host
at runtime (e.g. a `ujust` recipe that prompts for it); keep only placeholders in the repo. Before committing,
check the staged diff (`git diff --cached`) for anything like the above, and if a secret was ever pushed,
treat it as leaked: rotate it, don't just delete the commit.

## Building / validating changes

- There is no local build, lint, or test command in this repo. Recipe YAML is validated by BlueBuild
  itself at build time.
- Builds run via `.github/workflows/build.yml`, using the reusable `blue-build/github-action`, matrixed
  over `recipes/recipe-*.yml` (currently only `recipe-ucore.yml`, based on `ghcr.io/ublue-os/ucore:testing`). Triggers: push (except docs-only changes), pull_request, a daily
  06:00 UTC schedule, and manual `workflow_dispatch`. `.github/workflows/check-base-images.yml` also runs every
  2 hours: it compares each built recipe's base image digest with the `org.opencontainers.image.base.digest` label
  on our published `:latest` and dispatches `build.yml` when they differ (base tags aren't published at a fixed
  time, so a fixed cron can't track them). It skips if a build is running, or if the last build already failed on
  that base.
- The action runs with `chunkah: true`: the finished image is rechunked by content, so unchanged files keep
  identical layers across builds and an update only downloads what changed. Without it, every BlueBuild
  module layer gets a new digest on each build (~270 MB for ucore, re-downloaded daily). Don't combine it with the action's other rechunkers (`rechunk`, `build_chunked_oci`).
- Images are signed with cosign; the public key lives at `cosign.pub`, the private key is the
  `SIGNING_SECRET` GitHub Actions secret. Never commit `cosign.key`/`cosign.private` (already gitignored).
- The only real way to fully verify a change "works" is to open a PR and let CI build the image, or read the
  BlueBuild module schema/docs for the module types used.
- If the `bluebuild` CLI happens to be installed, you can validate a recipe without CI:
  `bluebuild generate ./recipes/recipe-<name>.yml -o Containerfile` renders the Containerfile (gitignored)
  so you can eyeball what a module produces, and `bluebuild build ./recipes/recipe-<name>.yml` does a full
  local build (needs podman/docker). Neither replaces CI — signing and the matrix only run there. See the
  `bluebuild-local-validate` skill.

## Adding a new image

New images = new `recipes/recipe-*.yml` file **and** a matching entry added to the `matrix.recipe` list in
`.github/workflows/build.yml` (both steps are required; a recipe file alone never gets built). If the image
needs its own tweaks, add a fragment under `recipes/base/` and reference it via `from-file:` the same way
`core.yml` is. See the `bluebuild-new-recipe` skill for the scaffolding steps.

## Architecture

- `recipes/recipe-*.yml` — top-level, buildable recipes (one per published image). Each sets
  `base-image`, `image-version`, and composes its `modules:` list mostly via `from-file:` includes
  pointing into `recipes/base/`. New images = new `recipe-*.yml` file + a matching entry added to the
  `matrix.recipe` list in `.github/workflows/build.yml`.
- `recipes/base/*.yml` — reusable module fragments shared across recipes, each just a `modules:` list
  fragment (not standalone recipes). Current split:
  - `common.yml` — base-agnostic bits: the `files` module (see below), `btrfsmaintenance`, a `systemd` module enabling the
    btrfsmaintenance timers (`btrfs-balance`, `btrfs-scrub`; trim is left to `fstrim.timer`; schedules come from
    `files/system/etc/sysconfig/btrfsmaintenance`), `fstrim.timer`, plus `podman-auto-update.timer` in
    both system and user scope and the user `podman.socket`, and the `signing` module.
  - `core.yml` — headless uCore (Fedora CoreOS) bits, used by `recipe-ucore.yml` on top of `common.yml`:
    the `files` module for the `files/core/` overlay (applied after `files/system`, so a file
    there replaces its `files/system` copy): `etc/modules-load.d/zfs.conf` (uCore ships the signed ZFS kmod but doesn't auto-load
    it), `usr/lib/modprobe.d/50-no-wifi.conf` (blocks `iwlwifi`; the server is wired-only),
    `usr/lib/sysctl.d/90-personal-os.conf` (server-tuned, incl. IP forwarding for the Tailscale exit node/subnet router and
    `kernel.sysrq = 1` for REISUB from an attached keyboard), `usr/lib/udev/rules.d/69-hdd.rules`
    (hdparm APM/spindown for HDDs, and `none` instead of Fedora's `bfq` for SATA HDDs, which are the ZFS disks), `usr/lib/NetworkManager/dispatcher.d/50-tailscale-udp-gro` (UDP GRO forwarding on physical NICs, for Tailscale throughput), `usr/lib/systemd/system.conf.d/90-personal-os.conf` (`RuntimeWatchdogSec=1min`: arms the board's `sp5100_tco` hardware watchdog so a hung server resets itself; the NMI lockup detector is left on, tuned's `powersave` profile already turns it off overnight), `zfs-unlock.service` (runs `zfs load-key -a` before `zfs-mount.service`; OpenZFS ships no key-loading
    unit of its own) plus the per-pool `zfs-unlock@<pool>.service` (`load-key -r <pool>`, shipped but not
    enabled; use one or the other) and the `power-profile@*` service/timers that switch tuned profiles by
    time of day. Those units live under `files/core/usr/lib/systemd/system/` (vendor location, so a local
    `/etc` copy never shadows image updates). There is no `systemd` module: the timers, `zfs-unlock.service`
    `tuned.service` and `tailscaled.service` (both shipped but disabled by uCore) are enabled by vendor symlinks in
    `files/core/usr/lib/systemd/system/*.wants/`, so a stale or rebased `/etc` can't drop them (turn one
    off on a host with `systemctl mask`). Prefer this over the `systemd` module for anything that must stay
    enabled, and prefer `/usr/lib` over `/etc` for shipped config wherever the program reads it: ostree
    keeps a locally modified or deleted `/etc` file forever. It also installs the
    CLI packages uCore doesn't ship (fish/fastfetch/htop/rsync/gh/chezmoi/ethtool, plus starship from the
    `atim/starship` copr). No Cockpit packages: uCore runs `cockpit-ws` as
    the `quay.io/cockpit/ws` container via its own `cockpit.service`, which the `cockpit`/`cockpit-ws` RPM would
    overwrite, and `cockpit-ostree` doesn't handle container-native/bootc deployments (ublue-os/ucore#196).
- `modules/` — reserved for custom BlueBuild module definitions; currently empty (only `.gitkeep`). A custom
  module lives at `modules/<name>/<name>.sh` (dash-separated name = the `type:` used in recipes); the script
  gets its module config as a JSON string in `$1`, must exit non-zero on failure (build fails with it), and
  automatically overrides any built-in module of the same name — no registration step needed.
- `files/system/` — a literal overlay of the target image's root filesystem. Anything under
  `files/system/<path>` is copied to `/<path>` in the built image via the `files` module in
  `common.yml` (`source: system`, `destination: /`).
- `files/scripts/` — shell scripts intended to be run during the build by a recipe's `script` module.
  Convention (see `files/scripts/example.sh`): start with `set -oue pipefail` so the build fails loudly
  on any error.
- No `justfiles` module is used: uCore gets no custom `ujust` recipes. If one is added, `include:` entries
  are matched by filename against `files/justfiles/` first, falling back to the community collection
  (ublue-os/bling).

## Signing (cosign)

- The keypair was generated once with `cosign generate-key-pair` (passphrase left empty — an encrypted key
  doesn't work in the unattended GitHub Actions signing step). `cosign.pub` is committed at the repo root;
  the private key is never committed (see `.gitignore`) and instead lives only as the `SIGNING_SECRET`
  repo secret (`gh secret set SIGNING_SECRET < cosign.key`), which the `blue-build/github-action` step in
  `build.yml` consumes as `cosign_private_key`.
- Rotating the key means regenerating the pair, replacing the committed `cosign.pub`, and updating
  `SIGNING_SECRET` — old images signed with the previous key won't verify against the new `cosign.pub`.
- End users verify an image with `cosign verify --key cosign.pub ghcr.io/francoism90/<image>` (documented in
  `README.md`).

## Syncing upstream template changes

This repo started from `blue-build/template`. It's rarely needed, but if the template gains a feature worth
pulling in: `git remote add template https://github.com/blue-build/template.git`, `git fetch --all`, then
`git merge template/main --allow-unrelated-histories` (do this on a throwaway branch first). Expect conflicts
in `config/`, `files/`, `recipes/`, `modules/`, `README.md`, and `cosign.pub` — those are this repo's own
customizations, so resolve in favor of what's already here unless the template change is clearly wanted.

## Reference docs

- Recipe schema: https://blue-build.org/reference/recipe/
- Module reference (all built-in module types): https://blue-build.org/reference/module/
- Writing a custom module: https://blue-build.org/how-to/making-modules/
- Multiple images in one repo: https://blue-build.org/how-to/multiple-images/
- Local builds with the `bluebuild` CLI: https://blue-build.org/how-to/local/
- Cosign / signing: https://blue-build.org/how-to/cosign/
- Syncing template updates: https://blue-build.org/how-to/sync/
