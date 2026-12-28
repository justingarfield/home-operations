# Aggregation switch runbook

_Last updated: December 28, 2026_

This runbook configures the MikroTik CRS326-24S+2Q+RM, the switch that both OPNsense firewalls plug into. It joins the firewalls, the access switch and the PoE switch, and carries every internal VLAN between them. The firewall side of the same links is in the [OPNsense configuration runbook](opnsense-configuration-runbook.md).

**This repository is public.** Keep management addresses, serial numbers, passwords and switch exports out of this file. Text in `<angle brackets>` stands for a value to record privately.

**Status:** this is a plan, and has not been tried on the real switch. The commands in Steps 2 to 4 were run on a virtual RouterOS 7.24.8, connected to a second one that played the firewalls and the other switches. All four bonds came up with four ports each, the VLANs passed where they should and nowhere else, and a bond kept working with one link down. That test says nothing about speed, cables, the switch chip, or OPNsense and FS equipment.

## Progress

| Step | Status |
| --- | --- |
| 1. Prepare the switch | |
| 2. Secure it | |
| 3. Create the bonds | |
| 4. Create the bridge and VLANs | |
| 5. Connect it | |
| 6. Test | |
| 7. Back it up | |

## How it fits together

```
Primary firewall lagg0 ---- QSFP+ 1 --+           +-- SFP+ 1 to 4 ---- PoE switch
                                      +-- CRS326--+
Secondary firewall lagg0 -- QSFP+ 2 --+           +-- SFP+ 5 to 8 ---- Access switch
                                           |
                                         ether1 ---- Access switch, management VLAN
```

| Bond | Switch ports | Connects to | VLANs, all tagged |
| --- | --- | --- | --- |
| `bond-poe` | `sfp-sfpplus1` to `sfp-sfpplus4` | PoE switch (MikroTik CRS320), SFP+ 1 to 4 | 16 |
| `bond-access` | `sfp-sfpplus5` to `sfp-sfpplus8` | Access switch (FS S5500-48T8SP), SFP+ 1 to 4 | 1, 2, 5 to 14, 16 |
| `bond-fw-primary` | `qsfpplus1-1` to `qsfpplus1-4` | Primary `lagg0` | 1, 2, 5 to 14, 16 |
| `bond-fw-secondary` | `qsfpplus2-1` to `qsfpplus2-4` | Secondary `lagg0` | 1, 2, 5 to 14, 16 |

- **Each link is an LACP bond of four 10 Gbps ports.** The 40 Gbps is a combined total. Any single connection is still limited to 10 Gbps.
- **Each QSFP+ port appears as four ports in RouterOS,** one for each SFP+ end of the breakout cable.
- **The switch only switches.** It has no address in any of these VLANs. The firewalls route between them, so firewall rules decide what may cross.
- **Nothing is untagged on the bonds,** including VLAN 1, which many switches send untagged. Untagged traffic is dropped.
- **Management is separate.** `ether1` has the only address. It is not in the bridge, and VLAN 67 is not on the bonds.
- **VLANs 901 and 902, the internet links, must never reach this switch.** They belong to the [gateways router](wan-gateways-and-switch-runbook.md).

