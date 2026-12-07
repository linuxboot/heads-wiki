---
layout: default
title: Installing and configuring
permalink: /Install-and-Configure
nav_order: 40
has_children: yes
has_toc: false
---


Installing and configuring Heads
===


Hardware Compatibility
----

The [Hardware Compatibility List]({{ site.baseurl }}/Hardware-Compatibility/) lists every supported platform with machine type, CPU, max RAM, max storage, display, and GPU; each platform name links to its Flashing Guide, or to its row for platforms without a guide.

Prerequisites
----

Heads is supported on a limited set of hardware (laptop and security dongle).  First, check the [Prerequisites]({{ site.baseurl }}/Prerequisites) page for details.


Downloading
----
You can [download ROMs]({{ site.baseurl }}/Downloading) directly from CircleCI for most of the boards configurations supported.

Building
----

If you are [building heads]({{ site.baseurl }}/Building/) check the build guides.  See below if you are using heads releases from this project.


Flashing Guides
----

The steps for [Flashing-Guides]({{ site.baseurl }}/Flashing-guides) on your system may vary based on the hardware in use.  


Secrets and Security
----

There are many secret pins, passphrases, and keys used in heads.  These are described in [Configuring Keys]({{ site.baseurl }}/Configuring-Keys/).

For information about different security modes available (Basic vs Restricted), see [Purism Boot Modes]({{ site.baseurl }}/PurismBootModes/).


Operating Systems
----

We assume you want to run something other than heads on your system.  The installation procedure could vary greatly depending on which distro you choose, which version of that distro, and if you are encrypting various partitions.  See [Operating System]({{ site.baseurl }}/InstallingOS/) for help.

For a documented Qubes setup with `/boot` and a detached LUKS2 header on an encrypted external drive, see [Qubes with external boot]({{ site.baseurl }}/Qubes-external-boot/). It covers the Heads boot flow and local initramfs maintenance code.


Recovery Shell
----

There is a [Recovery Shell]({{ site.baseurl }}/RecoveryShell/) built into the heads environment which may be used for troubleshooting.


Technical References
----

For detailed technical documentation on TPM integration, security mechanisms, TOTP/HOTP authentication, LUKS encryption, and firmware internals, see the [Heads DeepWiki](https://deepwiki.com/linuxboot/heads/3-secure-boot-runtime).
