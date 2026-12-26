# WAN gateways and MikroTik switch runbook

_Last updated: December 26, 2026_

This runbook connects two internet services to both OPNsense firewalls through one small switch. It covers the cable modem, the Starlink kit and the switch. Everything done inside OPNsense, such as the WAN VLANs, gateways and failover, is in the [OPNsense configuration runbook](opnsense-configuration-runbook.md).

**This repository is public.** Keep management addresses, public addresses, serial numbers, passwords and switch exports out of this file. Text in `<angle brackets>` stands for a value to record privately.

**Status:** this is a plan, checked against vendor documentation where noted. None of it has been tried on this hardware yet.

**Open decision:** this version uses the MikroTik as a plain switch, with each firewall connecting to both services itself. If the MikroTik is to route to a virtual IP shared by the firewalls instead, Steps 3, 4 and 7 change. Settle that before starting Step 3.

## Progress

| Step | Status |
| --- | --- |
| 1. Parts and cabling plan | |
| 2. Prepare the switch | |
| 3. Secure the switch | |
| 4. Configure the WAN VLANs | |
| 5. Xfinity modem | |
| 6. Starlink bypass mode | |
| 7. Connect the firewalls and test | |
| 8. Back up the switch | |

## How it fits together

| Service | Equipment | Speed |
| --- | --- | --- |
| Xfinity | Arris SURFboard S34 | 1.2 Gbps down, 35 Mbps up |
| Starlink | Standard 4 dish with its Starlink router | Varies |

The switch is a MikroTik CRS305-1G-4S+IN running RouterOS. It does no routing. It puts each service in its own VLAN and passes both to a firewall over one cable:

```
S34 modem --------- sfp-sfpplus3 (untagged 901) --+
                                                  +-- sfp-sfpplus1 (tagged 901, 902) -- primary igc0
Starlink router --- sfp-sfpplus2 (untagged 902) --+
                                                  +-- sfp-sfpplus4 (tagged 901, 902) -- secondary igc0
                                                                                        (unplugged)
Management VLAN --- ether1 (separate from all of the above)
```

| VLAN tag | Carries |
| --- | --- |
| 901 | Xfinity |
| 902 | Starlink |

These two tags exist only between this switch and `igc0` on the firewalls. **They must not match any VLAN tag used inside the network.** If you change them, change them here and in OPNsense.

**The secondary's cable stays unplugged at the secondary's `igc0` while the primary is on.** Otherwise the two firewalls compete for the single public address that Xfinity gives a home connection.

### Keep the two switches separate

The internal network runs on a different switch, a MikroTik CRS326-24S+2Q+RM, which carries each firewall's `lagg0` bond. The internet services stay on the CRS305, so that all traffic between the internet and the internal network has to pass through a firewall. A VLAN mistake on one switch then cannot join the two sides.

- **Never connect any of the CRS305's SFP+ ports to the CRS326.**
- The only link from the CRS305 to the internal network is `ether1`, on an untagged port in the management VLAN. It is not part of the CRS305's bridge, so no internet traffic can cross it.
- Do not create VLANs 901 and 902 on the CRS326.

**Possible fallback, not set up or tested:** if the CRS305 fails, the gateways could go on isolated WAN VLANs on the CRS326 and reach the firewalls over `lagg0`. That relies on VLAN settings alone to keep the internet out, so treat it as temporary.

## Step 1: Parts and cabling plan

The switch already has four **WTTOGTEC WT-SFP+-T** copper (RJ45) modules fitted, one per SFP+ port. The published specifications list 1, 2.5, 5 and 10 Gbps on the cable side, which covers every link in this plan. They have not been tested in this switch yet.

| Switch port | Connects to | Module must support | Link speed |
| --- | --- | --- | --- |
| `sfp-sfpplus1` | Primary `igc0` | 2.5 Gbps | 2.5 Gbps |
| `sfp-sfpplus2` | Starlink router, either LAN port | 1 Gbps | 1 Gbps |
| `sfp-sfpplus3` | S34 modem, **2.5 Gbps** port | 2.5 Gbps | 2.5 Gbps |
| `sfp-sfpplus4` | Secondary `igc0`, unplugged at the firewall | 2.5 Gbps | 2.5 Gbps |
| `ether1` | Access (untagged) port in the management VLAN, on the internal network | No module, built-in port | 1 Gbps |

