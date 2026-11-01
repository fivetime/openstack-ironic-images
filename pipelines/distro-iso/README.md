# distro-iso — bare-metal images from the vendor's own installer

This pipeline installs a distribution from its official installer ISO,
unattended, in a QEMU VM, and ships the resulting disk. It exists because
the VM pipelines in `openstack-cloud-images` — which adapt the daily cloud
images from images.linuxcontainers.org — produce disks that are fine on
KVM and unusable on a machine in a rack. That repository now refuses
`TARGET=baremetal` and points here.

## Why not a cloud image

Measured on the upstream Ubuntu 26.04 cloud disk (2026-09-08, build
`20260907_07:42`), not inferred:

| what | cloud image | why it matters on hardware |
| --- | --- | --- |
| passwords | `/etc/shadow` is all `!`/`*` — **no account has one** | plug in a keyboard and you cannot log in, which is exactly the situation where you needed to |
| serial console | no `console=ttyS*`, no `GRUB_TERMINAL`, no `serial-getty` | iLO/iDRAC serial-over-LAN shows nothing at all |
| grub menu | `GRUB_TIMEOUT=0`, `GRUB_TIMEOUT_STYLE=hidden`, `quiet splash` | no recovery entry, no boot messages, nothing to stop at |
| initramfs | no `ahci`, `smartpqi`, `hpsa`, `megaraid_sas`, `mpt3sas` | the machine never reaches its root filesystem and drops to the dracut shell |
| keyboard in that shell | `hid_generic` is a module and is not in the initramfs | the shell it dropped to cannot be typed into |
| screen in that shell | `mgag200`/`ast` are modules and are not in the initramfs | only the EFI framebuffer, if the firmware left one |
| firmware | `/usr/lib/firmware` is 16 KB (`regulatory.db`) | `bnx2x`, `qed`, `ice`, `cxgb4`, `tg3`, `qla2xxx` cards stay dark |

None of that is a bug. A cloud image's recovery path is "delete the
instance and make another one", so the console is dead weight. A
bare-metal image's recovery path is a person with a monitor and a
keyboard, or the BMC's serial console, and the image has to have kept
that path open.

The kernel modules themselves are *not* the problem: Ubuntu 26.04's
`linux-modules-<v>-generic` carries 329 ethernet drivers across ~50
vendor directories, and 26.04 no longer builds a separate "virtual"
kernel. What is missing is the firmware those drivers load, and the
initramfs entries that decide whether the machine boots at all.

## What the pipeline does

    seed      render the answer file (password hash, serial port) and
              build the CD the installer reads: subiquity takes
              cloud-init's NoCloud seed from a volume labelled CIDATA,
              anaconda takes /ks.cfg from one labelled OEMDRV
    install   QEMU/OVMF boots the ISO's own kernel and initrd directly -
              the options that make the install unattended have to be on
              the kernel command line and there is nobody to type them.
              Ubuntu gets "autoinstall" plus the command line copied out
              of the ISO's grub.cfg; Rocky gets inst.stage2=hd:LABEL=<the
              DVD's label, read with blkid> and inst.ks. The installer
              powers the machine off when it is done, and that is the
              completion signal
    verify    mount the result and check the console contract
    manifest

The installer boots with `console=ttyS0` and QEMU writes that serial
stream to `dist/<name>.install/serial.log`, so a failed build leaves a
readable transcript rather than a screenshot to squint at. Screenshots
are taken every two minutes as well, and a serial log that stops growing
for `INSTALL_STALL` seconds fails the build instead of waiting out the
timeout.

The installer VM's NIC is `restrict=on`: everything installed comes from
the ISO. A build that can reach the archive is a build that depends on
the day it ran.

## The console contract (what verify enforces)

Seventeen checks, each printing its own verdict - a checker that only speaks
when it is unhappy cannot be told apart from one that did not run. A
failure is a build failure: no image, no manifest, no upload.

    ok   local login: sysadmin has a password
    ok   grub console: tty0 + ttyS0, serial terminal, no quiet/splash
    ok   grub menu waits
    ok   serial-getty@ttyS0 enabled
    ok   early-boot storage drivers (ahci smartpqi hpsa megaraid_sas mpt3sas nvme)
    ok   early-boot console drivers (hid_generic usbhid mgag200 ast)
    ok   early-boot config-drive drivers (sr_mod isofs)
    ok   linux-firmware landed (bnx2x blobs present)
    ok   template identity (empty machine-id, no ssh host keys, no NVMe hostnqn/hostid)
    ok   NVMe-oF host identity generated on first boot (nvme-host-identity enabled)
    ok   cloud-init runs and uses ConfigDrive (growth and networking on)
    ok   cloud-init waits for the NICs (local stage after the udev coldplug)
    ok   stale signatures cleared before the root grows (wipe-stale-tail enabled)
    ok   growpart tool present (root grows to the disk on first boot)
    ok   no hypervisor guest agent (qemu-ga, vmtoolsd, hv_kvp_daemon, spice-vdagent)
    ok   NIC receive rings raised at boot (nic-rx-ring + udev rule, in the initramfs)
    ok   no network stack in the initramfs (unnamed NICs stay down)

