# personal-os &nbsp; [![bluebuild build badge](https://github.com/francoism90/personal-os/actions/workflows/build.yml/badge.svg)](https://github.com/francoism90/personal-os/actions/workflows/build.yml)

Custom [BlueBuild](https://blue-build.org/) image, built from the recipes in [`recipes/`](recipes/). Each recipe publishes its own image to `ghcr.io/francoism90/<recipe-name>`.

## Images

- `ucore` — headless Fedora CoreOS based on [`ghcr.io/ublue-os/ucore`](https://github.com/ublue-os/ucore), which includes ZFS ([`recipes/recipe-ucore.yml`](recipes/recipe-ucore.yml))

The `ucore` image loads the ZFS module at boot (`files/core/etc/modules-load.d/zfs.conf`). With Secure Boot enabled, first enroll the uBlue signing key with `sudo mokutil --import /etc/pki/akmods/certs/akmods-ublue.der`, otherwise the module won't load. `/` is immutable, so create pools with an explicit mountpoint under `/var`, e.g. `zpool create -m /var/tank tank /dev/sdb`.

> [!WARNING]
> [This is an experimental feature](https://www.fedoraproject.org/wiki/Changes/OstreeNativeContainerStable), try at your own discretion.

To rebase an existing atomic Fedora installation to the latest build, substitute `<image>` below with the image name from the [Images](#images) list (e.g. `ucore`):

- First rebase to the unsigned image, to get the proper signing keys and policies installed:

  ```bash
  rpm-ostree rebase ostree-unverified-registry:ghcr.io/francoism90/<image>:latest
  ```

- Reboot to complete the rebase:

  ```bash
  systemctl reboot
  ```

- Then rebase to the signed image, like so:

  ```bash
  rpm-ostree rebase ostree-image-signed:docker://ghcr.io/francoism90/<image>:latest
  ```

- Reboot again to complete the installation

  ```bash
  systemctl reboot
  ```

The `latest` tag will automatically point to the latest build. Images follow their base image's tag (`image-version`): `ucore` follows the uCore tag set in its recipe. Use `sudo bootc rollback` if an update misbehaves.

## ISO

If build on Fedora Atomic, you can generate an offline ISO with the instructions available [here](https://blue-build.org/how-to/generate-iso/#_top). These ISOs cannot unfortunately be distributed on GitHub for free due to large sizes, so for public projects something else has to be used for hosting.

## Verification

These images are signed with [Sigstore](https://www.sigstore.dev/)'s [cosign](https://github.com/sigstore/cosign). You can verify the signature by downloading the `cosign.pub` file from this repo and running the following command:

```bash
cosign verify --key cosign.pub ghcr.io/francoism90/<image>
```
