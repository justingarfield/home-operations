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
| Xfinity | Arris SURFboard SB8200 | 1.2 Gbps down, 35 Mbps up |
| Starlink | Standard 4 dish with its Starlink router | Varies |

The switch is a MikroTik CRS305-1G-4S+IN running RouterOS. It does no routing. It puts each service in its own VLAN and passes both to a firewall over one cable:

```
SB8200 modem ------ sfp-sfpplus2 (untagged 901) --+
                                                  +-- sfp-sfpplus1 (tagged 901, 902) -- primary igc0
Starlink router --- sfp-sfpplus3 (untagged 902) --+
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

## Step 1: Parts and cabling plan

The four SFP+ ports are empty cages, so each copper cable needs a module.

| Switch port | Connects to | Module | Link speed |
| --- | --- | --- | --- |
| `sfp-sfpplus1` | Primary `igc0` | 10GBASE-T multi-speed module, such as MikroTik S+RJ10 | 2.5 Gbps |
| `sfp-sfpplus2` | SB8200, Ethernet port 1 | 1 Gbps copper module, such as MikroTik S-RJ01 | 1 Gbps |
| `sfp-sfpplus3` | Starlink router, either LAN port | 1 Gbps copper module, such as MikroTik S-RJ01 | 1 Gbps |
| `sfp-sfpplus4` | Secondary `igc0`, unplugged at the firewall | Same as `sfp-sfpplus1` | 2.5 Gbps |
| `ether1` | Access (untagged) port in the management VLAN on the main switch | None needed | 1 Gbps |

- **Heat:** the S+RJ10 can reach 90 °C. MikroTik advises against putting two side by side, and calls for extra cooling in a switch without a fan, like this one. The table keeps them at opposite ends. Leave space around the switch, and point a small fan at it if it runs hot. MikroTik's stricter advice is one S+RJ10 in each block of four ports, so watch the temperature with two fitted.
- **2.5 Gbps:** the S+RJ10 always picks the fastest speed both ends support, and cannot be forced to a chosen one. `igc0` tops out at 2.5 Gbps, so that is what it should settle on.
- **Cables:** use Cat 5e or better.

### What the SB8200 limits

Each of the modem's Ethernet ports is 1 Gbps, so **one cable carries about 940 Mbps of the 1.2 Gbps service.** Start with one cable. See [Getting more than 1 Gbps from Xfinity](#getting-more-than-1-gbps-from-xfinity) for the alternatives.

**Check:** you have two multi-speed modules, two 1 Gbps modules, five cables, and a free port in the management VLAN.

## Step 2: Prepare the switch

Do this at a desk, with **only a laptop connected to `ether1`** and no modules cabled.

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
   add bridge=bridge-wan interface=sfp-sfpplus2 pvid=901 frame-types=admit-only-untagged-and-priority-tagged comment="Xfinity modem"
   add bridge=bridge-wan interface=sfp-sfpplus3 pvid=902 frame-types=admit-only-untagged-and-priority-tagged comment="Starlink"
   add bridge=bridge-wan interface=sfp-sfpplus4 frame-types=admit-only-vlan-tagged comment="Secondary igc0"
   ```

3. Define which ports belong to each VLAN:

   ```
   /interface/bridge/vlan
   add bridge=bridge-wan vlan-ids=901 tagged=sfp-sfpplus1,sfp-sfpplus4 untagged=sfp-sfpplus2
   add bridge=bridge-wan vlan-ids=902 tagged=sfp-sfpplus1,sfp-sfpplus4 untagged=sfp-sfpplus3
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

## Step 5: Xfinity modem

The SB8200 is only a modem, so it has no bridge or pass-through mode to set.

1. Connect the coaxial cable and power, and wait for the **Online** light to stay solid.
2. If the modem is new to the account, activate it in the Xfinity app first.
3. With a laptop connected directly to Ethernet port 1, open `https://192.168.100.1` and accept the certificate warning. Log in as `admin`. Arris documents the first password as either `password` or the last eight digits of the serial number. Set a new one and store it privately.
4. In **Advanced**, check that link aggregation (**Enable LAG**) is off. Arris warns that performance drops if only one side uses it.
5. Connect Ethernet port 1 to `sfp-sfpplus2`. Leave Ethernet port 2 empty.
6. **Restart the modem.** Cable modems commonly accept only the first device they see, which is now the laptop.

**Check:** `/interface/ethernet/monitor sfp-sfpplus2 once` shows `link-ok`.

## Step 6: Starlink bypass mode

Bypass mode is Starlink's name for pass-through. It turns off the Starlink router's Wi-Fi and routing, and hands the connection to the firewall. **The Starlink router must stay plugged in**, because it powers the dish.

1. Set up the dish in the Starlink app as normal. Confirm that it is online and has finished any update.
2. Make sure you have another way online, because **the Starlink Wi-Fi disappears** in the next step.
3. While connected to the Starlink Wi-Fi, open the app and go to **Settings → Router → Bypass Mode**, and confirm. Menu names vary between app versions.

   Without the app, open `http://192.168.1.1` from a device connected to the Starlink router, choose **Enable Router Bypass Mode**, and confirm.
4. Connect either LAN port on the Starlink router to `sfp-sfpplus3`.
5. Restart the Starlink router by unplugging its power for a few seconds.

**Check:** the Starlink Wi-Fi is gone, and `/interface/ethernet/monitor sfp-sfpplus3 once` shows `link-ok`.

**To undo bypass mode,** factory reset the router: press the recessed button between its Ethernet ports with a paper clip for 2 to 3 seconds. The app has no switch to turn it off. After any factory reset, turn bypass mode on again.

