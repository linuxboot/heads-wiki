---
layout: default
title: External boot maintenance code
permalink: /Qubes-external-boot-code/
parent: Qubes with external boot
grand_parent: Installing and configuring
nav_order: 1
---

# Maintenance code for my Qubes/Heads external boot setup

These are the four source files from the maintenance package described in the [setup guide]({{ site.baseurl }}/Qubes-external-boot/), with the review changes for maintenance locking, the checksum check of the temporary USB copy before activation, and the dracut configuration. These changes were tested locally with dummy data and have since been installed and tested on my V560TU with Qubes kernel `6.18.64-1.qubes.fc41.x86_64` as part of R6. I have replaced my four UUID/PARTUUID values in `common.sh` with quoted placeholders and translated the status and error messages into English. No header, initramfs image, DUK or private key is included.

I am sharing these files for review. They are not a ready-to-run installer: using them on another machine also requires checking the storage layout, dracut and kernel-install behavior, mounts and recovery procedure.

The initial installer and the tests with simulated devices are described in the guide, but are not part of this four-file appendix.

## common.sh

```bash
#!/bin/bash
# V56 only. No secrets are stored in this file.
DS_BOOT_UUID='<DS_BOOT_UUID>'
DS_ROOT_UUID='<DS_ROOT_UUID>'
DS_DATA_PARTUUID='<DS_DATA_PARTUUID>'
DS_HEADER_PARTUUID='<DS_HEADER_PARTUUID>'
DS_RAM=/run/datashur-maint
DS_HEADER_BYTES=33554432

ds_error() { printf 'DATASHUR: %s\n' "$*" >&2; return 1; }

ds_host() {
    [[ $EUID == 0 ]] || { ds_error 'Run in dom0 with sudo.'; return 1; }
    [[ $(findmnt -nr -M / -o UUID) == "$DS_ROOT_UUID" ]] || {
        ds_error 'This is not the expected V56 root filesystem.'; return 1;
    }
}

ds_boot() {
    local ds_uuid ds_fs ds_opts
    read -r ds_uuid ds_fs ds_opts < <(findmnt -nr -M /boot -o UUID,FSTYPE,OPTIONS)
    [[ $ds_uuid == "$DS_BOOT_UUID" && $ds_fs == ext4 && ,$ds_opts, == *,rw,* ]] || {
        ds_error '/boot must be the expected datAshur filesystem, mounted read/write.'; return 1;
    }
}

ds_swap() {
    local ds_device ds_rest ds_name ds_backing
    while read -r ds_device ds_rest; do
        [[ $ds_device == Filename ]] && continue
        ds_device=$(readlink -e -- "$ds_device") || {
            ds_error 'Cannot identify an active swap device.'; return 1;
        }
        [[ $ds_device =~ ^/dev/zram[0-9]+$ ]] || {
            ds_error 'Disk-backed swap detected: maintenance stopped.'; return 1;
        }
        ds_name=${ds_device##*/}
        if [[ -e /sys/block/$ds_name/backing_dev ]]; then
            read -r ds_backing < "/sys/block/$ds_name/backing_dev" || return 1
            [[ $ds_backing == none ]] || {
                ds_error 'Zram has a writeback device: maintenance stopped.'; return 1;
            }
        fi
    done < /proc/swaps
}

ds_ram() {
    local ds_target ds_fs ds_opts
    [[ ! -L $DS_RAM && -d $DS_RAM ]] || { ds_error 'RAM workspace missing or invalid.'; return 1; }
    read -r ds_target ds_fs ds_opts < <(findmnt -nr -M "$DS_RAM" -o TARGET,FSTYPE,OPTIONS)
    [[ $ds_target == "$DS_RAM" && $ds_fs == tmpfs && ,$ds_opts, == *,noswap,* ]] || {
        ds_error 'The dedicated tmpfs with noswap is required.'; return 1;
    }
    [[ $(stat -c '%u:%a' -- "$DS_RAM") == 0:700 ]] || {
        ds_error 'The RAM workspace must be owned by root with permissions 700.'; return 1;
    }
}

ds_crypttab() {
    local ds_line ds_expected ds_ramline
    ds_line=$(awk 'NF && $1 !~ /^#/ {print $1, $2, $3, $4}' /etc/crypttab) || return 1
    ds_expected="qubes_crypt /dev/disk/by-partuuid/$DS_DATA_PARTUUID none luks,header=/dev/disk/by-partuuid/$DS_HEADER_PARTUUID,x-initrd.attach"
    ds_ramline="qubes_crypt /dev/disk/by-partuuid/$DS_DATA_PARTUUID none luks,header=/luks/header.img,x-initrd.attach"
    [[ $ds_line == "$ds_expected" || $ds_line == "$ds_ramline" ]] || {
        ds_error 'crypttab differs from the expected configuration: review it before proceeding.'; return 1;
    }
}

ds_image_crypttab() {
    printf 'qubes_crypt /dev/disk/by-partuuid/%s none luks,header=/luks/header.img,x-initrd.attach\n' "$DS_DATA_PARTUUID"
}

ds_kernel() {
    [[ $1 =~ ^[a-zA-Z0-9][a-zA-Z0-9._+-]*$ ]] || { ds_error 'Invalid kernel version.'; return 1; }
    [[ -s /boot/vmlinuz-$1 && ! -L /boot/vmlinuz-$1 && -d /lib/modules/$1 ]] || {
        ds_error 'The dom0 kernel or its modules are missing from the expected paths.'; return 1;
    }
}

ds_header_device() {
    local ds_device=$1 ds_uuid ds_mapping
    [[ $ds_device == /dev/* && -b $ds_device ]] || { ds_error 'Specify the HEADER block device attached to dom0.'; return 1; }
    [[ $(blockdev --getsize64 "$ds_device") == "$DS_HEADER_BYTES" ]] || {
        ds_error 'The HEADER block device must be 32 MiB in size.'; return 1;
    }
    cryptsetup isLuks "$ds_device" || { ds_error 'The block device does not contain a readable LUKS header.'; return 1; }
    ds_uuid=$(cryptsetup luksUUID "$ds_device") || return 1
    [[ $ds_uuid =~ ^[a-fA-F0-9-]{36}$ ]] || { ds_error 'Invalid LUKS UUID.'; return 1; }
    ds_mapping=$(dmsetup info -c --noheadings -o uuid qubes_crypt) || return 1
    ds_mapping=${ds_mapping//[[:space:]]/}
    [[ $ds_mapping == "CRYPT-LUKS2-${ds_uuid//-/}-qubes_crypt" ]] || {
        ds_error 'The header does not match the open qubes_crypt volume.'; return 1;
    }
}

ds_fresh_header() {
    local ds_device
    ds_ram || return 1
    [[ -f $DS_RAM/source-device && ! -L $DS_RAM/source-device &&
       -f $DS_RAM/header.img && ! -L $DS_RAM/header.img ]] || {
        ds_error 'Prepare the temporary header copy first.'; return 1;
    }
    read -r ds_device < "$DS_RAM/source-device" || return 1
    ds_header_device "$ds_device" || return 1
    [[ $(stat -c %s "$DS_RAM/header.img") == "$DS_HEADER_BYTES" ]] || return 1
    cmp -s -n "$DS_HEADER_BYTES" -- "$ds_device" "$DS_RAM/header.img" || {
        ds_error 'Header changed or USB unavailable: run prepare again.'; return 1;
    }
}

ds_output() {
    local ds_out ds_stage ds_fs
    ds_out=$(readlink -m -- "$1") || return 1
    case "$ds_out" in
        "/boot/initramfs-$2.img" | "$DS_RAM/prova-$2.img") return 0 ;;
    esac
    ds_stage=${KERNEL_INSTALL_STAGING_AREA:-}
    if [[ $ds_stage =~ ^/tmp/kernel-install\.staging\.[a-zA-Z0-9]{6}$ &&
          $ds_out == "$ds_stage/initrd" && ${KERNEL_INSTALL_LAYOUT:-} == other ]]; then
        [[ $(readlink -e -- "$ds_stage") == "$ds_stage" ]] || return 1
        ds_fs=$(findmnt -nr -T "$ds_stage" -o FSTYPE) || return 1
        [[ $ds_fs == tmpfs ]] && return 0
    fi
    ds_error 'Initramfs destination not allowed: use only BOOT, the RAM candidate or tmpfs staging.'
}

ds_build_guard() {
    local ds_tmp ds_init ds_mount ds_item
    ds_host && ds_boot && ds_swap && ds_ram && ds_crypttab && ds_kernel "$kernel" || return 1
    ds_tmp=$(readlink -e -- "$DRACUT_TMPDIR") || return 1
    ds_init=$(readlink -e -- "$initdir") || return 1
    [[ $ds_tmp == "$DS_RAM/tmp/"* && $ds_init == "$ds_tmp/"* ]] || {
        ds_error 'Dracut temporary files must stay in the dedicated RAM workspace.'; return 1;
    }
    ds_mount=$(findmnt -nr -T "$ds_init" -o TARGET) || return 1
    [[ $ds_mount == "$DS_RAM" ]] || { ds_error 'Build directory is outside the dedicated tmpfs.'; return 1; }
    ds_output "$outfile" "$kernel" || return 1
    for ds_item in ${install_items[*]}; do
        [[ $ds_item != /etc/crypttab ]] || {
            ds_error 'install_items would overwrite the image crypttab.'; return 1;
        }
    done
    ds_fresh_header
}
```

