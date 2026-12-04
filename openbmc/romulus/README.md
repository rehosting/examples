# OpenBMC Romulus

OpenBMC firmware for Romulus, an IBM/OpenPOWER POWER9 reference server whose BMC (baseboard management controller)
is an ASPEED AST2500. Only the BMC is rehosted; there is no host server behind it.

Firmware: `obmc-phosphor-image-romulus.static.mtd` from OpenBMC's public Jenkins:
https://jenkins.openbmc.org/job/latest-master/label=docker-builder,target=romulus/

Jenkins keeps only the last few builds, so the Dockerfile downloads the latest successful one, and the firmware
behind that link changes over time. To keep a consistent version, an unmodified copy of Jenkins build 1808
(built 2026-12-03, SHA-1 `8efd8d6266414e280f3dd4a9d10ab21c093f5927`) is included here as
`obmc-phosphor-image-romulus.static.mtd`. When a `.mtd` sits next to the Dockerfile, the
build uses it instead of downloading; delete it to test the latest build.

## Configuration changes

All changes are in `patch_pseudofiles.yaml`.

- **Init and kernel:** `igloo_init` is `/sbin/init` (systemd), and the kernel is 6.13. The generated config picks a
  PAM library as init, and on kernel 4.10 systemd 261 can't load its libraries.
- **Network card:** netipmid's socket is `BindToDevice=eth0`, so it ignores penguin's port bridge, which delivers
  over loopback. `extra_qemu_args` gives the guest its own NIC with a UDP forward (host 6230 to guest 623).
- **Device models:** `/dev/input/by-path/platform-gpio-keys-event`, `/dev/ipmi-bt-host` and `/dev/ttyVUART0` open
  normally and wait forever (events from hardware or a host that isn't there). `/sys/class/tty/ttyVUART0/dev` lets
  the host console server find its tty.
- **Masked services:** `Chassis.Buttons` (sysfs GPIO), `Power@0` (needs GPIO line-handle file descriptors, which
  config-level models can't return), `serial-getty@ttyS4`, `mboxd` (host flash over LPC), and
  `mapper-wait@-org-openbmc-control-power0`, which waits forever for a D-Bus object only `Power@0` publishes.
- **u-boot environment:** a blank 128 KiB file replaces the missing flash partition, and `/etc/fw_env.config`
  points at it. The Dockerfile creates `files/u-boot-env.bin`.
- **Host console:** udev normally starts `obmc-console@ttyVUART0` when the VUART appears; a wants symlink starts it
  at boot, with a config stripped of VUART hardware settings.
- **Boot status:** `systemd.show_status=1` makes `console.log` record `Reached target Multi-User System` when the
  boot completes.

Not working: power control and buttons (GPIO), hwmon sensors (the pollers need a `device/driver` symlink in
sysfs, which pseudofiles can't create), and two kernel mounts (`dev-hugepages`, `dev-mqueue`) that penguin's kernel
doesn't support; no service uses them.

## Run the rehosting

Run your configuration under penguin. Allow about 4 minutes after boot: Redfish logins return HTTP 500 until the
user manager is up. Boot is complete when `console.log` shows
`Reached target Multi-User System`, and `systemctl is-system-running` in the root shell reports `degraded`
(only the two kernel mounts fail).

Connect to the root shell with `results/<n>/connect.sh` (or `penguin guest_cmd --shell`) once penguin reports `READY`.
You can view the `console.log` file in the results directory as it boots.

```
13:45:10 penguin.runner INFO Loading plugins
13:45:11 plugins.core INFO Root shell enabled over vsock (ttyS1 free); connect with results/<n>/connect.sh or 'penguin guest_cmd --shell'.
13:45:14 penguin.runner INFO Launching rehosting
13:45:20 plugins.netdevs INFO Failed to register netdev 'eth0' (kernel returned 0)
13:45:28 plugins.readiness INFO READY guest=192.168.126.2 telnet=192.168.126.2 ssh=root@192.168.126.2 results=/workspace/./results/0
13:48:10 plugins.vpn INFO      (sd-listen) binds tcp [::]:443         reach it at 192.168.126.2:443
13:48:43 plugins.vpn INFO      (sd-listen) binds tcp [::]:22          reach it at 192.168.126.2:1022   22 is already in use
13:49:09 plugins.vpn INFO      (sd-listen) binds tcp [::]:2200        reach it at 192.168.126.2:2200
13:49:25 plugins.vpn INFO      (sd-listen) binds udp [::]:623         reach it at 192.168.126.2:623
13:51:29 plugins.vpn INFO     avahi-daemon binds udp 0.0.0.0:5353     reach it at 192.168.126.2:5353
13:51:30 plugins.vpn INFO     avahi-daemon binds udp [::]:5353        reach it at 192.168.126.2:6353   5353 is already in use
```

The services are socket-activated, so systemd itself opens the ports and they show up as `(sd-listen)`. The
`eth0` message is expected: `eth0` is the NIC added by `extra_qemu_args`, not one of penguin's. Don't use the
UDP 623 that penguin lists: netipmid ignores packets from penguin's bridge, so use UDP 6230 (below).

Management interfaces, on the guest IP (default credentials `root` / `0penBmc`):

| Interface | Port | Example |
|---|---|---|
| Redfish (bmcweb) | TCP 443 | `curl -k -u root:0penBmc https://<ip>/redfish/v1/Managers/bmc` |
| Firmware SSH (dropbear) | TCP 1022 (guest 22; penguin's shell holds 22/23) | `ssh -p 1022 root@<ip>` |
| IPMI over LAN (netipmid) | UDP 6230 (guest 623) | `ipmitool -I lanplus -C 17 -H <ip> -p 6230 -U root -P 0penBmc mc info` |
| Host console (obmc-console) | TCP 2200 | `ssh -p 2200 root@<ip>` (stays attached; blank without a host) |

IPMI needs both `-I lanplus` and `-C 17`: the firmware rejects IPMI 1.5 (no encryption) and cipher suite 3 (SHA-1), and allows only suite 17 (SHA-256 + AES-128).
