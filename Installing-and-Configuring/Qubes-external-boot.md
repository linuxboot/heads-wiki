---
layout: default
title: Qubes with external boot
permalink: /Qubes-external-boot/
parent: Installing and configuring
nav_order: 7
has_children: true
has_toc: false
---

# Qubes with external encrypted boot and a detached LUKS2 header

This is the setup I use on my NovaCustom V560TU with Qubes 4.3.2 and Dasharo Heads 0.9.1. I keep `/boot` and the detached LUKS2 header on a hardware encrypted datAshur USB drive. The system itself is on the internal NVMe.

I wanted to keep both the header and the boot files outside the laptop, while keeping Heads TPM assisted unlock and Qubes USB isolation. The part to solve was the handoff: the dom0 initramfs needs the detached header to open the internal root volume, while the USB controllers are reserved for `sys-usb`. The local dracut module includes the header in the initramfs stored on the external `/boot`, so it is already in RAM when needed. I have used this setup successfully for boots and kernel updates.

Below I describe the small maintenance package developed for this setup and how I use it. It is local tooling, separate from Heads. The instructions assume that the detached-header layout is already configured; they do not cover converting an existing installation.

## My setup

| Component | Configuration used |
| --- | --- |
| Machine | NovaCustom V560TU, Intel Core Ultra 7 155H, integrated graphics |
| Memory | 64 GB in two 32 GB modules |
| OS | Qubes 4.3.2 |
| Firmware | Dasharo Heads 0.9.1 |
| Storage | Internal LUKS2 encrypted NVMe, detached header on external USB |
| External boot | ext4 `/boot` on a hardware encrypted datAshur drive |
| Unlock | TPM sealed DUK, with a separate DRK |
| Boot checks | Heads signed boot configuration and hashes, with Nitrokey HOTP verification |
| USB isolation | USB controllers assigned to `sys-usb`; `rd.qubes.hide_all_usb` remains enabled throughout this boot procedure |