## datashur-maint

```bash
#!/bin/bash
set -euo pipefail
umask 077
ulimit -c 0
. /usr/local/lib/datashur-maint/common.sh

verify_image() {
    local ds_k=$1 ds_image="$DS_RAM/prova-$1.img"
    ds_fresh_header
    [[ -f $ds_image && ! -L $ds_image ]] || { ds_error 'RAM candidate image is missing.'; return 1; }
    export TMPDIR="$DS_RAM/tmp"
    lsinitrd -f luks/header.img "$ds_image" > "$DS_RAM/header-verifica.img"
    cmp -s "$DS_RAM/header.img" "$DS_RAM/header-verifica.img" || {
        ds_error 'The candidate header differs from the original.'; return 1;
    }
    lsinitrd -f etc/crypttab "$ds_image" > "$DS_RAM/crypttab-verifica"
    ds_image_crypttab > "$DS_RAM/crypttab-attesa"
    cmp -s "$DS_RAM/crypttab-attesa" "$DS_RAM/crypttab-verifica" || {
        ds_error 'The candidate crypttab is incorrect.'; return 1;
    }
    lsinitrd -m "$ds_image" > "$DS_RAM/moduli-verifica"
    local ds_module
    for ds_module in crypt systemd-cryptsetup i18n qubes-pciback datashur-maint; do
        grep -qx "$ds_module" "$DS_RAM/moduli-verifica" || {
            ds_error "Required module missing: $ds_module"; return 1;
        }
    done
}

ds_host
# Keep one lock file outside the workspace, including across prepare/finish.
# Do not remove it: all invocations must lock the same inode.
ds_lock=/run/datashur-maint.lock
[[ ! -L $ds_lock && ( ! -e $ds_lock || -f $ds_lock ) ]] || {
    ds_error 'Invalid maintenance lock file.'; exit 1;
}
exec {ds_lock_fd}>>"$ds_lock"
flock -n "$ds_lock_fd" || {
    ds_error 'Another datashur-maint operation is already running.'; exit 1;
}
case "${1:-}" in
    prepare)
        [[ $# == 2 ]] || { ds_error 'Usage: datashur-maint prepare /dev/xvdi'; exit 1; }
        ds_boot
        ds_swap
        ds_crypttab
        ds_device=$(readlink -e -- "$2")
        ds_header_device "$ds_device"
        [[ $(findmnt -nr -T /run -o FSTYPE) == tmpfs ]] || {
            ds_error '/run must be tmpfs.'; exit 1;
        }
        [[ ! -L $DS_RAM ]] || { ds_error 'Invalid RAM workspace path.'; exit 1; }
        if ! mountpoint -q "$DS_RAM"; then
            install -d -m 700 "$DS_RAM"
            [[ -z $(find "$DS_RAM" -mindepth 1 -maxdepth 1 -print -quit) ]] || {
                ds_error 'RAM workspace is not mounted but is not empty: stop and check.'; exit 1;
            }
            mount -t tmpfs -o size=1G,noswap,mode=0700,nosuid,nodev tmpfs "$DS_RAM"
        fi
        ds_ram
        [[ ! -L $DS_RAM/header.img && ! -L $DS_RAM/source-device && ! -L $DS_RAM/tmp ]] || exit 1
        install -d -m 700 "$DS_RAM/tmp"
        dd if="$ds_device" of="$DS_RAM/header.img" bs=1M count=32 iflag=fullblock status=none
        chmod 600 "$DS_RAM/header.img"
        printf '%s\n' "$ds_device" > "$DS_RAM/source-device"
        ds_fresh_header
        printf 'HEADER_READY_IN_RAM\n'
        ;;
    candidate)
        [[ $# -le 2 ]] || exit 1
        ds_k=${2:-$(uname -r)}
        ds_boot
        ds_swap
        ds_ram
        ds_crypttab
        ds_kernel "$ds_k"
        ds_fresh_header
        export TMPDIR="$DS_RAM/tmp"
        rm -f -- "$DS_RAM/verified-$ds_k.sha256"
        dracut --force --fstab --tmpdir "$TMPDIR" "$DS_RAM/prova-$ds_k.img" "$ds_k"
        verify_image "$ds_k"
        sha256sum "$DS_RAM/prova-$ds_k.img" > "$DS_RAM/verified-$ds_k.sha256"
        printf 'CANDIDATE_VERIFIED_IN_RAM\n'
        ;;
    activate)
        [[ $# -le 2 ]] || exit 1
        ds_k=${2:-$(uname -r)}
        ds_boot
        ds_swap
        ds_ram
        ds_crypttab
        ds_kernel "$ds_k"
        [[ -f $DS_RAM/verified-$ds_k.sha256 && ! -L $DS_RAM/verified-$ds_k.sha256 ]] || {
            ds_error 'No verified rebuild found: run candidate.'; exit 1;
        }
        read -r ds_expected_hash ds_recorded_image < "$DS_RAM/verified-$ds_k.sha256"
        [[ $ds_expected_hash =~ ^[a-f0-9]{64}$ &&
           $ds_recorded_image == "$DS_RAM/prova-$ds_k.img" ]] || {
            ds_error 'Invalid candidate checksum record: run candidate again.'; exit 1;
        }
        printf '%s  %s\n' "$ds_expected_hash" "$ds_recorded_image" | sha256sum --status -c -
        verify_image "$ds_k"
        # Keep the working directory on the mounted USB. No fallback to the
        # underlying /boot directory if a normal unmount is attempted.
        cd /boot
        ds_boot
        ds_destination="initramfs-$ds_k.img"
        [[ -f $ds_destination && ! -L $ds_destination ]] || {
            ds_error 'The expected active image is missing: activation stopped.'; exit 1;
        }
        ds_new=$(mktemp ".datashur-$ds_k.XXXXXX")
        trap 'printf "DATASHUR: copy interrupted; any partial file is only on the USB drive: %s\n" "$ds_new" >&2' ERR
        cat "$DS_RAM/prova-$ds_k.img" > "$ds_new"
        chmod 600 "$ds_new"
        cmp -s "$DS_RAM/prova-$ds_k.img" "$ds_new"
        printf '%s  %s\n' "$ds_expected_hash" "$ds_new" | sha256sum --status -c -
        sync -f "$ds_new"
        mv -fT -- "$ds_new" "$ds_destination"
        sync -f .
        trap - ERR
        printf 'IMAGE_ACTIVE_ON_USB\n'
        ;;
    finish)
        [[ $# == 1 ]] || exit 1
        ds_ram
        umount "$DS_RAM"
        rmdir "$DS_RAM"
        printf 'RAM_WORKSPACE_UNMOUNTED\n'
        ;;
    *)
        printf 'Usage: datashur-maint prepare DEVICE | candidate [KERNEL] | activate [KERNEL] | finish\n' >&2
        exit 2
        ;;
esac
```

## module-setup.sh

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

## 99-datashur-maint.conf

```bash
# This file contains configuration only, never an LUKS header.
hostonly_cmdline="no"
tmpdir="/run/datashur-maint/tmp"
export TMPDIR="$tmpdir"
ulimit -c 0
force_add_dracutmodules+=" datashur-maint "
# The custom module writes the initramfs crypttab after crypt has run.
# Do not overwrite it afterwards with the host's physical-header version.
_datashur_keep=""
for _datashur_item in ${install_items[*]}; do
    if [[ $_datashur_item != /etc/crypttab ]]; then
        _datashur_keep+=" $_datashur_item "
    fi
done
install_items=("$_datashur_keep ")
unset _datashur_keep _datashur_item
```
