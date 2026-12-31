# PoE switch runbook (MikroTik CRS320)

_Last updated: December 31, 2026_

This runbook configures the MikroTik CRS320-8P-8B-4S+RM, the switch that connects and powers the eight Raspberry Pi Kubernetes nodes. Its other end, on the CRS326, is in the [aggregation switch runbook](aggregation-switch-runbook.md). The two must agree about the bond in Step 5.

**This repository is public.** Keep management addresses, serial numbers, passwords and switch exports out of this file. Text in `<angle brackets>` stands for a value to record privately.

**Status:** this is a plan. It has not been tried on this switch. The commands in Steps 3 to 6 were run on a virtual RouterOS 7.24.8, connected to a second one standing in for the CRS326. All four bond ports came up, two simulated Pis reached each other and their gateway, another VLAN was blocked, and traffic continued when one bond link was lost. **The PoE commands could not be tested,** because the virtual version has no PoE. They follow MikroTik's documentation. That test also says nothing about speed or the switch chip.

## Progress

| Step | Status |
| --- | --- |
| 1. Check the cabling plan | |
| 2. Prepare the switch | |
| 3. Secure it | |
| 4. Raspberry Pi ports and PoE | |
| 5. Bond to the CRS326 | |
| 6. Turn on VLAN filtering | |
| 7. Connect and test | |
| 8. Back it up | |

## How it fits together

```
Raspberry Pi 1 to 8 --- ether1 to ether8 --+
                        untagged, PoE      |
                                        CRS320 --- bond-agg, 4 x 10 Gbps --- CRS326 --- firewalls
                                           |       VLAN 16, tagged
Management VLAN -------- mgmt -------------+
(FS switch)             untagged
```

| Port on the switch | Connects to | VLAN | PoE |
| --- | --- | --- | --- |
| `ether1` to `ether8` | Raspberry Pi 1 to 8 | 16 (Kubernetes), untagged | On, 802.3af/at, up to 30 W each |
| `ether9` to `ether16` | Nothing | None. Disabled | Off. These can supply up to 90 W each (802.3bt) |
| `sfp-sfpplus1` to `sfp-sfpplus4`, bonded as `bond-agg` | CRS326 `sfp-sfpplus1` to `sfp-sfpplus4`, in the same order | 16, tagged | None |
| `ether17`, renamed `mgmt` and labeled **MGMT/BOOT** | FS switch, access port in VLAN 67 | Management, untagged | None |