The full cabling is in the private repository, on the [Layer 1 page](https://github.com/justingarfield/home-operations-private/blob/main/docs/layer-1-physical-connections.md). The VLAN names and addresses are on the [Layer 3 page](https://github.com/justingarfield/home-operations-private/blob/main/docs/layer-3-network-plan.md).

## Before you start

- **Every VLAN loses its gateway and internet access until Step 5 is finished.** Management still works, because each firewall has its own management port on the access switch.
- **If the switch already has a configuration that you want to keep,** save it first, and copy both files off the switch:

  ```
  /export file=before-runbook
  /system/backup/save name=before-runbook password=<backup-password>
  ```

- **Unplug both QSFP+ cables and all eight SFP+ cables from the CRS326 before Step 1,** and label them. With no bonds, four cables to the same switch form a loop. MikroTik's factory configuration may also join `ether1` to the other ports, which makes another loop through the access switch.
- Download these to the laptop first, while the internet works: [WinBox](https://mikrotik.com/download), and the current **long-term** RouterOS package for **MIPSBE**. This switch has a different processor from the RB5009 (ARM64) and the CRS305 (ARM), so their packages do not work on it. Version 7.24.8 was released in December 2026.

## Step 1: Prepare the switch

Connect **only a laptop**, to `ether1`.

1. Open WinBox. In **Neighbors**, connect by MAC address, so that later address changes do not cut you off. Log in as `admin`, with the password on the sticker, or no password if there is none.
2. If the switch started in SwOS instead, open its web page and use the **Boot RouterOS** button in the **System** tab. This runbook does not apply to SwOS, which also has [a reported fault with breakout cables](#troubleshooting).
3. Drag the downloaded package into **Files**, then restart to install it:

   ```
   /system/reboot
   ```

   The switch has only 16 MB of storage. If there is not enough room, delete old files and backups from **Files** first.
4. Update the boot firmware to match, make sure the switch always starts RouterOS, then restart again:

   ```
   /system/routerboard/upgrade
   /system/routerboard/settings/set boot-os=router-os
   /system/reboot
   ```

5. Remove the factory configuration. **This erases everything on the switch:**

   ```
   /system/reset-configuration no-defaults=yes skip-backup=yes
   ```

6. Connect again by MAC address in WinBox, and set a password for `admin` if it asks.

**Check:** `/system/routerboard/print` shows the same version for `current-firmware` and `upgrade-firmware`. `/interface/bridge/print` is empty. `/interface/ethernet/print` lists `ether1`, `sfp-sfpplus1` to `sfp-sfpplus24`, `qsfpplus1-1` to `qsfpplus1-4` and `qsfpplus2-1` to `qsfpplus2-4`.

## Step 2: Secure it

1. Name the management port and give it a static address in the management network:

   ```
   /interface/ethernet/set [find default-name=ether1] name=mgmt
   /interface/list/add name=MGMT
   /interface/list/member/add list=MGMT interface=mgmt
   /system/identity/set name=<switch-name>
   /ip/address/add interface=mgmt address=<management-address>/<prefix>
   ```

2. Add a gateway, so that the switch can reach the time server. Use the shared address of the firewalls in the management network:

   ```
   /ip/route/add dst-address=0.0.0.0/0 gateway=<management-gateway>
   ```

3. Stop the switch routing, and turn off IPv6 and DNS for others:

   ```
   /ip/settings/set ip-forward=no
   /ipv6/settings/set disable-ipv6=yes
   /ip/dns/set allow-remote-requests=no
   ```

4. Allow discovery and MAC access on `mgmt` only. MAC access there is your way back in if the address is wrong:

   ```
   /ip/neighbor/discovery-settings/set discover-interface-list=MGMT
   /tool/mac-server/set allowed-interface-list=none
   /tool/mac-server/mac-winbox/set allowed-interface-list=MGMT
   /tool/mac-server/ping/set enabled=no
   /tool/bandwidth-server/set enabled=no
   ```

5. Leave only WinBox and SSH on, and only for the management network:

   ```
   /ip/service/disable telnet,ftp,www,www-ssl,api,api-ssl,reverse-proxy
   /ip/service/set winbox,ssh available-from=<management-network>/<prefix>
   /ip/ssh/set strong-crypto=yes
   ```

6. Set the clock, so that log times are right:

   ```
   /system/clock/set time-zone-name=<time-zone>
   /system/ntp/client/servers/add address=<time-server-address>
   /system/ntp/client/set enabled=yes
   ```

   The time server is on another VLAN, so this works only after Step 5, and only if OPNsense allows NTP to it from the management network.

7. Add a personal user. Leave the password out of the command, and RouterOS asks for it without showing it:

   ```
   /user/add name=<your-user> group=full
   ```

8. Log in as that user, then disable the built-in one:

   ```
   /user/disable admin
   ```

9. Turn off the SFP+ ports that nothing uses:

   ```
   /interface/ethernet/disable [find default-name~"^sfp-sfpplus(9|1[0-9]|2[0-4])\$"]
   ```

**Check:** `/ip/service/print` shows an `X` next to everything you turned off. `/interface/ethernet/print` shows an `X` next to `sfp-sfpplus9` to `sfp-sfpplus24`, and not next to 1 to 8. You can log in as your user, and `admin` can no longer log in.

## Step 3: Create the bonds

```
/interface/bonding
add name=bond-poe mode=802.3ad lacp-rate=30secs slaves=sfp-sfpplus1,sfp-sfpplus2,sfp-sfpplus3,sfp-sfpplus4 comment="PoE switch"
add name=bond-access mode=802.3ad lacp-rate=30secs slaves=sfp-sfpplus5,sfp-sfpplus6,sfp-sfpplus7,sfp-sfpplus8 comment="Access switch"
add name=bond-fw-primary mode=802.3ad lacp-rate=30secs slaves=qsfpplus1-1,qsfpplus1-2,qsfpplus1-3,qsfpplus1-4 comment="Primary firewall lagg0"
add name=bond-fw-secondary mode=802.3ad lacp-rate=30secs slaves=qsfpplus2-1,qsfpplus2-2,qsfpplus2-3,qsfpplus2-4 comment="Secondary firewall lagg0"
```

- **`802.3ad` is LACP.** RouterOS uses active mode unless told otherwise.
- **`lacp-rate=30secs` is the slow rate.** It matches **Fast timeout** off in OPNsense. Both ends of each bond must match.
- **There is no hash setting to choose.** This switch chip always spreads traffic by MAC address, IP address and port, whatever RouterOS is set to.

**Check:** `/interface/bonding/print detail` shows four bonds, each with `mode=802.3ad`, `lacp-mode=active` and four ports under `slaves`.

## Step 4: Create the bridge and VLANs

The bridge joins the four bonds. Its VLAN table decides which VLANs each bond carries. Paste each block whole.

1. Create the bridge, with VLAN filtering still off:

   ```
   /interface/bridge
   add name=bridge-lan protocol-mode=rstp priority=0x1000 igmp-snooping=no frame-types=admit-only-vlan-tagged vlan-filtering=no
   ```

2. Add the bonds:

   ```
   /interface/bridge/port
   add bridge=bridge-lan interface=bond-poe frame-types=admit-only-vlan-tagged ingress-filtering=yes
   add bridge=bridge-lan interface=bond-access frame-types=admit-only-vlan-tagged ingress-filtering=yes
   add bridge=bridge-lan interface=bond-fw-primary frame-types=admit-only-vlan-tagged ingress-filtering=yes edge=yes
   add bridge=bridge-lan interface=bond-fw-secondary frame-types=admit-only-vlan-tagged ingress-filtering=yes edge=yes
   ```

3. Say which VLANs each bond carries:

   ```
   /interface/bridge/vlan
   add bridge=bridge-lan vlan-ids=1,2,5-14 tagged=bond-access,bond-fw-primary,bond-fw-secondary comment="Networks on the access switch"
   add bridge=bridge-lan vlan-ids=16 tagged=bond-access,bond-poe,bond-fw-primary,bond-fw-secondary comment="VLAN 16, also on the PoE switch"
   ```

4. Turn VLAN filtering on:

   ```
   /interface/bridge/set bridge-lan vlan-filtering=yes
   ```

Why it is set up this way:

- **Leave IGMP snooping off.** CARP uses multicast, and snooping can stop it reaching the other firewall. Both firewalls would then claim the shared addresses.
- **Do not limit MAC addresses on these ports.** Each shared address has its own MAC address, which moves between the firewalls in a takeover.
- **RSTP protects against loops between the switches.** The low priority makes this switch the root, because every path meets here. The firewalls do not take part, so `edge=yes` lets their bonds pass traffic at once.
- **Do not add `ether1` (`mgmt`) or VLAN 67 to the bridge.** Management would then have two paths through the access switch, and the firewalls would have the same network on two interfaces.
- **Do not create a second bridge.** The switch chip handles only one, and the processor is far too slow to carry the traffic of another.

**Check:**

- `/interface/bridge/port/print` lists exactly the four bonds, each with `admit-only-vlan-tagged` and with `yes` under `HW`.
- `/interface/bridge/vlan/print detail` shows the two entries above, and no entry with anything under `untagged`.

## Step 5: Connect it

### The other end of each bond

Set these before plugging in, so that no link comes up half configured:

| Device | Needs |
| --- | --- |
| Both firewalls | `lagg0` with all four SFP+ ports, as in Step 5 of the [OPNsense configuration runbook](opnsense-configuration-runbook.md#step-5-lacp-bond) |
| Access switch | SFP+ 1 to 4 in one LACP group: active mode, slow (long) timeout, trunk, VLANs 1, 2, 5 to 14 and 16. **VLAN 1 must be tagged.** If it needs a native VLAN, use an otherwise unused one |
| PoE switch | SFP+ 1 to 4 in one LACP group: active mode, slow timeout, VLAN 16 tagged. Its management port must be outside the bridge that holds the bond. See the [PoE switch runbook](poe-switch-runbook.md) |

### Plug in one device at a time

1. Connect `ether1` to an untagged (access) port in the management VLAN on the access switch. **Check:** WinBox connects to the new address from a device in the management VLAN.
2. Connect the **primary firewall** to QSFP+ 1.
3. Connect the **access switch** to SFP+ 5 to 8. **Check:** a device on an internal VLAN reaches its gateway.
4. Connect the **PoE switch** to SFP+ 1 to 4.
5. Connect the **secondary firewall** to QSFP+ 2. Its bond stays down while that server is shut down, which is normal.

After each one, wait up to a minute, then check its bond:

```
/interface/bonding/monitor [find] once
```

All four ports must be under `active-ports`, with a `lacp-partner-system-id` shown. In the OPNsense shell, `ifconfig lagg0` shows four `laggport` lines, each with `ACTIVE,COLLECTING,DISTRIBUTING`.

### If a breakout cable does not link

Some owners of this switch needed fixed speeds on the QSFP+ side. Try this only if the ports stay down:

```
/interface/ethernet/set [find default-name~"^qsfpplus1-"] auto-negotiation=no speed=10G-baseCR
```

Use `qsfpplus2-` for the secondary. If RouterOS rejects the speed, press Tab after `speed=` to list the ones it accepts. Keep all four ports of a cable on the same setting.

## Step 6: Test

Start the secondary firewall for these.

**Links**

- [ ] `/interface/bonding/monitor [find] once` shows four active ports on all four bonds.
- [ ] `/interface/bridge/monitor bridge-lan once` shows `root-bridge: yes`.
- [ ] `/interface/ethernet/print stats` shows no steadily rising error counters on the ports in use.

**VLANs**

- [ ] A device on each VLAN you use, wired and Wi-Fi, reaches its gateway.
- [ ] A device on VLAN 16 on the PoE switch reaches its gateway.
- [ ] In OPNsense, **Interfaces → Virtual IPs → Status** shows every shared address as MASTER on the primary and BACKUP on the secondary. If both say MASTER on a VLAN, that VLAN is not passing between the two firewall bonds.

**One link failing**

- [ ] During a continuous ping between two VLANs, unplug one SFP+ end of the primary's breakout cable. The ping continues, and the port returns to `active-ports` when you plug it back in.
- [ ] Repeat with the end that belongs to `qsfpplus1-1`. The other three ports must stay up. In SwOS they are reported to fail with it, so test this one on RouterOS.

**Firewall failover**

- [ ] During a continuous ping to the internet, make the secondary take over. The ping recovers in a few seconds, with no change on the switch.

**Load and security**

- [ ] During a large copy between two VLANs, `/system/resource/print` shows a low `cpu-load`. A high one means that the processor is carrying the traffic instead of the switch chip. Check the `HW` column in `/interface/bridge/port/print`.
- [ ] From a device on a VLAN other than management, WinBox and SSH to the switch fail. OPNsense's rules between VLANs block this too.

## Step 7: Back it up

```
/export file=aggregation-switch
/system/backup/save name=aggregation-switch password=<backup-password>
```

Copy both from **Files** to a private place straight away, then delete them from the switch, which has little storage. **Never commit either to this repository.** The export shows the management address, and the backup holds the user accounts.

## Later changes

**Use Safe Mode** for any change made over the network: the **Safe Mode** button in WinBox, or **Ctrl+X** in the terminal. If the change cuts you off, the switch undoes it. Press it again to keep the change.

### Add a VLAN

Add it here before OPNsense and the other switches. This example carries a new VLAN to the access switch and both firewalls:

```
/interface/bridge/vlan
add bridge=bridge-lan vlan-ids=<new-vlan> tagged=bond-access,bond-fw-primary,bond-fw-secondary comment="<description>"
```

Add `bond-poe` to the list if devices on the PoE switch need it. Then add the VLAN to the other end of every bond that carries it, to OPNsense, and to the private network plan.

### Update RouterOS

An update restarts the switch, and every VLAN goes down until it is back. Back up first, then repeat items 3 and 4 of Step 1, with the **MIPSBE** package. The restart does not erase the configuration.

## Troubleshooting

| Symptom | Try |
| --- | --- |
| A bond shows no `lacp-partner-system-id` | The other end is not using LACP, or is off. Check that it has the same four ports in one group, in active mode |
| Some ports of a bond stay under `inactive-ports` | Check the cable and that the port is in the right bond at both ends. All four must link at 10 Gbps, full duplex |
| All four ports of a breakout cable are down | See [If a breakout cable does not link](#if-a-breakout-cable-does-not-link) |
| When the first link of a breakout cable drops, the other three drop too | This is a [reported SwOS fault](https://forum.mikrotik.com/t/crs326-24s-2q-implicit-port-hierarchy-when-using-qsfp-to-4xsfp-breakout-cable/268496). Check that the switch is running RouterOS |
| The bond is up, but one VLAN does not work | Check that VLAN in `/interface/bridge/vlan/print`, then on the other end of each bond on its path |
| Only VLAN 1 does not work | The other end is sending it untagged. Tag it there |
| Both firewalls claim a shared address | Check that the VLAN is tagged on both firewall bonds, and that IGMP snooping is off here and on the access switch |
| The whole network is slow or stops when a cable goes in | Probably a loop. Unplug that cable, and check that its four ports are bonded at both ends, and that no management port is in a bridge |
| `root-bridge` says `no` | Another switch has a lower priority number. Raise it there |
| Locked out | Connect a laptop to `ether1` and use WinBox by MAC address. As a last resort, use the reset button and restore the backup |

## Sources

- CRS326-24S+2Q+RM: [manual](https://manual.mikrotik.com/hardware/crs326-24s-plus-2q-plus-rm), for the processor, storage, SwOS and reset button
- Switch chip: [Marvell Prestera features](https://manual.mikrotik.com/docs/bridging-and-switching/marvell-prestera-switch-chip-features/), for bonding, the fixed hash and the limit of one bridge
- RouterOS: [bonding](https://manual.mikrotik.com/docs/high-availability-solutions/bonding/), [bridge VLAN table](https://manual.mikrotik.com/docs/bridging-and-switching/user-guides/bridge-vlan-table/) and [Ethernet](https://manual.mikrotik.com/docs/wired-connections/ethernet)
- Breakout cables, from owners and not confirmed by MikroTik's manual: [fixed speed](https://forum.mikrotik.com/t/bug-in-crs326-24s-2q-with-qsfp-breakout-cable/145141), on an old version, [the SwOS fault](https://forum.mikrotik.com/t/crs326-24s-2q-implicit-port-hierarchy-when-using-qsfp-to-4xsfp-breakout-cable/268496) and [four ports by default](https://forum.mikrotik.com/t/configure-the-qsfp-ports-on-the-cr328-24s-2q-rm/160760)
- The spanning tree priority, management design, CARP advice, connection order and tests are general practice, not taken from vendor documentation