**What to expect from Starlink:** home plans normally give a shared address in `100.64.0.0/10` instead of a public one. Outgoing traffic works, but port forwards and VPN connections from outside do not.

## Step 7: Connect the firewalls and test

1. Set up the WAN VLANs and gateways on the firewall, following the [OPNsense configuration runbook](opnsense-configuration-runbook.md).
2. Connect `sfp-sfpplus1` to the primary's `igc0`.
3. Run the second cable from `sfp-sfpplus4` to the secondary, label it, and leave it unplugged at the secondary's `igc0`.

   **While you are still building the secondary and the primary is not in service,** plug it into the secondary instead. Never have both plugged in with both firewalls on.
4. Restart the modem, wait for its **Online** light, then check the addresses on the firewall.

**Check:**

- [ ] In the OPNsense shell, `ifconfig igc0` shows `2500Base-T`. Trust this over the switch, because RouterOS has been reported to show 10 Gbps for a copper module linked at 2.5 Gbps.
- [ ] The Xfinity interface has a public address, and the Starlink interface normally has one starting `100.`. An address starting `192.168.` on Starlink means bypass mode is not on.
- [ ] A speed test over Xfinity reaches about 900 Mbps down.
- [ ] Unplugging the modem moves traffic to Starlink, and plugging it back in returns it.
- [ ] After an hour of use, neither S+RJ10 link has dropped.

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

**The switch is now a single point of failure for both services.** If it fails, connect the SB8200 straight to the active firewall's `igc0`, and temporarily assign WAN to `igc0` itself in OPNsense instead of the VLAN.

## Getting more than 1 Gbps from Xfinity

| Option | What you gain | What to know |
| --- | --- | --- |
| Keep one cable (starting point) | Nothing | Costs about 200 Mbps of the 1.2 Gbps service |
| Replace the SB8200 with a modem that has a 2.5 Gbps port | The full 1.2 Gbps, even for one download | Check that Xfinity approves the model. Its switch port then needs a multi-speed module, which adds heat |
| Link aggregation on the SB8200 | More total speed when several downloads run at once. One download still stops at about 940 Mbps | Uncertain on Xfinity, and uses another switch port |

**Link aggregation is not confirmed for this setup.** One Xfinity customer reported about 1.4 Gbps in total across two devices, but in the same discussion Comcast said it does not list this modem for the 1.2 Gbps tier. Arris does not say whether the modem uses LACP or a fixed bond, so the switch setting would need testing.

It also needs a fifth SFP+ port. The way to free one is a single firewall cable, moved from one firewall to the other during a takeover.

## Troubleshooting

| Symptom | Try |
| --- | --- |
| Xfinity gives no address | Restart the modem with only one firewall connected |
| Starlink gives a `192.168.` address | Check bypass mode, then restart the Starlink router |
| `igc0` links at 1 Gbps or not at all | Try another cable, then the module in another port, then another module |
| A copper link drops after a while | Check the module's temperature with `/interface/ethernet/monitor sfp-sfpplus1 once`, and add airflow |
| Speeds are low and the switch's processor is busy | Check for the `H` flag on every port, as in Step 4 |
| Only one of the modem and dish status pages opens | Expected. Both use `192.168.100.1`, so the firewall can route to only one at a time |
| Locked out of the switch | Connect a laptop to `ether1` and use WinBox by MAC address. As a last resort, use the reset button and restore the backup |

## Sources

- SB8200: [Ethernet ports](https://arris.my.salesforce-sites.com/consumers/kA5Qi0000003RsvKAE), [link aggregation](https://arris.secure.force.com/consumers/articles/General_FAQs/SB8200-Link-Aggregation-Setup) and [user guide](https://m.media-amazon.com/images/I/A1bNasnS7SL.pdf)
- Xfinity: [one public address per home plan](https://forums.xfinity.com/conversations/your-home-network/connecting-two-routers-for-two-separate-networks-on-one-modem/687fb97d36c1e52cbdfd23c6) and [SB8200 link aggregation discussion](https://forums.xfinity.com/conversations/your-home-network/sb8200-asus-rtax88u-12gbps-tier-945mbps/607947c2f024b802281d374f)
- Modems remembering the previous device: [Netgear support](https://kb.netgear.com/000064992/Why-can-t-my-new-NETGEAR-router-get-Internet-access-when-connected-to-an-already-installed-modem). This is general advice, not specific to the SB8200
- Starlink, from third parties because Starlink's own support pages could not be read: [bypass mode](https://www.satelliteinternet.com/resources/starlink-router-bypass-mode/), [Standard V4 with a Router 3](https://kpp-public.s3.amazonaws.com/54-1586_StandardStarlinkConfig) and [Starlink with OPNsense](https://kb.protectli.com/?p=95807)
- MikroTik: [CRS305 manual](https://manual.mikrotik.com/hardware/crs305-1g-4s-plus-in), [switch chip and VLAN filtering](https://manual.mikrotik.com/docs/bridging-and-switching/marvell-prestera-switch-chip-features), [S+RJ10 guidance](https://manual.mikrotik.com/docs/hardware/s-plus-rj10-general-guidance), [securing the device](https://manual.mikrotik.com/docs/getting-started/securing-your-router) and [RouterOS 7.24.8](https://forum.mikrotik.com/t/7-24-8-long-term-is-released/274979)
- MikroTik forum: [S+RJ10 speeds cannot be forced](https://forum.mikrotik.com/t/mikrotik-s-rj10-in-crs310-8g-2s-in-setting-other-data-rate/169611) and [2.5 Gbps shown as 10 Gbps](https://forum.mikrotik.com/t/2-5gbps-on-spf-ports-broken/179972)
- The port layout, tag numbers, switch hardening beyond MikroTik's guide and takeover steps are general practice, not taken from vendor documentation