- **The switch does not route.** The firewalls are the gateway for the Kubernetes network, so firewall rules decide what the Pis can reach. Traffic between two Pis stays inside the switch.
- **VLAN 16 is the only VLAN on the bond.** To add another, see [Using a spare port](#using-a-spare-port).
- **Management does not depend on the bond.** `mgmt` is outside the bridge and has its own cable to the FS switch, so a mistake in the bond or VLANs cannot lock you out.
- **Any one connection tops out at 10 Gbps,** and each Pi at 1 Gbps. The bond is there for spare capacity and to survive a failed cable.

## Step 1: Check the cabling plan

1. Label the four SFP+ DAC cables 1 to 4 at both ends, so that each goes to the same port number on both switches.
2. Make sure that the FS switch port for `ether17` is an access port in VLAN 67.
3. Check the power budget. One power supply is rated for 600 W, for the switch and everything it powers. The switch uses up to 36 W itself, and eight Pis at the 15 W limit of their splitters need about 120 W, so one is enough.
4. Plan the outage. **All eight Pis lose their network during Steps 2 to 7,** which takes the Kubernetes nodes on them offline.

## Step 2: Prepare the switch

**Unplug the four SFP+ cables and `ether17` first.** The factory configuration puts every port in one bridge, which would join the management network to the bond and could create a loop through the FS switch.

1. If the switch already has settings you may want again, save them and copy the file from **Files** to a private place:

   ```
   /export file=before-runbook
   ```

2. Shut down the Pis cleanly. A reset or update can cut their power.
3. Connect a laptop to `ether17`, and open [WinBox](https://mikrotik.com/download). In **Neighbors**, connect by MAC address. Log in as `admin`, with the password on the device's sticker, or no password if there is none.
4. If WinBox does not find it, the switch may have started in SwOS. Open its web page, normally `http://192.168.88.1`, and use **Boot RouterOS** in the **System** tab.
5. Download the current **long-term** RouterOS package for **ARM**, not ARM64. Version 7.24.8 was released in December 2026. Drag it into **Files**, then restart to install it:

   ```
   /system/reboot
   ```

6. Update the boot firmware to match, then restart again:

   ```
   /system/routerboard/upgrade
   /system/reboot
   ```

7. Remove the existing configuration. **This erases every setting on the switch:**

   ```
   /system/reset-configuration no-defaults=yes skip-backup=yes
   ```

8. Connect again by MAC address in WinBox.

If WinBox stops working, use the RJ45 serial console port: 115200 baud, 8 data bits, no parity, 1 stop bit.

**Check:** `/system/routerboard/print` shows the same version for `current-firmware` and `upgrade-firmware`. `/interface/bridge/print` is empty. `/interface/ethernet/print` lists `ether1` to `ether17` and `sfp-sfpplus1` to `sfp-sfpplus4`.

## Step 3: Secure it

1. Name the management port `mgmt`, as on the other MikroTik devices, and give it a group:

   ```
   /interface/ethernet/set [find default-name=ether17] name=mgmt comment="Management, FS switch"
   /interface/list/add name=MGMT
   /interface/list/member/add list=MGMT interface=mgmt
   ```

2. Name the switch, and set its address and gateway in the management network. The gateway is the address that the two firewalls share there:

   ```
   /system/identity/set name=<switch-name>
   /ip/address/add interface=mgmt address=<management-address>/<prefix>
   /ip/route/add dst-address=0.0.0.0/0 gateway=<management-gateway>
   /ip/dns/set allow-remote-requests=no servers=<dns-server>
   ```

   The real addresses are in the private repository, on the [Layer 3 page](https://github.com/justingarfield/home-operations-private/blob/main/docs/layer-3-network-plan.md).

3. Stop the switch from routing, and turn off IPv6 on the switch itself. The Pis can still use IPv6 between themselves:

   ```
   /ip/settings/set ip-forward=no
   /ipv6/settings/set disable-ipv6=yes
   ```

4. Allow discovery and MAC access on `mgmt` only. MAC access there is your way back in if the address is wrong:

   ```
   /ip/neighbor/discovery-settings/set discover-interface-list=MGMT
   /tool/mac-server/set allowed-interface-list=none
   /tool/mac-server/mac-winbox/set allowed-interface-list=MGMT
   /tool/mac-server/ping/set enabled=no
   /tool/bandwidth-server/set enabled=no
   ```

5. Turn off every service except WinBox and SSH, and accept those two from the management network only:

   ```
   /ip/service/disable [find where !dynamic and name!="winbox" and name!="ssh"]
   /ip/service/set winbox available-from=<management-network>/<prefix>
   /ip/service/set ssh available-from=<management-network>/<prefix>
   ```

6. Set the clock, so that log times are right. The firewalls must allow the switch to reach the time server:

   ```
   /system/clock/set time-zone-name=<time-zone>
   /system/ntp/client/servers/add address=<ntp-server>
   /system/ntp/client/set enabled=yes
   ```

7. In **System → Users**, add a personal user in the `full` group with a strong password. Log in as that user, then disable `admin`.

**Check:** give the laptop a free address in the management network and connect WinBox to `<management-address>` as your user. `admin` can no longer log in.

## Step 4: Raspberry Pi ports and PoE

1. Create the bridge. **Leave `vlan-filtering` off until Step 6:**

   ```
   /interface/bridge/add name=bridge protocol-mode=rstp priority=0x8000 igmp-snooping=no frame-types=admit-only-vlan-tagged vlan-filtering=no
   ```

   Do not create a second bridge. Only one can use the switch chip, and the other would run on the slow processor.

2. Add the eight Pi ports, untagged in VLAN 16:

   ```
   /interface/bridge/port
   add bridge=bridge interface=ether1 pvid=16 frame-types=admit-only-untagged-and-priority-tagged edge=yes bpdu-guard=yes comment="Raspberry Pi 1"
   add bridge=bridge interface=ether2 pvid=16 frame-types=admit-only-untagged-and-priority-tagged edge=yes bpdu-guard=yes comment="Raspberry Pi 2"
   add bridge=bridge interface=ether3 pvid=16 frame-types=admit-only-untagged-and-priority-tagged edge=yes bpdu-guard=yes comment="Raspberry Pi 3"
   add bridge=bridge interface=ether4 pvid=16 frame-types=admit-only-untagged-and-priority-tagged edge=yes bpdu-guard=yes comment="Raspberry Pi 4"
   add bridge=bridge interface=ether5 pvid=16 frame-types=admit-only-untagged-and-priority-tagged edge=yes bpdu-guard=yes comment="Raspberry Pi 5"
   add bridge=bridge interface=ether6 pvid=16 frame-types=admit-only-untagged-and-priority-tagged edge=yes bpdu-guard=yes comment="Raspberry Pi 6"
   add bridge=bridge interface=ether7 pvid=16 frame-types=admit-only-untagged-and-priority-tagged edge=yes bpdu-guard=yes comment="Raspberry Pi 7"
   add bridge=bridge interface=ether8 pvid=16 frame-types=admit-only-untagged-and-priority-tagged edge=yes bpdu-guard=yes comment="Raspberry Pi 8"
   ```

   `edge=yes` lets a Pi use the network as soon as it starts. `bpdu-guard=yes` shuts the port if someone plugs a switch into it by mistake.

3. Set PoE. `auto-on` supplies power only after the switch detects a PoE device:

   ```
   /interface/ethernet/poe
   set ether1,ether2,ether3,ether4,ether5,ether6,ether7,ether8 poe-out=auto-on
   set ether9,ether10,ether11,ether12,ether13,ether14,ether15,ether16 poe-out=off
   ```

   **Never use `forced-on`.** It skips the detection and can damage a device that does not expect power.

4. Turn off the unused ports:

   ```
   /interface/ethernet/disable ether9,ether10,ether11,ether12,ether13,ether14,ether15,ether16
   ```

**Check:** `/interface/bridge/port/print` lists eight ports with PVID 16, and not `mgmt`. `/interface/ethernet/poe/print` shows `auto-on` for `ether1` to `ether8` and `off` for the rest.

## Step 5: Bond to the CRS326

```
/interface/bonding
add name=bond-agg slaves=sfp-sfpplus1,sfp-sfpplus2,sfp-sfpplus3,sfp-sfpplus4 mode=802.3ad lacp-mode=active lacp-rate=30secs transmit-hash-policy=layer-2-and-3 comment="CRS326 aggregation switch"
/interface/bridge/port
add bridge=bridge interface=bond-agg frame-types=admit-only-vlan-tagged comment="CRS326 aggregation switch"
/interface/bridge/vlan
add bridge=bridge vlan-ids=16 tagged=bond-agg untagged=ether1,ether2,ether3,ether4,ether5,ether6,ether7,ether8 comment="Kubernetes"
```

These must match the CRS326:

| Setting | CRS320, `bond-agg` | CRS326, `bond-poe` |
| --- | --- | --- |
| Mode | 802.3ad (LACP), active | Same |
| LACP rate | 30 seconds | Same |
| MTU | 1500, the default | Same |
| VLANs | 16, tagged. Untagged traffic is dropped | Same |
| Spanning tree | RSTP, priority `0x8000` | RSTP, priority `0x1000`, so it is the root |

- **Add the bond to the bridge, never the four SFP+ ports.**
- The switch chip always spreads traffic by MAC address, IP address and port number, whatever `transmit-hash-policy` says. The two ends do not have to agree on that.
- **Leave IGMP snooping off,** as on the CRS326.

## Step 6: Turn on VLAN filtering

The VLAN settings do nothing until this is on:

```
/interface/bridge/set bridge vlan-filtering=yes
```

**Check**

- `/interface/bridge/vlan/print` shows VLAN 16, tagged on `bond-agg` and untagged on the Pi ports. The current columns fill in as ports come up.
- `/interface/bridge/port/print` shows the `H` flag beside each connected port, which means that the switch chip is doing the work. If it is missing, traffic goes through the slow processor.

## Step 7: Connect and test

**Finish the CRS326's side of the bond first.** Then connect the cables in this order:

1. `ether17` (`mgmt`) to the FS switch.
2. The four SFP+ cables, each to the same port number on the CRS326.
3. The Pis, one at a time.

**Management**

- [ ] From a computer in the management VLAN, WinBox opens `<management-address>`.
- [ ] From a device on another VLAN that should not have access, WinBox and SSH to it fail.
- [ ] `/system/ntp/client/print` shows `status: synchronized`.

**Bond**

- [ ] All four ports are listed under `active-ports`, and `lacp-partner-system-id` is not all zeros:

  ```
  /interface/bonding/monitor bond-agg once
  ```

- [ ] Each SFP+ port shows `status: link-ok` and `rate: 10Gbps`:

  ```
  /interface/ethernet/monitor sfp-sfpplus1,sfp-sfpplus2,sfp-sfpplus3,sfp-sfpplus4 once
  ```

- [ ] The CRS326 is the spanning tree root. `root-bridge` is `no` and `root-port` is `bond-agg`:

  ```
  /interface/bridge/monitor bridge once
  ```

- [ ] With a ping running from a Pi to its gateway, unplug one SFP+ cable. The ping carries on, or recovers within a few seconds. Plug it back in and check that all four ports are active again.

**Raspberry Pis**

- [ ] `ether1` to `ether8` show `powered-on`, with a sensible wattage:

  ```
  /interface/ethernet/poe/monitor ether1,ether2,ether3,ether4,ether5,ether6,ether7,ether8 once
  ```

- [ ] Each Pi links at 1 Gbps:

  ```
  /interface/ethernet/monitor ether1,ether2,ether3,ether4,ether5,ether6,ether7,ether8 once
  ```

- [ ] Each Pi can ping another Pi and the Kubernetes network's gateway.
- [ ] `kubectl get nodes` shows every node as `Ready`.

## Step 8: Back it up

```
/export file=poe-switch-config
/system/backup/save name=poe-switch password=<backup-password>
```

Copy both from **Files** to a private place. **Never commit either to this repository.** The export shows the management address, and the backup holds the user accounts.

## Restarting a Raspberry Pi remotely

This cuts the Pi's power, like pulling its plug, and can damage its storage. Use it for a Pi that no longer responds, and shut down a working one properly instead. For Pi 3, which is on `ether3`:

```
/interface/ethernet/poe/power-cycle ether3 duration=10s
```

## Using a spare port

`ether9` to `ether16` are off. To add a Kubernetes device on `ether9`:

```
/interface/bridge/port/add bridge=bridge interface=ether9 pvid=16 frame-types=admit-only-untagged-and-priority-tagged edge=yes bpdu-guard=yes comment="<device>"
/interface/ethernet/poe/set ether9 poe-out=auto-on
/interface/ethernet/enable ether9
```

- Leave `poe-out` at `off` if the device has its own power supply.
- **For a device in another VLAN,** change `pvid`, and add that VLAN here with `bond-agg` tagged. Add the VLAN to `bond-poe` on the CRS326 too, or the device cannot reach its gateway:

  ```
  /interface/bridge/vlan/add bridge=bridge vlan-ids=<vlan> tagged=bond-agg untagged=ether9
  ```

- Check the power budget before adding a high-power device. A single 802.3bt port can draw 90 W.

## Updating the switch

The Pis lose their network for a few minutes, and may lose power. Shut them down first if they must not restart suddenly.

1. Make a fresh backup, as in Step 8.
2. In **System → Packages**, choose **Check For Updates**, with the **long-term** channel, then install. This needs a firewall rule that lets the switch reach the internet. Otherwise, copy the ARM package into **Files** and restart, as in Step 2.
3. After the restart, run `/system/routerboard/upgrade` and restart once more.
4. Repeat the bond and Raspberry Pi checks in Step 7.

Do not update this switch and the CRS326 at the same time.

## Troubleshooting

| Symptom | Try |
| --- | --- |
| Locked out | Connect a laptop to `ether17` (`mgmt`) and use WinBox by MAC address, or use the serial console. As a last resort, use the reset button and restore the backup |
| The bond has no active ports | Check that the CRS326 side is an 802.3ad bond on `sfp-sfpplus1` to `sfp-sfpplus4`, not four separate bridge ports |
| Only some ports are active | Check that port's cable and link, and that it is not plugged into a port belonging to another bond |
| An SFP+ port has no link | `/interface/ethernet/monitor <port> once` shows whether the cable is detected. Try another cable, then a fixed speed at both ends: `/interface/ethernet/set <port> auto-negotiation=no speed=10G-baseCR` |
| Pis reach each other but not their gateway | VLAN 16 is missing somewhere on the way: `bond-agg`, `bond-poe`, or the CRS326's bonds to the firewalls |
| One Pi has no network | `/interface/bridge/port/print` and check PVID 16. If it says that BPDU guard disabled the port, unplug the switch or bridge that caused it. Then turn the bridge port off and on: `/interface/bridge/port/disable [find interface=<port>]`, then the same with `enable` |
| A Pi has no power | In the PoE monitor, `waiting-for-load` means that no PoE device is detected, so check the cable and splitter. `short-circuit` or `overload` points to a faulty splitter or cable |
| Slow traffic and a busy processor | Look for a missing `H` flag, as in Step 6, and for a second bridge |

## Sources

- CRS320: [product page](https://mikrotik.com/product/crs320_8p_8b_4s_rm), [manual](https://manual.mikrotik.com/hardware/crs320-8p-8b-4s-plus-rm) and [port names](https://netboxlabs.com/ndx/mikrotik/mikrotik-crs320-8p-8b-4s-plus-rm/), from a third party
- RouterOS: [switch chip features](https://manual.mikrotik.com/docs/bridging-and-switching/marvell-prestera-switch-chip-features), [bonding](https://manual.mikrotik.com/docs/high-availability-solutions/bonding), [bridging and switching](https://manual.mikrotik.com/docs/bridging-and-switching/) and [PoE out](https://manual.mikrotik.com/docs/hardware/poe-out)
- The port plan, management layout and test list are general practice, not taken from vendor documentation
