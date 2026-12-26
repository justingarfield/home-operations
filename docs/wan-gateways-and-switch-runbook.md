# WAN gateways and MikroTik router runbook

_Last updated: December 26, 2026_

This runbook connects two internet services to both OPNsense firewalls through a MikroTik router. It covers the cable modem, the Starlink kit and the MikroTik. Everything done inside OPNsense, such as its WAN address, CARP and outbound NAT, is in the [OPNsense configuration runbook](opnsense-configuration-runbook.md).

**This repository is public.** Keep management addresses, public addresses, serial numbers, passwords and router exports out of this file. Text in `<angle brackets>` stands for a value to record privately.

**Status:** this is a plan, checked against vendor documentation where noted. None of it has been tried on this hardware. The router configuration in Steps 3 to 5 was run on a virtual RouterOS 7.24.8 with simulated providers. Addressing, translation, the firewall rules, provider failover, a published port and a restart all worked there. That test says nothing about speed, modules, CARP or the real providers.

**Open decision:** run this on the CRS305 already owned, or on an RB5009. The configuration is the same for both. Only the port names in Step 3 differ.

## Progress

| Step | Status |
| --- | --- |
| 1. Choose the device and plan the cabling | |
| 2. Prepare the MikroTik | |
| 3. Secure it | |
| 4. Connect the firewall side | |
| 5. Firewall, internet connections and failover | |
| 6. Xfinity modem | |
| 7. Starlink bypass mode | |
| 8. Connect and test | |
| 9. Back it up | |

## How it fits together

| Service | Equipment | Speed | Role |
| --- | --- | --- | --- |
| Xfinity | Arris SURFboard S34 | 1.2 Gbps down, 35 Mbps up | Main |
| Starlink | Standard 4 dish with its Starlink router | Varies | Backup |

Both firewalls run at the same time during changes, and hand over to each other with CARP. CARP needs a fixed address that both firewalls can share, but each provider gives out only one changing address. So the MikroTik holds both provider addresses, and the firewalls share a fixed address behind it:

```
S34 modem -------- wan-xfinity  --+             +-- fw-primary   -- primary igc0
                                  +-- MikroTik--+
Starlink router -- wan-starlink --+             +-- fw-secondary -- secondary igc0
                                        |
Management VLAN ------- mgmt -----------+
```

### Link between the MikroTik and the firewalls

| Address (example) | Held by |
| --- | --- |
| `172.31.255.1` | MikroTik, the firewalls' only gateway |
| `172.31.255.2` | Primary `igc0` |
| `172.31.255.3` | Secondary `igc0` |
| `172.31.255.4` | CARP address, held by whichever firewall is active |

The network is `172.31.255.0/29`, untagged, with every address set by hand. **It is an example: it must not overlap any internal network.** If you change it, change it here and in OPNsense, and record the real one privately.

- **Both firewall cables stay plugged in.** A takeover needs no work on the MikroTik, no cable moves and no modem restart, because the providers only ever see the MikroTik.
- **Traffic is translated twice.** OPNsense translates internal addresses to `.4`, and the MikroTik translates that to the provider's address. The MikroTik therefore never needs to know the internal networks.
- **The MikroTik picks the provider.** OPNsense cannot see which one is in use.
- **IPv6 is off** in this version, on both the MikroTik and the firewalls' WAN.

### Keep it separate from the internal switch

The internal network runs on a MikroTik CRS326-24S+2Q+RM, which carries each firewall's `lagg0` bond. All traffic between the internet and the internal network must pass through a firewall.

- **Never connect a WAN or firewall port of this MikroTik to the CRS326.**
- The only link to the internal network is `mgmt`, on an untagged port in the management VLAN. The MikroTik now routes, so **the firewall rules in Step 5 are what stop traffic crossing between `mgmt` and the internet.** Test that in Step 8.

## Step 1: Choose the device and plan the cabling

| | RB5009UG+S+IN | CRS305-1G-4S+IN |
| --- | --- | --- |
| Status | Would need buying. List price $219 | Already owned |
| Built as | A router | A switch that can route slowly |
| MikroTik's routing test, 25 filter rules, large packets | 9,366 Mbps | 787 Mbps |
| Same test, medium (512-byte) packets | 3,096 Mbps | 270 Mbps |
| Fit for 1.2 Gbps Xfinity | Yes, with plenty to spare | **No.** Expect well under 1 Gbps. One forum user estimates about 800 Mbps at full load |