- **Heat:** 10 Gbps copper modules run hot. These are rated for 0 to 70 °C. One listing gives their power as under 1 W and another as under 2.5 W, so plan for the higher figure. MikroTik's advice for its own similar module is one in each block of four ports, and extra cooling when they sit side by side or the switch has no fan. **Four is well beyond that, so point a small fan at the switch from the start.** To reduce the heat:
  - Take the secondary's module out until a takeover. Its port has no link in normal use.
  - Replace the Starlink module with a 1 Gbps copper one, such as MikroTik S-RJ01. Starlink's link is only 1 Gbps.
- **Speed:** the module always talks to the switch at 10 Gbps, and picks the cable speed itself. The switch therefore shows 10 Gbps whatever the cable is doing, and changing the port's advertised speeds in RouterOS is unlikely to help.
- **Cables:** use Cat 5e or better.

### Modem speed

The S34 has one 2.5 Gbps port and one 1 Gbps port. **Use the 2.5 Gbps port.** The other would cap the 1.2 Gbps service at about 940 Mbps. The modem's module must support 2.5 Gbps for the same reason.

The firewall's 2.5 Gbps link has room for the full Xfinity service and Starlink together.

**Check:** you have four modules, five cables, a small fan, and a free port in the management VLAN.

### Check the modules

Run this on the switch once Step 2 is done. The model shows without a cable. For the link speed, connect each module to the equipment it will serve:

```
/interface/ethernet/monitor sfp-sfpplus1,sfp-sfpplus2,sfp-sfpplus3,sfp-sfpplus4 once
```

| Field | What to look for |
| --- | --- |
| `sfp-vendor-name`, `sfp-vendor-part-number` | The model. Expect WT-SFP+-T, although the module may report another maker's name |
| `sfp-temperature` | The module's temperature, in °C. The rated range is 0 to 70 °C, but the sensor may read higher than the case. The specifications do not say whether this model reports one |
| `status` | `link-ok` with a cable connected |
| `rate` | The speed the switch believes it has. **Expect 10 Gbps here, even on a 2.5 or 1 Gbps link** |

Because `rate` does not show the cable speed, confirm the real speed at the other end: `ifconfig igc0` on the firewall, and the speed test in Step 7 for the modem.

**If a module does not link,** turn off auto-negotiation on that port, which one CRS305 owner needed for a different copper module. Replace the module if that does not help:

```
/interface/ethernet/set sfp-sfpplus1 auto-negotiation=no speed=10G-baseCR
```

If RouterOS rejects that speed, press Tab after `speed=` to list the ones it accepts, and choose a 10 Gbps one.

**If a link works but is slow in one direction,** the switch may be sending faster than the cable side can carry. This is most likely on uploads to Starlink, where a 2.5 Gbps firewall link feeds a 1 Gbps one. CRS305 owners with other copper modules fixed it by letting the module pause the switch:

```
/interface/ethernet/set sfp-sfpplus2 rx-flow-control=on
```

Leave this off unless a speed test shows the problem.

## Step 2: Prepare the switch

Do this at a desk, with **only a laptop connected to `ether1`** and nothing connected to the SFP+ modules.

