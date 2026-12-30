# WAN gateways and MikroTik router runbook

_Last updated: December 30, 2026_

This runbook connects two internet services to both OPNsense firewalls through a MikroTik router. It covers the cable modem, the Starlink kit and the MikroTik. Everything done inside OPNsense, such as its WAN addresses, CARP and firewall rules, is in the [OPNsense configuration runbook](opnsense-configuration-runbook.md).

**This repository is public.** Keep management addresses, public addresses, serial numbers, passwords and router exports out of this file. Text in `<angle brackets>` stands for a value to record privately.

**Status:** the RB5009 is installed and cabled, and Steps 1 to 5 were completed on it on December 30, 2026. Steps 6 to 9 are not confirmed yet, and neither is the link speed of its SFP+ module. The rest is checked against vendor documentation where noted. On the CRS305, only the Starlink module's speed was confirmed. The router configuration in Steps 3 to 5 was run on virtual routers with RouterOS 7.24.8 and 7.25.3, with simulated providers. Both providers worked at the same time, an outage on one did not affect the other, and the firewall rules and a published port worked. That test says nothing about speed, modules, CARP or the real providers.

**Device:** a MikroTik RB5009UG+S+IN. The CRS305-1G-4S+IN used before it is now offline and kept as the spare. The configuration is the same for both. Only the port names in Step 3 and the [Starlink port's speed](#copper-modules) differ.

## Progress

| Step | Status |
| --- | --- |
| 1. Plan the devices and cabling | Done. RB5009 installed and cabled |
| 2. Prepare the MikroTik | Done on the RB5009 |
| 3. Secure it | Done on the RB5009 |
| 4. Connect the firewall side | Done on the RB5009 |
| 5. Firewall and internet connections | Done on the RB5009 |
| 6. Xfinity modem | |
| 7. Starlink bypass mode | |
| 8. Connect and test | |
| 9. Back it up | |

## How it fits together

| Service | Equipment | Speed | Role |
| --- | --- | --- | --- |
| Xfinity | Arris SURFboard S34 | 1.2 Gbps down, 35 Mbps up | In use at the same time as Starlink |
| Starlink | Standard 4 dish with its Starlink router | 100 Mbps down, 35 Mbps up | In use at the same time as Xfinity |

Two things shape this design:

- **Both providers are in use at once.** OPNsense decides which traffic uses which provider, because that is where the rules for each internal network are.
- **Both firewalls run at the same time during changes,** and hand over to each other with CARP. CARP needs a fixed address that both firewalls can share, but each provider gives out only one changing address.

So the MikroTik holds both provider addresses and gives the firewalls a separate link for each provider. The two links share each firewall's one cable as VLANs:

```
S34 modem -------- wan-xfinity  --+             +-- fw-primary   -- primary igc0
                                  +-- RB5009 ---+
Starlink router -- wan-starlink --+             +-- fw-secondary -- secondary igc0
                                        |
Management VLAN ------- mgmt -----------+
```

### Links between the MikroTik and the firewalls

| | Xfinity link | Starlink link |
| --- | --- | --- |
| VLAN tag on `igc0` | 901 | 902 |
| Interface in OPNsense | WAN | WAN2 |
| Network (example) | `172.31.255.0/29` | `172.31.255.8/29` |
| MikroTik, the gateway | `172.31.255.1` | `172.31.255.9` |
| Primary | `172.31.255.2` | `172.31.255.10` |
| Secondary | `172.31.255.3` | `172.31.255.11` |
| CARP address, held by the active firewall | `172.31.255.4` | `172.31.255.12` |

Every address is set by hand, and nothing on these cables is untagged. **The networks and tags are examples: they must not overlap any internal network or VLAN tag.** If you change them, change them here and in OPNsense, and record the real ones privately. **Keep them out of `192.168.100.0/24` and `192.168.101.0/24` too,** and do not use those two inside the network. The modem and dish management pages need them.

**Who does what**

| Job | Done by |
| --- | --- |
| Choosing a provider for each kind of traffic | OPNsense |
| Noticing an outage and moving traffic to the other provider | OPNsense |
| Sending each link out through its own provider, **and never the other** | MikroTik |
| Provider addresses, and all address translation (NAT) | MikroTik |
| Sending replies back to the active firewall, over the link they belong to | MikroTik |

- **The MikroTik deliberately does not reroute.** If Xfinity fails, everything on the Xfinity link stops. That is how OPNsense notices the outage.
- **OPNsense must test each provider with an address on the internet,** not the MikroTik's, which keeps answering during an outage. It uses `208.67.222.222` for Xfinity and `208.67.220.220` for Starlink. Do not use either as a DNS server.
- **Both firewall cables stay plugged in.** A takeover needs no work on the MikroTik, no cable moves and no modem restart, because the providers only ever see the MikroTik.
- **Traffic is translated once, on the MikroTik.** OPNsense passes internal addresses through unchanged, and the MikroTik translates them to the provider's address.
- **The MikroTik sends every private address back to the firewalls,** through the link's CARP address. A new VLAN therefore needs no change here.
- **IPv6 is off** in this version, on both the MikroTik and the firewalls' WAN links.

### Keep it separate from the internal switch

The internal network runs on a MikroTik CRS326-24S+2Q+RM, which carries each firewall's `lagg0` bond. All traffic between the internet and the internal network must pass through a firewall.

- **Never connect a WAN or firewall port of this MikroTik to the CRS326.**
- The only link to the internal network is `mgmt`, on an untagged port in the management VLAN. The MikroTik now routes, so **the firewall rules in Step 5 are what stop traffic crossing between `mgmt` and the internet.** Test that in Step 8.

## Step 1: Plan the devices and cabling

| | RB5009UG+S+IN | CRS305-1G-4S+IN |
| --- | --- | --- |
| Role | **Main router, installed** | Spare, offline |
| Built as | A router | A switch that can route slowly |
| MikroTik's routing test, 25 filter rules, large packets | 9,366 Mbps | 787 Mbps |
| Same test, medium (512-byte) packets | 3,096 Mbps | 270 Mbps |
| Fit for 1.2 Gbps Xfinity | Yes, with plenty to spare | **No.** Expect well under 1 Gbps. One forum user estimates about 800 Mbps at full load |

The spare keeps the house online if the RB5009 fails, but not at full speed.

These tests do not include address translation, so real speeds will be lower on both.

### Port layout

The RB5009 has been cabled this way since December 30, 2026.

| Name used below | Connects to | RB5009 port | Spare CRS305 port |
| --- | --- | --- | --- |
| `wan-xfinity` | S34 modem, **2.5 Gbps** port | `ether1` (2.5 Gbps) | `sfp-sfpplus1` |
| `wan-starlink` | Starlink router, either Ethernet port | `ether2` (1 Gbps) | `sfp-sfpplus2` |
| `fw-primary` | Primary `igc0` | `sfp-sfpplus1`, with a copper module | `sfp-sfpplus3` |
| `fw-secondary` | Secondary `igc0` | `ether3` (1 Gbps) | `sfp-sfpplus4` |
| `mgmt` | Access (untagged) port in the management VLAN, on the internal network | `ether8` (1 Gbps) | `ether1` |

- **SFP+ 1 has a different job on each device:** the primary firewall on the RB5009, and the modem on the CRS305. Check the port when you swap them.
- On the RB5009, both providers share about 940 Mbps while the secondary is active. That only applies during changes or a failure.
- Use Cat 5e or better.
- Put the MikroTik, modem and Starlink router on the UPS with the firewalls.

### Copper modules

The four **WTTOGTEC WT-SFP+-T** modules already owned are listed for 1, 2.5, 5 and 10 Gbps on the cable side. They stay with the spare CRS305, which uses all four. The RB5009 has an **FS SFP-10G-T** (10GBASE-T, 30 m) in its SFP+ port, for the primary.

- **In the CRS305, the Starlink port works only at a fixed `1G-baseX`,** with auto-negotiation off. Seen on December 28, 2026. The other three ports, and the RB5009, are not confirmed.
- **Check the FS module's speed before relying on it.** FS lists the SFP-10G-T for 10 Gbps only, and the firewall's `igc0` runs at 2.5 Gbps at most. If `igc0` shows no link in Step 8:
  - **For now,** move the primary's cable to `ether4`, at 1 Gbps, and add that port beside the other two:

    ```
    /interface/ethernet/set [find default-name=ether4] name=fw-primary-1g
    /interface/bridge/port/add bridge=bridge-fw interface=fw-primary-1g frame-types=admit-only-vlan-tagged
    /interface/bridge/vlan/set [find bridge=bridge-fw dynamic=no] tagged=bridge-fw,fw-primary,fw-primary-1g,fw-secondary
    ```

  - **For the full speed,** use a module listed for 2.5 Gbps: MikroTik's S+RJ10, which MikroTik lists as compatible with the RB5009, or FS's multi-speed SFP-10GM-T.
- **The speed that the MikroTik shows may not be the cable's.** Check the real speed at the other end.
- **Heat:** these modules are rated for 0 to 70 °C and run hot. MikroTik's advice for its own similar module is one in each block of four ports, and extra cooling in a device with no fan. One in the RB5009 fits that advice. **If the CRS305 is put into use, it runs all four, so point a small fan at it.**

To see each module's model, temperature and link:

```
/interface/ethernet/monitor [find where default-name~"sfp"] once
```

**If you use the CRS305, set its Starlink port like this.** The RB5009 does not need it, because its Starlink port is built in:

```
/interface/ethernet/set wan-starlink auto-negotiation=no speed=1G-baseX
```

What the other settings did on that port:

| Setting | Result |
| --- | --- |
| Auto-negotiation | No link |
| `10G-baseT`, `10G-baseCR` or `10G-baseSR-LR`, fixed | No link |
| `1G-baseT-full`, fixed | Link, but nothing received |
| `1G-baseX`, fixed | Works |

**A link does not prove that data passes.** Check that the port's **Rx** counter goes up as well as **Tx**.

**If another module does not work,** try fixed speeds on its port, one at a time. The modem and the primary firewall need more than 1 Gbps, so try `2.5G-baseX` there before `1G-baseX`, which would limit them to 1 Gbps. If RouterOS rejects a speed, press Tab after `speed=` to list the ones it accepts.

**If one direction is much slower,** the MikroTik may be sending faster than the cable side can carry. Let the module pause it:

```
/interface/ethernet/set <port> rx-flow-control=on
```

## Step 2: Prepare the MikroTik

Do this at a desk, with **only a laptop connected**, to the port that will become `mgmt`. **Do not connect the modem, Starlink or the firewalls until Step 5 is finished.** Until then the device has no firewall.

1. Install [WinBox](https://mikrotik.com/download) on the laptop, and download the RouterOS package. **It differs by device: ARM64 for the RB5009, ARM for the CRS305.** The current **long-term** version is 7.24.8. The RB5009 already runs 7.25.3 from the **stable** channel, so keep it on that or newer.
2. Power on the MikroTik and open WinBox. In **Neighbors**, connect by MAC address, so that later address changes do not cut you off. Log in as `admin`, with the password on the device's sticker, or no password if there is none.
3. If a CRS305 started in SwOS instead, its web page has a **Boot RouterOS** button in the **System** tab.
4. List the installed packages:

   ```
   /system/package/print
   ```

   **If it shows any besides `routeros`, download each of those too,** in the same version and for the same device. They are in the **Extra packages** download. The RB5009 has `container`, so it needs both of these:

   ```
   routeros-<version>-arm64.npk
   container-<version>-arm64.npk
   ```

5. Drag all the packages into the top level of **Files**, not into a folder, then restart to install them:

   ```
   /system/reboot
   ```

6. Run `/system/package/print` again. Every package must show the new version. **If the old version is still there,** a package was missing or did not match. The log gives the reason:

   ```
   /log/print where message~"install"
   ```

7. Update the boot firmware to match, then restart again. This does not install RouterOS, so do it only after the new version shows:

   ```
   /system/routerboard/upgrade
   /system/reboot
   ```

8. Remove the factory configuration. **This erases everything on the device:**

   ```
   /system/reset-configuration no-defaults=yes skip-backup=yes
   ```

9. Connect again by MAC address in WinBox.

**Check:** `/system/routerboard/print` shows the same version for `current-firmware` and `upgrade-firmware`, and `/interface/bridge/print` is empty.

## Step 3: Secure it

1. Name the ports. **Use the block for your device only.**

   RB5009:

   ```
   /interface/ethernet
   set [find default-name=ether1] name=wan-xfinity
   set [find default-name=ether2] name=wan-starlink
   set [find default-name=sfp-sfpplus1] name=fw-primary
   set [find default-name=ether3] name=fw-secondary
   set [find default-name=ether8] name=mgmt
   ```

   Spare CRS305:

   ```
   /interface/ethernet
   set [find default-name=sfp-sfpplus1] name=wan-xfinity
   set [find default-name=sfp-sfpplus2] name=wan-starlink
   set [find default-name=sfp-sfpplus3] name=fw-primary
   set [find default-name=sfp-sfpplus4] name=fw-secondary
   set [find default-name=ether1] name=mgmt
   ```

2. Group the ports. The firewall rules use these groups:

   ```
   /interface/list
   add name=WAN
   add name=MGMT
   /interface/list/member
   add list=WAN interface=wan-xfinity
   add list=WAN interface=wan-starlink
   add list=MGMT interface=mgmt
   ```

3. Name the router and give `mgmt` a static address in the management network. Do not add a gateway there:

   ```
   /system/identity/set name=<router-name>
   /ip/address/add interface=mgmt address=<management-address>/<prefix>
   ```

   The RB5009 and the spare CRS305 each need their own address. The real ones are in the private repository, on the [Layer 3 page](https://github.com/justingarfield/home-operations-private/blob/main/docs/layer-3-network-plan.md).

4. Allow discovery and MAC access on `mgmt` only. MAC access there is your way back in if the address is wrong:

   ```
   /ip/neighbor/discovery-settings/set discover-interface-list=MGMT
   /tool/mac-server/set allowed-interface-list=none
   /tool/mac-server/mac-winbox/set allowed-interface-list=MGMT
   /tool/mac-server/ping/set enabled=no
   /tool/bandwidth-server/set enabled=no
   ```

5. Turn off IPv6, and stop the router answering DNS for others:

   ```
   /ipv6/settings/set disable-ipv6=yes
   /ip/dns/set allow-remote-requests=no servers=9.9.9.9
   ```

6. In **IP → Services**, turn off everything except `winbox` and `ssh`. For those two, set **Available From** to the management network.
7. In **System → Users**, add a personal user in the `full` group with a strong password. Log in as that user, then disable `admin`.

**Check:** from a device in the management VLAN, WinBox connects to the new address as your user, and `admin` can no longer log in.

## Step 4: Connect the firewall side

Join the two firewall ports, so that CARP messages pass between the firewalls, and create the two links on top:

```
/interface/bridge
add name=bridge-fw protocol-mode=none igmp-snooping=no frame-types=admit-only-vlan-tagged vlan-filtering=no
/interface/bridge/port
add bridge=bridge-fw interface=fw-primary frame-types=admit-only-vlan-tagged
add bridge=bridge-fw interface=fw-secondary frame-types=admit-only-vlan-tagged
/interface/bridge/vlan
add bridge=bridge-fw vlan-ids=901,902 tagged=bridge-fw,fw-primary,fw-secondary
/interface/vlan
add interface=bridge-fw name=link-xfinity vlan-id=901
add interface=bridge-fw name=link-starlink vlan-id=902
/ip/address
add interface=link-xfinity address=172.31.255.1/29 comment="Xfinity gateway for the firewalls"
add interface=link-starlink address=172.31.255.9/29 comment="Starlink gateway for the firewalls"
/interface/list
add name=LINKS
/interface/list/member
add list=LINKS interface=link-xfinity
add list=LINKS interface=link-starlink
/interface/bridge
set bridge-fw vlan-filtering=yes
```

- **Leave IGMP snooping off.** CARP uses multicast, and snooping can stop it reaching the other firewall. Both firewalls would then claim the shared addresses.
- **Do not limit MAC addresses on these ports.** Each shared address has its own MAC address, which moves between them in a takeover.
- **Do not set up VRRP on these links.** It uses the same kind of MAC address as CARP.

**Check:** `/interface/bridge/port/print` lists only `fw-primary` and `fw-secondary`. The WAN and `mgmt` ports must not be in any bridge.

## Step 5: Firewall and internet connections

Add the firewall rules first, so that the router is protected before it reaches the internet.

### Rules that protect the router and the networks

Order matters. Paste each block whole.

```
/ip/firewall/address-list
add list=private address=10.0.0.0/8
add list=private address=172.16.0.0/12
add list=private address=192.168.0.0/16
add list=private address=169.254.0.0/16
add list=internal address=10.0.0.0/8
add list=internal address=172.16.0.0/12
add list=internal address=192.168.0.0/16

/ip/firewall/filter
add chain=input action=accept connection-state=established,related,untracked comment="Router: replies"
add chain=input action=drop connection-state=invalid comment="Router: invalid"
add chain=input action=accept in-interface-list=MGMT protocol=tcp dst-port=22,8291 comment="Router: SSH and WinBox from management"
add chain=input action=accept in-interface-list=MGMT protocol=icmp comment="Router: ping from management"
add chain=input action=accept in-interface-list=LINKS protocol=icmp comment="Router: ping from the firewalls"
add chain=input action=drop comment="Router: block everything else"
```

```
/ip/firewall/filter
add chain=forward action=fasttrack-connection connection-state=established,related comment="Forward: fast path"
add chain=forward action=accept connection-state=established,related,untracked comment="Forward: replies"
add chain=forward action=drop connection-state=invalid comment="Forward: invalid"
add chain=forward action=accept in-interface-list=LINKS out-interface-list=WAN dst-address=192.168.100.1 comment="Forward: modem and dish status pages"
add chain=forward action=drop out-interface-list=WAN dst-address-list=private comment="Forward: private addresses stay inside"
add chain=forward action=accept in-interface=link-xfinity out-interface=wan-xfinity src-address-list=internal comment="Forward: Xfinity link to Xfinity"
add chain=forward action=accept in-interface=link-starlink out-interface=wan-starlink src-address-list=internal comment="Forward: Starlink link to Starlink"
add chain=forward action=accept in-interface=wan-xfinity out-interface=link-xfinity connection-nat-state=dstnat comment="Forward: published ports"
add chain=forward action=drop comment="Forward: block everything else"
```

The last rule also blocks anything between `mgmt` and the other ports, and between the two links. The `internal` list covers your VLANs, which arrive with their own addresses, and the firewalls' link addresses. Each firewall can therefore test the providers and update itself while it is the backup.

### Address translation

```
/ip/firewall/nat
add chain=srcnat action=masquerade out-interface-list=WAN comment="Translate to the provider address"
add chain=dstnat in-interface=link-xfinity dst-address=192.168.101.1 action=dst-nat to-addresses=192.168.100.1 comment="Modem page: stand-in address"
```

### One provider for each link

1. Give each provider its own routing table, and tie both sides of that provider to it. The link rules stop traffic falling back to the other provider. The provider rules send replies back over the link they belong to:

   ```
   /routing/table
   add name=to-xfinity fib
   add name=to-starlink fib
   /routing/rule
   add interface=link-xfinity action=lookup-only-in-table table=to-xfinity comment="Xfinity link uses Xfinity only"
   add interface=link-starlink action=lookup-only-in-table table=to-starlink comment="Starlink link uses Starlink only"
   add interface=wan-xfinity action=lookup-only-in-table table=to-xfinity comment="Xfinity replies use the Xfinity link"
   add interface=wan-starlink action=lookup-only-in-table table=to-starlink comment="Starlink replies use the Starlink link"
   ```

2. Send internal addresses back to the active firewall, through each link's CARP address. The first line of each block reaches the firewalls' own addresses directly:

   ```
   /ip/route
   add comment=xfinity-link dst-address=172.31.255.0/29 gateway=link-xfinity routing-table=to-xfinity
   add comment=internal-xfinity dst-address=10.0.0.0/8 gateway=172.31.255.4 routing-table=to-xfinity
   add comment=internal-xfinity dst-address=172.16.0.0/12 gateway=172.31.255.4 routing-table=to-xfinity
   add comment=internal-xfinity dst-address=192.168.0.0/16 gateway=172.31.255.4 routing-table=to-xfinity
   ```

   ```
   /ip/route
   add comment=starlink-link dst-address=172.31.255.8/29 gateway=link-starlink routing-table=to-starlink
   add comment=internal-starlink dst-address=10.0.0.0/8 gateway=172.31.255.12 routing-table=to-starlink
   add comment=internal-starlink dst-address=172.16.0.0/12 gateway=172.31.255.12 routing-table=to-starlink
   add comment=internal-starlink dst-address=192.168.0.0/16 gateway=172.31.255.12 routing-table=to-starlink
   ```

   The router's own answers, such as to a ping or traceroute from a VLAN, use the main table, so it needs the routes too:

   ```
   /ip/route
   add comment=internal-main dst-address=10.0.0.0/8 gateway=172.31.255.4
   add comment=internal-main dst-address=172.16.0.0/12 gateway=172.31.255.4
   add comment=internal-main dst-address=192.168.0.0/16 gateway=172.31.255.4
   ```

3. Get an address from each provider. This puts each provider's route in its own table. The router's own traffic, such as updates, uses the main table and prefers Xfinity:

   ```
   /ip/dhcp-client
   add interface=wan-xfinity add-default-route=special-classless default-route-tables=to-xfinity,main default-route-distance=1 use-peer-dns=no use-peer-ntp=no
   add interface=wan-starlink add-default-route=special-classless default-route-tables=to-starlink,main default-route-distance=2 use-peer-dns=no use-peer-ntp=no
   ```

4. Make the modem's and dish's management pages reachable, each through its own link:

   ```
   /ip/route
   add comment=modem-status dst-address=192.168.100.1/32 gateway=wan-xfinity routing-table=to-xfinity
   add comment=dish-status dst-address=192.168.100.1/32 gateway=wan-starlink routing-table=to-starlink
   ```

   Both devices use `192.168.100.1`, so the modem gets a stand-in address. See [Management pages](#management-pages).

5. Set the clock, so that log times are right:

   ```
   /system/clock/set time-zone-name=<time-zone>
   /system/ntp/client/servers/add address=time.cloudflare.com
   /system/ntp/client/set enabled=yes
   ```

**Check before connecting anything:** `/ip/firewall/filter/print` shows the 15 rules above, with a plain `drop` rule at the end of both the `input` and `forward` chains.

## Step 6: Xfinity modem

The S34 is only a modem, so it has no bridge or pass-through mode to set. It has one 2.5 Gbps port and one 1 Gbps port. **Use the 2.5 Gbps port.** The other would cap the 1.2 Gbps service at about 940 Mbps.

1. Connect the coaxial cable and power, and wait for the front light to stay solid. Blue means DOCSIS 3.1 and green means DOCSIS 3.0. Both are online.
2. If the modem is new to the account, activate it in the Xfinity app first.
3. With a laptop connected directly to the modem, open `http://192.168.100.1` and log in as `admin`. Arris documents the first password as `password` or the last eight digits of the serial number, depending on the firmware. Set a new one and store it privately.
4. Connect the modem's **2.5 Gbps** port to the `wan-xfinity` port. Leave the 1 Gbps port empty.
5. **Restart the modem.** Cable modems commonly accept only the first device they see, which is now the laptop.

**Check:** `/ip/dhcp-client/print` shows `wan-xfinity` as `bound` with a public address, and `/ip/route/print where routing-table=to-xfinity` shows a default route (`0.0.0.0/0`).

## Step 7: Starlink bypass mode

Bypass mode is Starlink's name for pass-through. It turns off the Starlink router's Wi-Fi and routing, and hands the connection to the MikroTik.

This is written for the full-size Standard 4 dish with its companion Wi-Fi router, the **Router 3**. The dish's cable plugs straight into that router, and its two Ethernet ports are under a rubber cover on the back. **The router must stay plugged in,** because it powers the dish.

If the dish's cable goes to a separate power supply instead, see [the note on the Router Mini](#if-the-kit-has-a-router-mini).

1. Set up the dish in the Starlink app as normal. Confirm that it is online and has finished any update.
2. Make sure you have another way online, because **the Starlink Wi-Fi disappears** in the next step.
3. While connected to the Starlink Wi-Fi, open the app and go to **Settings → Router → Bypass Mode**, and confirm. Menu names vary between app versions.

   Without the app, open `http://192.168.1.1` from a device connected to the Starlink router, choose **Enable Router Bypass Mode**, and confirm.
4. Connect either Ethernet port on the Starlink router to the `wan-starlink` port.
5. Restart the Starlink router by unplugging its power for 30 seconds.

**Check:** the Starlink Wi-Fi is gone, and `/ip/dhcp-client/print` shows `wan-starlink` as `bound`, normally with an address starting `100.`. An address starting `192.168.` means bypass mode is not on, or the dish is not online yet. `/ip/route/print where routing-table=to-starlink` shows a default route.

**To undo bypass mode,** factory reset the router: press the recessed button between its Ethernet ports with a paper clip for 2 to 3 seconds. The app has no switch to turn it off. After any factory reset, turn bypass mode on again.

**What to expect from Starlink:** home plans normally give a shared address in `100.64.0.0/10` instead of a public one. Outgoing traffic works, but port forwards and VPN connections from outside do not.

### If the kit has a Router Mini

Starlink's current setup guide for the Standard 4 shows a smaller router and a separate power supply that feeds both it and the dish. With that kit, three things differ:

- Bypass mode is under **Network → Networks → Bypass Mode** in the app.
- Connect the MikroTik to the Ethernet port on the router that the power supply is not using. **Never connect it to the power supply,** whose ports carry power.
- Keep both the router and the power supply plugged in.

## Step 8: Connect and test

1. Set up WAN, WAN2, CARP and the gateway rules, and turn outbound NAT off, on the firewalls, following the [OPNsense configuration runbook](opnsense-configuration-runbook.md).
2. Connect both firewalls' `igc0` ports, and `mgmt`, as in the [port layout](#port-layout).

**The link**

- [ ] `ifconfig igc0` in the OPNsense shell shows `2500Base-T`, or `1000baseT` for the secondary on an RB5009.
- [ ] With both firewalls on, both shared addresses, `.4` and `.12`, are MASTER on the same firewall and BACKUP on the other. If both say MASTER, CARP is not passing between them. Recheck Step 4.
- [ ] Each firewall can check for updates, including the one that is the backup.

**Speed**

- [ ] A speed test over Xfinity goes clearly above 940 Mbps through the primary.
- [ ] A speed test over Starlink reaches about 100 Mbps down and 35 Mbps up.
- [ ] `/system/resource/print` during the test shows how busy the processor is.

**Failover between firewalls**

- [ ] Start a long download and a continuous ping, then make the other firewall take over. The ping recovers in a few seconds, with no change on the MikroTik.

**Both providers at once**

- [ ] A device that OPNsense sends to Xfinity and one that it sends to Starlink show different public addresses on an address-checking website.
- [ ] Unplug the modem's **coaxial** cable, not its network cable. This is the harder case, because the link to the MikroTik stays up. OPNsense marks the Xfinity gateway as down and moves its traffic to Starlink. Traffic already on Starlink is not interrupted.
- [ ] Reconnect it. OPNsense marks Xfinity as up, and its traffic returns.
- [ ] Repeat with Starlink, by unplugging the Starlink router's power.

**Management pages**

- [ ] From the management VLAN, both addresses in [Management pages](#management-pages) open.
- [ ] On your own Wi-Fi, the Starlink app shows the dish as connected.
- [ ] From a VLAN that should not have access, neither address opens.

**Security**

- [ ] From a device on an internal VLAN other than management, WinBox and SSH to the MikroTik fail, on its management address, `172.31.255.1` and `172.31.255.9`.
- [ ] From a phone on mobile data, a scan of the Xfinity address shows no open ports.
- [ ] From a device in the management VLAN with the MikroTik set as its gateway, the internet is **not** reachable.

## Step 9: Back it up

```
/export file=router-config
/system/backup/save name=router password=<backup-password>
```

Copy both from **Files** to a private place. **Never commit either to this repository.** The export shows the management address, and the backup holds the user accounts.

## Management pages

The modem and the dish both use `192.168.100.1`, and that cannot be changed on either device. The dish keeps it in bypass mode. The Starlink app looks for the dish at that address, so the dish keeps it, and the MikroTik gives the modem a stand-in:

| Device | Open | Must leave OPNsense by |
| --- | --- | --- |
| Starlink dish, and the Starlink app | `http://192.168.100.1` | WAN2 (Starlink) |
| S34 modem | `http://192.168.101.1` | WAN (Xfinity) |

- **OPNsense needs a static route and a firewall rule for each,** so that each page uses the right link. The modem should open only from the management VLAN. The dish must also be reachable from the VLAN your phone is on. See **Reach the modem and Starlink pages** in Step 9 of the [OPNsense configuration runbook](opnsense-configuration-runbook.md).
- **The app needs more than the web page's port.** Owners report that it uses TCP 9200 and 9201 as well as 80. Starlink's own documentation could not be read to confirm this.
- **The CARP addresses do not need to be in either network.** The devices only see the MikroTik's own provider address, and it does the routing.

**If the modem's page does not open at `192.168.101.1`,** it may be redirecting to its real address, or refusing the stand-in name. Connect a laptop directly to the modem instead. The stand-in has only been tested in the virtual router.

## Publishing a game server

Forward the port here, straight to the server's internal address. In OPNsense, add only a rule on WAN that allows that address and port. **Do not add a port forward there.** Use the ports that the game's documentation lists, and only those:

```
/ip/firewall/nat
add chain=dstnat in-interface=wan-xfinity protocol=udp dst-port=<game-ports> action=dst-nat to-addresses=<server-address> comment="Game: <name>" disabled=yes
```

Add a second rule with `protocol=tcp` if the game needs it. Several ports can go in one rule, such as `27015,27020-27025`.

- **Turn it on only while hosting,** with the first command, and off again with the other two. The last one disconnects anyone still playing, because turning the rule off only stops new connections:

  ```
  /ip/firewall/nat/enable [find comment="Game: <name>"]
  /ip/firewall/nat/disable [find comment="Game: <name>"]
  /ip/firewall/connection/remove [find reply-src-address=<server-address>]
  ```

- **Players can connect over Xfinity only.** During an Xfinity outage the server cannot be reached from outside, because Starlink's shared address does not accept incoming connections.
- **Inside your network, connect to the server's internal address.** The public address only works from outside.
- **Put game servers in their own VLAN,** which OPNsense blocks from reaching the others. A published server is the most likely way in.
- **Do not turn on UPnP or NAT-PMP** on the MikroTik. Either would let devices open ports by themselves.
- The Xfinity address can change. Use a dynamic DNS name for players instead of the number.

**Check:** a player outside your network can join, and cannot any more once the rule is off.

## Many connections at once

Some applications open thousands of connections. The router keeps a record of each one, up to a limit that RouterOS sets from the device's memory. To compare the two during normal busy use:

```
/ip/firewall/connection/tracking/print
```

**Check:** `total-entries` stays well below `max-entries`. If it gets close, new connections start to fail for everyone. OPNsense has its own limit, shown in its state table.

A virtual router with 384 MB of memory allowed 198,656 connections. The RB5009 has 1 GB and the CRS305 512 MB, so memory should not be the limit on either. On the spare CRS305, the processor would be.

## Updating the MikroTik

Both providers go down for a few minutes, whichever firewall is active. CARP does not help here.

1. Make a fresh backup, as in Step 9.
2. In **System → Packages**, choose **Check For Updates**, then install. Use the **stable** channel on the RB5009, because it already runs a newer version than long-term offers. Use **long-term** on the CRS305. To install by hand instead, follow items 4 to 6 of [Step 2](#step-2-prepare-the-mikrotik), **including every extra package**.
3. After the restart, check that `/system/package/print` shows the new version.
4. Run `/system/routerboard/upgrade` and restart once more.
5. Repeat the provider and security checks in Step 8.

## If the MikroTik fails

**It is a single point of failure for both providers.** CARP only protects against losing a firewall.

- **With the spare CRS305:** it is offline, so run Steps 2 to 5 on it in advance, using its port names in Step 3 and the Starlink port speed in [Copper modules](#copper-modules). **Do this with only a laptop connected.** Repeat any later change on it. To swap, unplug the RB5009, move the cables over, then restart the modem and the Starlink router. **Never have both connected,** because they use the same addresses.
- **Without it:** connect the modem straight to the primary. This is from OPNsense's documentation and source, and has not been tested:
  1. Turn the secondary off, and keep it off. Do not synchronize the firewalls until you are back to normal.
  2. Download a configuration backup from the primary.
  3. In **Interfaces → Virtual IPs → Settings**, disable the CARP addresses on WAN and WAN2. Otherwise the modem may lock on to a CARP MAC address instead of the firewall's.
  4. In **System → Gateways → Configuration**, disable both gateways that point to the MikroTik, and disable the WAN2 interface. In **Firewall → Settings → Advanced**, turn off **Skip rules when gateway is down** if it is on. Otherwise OPNsense leaves out every rule that names a gateway, and the VLANs lose internet access. With it off, those rules use the default gateway, which is now the modem.
  5. In **Firewall → NAT → Source NAT**, change the mode from **Disable Source NAT rule generation** to **Automatic Source NAT rule generation**. The MikroTik was doing all the translation, so without this no VLAN has internet access.
  6. In **Interfaces → Assignments**, change WAN from its VLAN to `igc0`. Set it to DHCP, and turn on **Block private networks** and **Block bogon networks**, because WAN now faces the internet directly.
  7. Connect the modem to the primary's `igc0`, then restart the modem.

  To go back, reverse every one of these, including turning both **Block** options off, and **Skip rules when gateway is down** back on if you use it.

## Troubleshooting

| Symptom | Try |
| --- | --- |
| Xfinity gives no address | Restart the modem. It may still remember another device |
| A RouterOS update does not install | An extra package, such as `container`, was not uploaded in the same version. See items 4 to 6 of [Step 2](#step-2-prepare-the-mikrotik) |
| Starlink gives no address | If **Rx** on its port stays at 0, set the speed as in [Copper modules](#copper-modules). Otherwise, plug a laptop into the Starlink router. If the laptop gets an address starting `100.`, restart that router before reconnecting the MikroTik |
| Starlink gives a `192.168.` address | Check bypass mode, then restart the Starlink router |
| A provider is bound, but its link has no internet | `/ip/route/print where dst-address=0.0.0.0/0` should show one default route in `to-xfinity` and one in `to-starlink`. If one is missing, use **Release** in **IP → DHCP Client** |
| OPNsense marks a provider as down while it works | The test address may be down. Ping it from the router, and choose another in OPNsense if this recurs |
| Traffic uses the wrong provider | Check the rules in OPNsense. The MikroTik only follows the VLAN that the traffic arrives on |
| VLANs have no internet, but the firewalls do | `/ip/route/print where comment~"internal"` should show nine active routes. Also check that OPNsense's Source NAT is disabled, and that the VLANs use private addresses |
| Both firewalls claim a shared address | Check that both ports are in `bridge-fw` and tagged in VLANs 901 and 902, and that IGMP snooping is off |
| `igc0` links at 1 Gbps or not at all | Try another cable, then the settings in [Copper modules](#copper-modules), then another module |
| A copper link drops after a while | Check the module's temperature and add airflow |
| Speeds are low and the processor is busy | Expected on the spare CRS305. On the RB5009, check that the fast path rule is counting traffic |
| A management page does not open | Check that OPNsense sends it to the right link, as in [Management pages](#management-pages) |
| Locked out | Connect a laptop to `mgmt` and use WinBox by MAC address. As a last resort, use the reset button and restore the backup |

## Sources

- S34: [data sheet](https://webcdn.cox.com/content/dam/cox/residential/support/internet/print_media/Arris_S34_DataSheet.pdf), [product page](https://www.surfboard.com/products/cable-modems/S34/), [installation](https://arris.my.salesforce-sites.com/consumers/kA5Qi0000003RjbKAE) and [web manager](https://arris.my.salesforce-sites.com/consumers/kA5Qi0000003RhmKAE)
- Xfinity: [one public address per home plan](https://forums.xfinity.com/conversations/your-home-network/connecting-two-routers-for-two-separate-networks-on-one-modem/687fb97d36c1e52cbdfd23c6)
- Modems remembering the previous device: [Netgear support](https://kb.netgear.com/000064992/Why-can-t-my-new-NETGEAR-router-get-Internet-access-when-connected-to-an-already-installed-modem). This is general advice, not specific to the S34
- Starlink: [Standard 4 setup guide](https://starlink.com/public-files/installation_guide_standard4_kit.pdf). From third parties, because Starlink's support articles could not be read: [bypass mode on both routers](https://speedify.com/blog/satellite-internet/starlink-bypass-mode/), [bypass mode on the Router 3](https://www.satelliteinternet.com/resources/starlink-router-bypass-mode/), [reaching the dish in bypass mode](https://zuralink.ng/starlink-bypass-mode-own-router/), [the same from a forum](https://community.home-assistant.io/t/starlink-in-bypass-mode-with-udm-pro/535929) and [Starlink with OPNsense](https://kb.protectli.com/?p=95807)
- RB5009: [product page and speed tests](https://mikrotik.com/product/rb5009ug_s_in), [manual](https://manual.mikrotik.com/hardware/rb5009ug-plus-s-plus-in), [module compatibility](https://manual.mikrotik.com/docs/wired-connections/mikrotik-wired-interface-compatibility) and [a similar copper module in one](https://forum.mikrotik.com/t/rb5009-and-10gtek-asf-10g2-t-link-failures/268533)
- CRS305: [product page and speed tests](https://mikrotik.com/product/crs305_1g_4s_in), [manual](https://manual.mikrotik.com/hardware/crs305-1g-4s-plus-in), [forum estimate as a router](https://forum.mikrotik.com/t/is-crs305-1g-4s-in-fast-enough-for-1000mbit-home-router/163705) and [copper modules at lower speeds](https://forum.mikrotik.com/t/crs305-1g-4s-in-w-at-t-5gbps-horrible-upload-speed/157377)
- FS modules: [SFP-10G-T](https://img-en.fs.com/file/datasheet/10g-t-sfp-plus.pdf), [current 30 m version](https://resource.fs.com/mall/resource/cn_sfp-10g-t-30-data-sheet-20251128144358.pdf) and [multi-speed SFP-10GM-T](https://resource.fs.com/mall/doc/20230703171048mayfbu.pdf)
- WT-SFP+-T: [Wintop listing for this model](https://www.wintopshop.com/shop/a/114.html) and [WTTOGTEC listing](https://home.woot.com/offers/wttogtec-transceiver), which does not name the model number
- RouterOS: [upgrading](https://manual.mikrotik.com/docs/getting-started/installation-and-upgrade/upgrade/), [DHCP client](https://manual.mikrotik.com/docs/network-management/dhcp/client), [securing the device](https://manual.mikrotik.com/docs/getting-started/securing-your-router), [S+RJ10 heat guidance](https://manual.mikrotik.com/docs/hardware/s-plus-rj10-general-guidance) and [version 7.24.8](https://forum.mikrotik.com/t/7-24-8-long-term-is-released/274979)
- The address plan, firewall rule set, one routing table per provider, CARP advice and recovery steps are general practice, not taken from vendor documentation