Seven of them are the way they are because an earlier version could not do
its job, and every one of those was found by watching what the stage said
about an image that was actually fine, or actually broken:

- **"`/lib/firmware` is not empty"** passes on a cloud image that ships
  only `regulatory.db`. It now looks for a `bnx2x` blob.
- **A check for `hid_generic.ko`** can never pass: the file is
  `hid-generic.ko`. Module file names are not modprobe names.
- **"the driver is in the initramfs"** can never pass on Rocky, which
  builds `HID_GENERIC` and `USB_HID` into the kernel - there is no module
  to find. The checks now ask whether the driver is available *at early
  boot*: in the initramfs, **or** `=y` in the image's own
  `/boot/config-*`. Hence "early-boot", not "initramfs".
- **Reading `/boot` off the root filesystem** finds nothing when the
  image has a separate `/boot` partition, as the Rocky kickstart does.
  The stage mounts it (from the image's own fstab) before looking.
- **"grep ConfigDrive in cloud.cfg.d"** finds the file this pipeline
  wrote and says nothing about what wins. Subiquity leaves
  `99-installer.cfg` behind, `cloud.cfg.d` is merged in lexicographic
  order, and `99-installer` sorts after `99-datasources`: the installed
  image had `datasource_list: [None]`, whose datasource writes
  `/etc/cloud/cloud-init.disabled` on first boot and turns off `growpart`
  and `resize_rootfs`. Deployed, that machine reads no metadata,
  configures no network, keeps the hostname `baremetal` and never grows
  past 12 GB - and Ironic reports success. The check now computes the
  effective configuration the way cloud-init would and looks at the
  outcome. It failed on the Ubuntu image and passed on the Rocky one,
  which is how we know it discriminates.
- **"console=ttyS1 is mentioned"** was true of a Rocky image that also
  carried `console=ttyS0` in every BLS entry: anaconda copies the
  *installer's* boot arguments into the installed system, and the kernel
  hands /dev/console to the *last* `console=` it sees. The check now
  allows exactly one serial console, reads the BLS entries and
  `grubenv` (where RHEL keeps the real command line, not `grub.cfg`),
  and deliberately does not read `/etc/default/grub` (an input, not
  what boots). Its first two versions passed on the broken image - one
  because `grep -q` on the right of a pipe under `pipefail` turns a
  match into a failed pipeline that a leading `!` reads as success, one
  because a bare `[[ ]]` that is not a function's last statement
  decides nothing. Both were caught by re-running the check against the
  known-bad image and refusing to believe a green result.
- **Under Nova the config drive was never found.** Ironic writes the
  config drive as a partition of the root disk, so the DL360 acceptance
  never noticed. Nova attaches it as a CD-ROM on the default i440fx
  machine's IDE bus, and this image's 7.0 kernel does not detect that
  device on a QEMU 8.2 host: `ata_piix` probes the channel and finds no
  ATAPI drive, `lsblk` shows only `vda`, and cloud-init boots with
  DataSourceNone - no network config, no user-data, hostname `baremetal`
  (2026-09-09, a Magnum test cluster that never formed). A 6.8 cloud
  image on the same host sees the drive, and the same image under QEMU
  10.2 sees it too, so it is the kernel/QEMU pair. With
  `hw_machine_type=q35` on the Glance record the CD-ROM is SATA and is
  found. The CD-ROM drivers are additionally pinned into the initramfs
  and checked (6b), which covers a kernel where they are modules; it did
  not cover this.
- **cloud-init's growpart module only calls `growpart`**; on RPM distros
  the tool is a separate package, and the first Rocky deploy kept a
  10 GB root on a 372 GB disk with nothing but a warning in the log.
  `cloud-utils-growpart` is now in the kickstart and the tool's presence
  is checked.

Two more things the checks have to know about the RPM side: with BLS the
kernel command line is in `/boot/loader/entries/*.conf` and *not* in
`grub.cfg`, so checking `grub.cfg` alone would pass an image whose entries
say `rhgb quiet`; and `grub.cfg` lives in `/boot/grub2`, not `/boot/grub`.

The checks were verified against a deliberately broken copy (2026-09-08):
four of the eight sabotaged, exactly those four failed, the other four
passed, exit status 1.

## Receive rings (payload/)

`payload/` holds files both answer files install: `nic-rx-ring`, the udev
rule `70-nic-rx-ring.rules` that runs it for every network interface with
a device behind it, and `90-nic-rx-ring.conf`, which puts both (and
`ethtool`) into the initramfs. An answer file names one as
`@@B64:<file>@@`; the seed stage substitutes the file's base64 on one line,
which survives YAML, kickstart and heredoc terminators alike. The verify
check compares what landed in the image byte for byte with `payload/`,
looks for it in the initramfs listing, and on an enforcing SELinux image
for a label.

Why: a driver given no ring size picks its own. bnx2x splits a fixed
4078-entry budget across its queues, and the kernel gives a 36-core DL360
18 of them - 214 entries each. kvm-worker4/5 dropped 0.2-0.7% of all
received packets in bursts ("fifo" receive errors, no CRC errors); with
the ring at 4078 they dropped none over 59 hours and 1.6 G packets
(2026-10-01..04). The script raises each NIC to its own maximum, capped at
4096 for memory, halves on refusal, and leaves alone what reports no ring
(USB NICs, some virtual ones).

When: networkd configures a link only after udev is done with it, RUN
programs included, so the ring is set before the first link-up wherever the
NIC first appears. On server01 (2026-10-04) the images still had a network
stack in the initramfs, which brought the links up there; the rule, in the
root filesystem only, then ran too late and each bnx2x port reloaded
mid-boot. The rule is in the initramfs as well for that reason, but the
real fix was the next section: with no network in the initramfs the NIC
drivers load in the root filesystem, every ring was set before networkd
started, and each port initialised once.

## NVMe-oF host identity (payload/)

A Cinder NVMe-oF gateway authorises a host by its NQN, so two machines
with the same one see each other's volumes. Ubuntu's nvme-cli postinst
writes `/etc/nvme/hostnqn` (`nvme gen-hostnqn`) and `/etc/nvme/hostid`
(`uuidgen`) when the package is installed - on the build VM, once, for
every machine deployed from the image: `ubuntu-26.04-baremetal` 364f0e22
gave server01 and the X8-2 the same `uuid:1455c7f6-...` (2026-10-13).
Rocky's nvme-cli 2.16 writes neither, but anaconda copies the installer
environment's pair into the target before `%post`: `rocky-10-baremetal`
b319e911 and both of its Kubernetes layers carry one each.

Both answer files delete the two files and install `nvme-host-identity`
with `nvme-host-identity.service`, a oneshot in `sysinit.target`
(`ConditionPathExists=!/etc/nvme/hostnqn`, before `nvmf-autoconnect`),
which writes a random UUID into both on first boot. Random rather than
DMI-derived: some firmware ships a UUID that is half `ffff` (the X8-2's is
`080020ff-ffff-ffff-ffff-0010e0ea377e`) and may repeat across a model, and
a DMI-derived NQN survives Ironic cleaning, so the next tenant of a
machine would inherit grants the last one never revoked. A file that is
already there - an operator's, or an earlier boot's - is left alone. The
template check fails on either file in the image; a second check compares
script and unit byte for byte with `payload/` and wants the unit enabled.

## cloud-init waits for the NICs (payload/)

With no network stack in the initramfs (next section) the NIC drivers load
in the root filesystem, from the coldplug `systemd-udev-trigger` starts.
`cloud-init-local.service` is ordered only after `systemd-remount-fs` and
can win that race. cloud-init then looks the NICs up by MAC and finds
none; for the physical links it waits for udev and looks again, but the
names it gives a bond's members come from the first lookup only
(`convert_net_json`, `link_id_info`). The bond Ironic describes for a port
group is rendered with the member `None`: netplan creates a bond `None`
and a `bond0` with no slave, the NIC stays on its own, no LACP frame ever
leaves it, and the switch keeps the port-channel in LACP fallback
(cloud-init 26.1, Server09, 2026-11-01; server07's 2026-09-08 acceptance
passed because its initramfs still carried the NIC drivers). Both answer
files install `cloud-init-local-wait-nics.conf` as a drop-in that orders
the local stage after `systemd-udev-trigger` and runs `udevadm settle`
first; a check compares it byte for byte with `payload/`.

## Stale signatures where the root grows (payload/)

The image covers the first few GB of the disk and Ironic writes the config
drive at its very end; the space between is whatever the previous
deployment left. Metadata cleaning wipes only the first and last MBs of
the disk. A filesystem that keeps signatures at its end - ZFS keeps two of
its four labels in the last 512 KiB of the vdev - leaves them right before
the config drive, which is exactly where growpart ends the grown root. On
Server09 after the `freebsd-zfs-*` acceptance, `wipefs` found ext4 plus two
`zfs_member` labels (`zroot`) on the Ubuntu root; `blkid -p` called it
ambivalent (exit 2), udev made no `/dev/disk/by-uuid` link, and every boot
after the first stopped in dracut waiting for `root=UUID=...` - the first
boot worked only because the root had not grown yet (2026-11-01; the same
labels suspended a ZFS pool there on 2026-09-26). `update-grub` run in
that state silently writes `root=/dev/sdX2` instead.

`wipe-stale-tail.service` (once, by a marker in `/var/lib`, before
cloud-init-local) zeroes the last 2 MiB of the free space after the root
partition - up to the next partition, or the backup GPT - before growpart
runs, and does nothing once there is no gap. It writes with python3: the
`dd` on Ubuntu 26.04 is uutils 0.8.0, which fails to seek on a block
device. Reproduced on a loop disk with a real ZFS pool grown the same way:
without the unit `blkid -p` exits 2 with ext4 + two `zfs_member`; with it,
ext4 alone, and the config-drive partition is unchanged. A check compares
script and unit with `payload/` and wants the unit enabled; the boot gate of
the layered images wants the marker, because the unit has to have actually
run. It is not `ConditionFirstBoot=yes`: the template's machine-id is empty,
not `uninitialized`, systemd does not count that as a first boot, and the
first version of the unit was skipped on real hardware with every offline
check green (Server09, 2026-11-01).

## No network in the initramfs

`hostonly="no"` makes dracut take every module, systemd-networkd among
them. Its cmdline hook, finding no `ip=`, copies a default network - DHCP
on every link that is not a loopback - into `/run/systemd/network`, and
`/run` survives the switch to the root filesystem. The booted system's
networkd kept applying it: on server01 every NIC the config drive did not
name asked for DHCP, eno6 took a SLAAC address, and the iLO's USB NIC
took `16.1.15.2`. A second cable into some other VLAN would have brought a
second default route. The root is on a local disk and nothing here boots
from the network (Ironic's storage interface is `noop` on every node), so
both answer files omit the network modules (`omit_dracutmodules`), and
check 13 fails an image whose initramfs carries networkd, NetworkManager,
dhclient or dracut's default network. Without them, only the interfaces
the config drive describes are configured; the rest stay down.

## Serial port per vendor

Which COM port the BMC's serial-over-LAN is depends on the machine and
its BIOS, so it is declared per image (`serial_console:` in
`image.yaml`), not passed at run time. On this fleet's DL360 Gen10 the iLO
virtual serial port is **COM1 = ttyS0** (BIOS `VirtualSerialPort =
Com1Irq4`; COM2 is the rear DB9 port). This README used to say ttyS1, and
the images were built that way until 2026-09-24: on Server07, whose image
had the console and getty on ttyS1, a line written to `/dev/ttyS0` appeared
on the iLO VSP and one written to `/dev/ttyS1` did not - the console
contract's check passed in QEMU while the real console was silent. Dell
iDRAC is usually COM2, Supermicro COM2 or COM3; read the BIOS of the
machine before writing its declaration. The answer files also put a getty
on the other COM port, so a login works on either; only the kernel
console and grub follow the declaration.

## Usage

    ci/fetch-upstream.sh ubuntu-2604-live-server
    BAREMETAL_ADMIN_PASSWORD='...' ./build.sh ubuntu-26.04-baremetal

    ci/fetch-upstream.sh rocky-10-dvd
    BAREMETAL_ADMIN_PASSWORD='...' ./build.sh rocky-10-baremetal

`INSTALL_ONLY=1` stops after the install, `VERIFY_ONLY=1` re-runs verify
and the manifest against the disk already in `dist/`, and
`KEEP_VM_ON_FAILURE=1` leaves the VM up for inspection.

Needs root (loop mounts) and `/dev/kvm`.

## Not done yet

- A CI workflow, with the console password coming from a secret.
- Machines whose BMC uses another COM port (Dell iDRAC, Supermicro). That
  is one more declaration, not a code change.
- A real acceptance run on a DL360: `tests/smoke-baremetal.md` is the
  list, and the switch port negotiating 10G is the judge, not the Ironic
  provision state.