**Recommended: the RB5009.** The CRS305 works as a start, and afterwards makes a ready-made spare.

These tests do not include address translation, so real speeds will be lower on both.

### Port layout

| Name used below | Connects to | RB5009 port | CRS305 port |
| --- | --- | --- | --- |
| `wan-xfinity` | S34 modem, **2.5 Gbps** port | `ether1` (2.5 Gbps) | `sfp-sfpplus3` |
| `wan-starlink` | Starlink router, either LAN port | `ether2` (1 Gbps) | `sfp-sfpplus2` |
| `fw-primary` | Primary `igc0` | `sfp-sfpplus1`, with a copper module | `sfp-sfpplus1` |
| `fw-secondary` | Secondary `igc0` | `ether3` (1 Gbps) | `sfp-sfpplus4` |
| `mgmt` | Access (untagged) port in the management VLAN, on the internal network | `ether8` (1 Gbps) | `ether1` |

- On the RB5009, Xfinity is limited to about 940 Mbps while the secondary is active. That only applies during changes or a failure.
- Use Cat 5e or better.
- Put the MikroTik, modem and Starlink router on the UPS with the firewalls.

### Copper modules

The four **WTTOGTEC WT-SFP+-T** modules already owned are listed for 1, 2.5, 5 and 10 Gbps on the cable side. The CRS305 uses all four, and the RB5009 one.

- **Not confirmed in either device.** MikroTik lists its own S+RJ10 as compatible with the RB5009, but not this model. Forum reports on a similar 10Gtek copper module in an RB5009 are mixed. If it does not work there, connect the primary to `ether4` at 1 Gbps until you have an S+RJ10.
- **The MikroTik will probably show 10 Gbps** whatever the cable is doing, because the module picks the cable speed itself. Check the real speed at the other end.
- **Heat:** these modules are rated for 0 to 70 °C and run hot. MikroTik's advice for its own similar module is one in each block of four ports, and extra cooling in a device with no fan. **On the CRS305, four is well beyond that, so point a small fan at it from the start.**

To see each module's model, temperature and link:

```
/interface/ethernet/monitor [find where default-name~"sfp"] once
```

**If a module does not link,** try these on its port, one at a time:

```
/interface/ethernet/set <port> sfp-ignore-rx-los=yes
/interface/ethernet/set <port> auto-negotiation=no speed=10G-baseCR
```

If RouterOS rejects that speed, press Tab after `speed=` to list the ones it accepts, and choose a 10 Gbps one.

**If one direction is much slower,** the MikroTik may be sending faster than the cable side can carry. Let the module pause it:

```
/interface/ethernet/set <port> rx-flow-control=on
```

## Step 2: Prepare the MikroTik

Do this at a desk, with **only a laptop connected**, to the port that will become `mgmt`. **Do not connect the modem, Starlink or the firewalls until Step 5 is finished.** Until then the device has no firewall.