1. Install [WinBox](https://mikrotik.com/download) on the laptop, and download the current **long-term** RouterOS package for **ARM**. Version 7.24.8 was released in December 2026.
2. Power on the switch and open WinBox. In **Neighbors**, connect by the switch's MAC address, so that later address changes do not cut you off. Log in as `admin`, with the password on the device's sticker, or no password if there is none.
3. If the switch started in SwOS instead, its web page has a **Boot RouterOS** button in the **System** tab.
4. Drag the downloaded package into **Files**, then restart to install it:

   ```
   /system/reboot
   ```

5. Update the boot firmware to match, then restart again:

   ```
   /system/routerboard/upgrade
   /system/reboot
   ```

6. Remove the factory configuration, which joins all five ports into one network. **This erases everything on the switch:**

   ```
   /system/reset-configuration no-defaults=yes skip-backup=yes
   ```

7. Connect again by MAC address in WinBox.

**Check:** `/system/routerboard/print` shows the same version for `current-firmware` and `upgrade-firmware`, and `/interface/bridge/print` is empty.

## Step 3: Secure the switch

The switch sits directly on two internet connections, so only `ether1` gets an address, and nothing answers on the other ports.

1. Name the switch, and give `ether1` a static address in the management network:

   ```
   /system/identity/set name=<switch-name>
   /interface/ethernet/set ether1 comment="Management"
   /ip/address/add interface=ether1 address=<management-address>/<prefix>
   ```

   Do not add a gateway. Devices in the management VLAN can then reach the switch even when both firewalls are off, and the switch has no route to the internet.

2. Allow discovery and MAC access on `ether1` only. Keeping MAC access there gives you a way back in if the address is wrong:

   ```
   /interface/list/add name=MGMT
   /interface/list/member/add list=MGMT interface=ether1
   /ip/neighbor/discovery-settings/set discover-interface-list=MGMT
   /tool/mac-server/set allowed-interface-list=none
   /tool/mac-server/mac-winbox/set allowed-interface-list=MGMT
   /tool/mac-server/ping/set enabled=no
   /tool/bandwidth-server/set enabled=no
   ```

3. Turn off IPv6 on the switch itself. This does not affect IPv6 passing through it:

   ```
   /ipv6/settings/set disable-ipv6=yes
   ```

4. In **IP → Services**, turn off everything except `winbox` and `ssh`. For those two, set **Available From** to the management network.
5. In **System → Users**, add a personal user in the `full` group with a strong password. Log in as that user, then disable `admin`.

**Check:** from a device in the management VLAN, WinBox connects to the new address as your user, and `admin` can no longer log in.

## Step 4: Configure the WAN VLANs

Stay connected through `ether1`. It is not part of the bridge, so a mistake here cannot lock you out.

1. Create the bridge, with filtering off for now:

   ```
   /interface/bridge
   add name=bridge-wan protocol-mode=none frame-types=admit-only-vlan-tagged vlan-filtering=no
   ```

   `protocol-mode=none` stops the switch sending spanning tree messages to the internet providers. There is no loop to protect against, because each device has one cable.

2. Add the ports. The modem and Starlink ports accept only untagged traffic, and the firewall ports only tagged traffic:

   ```
   /interface/bridge/port
   add bridge=bridge-wan interface=sfp-sfpplus1 frame-types=admit-only-vlan-tagged comment="Primary igc0"
   add bridge=bridge-wan interface=sfp-sfpplus2 pvid=902 frame-types=admit-only-untagged-and-priority-tagged comment="Starlink"
   add bridge=bridge-wan interface=sfp-sfpplus3 pvid=901 frame-types=admit-only-untagged-and-priority-tagged comment="Xfinity modem"
   add bridge=bridge-wan interface=sfp-sfpplus4 frame-types=admit-only-vlan-tagged comment="Secondary igc0"
   ```

3. Define which ports belong to each VLAN:

   ```
   /interface/bridge/vlan
   add bridge=bridge-wan vlan-ids=901 tagged=sfp-sfpplus1,sfp-sfpplus4 untagged=sfp-sfpplus3
   add bridge=bridge-wan vlan-ids=902 tagged=sfp-sfpplus1,sfp-sfpplus4 untagged=sfp-sfpplus2
   ```

   **Do not add `bridge-wan` itself to either VLAN, or give it an address.** Leaving it out keeps the switch unreachable from the internet.

4. Turn on filtering. **Do this before connecting the modem or Starlink**, because until then all four ports share one network:

   ```
   /interface/bridge/set bridge-wan vlan-filtering=yes
   ```

**Check:**

- [ ] `/interface/bridge/vlan/print` shows 901 and 902 with the ports above, and no other VLAN with ports in it.
- [ ] `/interface/bridge/port/print` shows the `H` flag on all four ports. It means the switch chip forwards the traffic, not the much slower processor.
- [ ] `/ip/address/print` shows one address, on `ether1`.
- [ ] `ether1` is not listed in `/interface/bridge/port/print`, and no SFP+ port is cabled to the CRS326.

## Step 5: Xfinity modem

The S34 is only a modem, so it has no bridge or pass-through mode to set.

1. Connect the coaxial cable and power, and wait for the front light to stay solid. Blue means DOCSIS 3.1 and green means DOCSIS 3.0. Both are online.
2. If the modem is new to the account, activate it in the Xfinity app first.
3. With a laptop connected directly to the modem, open `http://192.168.100.1` and log in as `admin`. Arris documents the first password as `password` or the last eight digits of the serial number, depending on the firmware. Set a new one and store it privately.
4. Connect the modem's **2.5 Gbps** port to `sfp-sfpplus3`. Leave the 1 Gbps port empty.
5. **Restart the modem.** Cable modems commonly accept only the first device they see, which is now the laptop.

**Check:** `/interface/ethernet/monitor sfp-sfpplus3 once` shows `link-ok`. The speed test in Step 7 confirms the rate, because RouterOS may show 10 Gbps for a 2.5 Gbps link.

## Step 6: Starlink bypass mode

Bypass mode is Starlink's name for pass-through. It turns off the Starlink router's Wi-Fi and routing, and hands the connection to the firewall. **The Starlink router must stay plugged in**, because it powers the dish.

1. Set up the dish in the Starlink app as normal. Confirm that it is online and has finished any update.
2. Make sure you have another way online, because **the Starlink Wi-Fi disappears** in the next step.
3. While connected to the Starlink Wi-Fi, open the app and go to **Settings → Router → Bypass Mode**, and confirm. Menu names vary between app versions.

   Without the app, open `http://192.168.1.1` from a device connected to the Starlink router, choose **Enable Router Bypass Mode**, and confirm.
4. Connect either LAN port on the Starlink router to `sfp-sfpplus2`.
5. Restart the Starlink router by unplugging its power for a few seconds.

**Check:** the Starlink Wi-Fi is gone, and `/interface/ethernet/monitor sfp-sfpplus2 once` shows `link-ok`.

**To undo bypass mode,** factory reset the router: press the recessed button between its Ethernet ports with a paper clip for 2 to 3 seconds. The app has no switch to turn it off. After any factory reset, turn bypass mode on again.

**What to expect from Starlink:** home plans normally give a shared address in `100.64.0.0/10` instead of a public one. Outgoing traffic works, but port forwards and VPN connections from outside do not.

## Step 7: Connect the firewalls and test

1. Set up the WAN VLANs and gateways on the firewall, following the [OPNsense configuration runbook](opnsense-configuration-runbook.md).
2. Connect `sfp-sfpplus1` to the primary's `igc0`.
3. Run the second cable from `sfp-sfpplus4` to the secondary, label it, and leave it unplugged at the secondary's `igc0`.

   **While you are still building the secondary and the primary is not in service,** plug it into the secondary instead. Never have both plugged in with both firewalls on.
4. Restart the modem, wait for its light to stay solid, then check the addresses on the firewall.

**Check:**

- [ ] In the OPNsense shell, `ifconfig igc0` shows `2500Base-T`. Trust this over the switch, because RouterOS has been reported to show 10 Gbps for a copper module linked at 2.5 Gbps.
- [ ] The Xfinity interface has a public address, and the Starlink interface normally has one starting `100.`. An address starting `192.168.` on Starlink means bypass mode is not on.
- [ ] A speed test over Xfinity goes clearly above 940 Mbps down. A result stuck near 940 Mbps means a link is running at 1 Gbps: the modem's port, a module, or the test device itself.
- [ ] A speed test over Starlink gives normal upload as well as download speeds.
- [ ] Unplugging the modem moves traffic to Starlink, and plugging it back in returns it.
- [ ] After an hour of use, no link has dropped, and no module is running close to its limit. Use the command in [Check the modules](#check-the-modules).

## Step 8: Back up the switch

```
/export file=switch-config
/system/backup/save name=switch password=<backup-password>
```

Copy both from **Files** to a private place. **Never commit either to this repository.** The export shows the management address, and the backup holds the user accounts.

**Updates:** the switch has no internet access by design. To update it, repeat Step 2, items 4 and 5, with a package you downloaded elsewhere. Every restart interrupts both internet connections for a few minutes.

## If the primary firewall fails

Follow **If the primary fails** in the [OPNsense configuration runbook](opnsense-configuration-runbook.md). At this end, once the primary is fully off:

1. Plug the labelled cable from `sfp-sfpplus4` into the secondary's `igc0`.
2. Start the secondary.
3. If Xfinity gives no address, restart the modem. If Starlink gives none, restart its router.

Unplug the cable again before the primary returns.

**The switch is now a single point of failure for both services.** If it fails, connect the S34 straight to the active firewall's `igc0`, and temporarily assign WAN to `igc0` itself in OPNsense instead of the VLAN.

## Troubleshooting

| Symptom | Try |
| --- | --- |
| Xfinity gives no address | Restart the modem with only one firewall connected |
| Starlink gives a `192.168.` address | Check bypass mode, then restart the Starlink router |
| `igc0` links at 1 Gbps or not at all | Try another cable, then auto-negotiation as in [Check the modules](#check-the-modules), then another module |
| Xfinity is stuck near 940 Mbps | Check that the cable is in the modem's 2.5 Gbps port, then swap the modules on its path one at a time |
| One direction is much slower | Turn on `rx-flow-control`, as in [Check the modules](#check-the-modules) |
| A copper link drops after a while | Check the module's temperature with `/interface/ethernet/monitor sfp-sfpplus1 once`, and add airflow |
| Speeds are low and the switch's processor is busy | Check for the `H` flag on every port, as in Step 4 |
| Only one of the modem and dish status pages opens | Expected. Both use `192.168.100.1`, so the firewall can route to only one at a time |
| Locked out of the switch | Connect a laptop to `ether1` and use WinBox by MAC address. As a last resort, use the reset button and restore the backup |

## Sources

- S34: [data sheet](https://webcdn.cox.com/content/dam/cox/residential/support/internet/print_media/Arris_S34_DataSheet.pdf), [product page](https://www.surfboard.com/products/cable-modems/S34/), [installation](https://arris.my.salesforce-sites.com/consumers/kA5Qi0000003RjbKAE) and [web manager](https://arris.my.salesforce-sites.com/consumers/kA5Qi0000003RhmKAE)
- Xfinity: [one public address per home plan](https://forums.xfinity.com/conversations/your-home-network/connecting-two-routers-for-two-separate-networks-on-one-modem/687fb97d36c1e52cbdfd23c6)
- Modems remembering the previous device: [Netgear support](https://kb.netgear.com/000064992/Why-can-t-my-new-NETGEAR-router-get-Internet-access-when-connected-to-an-already-installed-modem). This is general advice, not specific to the S34
- Starlink, from third parties because Starlink's own support pages could not be read: [bypass mode](https://www.satelliteinternet.com/resources/starlink-router-bypass-mode/), [Standard V4 with a Router 3](https://kpp-public.s3.amazonaws.com/54-1586_StandardStarlinkConfig) and [Starlink with OPNsense](https://kb.protectli.com/?p=95807)
- WT-SFP+-T: [Wintop listing for this model](https://www.wintopshop.com/shop/a/114.html) and [WTTOGTEC listing](https://home.woot.com/offers/wttogtec-transceiver), which does not name the model number
- MikroTik: [CRS305 manual](https://manual.mikrotik.com/hardware/crs305-1g-4s-plus-in), [switch chip and VLAN filtering](https://manual.mikrotik.com/docs/bridging-and-switching/marvell-prestera-switch-chip-features), [S+RJ10 guidance](https://manual.mikrotik.com/docs/hardware/s-plus-rj10-general-guidance), [securing the device](https://manual.mikrotik.com/docs/getting-started/securing-your-router) and [RouterOS 7.24.8](https://forum.mikrotik.com/t/7-24-8-long-term-is-released/274979)
- MikroTik forum: [copper modules at lower speeds in a CRS305](https://forum.mikrotik.com/t/crs305-1g-4s-in-w-at-t-5gbps-horrible-upload-speed/157377) and [2.5 Gbps shown as 10 Gbps](https://forum.mikrotik.com/t/2-5gbps-on-spf-ports-broken/179972)
- The port layout, tag numbers, switch hardening beyond MikroTik's guide and takeover steps are general practice, not taken from vendor documentation