The firmware corresponds to the [Dasharo Heads 0.9.1 release for V560TU](https://docs.dasharo.com/variants/novacustom_v560tu/releases_heads/) and Heads revision [927a84ee2b51aba6afab77e681be0e0f81af7dfe](https://github.com/Dasharo/heads/tree/927a84ee2b51aba6afab77e681be0e0f81af7dfe). I have tested this setup on this machine, not on other Heads boards or OS versions.

## Storage layout and disk unlock

My internal NVMe contains the LUKS2 encrypted data, opened as `/dev/mapper/qubes_crypt`, with the dom0 Btrfs root inside. The datAshur contains a 32 MiB raw `HEADER` partition and an ext4 `BOOT` partition of about 14.4 GiB. I attach only HEADER and BOOT to dom0 for maintenance. HEADER is a raw LUKS header area, not a filesystem to mount. The external boot encryption is provided by the datAshur hardware. After keypad unlock, Heads sees an ordinary ext4 BOOT partition; there is no additional LUKS layer around /boot in this setup.

There are two distinct inputs to disk unlock:

| Input | Persistent location / preparation | Use at boot |
| --- | --- | --- |
| Detached LUKS2 header, including keyslot data | Raw HEADER partition; also copied into each built initramfs on BOOT | The initramfs uses `/luks/header.img` to interpret and unlock the encrypted volume. |
| DUK | Managed and sealed by the existing Heads TPM flow | Heads unseals it and inserts `/secret.key` into a temporary boot image. |

The header is not a plaintext copy of the active disk encryption key. A suitable credential is still required. However, an initramfs containing the header is also a persistent header copy, including its keyslot state; keeping only the raw HEADER partition off the SSD would not be enough if these images were then stored on the SSD.

The local module supplies the first input. It does not implement the TPM operation or add the DUK to the image stored on the USB.

The credentials also have different purposes: the datAshur PIN unlocks the external drive, the Heads DUK passphrase is used in the TPM-unsealing flow, and the DRK provides a separate disk-unlock route with a matching header. Nitrokey HOTP is used for the configured Heads check; GPG signatures cover the boot configuration and file hashes. None of those operations is performed by `datashur-maint`.

## Making the datAshur available in Heads

There is a menu sequence I need to follow before boot. Without it, Heads 0.9.1 does not make the datAshur available for my normal boot. This is the only method I have found and tested to keep TPM unlock working with this setup.

When Heads reports that it needs an unencrypted boot partition, I choose "Continue to the main menu". From Options I open "GPG Options", then "Add GPG key to running BIOS and reflash". I answer Yes to "GPG public key required" and choose Abort when "Select your USB disk" displays the partition list, before importing any key or reflashing.

I then return to Options, open "Change configuration settings", select "Change the /boot device" and choose the datAshur BOOT partition. This selects and mounts the intended boot filesystem. I insert the Nitrokey and use "Refresh TOTP/HOTP", then start "Default boot", press Esc when the TOTP screen appears and remove the Nitrokey. I continue with the normal DUK passphrase prompt. Refresh here means the existing menu action, not creating new OTP secrets for every boot.

This behavior has a source-level explanation. In the matching revision, `gpg_add_key_reflash` invokes the USB mount script, but `mount-usb.sh` calls `enable_usb` and `enable_usb_storage` before displaying the partition selector. Abort there returns before mounting a partition, while the USB drivers remain loaded. The configuration menu later mounts the chosen BOOT partition read-only. The GPG path's key selection and firmware operations come after the point where I abort.

Entering the recovery shell follows a different path. The `recovery()` function clears temporary secrets and extends PCR 4 to prevent further secret unsealing. The DUK unseal uses PCRs 0 through 7. The change to TPM state is caused by entering that shell; mounting the partition is not itself the cause. The menu sequence above avoids entering it.

These menu and PCR details were checked in the local copy of the pinned Heads source: [gui-init.sh](https://github.com/Dasharo/heads/blob/927a84ee2b51aba6afab77e681be0e0f81af7dfe/initrd/bin/gui-init.sh), [gpg-gui.sh](https://github.com/Dasharo/heads/blob/927a84ee2b51aba6afab77e681be0e0f81af7dfe/initrd/bin/gpg-gui.sh), [gpg_functions.sh](https://github.com/Dasharo/heads/blob/927a84ee2b51aba6afab77e681be0e0f81af7dfe/initrd/etc/gpg_functions.sh), [mount-usb.sh](https://github.com/Dasharo/heads/blob/927a84ee2b51aba6afab77e681be0e0f81af7dfe/initrd/bin/mount-usb.sh), [config-gui.sh](https://github.com/Dasharo/heads/blob/927a84ee2b51aba6afab77e681be0e0f81af7dfe/initrd/bin/config-gui.sh) and [functions.sh](https://github.com/Dasharo/heads/blob/927a84ee2b51aba6afab77e681be0e0f81af7dfe/initrd/etc/functions.sh).

## From image construction to a Qubes boot

At build time, the dracut module copies the prepared header to `/luks/header.img` and generates this entry inside the image:

```text
qubes_crypt /dev/disk/by-partuuid/<DATA_PARTUUID> none luks,header=/luks/header.img,x-initrd.attach
```

`<DATA_PARTUUID>` represents this installation's internal encrypted partition. The third field, `none`, means that this entry does not specify a key file. The `header=` option points to a file inside the initramfs, not a physical USB partition. This image is written to the external BOOT filesystem and included in the boot files checked by Heads.

For the configured normal boot:

1. I unlock the datAshur using its keypad, follow the menu sequence above and select its BOOT partition. Heads can then access the external boot files and check their signed configuration and hashes.
2. The selected initramfs already contains the header. In the configured DUK path, Heads measures the configured LUKS headers and attempts to unseal the DUK after the DUK passphrase is entered.
3. Heads copies/pads the selected initramfs into a temporary image and appends a CPIO extension containing `/secret.key` and the saved `crypttab` override. It does not write this unsealed key into the persistent USB initramfs in the inspected code path.
4. The resulting entry inside the temporary boot image is:

   ```text
   qubes_crypt /dev/disk/by-partuuid/<DATA_PARTUUID> /secret.key luks,header=/luks/header.img,x-initrd.attach
   ```

5. Heads passes this prepared image to the selected Qubes entry, starting Xen with the dom0 kernel and initramfs. The initramfs uses the RAM-resident header and the supplied key to open `qubes_crypt` and mount root.
6. The USB controllers are reserved for `sys-usb`; dom0 does not need to fetch the header through them during root unlock. After startup, I attach the external block devices from `sys-usb` to dom0 when I need to do maintenance.

The distinction is visible in the matching Heads revision:

- [`kexec-save-default.sh`](https://github.com/Dasharo/heads/blob/927a84ee2b51aba6afab77e681be0e0f81af7dfe/initrd/bin/kexec-save-default.sh) extracts the selected image's `crypttab`, prepares `/secret.key` overrides, and includes them in the configuration to be signed.
- [`kexec-unseal-key.sh`](https://github.com/Dasharo/heads/blob/927a84ee2b51aba6afab77e681be0e0f81af7dfe/initrd/bin/kexec-unseal-key.sh) handles the DUK passphrase and TPM unsealing.
- [`kexec-insert-key.sh`](https://github.com/Dasharo/heads/blob/927a84ee2b51aba6afab77e681be0e0f81af7dfe/initrd/bin/kexec-insert-key.sh) prepares `/tmp/secret/initrd.cpio`, appending the key and overrides after successful unsealing.
- [`kexec-select-boot.sh`](https://github.com/Dasharo/heads/blob/927a84ee2b51aba6afab77e681be0e0f81af7dfe/initrd/bin/kexec-select-boot.sh) passes that image to the boot command with the initramfs override option.

Those are existing Heads scripts, not additions from the local maintenance package. The custom dracut module runs only while building an image. It installs files used by the normal initramfs components; it adds no service which contacts `sys-usb` during boot.

Once the root volume is open, it no longer needs the USB drive to read its header for each disk operation. Removing the drive does not remove the active disk encryption key from RAM or lock an already running system. HOTP verification, boot-file signatures and disk unlocking have separate roles; this package does not implement or strengthen the HOTP/TPM mechanism.

## Code and installed components

I have included the four source files in the [code appendix]({{ site.baseurl }}/Qubes-external-boot-code/), with my four UUID/PARTUUID values replaced by placeholders and the status and error messages translated into English. The appendix also includes the review changes described below, which were tested locally with dummy data and have since been installed and tested on my V560TU with Qubes kernel `6.18.64-1.qubes.fc41.x86_64` as part of R6. The current implementation is being reviewed in [Heads PR #2275](https://github.com/linuxboot/heads/pull/2275). These are the files for review; they need adaptation before use on another installation.

| File in the package | Installed location | Role |
| --- | --- | --- |
| `common.sh` | `/usr/local/lib/datashur-maint/common.sh` | Installation identity and reusable guards. |
| `datashur-maint` | `/usr/local/sbin/datashur-maint` | Maintenance command and candidate-image verification. |
| `module-setup.sh` | `/usr/lib/dracut/modules.d/99datashur-maint/module-setup.sh` | Dracut build-time module. |
| `99-datashur-maint.conf` | `/etc/dracut.conf.d/99-datashur-maint.conf` | Selects the module and controls build configuration. |

The module is small enough to show in full:

```bash
#!/bin/bash
# Build-time module only: none of this code runs during boot.
check() { return 0; }
depends() { echo 'crypt systemd-cryptsetup i18n qubes-pciback'; }
install() {
    . /usr/local/lib/datashur-maint/common.sh || exit 1
    ulimit -c 0 || exit 1
    ds_build_guard || exit 1
    inst_dir /luks || exit 1
    inst_dir /etc || exit 1
    cp -- "$DS_RAM/header.img" "$initdir/luks/header.img" || exit 1
    chmod 600 "$initdir/luks/header.img" || exit 1
    ds_image_crypttab > "$initdir/etc/crypttab" || exit 1
    chmod 600 "$initdir/etc/crypttab" || exit 1
}
```

`ds_build_guard` must succeed before the copy takes place. `ds_image_crypttab` writes the entry shown above using the configured data-partition identifier. The module requires `crypt`, `systemd-cryptsetup`, `i18n` and `qubes-pciback`; it does not change PCI assignments itself.

The companion dracut configuration sets `hostonly_cmdline="no"`, forces inclusion of `datashur-maint`, and directs temporary files to `/run/datashur-maint/tmp`. It also removes `/etc/crypttab` from `install_items`. Without that last part, a later copy of the host's physical-header entry could overwrite the image's `/luks/header.img` entry.

The original package also has `INSTALLA.sh`, for first installation only, and `test_guards.py`, for local tests with simulated devices and dummy data. The installer copies the four components; it does not copy a header or build an image. It rejects existing installation paths, including in its `--check` mode, so it is not an update or installed-system audit command.

## Building images without staging the header on the internal disk

The maintenance package uses a dedicated `tmpfs` with `noswap` for the working header and dracut temporary files. Its checks include:

- The expected host root filesystem and the correct external `/boot`, mounted read/write.
- A readable 32 MiB header block whose LUKS UUID matches the already open encrypted root mapping. This is an identifier check, not a new test that a particular key unlocks the payload.
- No disk-backed swap; zram is accepted only without a writeback device.
- Restricted temporary directory ownership and permissions.
- A fresh byte comparison between the working header and the attached header block.
- Image output restricted to the expected external `/boot`, the candidate in RAM, or a checked kernel-install staging directory on tmpfs.

`prepare` creates a dedicated 1 GiB `tmpfs` at `/run/datashur-maint`, with `noswap,nosuid,nodev` and a root-owned 0700 directory. It copies exactly 32 MiB from the attached header device, sets the header file to mode 0600, records the source device and checks the copy. A filesystem merely being named `/run` or `/tmp` is not sufficient: the guards inspect the actual mounts.

The principal checks in `common.sh` are:

| Function | What it checks |
| --- | --- |
| `ds_host`, `ds_boot` | Root privileges, the expected root filesystem UUID, and the expected ext4 BOOT filesystem mounted read/write at `/boot`. |
| `ds_swap`, `ds_ram` | No disk-backed swap; zram only without writeback; the dedicated workspace really is a root-only `tmpfs` with `noswap`. |
| `ds_crypttab`, `ds_kernel` | The recognized root-unlock configuration and the selected kernel image/modules. |
| `ds_header_device`, `ds_fresh_header` | Header size, readable LUKS metadata, UUID match to the open mapping, and byte equality of the prepared header with the attached source. |
| `ds_output`, `ds_build_guard` | Approved output destination and dracut temporaries inside the prepared workspace; no later host-crypttab overwrite; all prerequisite checks. |

The allowed image destinations are the expected `/boot/initramfs-<kernel>.img`, the candidate in the dedicated RAM workspace, or the checked `kernel-install` staging path on `tmpfs` with layout `other`.

These are checks against anticipated mistakes. They do not make a compromised dom0 trustworthy and do not provide rollback for an entire interrupted package update.

## Normal dom0 and kernel updates

For normal updates on my configured system, I do the following:

1. I unlock the external drive, attach its BOOT and HEADER block devices to dom0 and mount the external filesystem at `/boot`. The HEADER block is not mounted as a filesystem.
2. I run `prepare` using the current HEADER device. It checks the layout and prepares the temporary header in RAM.
3. I use the normal Qubes dom0 updater. Dracut uses the local module when a new initramfs is built, and the final image is written to the external `/boot`.
4. After the update finishes successfully, I run `finish`, then separately unmount `/boot` and detach the external block devices.
5. On the next Heads boot, I review and sign the expected boot-file changes, test the boot entry and set the default as needed.

The local command names are `datashur-maint prepare` and `datashur-maint finish`. They are not commands available in a standard Heads or Qubes installation. Device names such as `sda3` or `xvdi` are not stable identifiers to copy from another machine.

On my configured installation, this is the command sequence, with the current HEADER device left as a placeholder:

```text
sudo mount /boot && \
sudo datashur-maint prepare <CURRENT_HEADER_BLOCK_DEVICE> && \
sudo qubes-dom0-update && \
sudo datashur-maint finish && \
sudo umount /boot
```

The device attachment happens before these commands, and detachment happens after the successful unmount. The placeholder must be replaced with the verified current HEADER device. `finish` follows a successful update; it is not a way to turn an update error into success. The Qubes GUI updater can also be used for the update step.

The chain stops at the first failure, including a failed mount. If `prepare` or the updater fails, it does not run `finish` or unmount `/boot`. I leave the drive attached and inspect the error before deciding how to recover; I do not proceed with cleanup or reboot as if the update had succeeded.

The external drive and its backend qube must remain available until the writes and unmount are complete. If an update fails or USB disappears, `finish` does not repair the boot image: it only unmounts the script's temporary RAM filesystem. It neither unmounts `/boot` nor certifies physical RAM erasure.

## Manual rebuilds and header changes

The local script has separate `candidate` and `activate` operations for a selected installed kernel. These are useful when rebuilding existing images, for example after an external-header change. They are not additional steps required after every normal update.

`candidate` constructs the image in RAM. It extracts the embedded header and `crypttab`, compares them with the expected contents, and checks for the required dracut modules. Only after those checks succeed does it record the candidate SHA-256. `activate` checks that hash, repeats the image verification, changes directory into the mounted `/boot`, rechecks the mount and requires an existing destination image. It copies the candidate to a temporary file on that filesystem, compares it with the RAM candidate and checks its SHA-256 against the hash captured before image verification. Only then does it synchronize the copy, rename it over the existing image and synchronize again. It does not create an automatic backup.

In this revision, `prepare`, `candidate`, `activate` and `finish` hold the same exclusive lock for the duration of each command. A second invocation stops with an error instead of sharing or removing a workspace that is in use. The lock uses `flock` and stays at `/run/datashur-maint.lock`, outside the workspace removed by `finish`; the file is not deleted when the command ends. This coordinates `datashur-maint` invocations, not the separate Qubes updater or a direct `dracut` command. Those operations must still be run separately from manual maintenance commands.

This extraction/comparison/module verification is specific to the explicit candidate/activate path. Ordinary package updates run the module's build-time guards, not the script's full `verify_image` routine.

Both commands accept an explicit installed kernel version. If omitted, they use `uname -r`: the running kernel, which need not be the newest installed kernel. For each existing image I want to refresh, I run the following after `prepare` and a separately verified backup:

```text
sudo datashur-maint candidate <EXACT_INSTALLED_KERNEL_VERSION>
sudo datashur-maint activate <EXACT_INSTALLED_KERNEL_VERSION>
```

After firmware recovery and DUK resealing, I still had the previous header embedded in the initramfs images. Qubes was asking for the DRK even after the Heads DUK step. I rebuilt the relevant images with the current header and updated the boot signatures. Normal unlock worked again, without the second DRK prompt. I updated the fallback kernel images as well.

Typing the same DUK passphrase during a new setup does not imply the DUK and LUKS keyslot remain unchanged. The inspected Heads [`kexec-seal-key.sh`](https://github.com/Dasharo/heads/blob/927a84ee2b51aba6afab77e681be0e0f81af7dfe/initrd/bin/kexec-seal-key.sh) can create a new random DUK and add it to the designated LUKS slot. Unsealing that key successfully does not make an older embedded header contain the new keyslot state. This explains why updating the physical header alone is not enough for this layout.

Changes to keyslots or the DRK require reviewing every retained boot image and header backup, including fallback kernels. An old header copy can retain a keyslot which was removed from the current header.

## Recovery and observations

Recovery requires a usable header matching the encrypted data and a valid DRK, together with a working boot or rescue environment. The passphrase alone is not a replacement for a lost detached header. Restoring a firmware backup does not restore TPM state, the external header or the initramfs images.

Before manually replacing the existing images, I kept copies on the encrypted external drive and verified that they matched the originals. Those copies are sensitive because they contain the header; their keyslot state also matters when credentials are revoked.

The successful boots, kernel updates and refreshed-header boots described here are from my experience on the V560TU.

The scripts still use identifiers specific to my installation. Turning them into a reusable installer would need a separate change and review.

Normally the datAshur locks itself around the kexec handoff from Heads to Xen, but this does not happen on every boot. I still have not found a reliable explanation for this difference.

I have also successfully removed the datAshur at the final OK stage while Heads was still on screen: the drive locked and Qubes continued without asking for the DRK. The source distinguishes that final handoff from earlier messages: `kexec-boot.sh` loads the boot files before printing the final firmware-job-done / starting-OS status, then calls `kexec -e`. This does not establish that removal works at any earlier OK message, including the HOTP result. I have not measured the exact timing of the physical removal.

Locking the datAshur protects access to that USB device. It does not withdraw boot material already loaded into RAM, and it does not close an internal volume which has already been opened. I do not have a USB power or reset trace to explain why the automatic lock happens on some boots and not others.

My separate BusKill setup is outside this maintenance package.

## Related documentation

- [Setup report and discussion, heads issue 2274](https://github.com/linuxboot/heads/issues/2274)

- [Installing Qubes and other operating systems]({{ site.baseurl }}/InstallingOS/)
- [Configuring keys]({{ site.baseurl }}/Configuring-Keys/)
- [Keys and passwords in Heads]({{ site.baseurl }}/Keys/)
- [Heads contribution guidelines](https://github.com/linuxboot/heads/blob/master/CONTRIBUTING.md)