1. Install [WinBox](https://mikrotik.com/download) on the laptop, and download the current **long-term** RouterOS package. Version 7.24.8 was released in December 2026. **The package differs by device: ARM64 for the RB5009, ARM for the CRS305.**
2. Power on the MikroTik and open WinBox. In **Neighbors**, connect by MAC address, so that later address changes do not cut you off. Log in as `admin`, with the password on the device's sticker, or no password if there is none.
3. If a CRS305 started in SwOS instead, its web page has a **Boot RouterOS** button in the **System** tab.
4. Drag the downloaded package into **Files**, then restart to install it:

   ```
   /system/reboot
   ```

5. Update the boot firmware to match, then restart again:

   ```
   /system/routerboard/upgrade
   /system/reboot
   ```

6. Remove the factory configuration. **This erases everything on the device:**

   ```
   /system/reset-configuration no-defaults=yes skip-backup=yes
   ```

7. Connect again by MAC address in WinBox.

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

   CRS305:

   ```
   /interface/ethernet
   set [find default-name=sfp-sfpplus3] name=wan-xfinity
   set [find default-name=sfp-sfpplus2] name=wan-starlink
   set [find default-name=sfp-sfpplus1] name=fw-primary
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

Join the two firewall ports into one network, so that CARP messages pass between the firewalls:

```
/interface/bridge
add name=bridge-fw protocol-mode=none igmp-snooping=no
/interface/bridge/port
add bridge=bridge-fw interface=fw-primary
add bridge=bridge-fw interface=fw-secondary
/ip/address
add interface=bridge-fw address=172.31.255.1/29 comment="Gateway for the firewalls"
```

- **Leave IGMP snooping off.** CARP uses multicast, and snooping can stop it reaching the other firewall. Both firewalls would then claim the shared address.
- **Do not limit MAC addresses on these ports.** The shared address has its own MAC address, which moves between them in a takeover.
- **Do not set up VRRP on this bridge.** It uses the same kind of MAC address as CARP.

**Check:** `/interface/bridge/port/print` lists only `fw-primary` and `fw-secondary`. The WAN and `mgmt` ports must not be in any bridge.

## Step 5: Firewall, internet connections and failover

Add the firewall rules first, so that the router is protected before it reaches the internet.

### Rules that protect the router and the networks

Order matters. Paste each block whole.

```
/ip/firewall/address-list
add list=private address=10.0.0.0/8
add list=private address=172.16.0.0/12
add list=private address=192.168.0.0/16
add list=private address=169.254.0.0/16

/ip/firewall/filter
add chain=input action=accept connection-state=established,related,untracked comment="Router: replies"
add chain=input action=drop connection-state=invalid comment="Router: invalid"
add chain=input action=accept in-interface-list=MGMT protocol=tcp dst-port=22,8291 comment="Router: SSH and WinBox from management"
add chain=input action=accept in-interface-list=MGMT protocol=icmp comment="Router: ping from management"
add chain=input action=accept in-interface=bridge-fw protocol=icmp comment="Router: ping from the firewalls"
add chain=input action=drop comment="Router: block everything else"
```

```
/ip/firewall/filter
add chain=forward action=fasttrack-connection connection-state=established,related comment="Forward: fast path"
add chain=forward action=accept connection-state=established,related,untracked comment="Forward: replies"
add chain=forward action=drop connection-state=invalid comment="Forward: invalid"
add chain=forward action=accept in-interface=bridge-fw out-interface=wan-xfinity dst-address=192.168.100.1 comment="Forward: modem status page"
add chain=forward action=drop out-interface-list=WAN dst-address-list=private comment="Forward: private addresses stay inside"
add chain=forward action=accept in-interface=bridge-fw out-interface-list=WAN src-address=172.31.255.0/29 comment="Forward: firewalls to internet"
add chain=forward action=accept in-interface-list=WAN out-interface=bridge-fw connection-nat-state=dstnat comment="Forward: published ports"
add chain=forward action=drop comment="Forward: block everything else"
```

The last rule also blocks anything between `mgmt` and the other ports. The rules allow outgoing traffic from `.2` and `.3` as well as `.4`, so that a firewall can still update itself while it is the backup.

### Address translation

```
/ip/firewall/nat
add chain=srcnat action=masquerade out-interface-list=WAN comment="Translate to the provider address"
```

### Provider failover

The router tests each provider by pinging an address on the internet that it can only reach through that provider. If Xfinity's test address stops answering, Starlink's route takes over. MikroTik says a switch takes about 20 seconds with the default timing. In the virtual test it took 25 to 31 seconds, and about 8 seconds to return.

1. Add the routes. The two test routes stay disabled until a provider gives an address:

   ```
   /ip/route
   add comment=check-xfinity dst-address=208.67.222.222/32 gateway=192.0.2.1 scope=10 disabled=yes
   add comment=check-starlink dst-address=208.67.220.220/32 gateway=192.0.2.1 scope=10 disabled=yes
   add comment=default-xfinity dst-address=0.0.0.0/0 gateway=208.67.222.222 target-scope=11 distance=1 check-gateway=ping
   add comment=default-starlink dst-address=0.0.0.0/0 gateway=208.67.220.220 target-scope=11 distance=2 check-gateway=ping
   add comment=modem-status dst-address=192.168.100.1/32 gateway=wan-xfinity
   ```

   The test addresses belong to OpenDNS. **Do not use either as a DNS server in OPNsense or on any device,** because each works through one provider only.

2. Get an address from each provider. The scripts fill in that provider's gateway whenever it changes. Paste them in WinBox, in **IP → DHCP Client**, one entry for each provider:

   | Option | Xfinity | Starlink |
   | --- | --- | --- |
   | Interface | `wan-xfinity` | `wan-starlink` |
   | Use Peer DNS, Use Peer NTP | No | No |
   | Add Default Route | No | No |
   | Script | First block below | Second block below |

   ```
   :if ($bound=1) do={
     /ip/route/set [find where comment="check-xfinity"] gateway=$"gateway-address" disabled=no
   } else={
     /ip/route/set [find where comment="check-xfinity"] disabled=yes
   }
   ```

   ```
   :if ($bound=1) do={
     /ip/route/set [find where comment="check-starlink"] gateway=$"gateway-address" disabled=no
   } else={
     /ip/route/set [find where comment="check-starlink"] disabled=yes
   }
   ```

3. Set the clock. **Do this before the next item,** because changing the time zone later can delay the schedule by hours:

   ```
   /system/clock/set time-zone-name=<time-zone>
   /system/ntp/client/servers/add address=time.cloudflare.com
   /system/ntp/client/set enabled=yes
   ```

4. Drop old connections when the provider changes. Otherwise long-lived ones, such as calls and VPNs, can stay stuck on the provider that is no longer in use. In **System → Scripts**, add a script named `wan-watch`:

   ```
   :global wanActive
   :local current ""
   :local routes [/ip/route/find where dst-address=0.0.0.0/0 active]
   :if ([:len $routes] > 0) do={ :set current [/ip/route/get [:pick $routes 0] comment] }
   :if ([:len $current] > 0) do={
     :if ([:typeof $wanActive] = "nothing") do={ :set wanActive $current }
     :if ($wanActive != $current) do={
       :log warning ("WAN changed from " . $wanActive . " to " . $current)
       :set wanActive $current
       /ip/firewall/connection/remove [find where src-address~"^172.31.255."]
     }
   }
   ```

   Then run it every 10 seconds:

   ```
   /system/scheduler/add name=wan-watch start-time=startup interval=10s on-event="/system/script/run wan-watch"
   ```

   This also drops connections when Xfinity returns. If the link network is not `172.31.255.0/29`, change the address in the script.

   **Check:** `/system/scheduler/print` shows a `next-run` within the next 10 seconds.

**Check before connecting anything:** `/ip/firewall/filter/print` shows the 14 rules above, with a plain `drop` rule at the end of both the `input` and `forward` chains.

## Step 6: Xfinity modem

The S34 is only a modem, so it has no bridge or pass-through mode to set. It has one 2.5 Gbps port and one 1 Gbps port. **Use the 2.5 Gbps port.** The other would cap the 1.2 Gbps service at about 940 Mbps.

1. Connect the coaxial cable and power, and wait for the front light to stay solid. Blue means DOCSIS 3.1 and green means DOCSIS 3.0. Both are online.
2. If the modem is new to the account, activate it in the Xfinity app first.
3. With a laptop connected directly to the modem, open `http://192.168.100.1` and log in as `admin`. Arris documents the first password as `password` or the last eight digits of the serial number, depending on the firmware. Set a new one and store it privately.
4. Connect the modem's **2.5 Gbps** port to the `wan-xfinity` port. Leave the 1 Gbps port empty.
5. **Restart the modem.** Cable modems commonly accept only the first device they see, which is now the laptop.

**Check:** `/ip/dhcp-client/print` shows `wan-xfinity` as `bound` with a public address, and `/ip/route/print where active` shows `default-xfinity`.

## Step 7: Starlink bypass mode

Bypass mode is Starlink's name for pass-through. It turns off the Starlink router's Wi-Fi and routing, and hands the connection to the MikroTik. **The Starlink router must stay plugged in**, because it powers the dish.

1. Set up the dish in the Starlink app as normal. Confirm that it is online and has finished any update.
2. Make sure you have another way online, because **the Starlink Wi-Fi disappears** in the next step.
3. While connected to the Starlink Wi-Fi, open the app and go to **Settings → Router → Bypass Mode**, and confirm. Menu names vary between app versions.

   Without the app, open `http://192.168.1.1` from a device connected to the Starlink router, choose **Enable Router Bypass Mode**, and confirm.
4. Connect either LAN port on the Starlink router to the `wan-starlink` port.
5. Restart the Starlink router by unplugging its power for a few seconds.

**Check:** the Starlink Wi-Fi is gone, and `/ip/dhcp-client/print` shows `wan-starlink` as `bound`, normally with an address starting `100.`. An address starting `192.168.` means bypass mode is not on, or the dish is not online yet.

**To undo bypass mode,** factory reset the router: press the recessed button between its Ethernet ports with a paper clip for 2 to 3 seconds. The app has no switch to turn it off. After any factory reset, turn bypass mode on again.

**What to expect from Starlink:** home plans normally give a shared address in `100.64.0.0/10` instead of a public one. Outgoing traffic works, but port forwards and VPN connections from outside do not.

## Step 8: Connect and test

1. Set up WAN, CARP and outbound NAT on the firewalls, following the [OPNsense configuration runbook](opnsense-configuration-runbook.md).
2. Connect both firewalls' `igc0` ports, and `mgmt`, as in the [port layout](#port-layout).

**The link**

- [ ] `ifconfig igc0` in the OPNsense shell shows `2500Base-T`, or `1000baseT` for the secondary on an RB5009.
- [ ] With both firewalls on, the shared address `.4` is MASTER on one and BACKUP on the other. If both say MASTER, CARP is not passing between them. Recheck Step 4.
- [ ] Each firewall can check for updates, including the one that is the backup.

**Speed**

- [ ] A speed test over Xfinity goes clearly above 940 Mbps on an RB5009. On a CRS305, note the result, and expect less.
- [ ] `/system/resource/print` during the test shows how busy the processor is.

**Failover between firewalls**

- [ ] Start a long download and a continuous ping, then make the other firewall take over. The ping recovers in a few seconds, with no change on the MikroTik.

**Failover between providers**

- [ ] Unplug the modem's **coaxial** cable, not its network cable. This is the harder case, because the link to the MikroTik stays up. Within about 45 seconds, `/ip/route/print where active` shows `default-starlink` and browsing works.
- [ ] Reconnect it. Traffic returns to Xfinity.

**Security**

- [ ] From a device on an internal VLAN other than management, WinBox and SSH to the MikroTik fail, on both its management address and `172.31.255.1`.
- [ ] From a phone on mobile data, a scan of the Xfinity address shows no open ports.
- [ ] From a device in the management VLAN with the MikroTik set as its gateway, the internet is **not** reachable.

## Step 9: Back it up

```
/export file=router-config
/system/backup/save name=router password=<backup-password>
```

Copy both from **Files** to a private place. **Never commit either to this repository.** The export shows the management address, and the backup holds the user accounts.

## Publishing a game server

A port has to be opened twice: here, towards the shared address, and then in OPNsense, towards the server. Use the ports that the game's documentation lists, and only those:

```
/ip/firewall/nat
add chain=dstnat in-interface=wan-xfinity protocol=udp dst-port=<game-ports> action=dst-nat to-addresses=172.31.255.4 comment="Game: <name>" disabled=yes
```

Add a second rule with `protocol=tcp` if the game needs it. Several ports can go in one rule, such as `27015,27020-27025`.

- **Turn it on only while hosting,** with the first command, and off again with the second:

  ```
  /ip/firewall/nat/enable [find comment="Game: <name>"]
  /ip/firewall/nat/disable [find comment="Game: <name>"]
  ```

- **Players can connect over Xfinity only.** While Starlink is in use, the server cannot be reached from outside, because Starlink's shared address does not accept incoming connections.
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

A virtual router with 384 MB of memory allowed 198,656 connections. The RB5009 has 1 GB and the CRS305 512 MB, so memory should not be the limit on either. On the CRS305, the processor is. The many small packets of such traffic are its weakest case.

## Updating the MikroTik

Both providers go down for a few minutes, whichever firewall is active. CARP does not help here.

1. Make a fresh backup, as in Step 9.
2. In **System → Packages**, choose **Check For Updates**, with the **long-term** channel, then install.
3. After the restart, run `/system/routerboard/upgrade` and restart once more.
4. Repeat the provider and security checks in Step 8.

## If the MikroTik fails

**It is a single point of failure for both providers.** CARP only protects against losing a firewall.

- **With a spare MikroTik:** run Steps 2 to 5 on it in advance, and keep it on the shelf. If you buy an RB5009, the CRS305 can be that spare. Swap the cables over, then restart the modem and the Starlink router.
- **Without one:** connect the modem straight to the primary. This is from OPNsense's documentation and source, and has not been tested:
  1. Turn the secondary off, and keep it off. Do not synchronize the firewalls until you are back to normal.
  2. Download a configuration backup from the primary.
  3. In **Interfaces → Virtual IPs → Settings**, disable the WAN CARP address. Otherwise the modem may lock on to its MAC address instead of the firewall's.
  4. In **System → Gateways → Configuration**, disable the gateway that points to the MikroTik.
  5. In **Firewall → NAT → Source NAT**, change the mode from Manual to Automatic. The manual rule stays saved.
  6. Set WAN to DHCP, and turn on **Block private networks** and **Block bogon networks**, because WAN now faces the internet directly.
  7. Connect the modem to the primary's `igc0`, then restart the modem.

  To go back, reverse every one of these, including turning both **Block** options off.

## Troubleshooting

| Symptom | Try |
| --- | --- |
| Xfinity gives no address | Restart the modem. It may still remember another device |
| Starlink gives a `192.168.` address | Check bypass mode, then restart the Starlink router |
| Both providers are bound, but there is no internet | `/ip/route/print detail`: each `check-` route needs the provider's gateway and must not be disabled. In **IP → DHCP Client**, use **Release** to run the script again |
| Traffic moves to Starlink while Xfinity works | The test address may be down. Ping `208.67.222.222` from the router. If this recurs, add a second test address, as MikroTik's failover guide describes |
| Both firewalls claim the shared address | Check that both ports are in `bridge-fw`, and that IGMP snooping is off |
| `igc0` links at 1 Gbps or not at all | Try another cable, then the settings in [Copper modules](#copper-modules), then another module |
| A copper link drops after a while | Check the module's temperature and add airflow |
| Speeds are low and the processor is busy | Expected on a CRS305. On an RB5009, check that the fast path rule is counting traffic |
| The modem's status page opens but the dish's does not | Expected. Both use `192.168.100.1`, and this setup sends it to the modem. Use the Starlink app for the dish |
| Locked out | Connect a laptop to `mgmt` and use WinBox by MAC address. As a last resort, use the reset button and restore the backup |

## Sources

- S34: [data sheet](https://webcdn.cox.com/content/dam/cox/residential/support/internet/print_media/Arris_S34_DataSheet.pdf), [product page](https://www.surfboard.com/products/cable-modems/S34/), [installation](https://arris.my.salesforce-sites.com/consumers/kA5Qi0000003RjbKAE) and [web manager](https://arris.my.salesforce-sites.com/consumers/kA5Qi0000003RhmKAE)
- Xfinity: [one public address per home plan](https://forums.xfinity.com/conversations/your-home-network/connecting-two-routers-for-two-separate-networks-on-one-modem/687fb97d36c1e52cbdfd23c6)
- Modems remembering the previous device: [Netgear support](https://kb.netgear.com/000064992/Why-can-t-my-new-NETGEAR-router-get-Internet-access-when-connected-to-an-already-installed-modem). This is general advice, not specific to the S34
- Starlink, from third parties because Starlink's own support pages could not be read: [bypass mode](https://www.satelliteinternet.com/resources/starlink-router-bypass-mode/), [Standard V4 with a Router 3](https://kpp-public.s3.amazonaws.com/54-1586_StandardStarlinkConfig) and [Starlink with OPNsense](https://kb.protectli.com/?p=95807)
- RB5009: [product page and speed tests](https://mikrotik.com/product/rb5009ug_s_in), [manual](https://manual.mikrotik.com/hardware/rb5009ug-plus-s-plus-in), [module compatibility](https://manual.mikrotik.com/docs/wired-connections/mikrotik-wired-interface-compatibility) and [a similar copper module in one](https://forum.mikrotik.com/t/rb5009-and-10gtek-asf-10g2-t-link-failures/268533)
- CRS305: [product page and speed tests](https://mikrotik.com/product/crs305_1g_4s_in), [manual](https://manual.mikrotik.com/hardware/crs305-1g-4s-plus-in), [forum estimate as a router](https://forum.mikrotik.com/t/is-crs305-1g-4s-in-fast-enough-for-1000mbit-home-router/163705) and [copper modules at lower speeds](https://forum.mikrotik.com/t/crs305-1g-4s-in-w-at-t-5gbps-horrible-upload-speed/157377)
- WT-SFP+-T: [Wintop listing for this model](https://www.wintopshop.com/shop/a/114.html) and [WTTOGTEC listing](https://home.woot.com/offers/wttogtec-transceiver), which does not name the model number
- RouterOS: [provider failover](https://manual.mikrotik.com/docs/high-availability-solutions/load-balancing/failover-wan-backup), [DHCP client scripts](https://manual.mikrotik.com/docs/network-management/dhcp/client), [securing the device](https://manual.mikrotik.com/docs/getting-started/securing-your-router), [S+RJ10 heat guidance](https://manual.mikrotik.com/docs/hardware/s-plus-rj10-general-guidance) and [version 7.24.8](https://forum.mikrotik.com/t/7-24-8-long-term-is-released/274979)
- The address plan, firewall rule set, `wan-watch` script, CARP advice and recovery steps are general practice, not taken from vendor documentation
