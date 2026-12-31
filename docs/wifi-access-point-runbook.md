# Wi-Fi access point runbook (MikroTik hAP be lite)

_Last updated: December 31, 2026_

This runbook configures the MikroTik hAP be lite as a plain Wi-Fi access point. It replaces the FS AP3000C, and carries the same eight Wi-Fi networks on the same VLANs, with new names and WPA3. The gaming network also accepts WPA2, for a Nintendo Switch.

**This repository is public.** Keep management addresses, Wi-Fi names, passwords, serial numbers and exports out of this file. Text in `<angle brackets>` stands for a value to record privately.

**Status:** this is a plan. It has not been tried on this access point. The commands in Steps 3 to 5 were run on a virtual RouterOS 7.25.3, connected to a second one standing in for the FS switch. All three bond ports came up, traffic stayed in its VLAN, simulated guests could reach their gateway but not each other, and traffic continued with one bond link down. **The virtual version has no radios,** so RouterOS accepted the Wi-Fi settings but no Wi-Fi network was ever on the air. The FS switch steps have not been tried either.

## Progress

| Step | Status |
| --- | --- |
| 1. Check the plan | |
| 2. Prepare the access point | |
| 3. Secure it | |
| 4. Bond, bridge and VLANs | |
| 5. Wi-Fi networks | |
| 6. Set the FS switch ports | |
| 7. Connect and test | |
| 8. Move the devices over | |
| 9. Back it up | |

## How it fits together

```
Wi-Fi devices --- 2.4 and 5 GHz --- hAP be lite --- bond-fs, 3 x 1 Gbps --- FS switch, ports 46 to 48
                                        |           8 VLANs, tagged
                                       mgmt ----------- untagged ---------- FS switch, port 37
                                                                            (management VLAN)
```

| Port on the access point | FS S5500-48T8SP port | VLANs |
| --- | --- | --- |
| `ether1`, renamed `mgmt` (2.5 Gbps, links at 1 Gbps here) | 37 | 67 (management), untagged |
| `ether2`, in `bond-fs` | 46 | 2, 5, 6, 7, 9, 10, 11, 14, all tagged |
| `ether3`, in `bond-fs` | 47 | Same |
| `ether4`, in `bond-fs` | 48 | Same |

All four cables are Cat 8 Ethernet.

- **It does not route.** The firewalls stay the gateway, DHCP server and filter for every Wi-Fi network, as before.
- **Wi-Fi devices cannot reach its management address directly.** `mgmt` is outside the bridge, VLAN 67 is not on the bond, and the access point has no address on any Wi-Fi network.
- **`ether1` is for management because the bond needs three matching ports.** The FS ports are 1 Gbps, so its 2.5 Gbps would not be used in the bond either.
- **One Wi-Fi device tops out at 1 Gbps.** A bond keeps each connection on one cable. Three cables add room for several busy devices, and keep Wi-Fi up if one fails.
- **The processor handles the bond.** MikroTik does not list this model's switch chip, and the related EN7523 has no hardware offloading for bonds. Wi-Fi traffic goes through the processor anyway, so check the speed in Step 7.

## Step 1: Check the plan

1. **Plan for a power outlet.** The hAP be lite has no PoE. It runs from its USB-C adapter, 5 V at 2.4 A. The AP3000C got its power from the switch.
2. **Check which devices can use WPA3.** A device without it cannot join a WPA3-only network at all:

   | Device | WPA3 |
   | --- | --- |
   | Recent iPhones, iPads, Macs and Windows PCs | Yes |
   | Nintendo Switch 2 | Yes, according to Nintendo |
   | **Nintendo Switch, OLED and Lite** | **No. Nintendo lists WPA2 at most** |
   | Printers, scanners, speakers and similar devices | Often not. Check each model |

   **VLAN 7, the gaming network, accepts both WPA2 and WPA3** because of the Nintendo Switch. The other seven are WPA3 only. If another device cannot join, use [Allowing WPA2 on one network](#allowing-wpa2-on-one-network).
3. **Choose a new password for each network.** Every device has to join again because the names change, so there is no reason to reuse the old ones.
4. **Disconnect the AP3000C,** including its power. The new access point takes over its management address and port 48.
5. Download these while the internet works, from [MikroTik](https://mikrotik.com/download): WinBox, and version **7.25.3 or later on the stable channel** for **ARM**, not ARM64. You need two files, the main `routeros` package and `wifi-mediatek` from the extra packages.

   **Use stable here, not long-term as on the switches.** Version 7.25 fixed a fault where this model's 5 GHz network failed to start after a settings change, and 7.25.2 fixed a connection fault that 7.25 brought in. MikroTik's notes for long-term 7.24.8 and earlier 7.24 versions do not list the first fix.

   **This choice is not certain.** Several owners report that Wi-Fi on this model stops after a while on 7.25 to 7.25.2, and one reports 7.24.7 as solid. No reports were found for 7.25.3 as of December 31, 2026. If it happens, long-term 7.24.8 is the version to try.

## Step 2: Prepare the access point

**Do not connect it to the FS switch yet.** Its factory settings run a router and a DHCP server, and join three of its ports together.

1. Power it on and connect a laptop to `ether2`.
2. Open WinBox. In **Neighbors**, connect by MAC address. Log in as `admin`, with the password on the device's sticker, or no password if there is none.
3. Drag both packages into **Files**, then restart to install them:

   ```
   /system/reboot
   ```

4. Update the boot firmware to match, then restart again:

   ```
   /system/routerboard/upgrade
   /system/reboot
   ```

5. Remove the factory settings. **This erases every setting:**

   ```
   /system/reset-configuration no-defaults=yes skip-backup=yes
   ```

6. Move the laptop to `ether1`, and connect again by MAC address.

**Check:** `/system/package/print` lists `routeros` and `wifi-mediatek` with the same version. `/system/routerboard/print` shows the same version for `current-firmware` and `upgrade-firmware`. `/interface/bridge/print` is empty. `/interface/wifi/print` lists two radios.

## Step 3: Secure it

1. Name the management port `mgmt`, as on the other MikroTik devices, and give it a group:

   ```
   /interface/ethernet/set [find default-name=ether1] name=mgmt comment="Management, FS switch port 37"
   /interface/list/add name=MGMT
   /interface/list/member/add list=MGMT interface=mgmt
   ```

2. Name it, and set its address and gateway in the management network. **Use the address that the AP3000C had:**

   ```
   /system/identity/set name=<access-point-name>
   /ip/address/add interface=mgmt address=<management-address>/<prefix>
   /ip/route/add dst-address=0.0.0.0/0 gateway=<management-gateway>
   /ip/dns/set allow-remote-requests=no servers=<dns-server>
   ```

   The real addresses are in the private repository, on the [Layer 3 page](https://github.com/justingarfield/home-operations-private/blob/main/docs/layer-3-network-plan.md).

3. Stop it from routing, and turn off IPv6 on the access point itself. Wi-Fi devices can still use IPv6:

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

6. Set the clock. The firewalls must allow the access point to reach the time server:

   ```
   /system/clock/set time-zone-name=<time-zone>
   /system/ntp/client/servers/add address=<ntp-server>
   /system/ntp/client/set enabled=yes
   ```

7. In **System → Users**, add a personal user in the `full` group with a strong password. Log in as that user, then disable `admin`.

**Check:** give the laptop a free address in the management network and connect WinBox to `<management-address>` as your user. `admin` can no longer log in.

## Step 4: Bond, bridge and VLANs

```
/interface/bonding
add name=bond-fs slaves=ether2,ether3,ether4 mode=802.3ad lacp-mode=active lacp-rate=30secs transmit-hash-policy=layer-2-and-3 comment="FS switch ports 46 to 48"
/interface/bridge
add name=bridge protocol-mode=rstp priority=0xF000 igmp-snooping=no frame-types=admit-only-vlan-tagged vlan-filtering=yes
/interface/bridge/port
add bridge=bridge interface=bond-fs frame-types=admit-only-vlan-tagged comment="FS switch ports 46 to 48"
/interface/bridge/vlan
add bridge=bridge vlan-ids=2,5,6,7,9,10,11,14 tagged=bond-fs comment="Wi-Fi networks"
```

- **Add the bond to the bridge, never `ether2` to `ether4`.**
- Priority `0xF000` is the lowest there is, so this access point never becomes the spanning tree root.
- `mgmt` stays out of the bridge, so turning VLAN filtering on here cannot lock you out.

**Check:** `/interface/bridge/port/print` lists only `bond-fs`.

## Step 5: Wi-Fi networks

### Radios

1. See which radio is which. Look at `interface`, `bands` and `max-interfaces`:

   ```
   /interface/wifi/radio/print detail
   ```

   On this access point, `wifi1` is 2.4 GHz and `wifi2` is 5 GHz. Each allows 16 interfaces, and this setup uses eight.

2. Name them by band. **The next steps fail with `no such item` if these names are missing.** Swap them if the last command shows the bands the other way round:

   ```
   /interface/wifi/set wifi1 name=wifi-2g
   /interface/wifi/set wifi2 name=wifi-5g
   ```

3. Detach both radios from `mld1`. The factory settings attach them, and **no network starts while they are attached to it and it is disabled:**

   ```
   /interface/wifi/unset wifi-2g,wifi-5g mld-interface
   ```

   `mld1` is for multi-link, which lets one Wi-Fi 7 device use both bands at once. Wi-Fi 7 works without it. It covers only one network name, and owners report dropped connections and lower speeds with it.

4. Set the channels:

   ```
   /interface/wifi/channel
   add name=ch-2g band=2ghz-be width=20mhz frequency=2412,2437,2462
   add name=ch-5g band=5ghz-be width=20/40/80mhz skip-dfs-channels=all
   ```

   Skipping the DFS channels means that radar never forces the 5 GHz network to move. It leaves fewer channels to choose from.

### Names and passwords

1. Create the shared WPA3 settings:

   ```
   /interface/wifi/security
   add name=wpa3 authentication-types=wpa3-psk management-protection=required wps=disable
   ```

2. Create one configuration for each network. The names start with `MT` instead of `FS`. **The [Layer 1 page](https://github.com/justingarfield/home-operations-private/blob/main/docs/layer-1-physical-connections.md#wi-fi-access-point) has this block with the real names filled in:**

   ```
   /interface/wifi/configuration
   add name=vlan2 mode=ap country="United States" security=wpa3 datapath.client-isolation=yes ssid="<ssid-vlan-2>" security.passphrase="<password-vlan-2>"
   add name=vlan5 mode=ap country="United States" security=wpa3 ssid="<ssid-vlan-5>" security.passphrase="<password-vlan-5>"
   add name=vlan6 mode=ap country="United States" security=wpa3 ssid="<ssid-vlan-6>" security.passphrase="<password-vlan-6>"
   add name=vlan7 mode=ap country="United States" security=wpa3 security.authentication-types=wpa2-psk,wpa3-psk security.management-protection=allowed ssid="<ssid-vlan-7>" security.passphrase="<password-vlan-7>"
   add name=vlan9 mode=ap country="United States" security=wpa3 ssid="<ssid-vlan-9>" security.passphrase="<password-vlan-9>"
   add name=vlan10 mode=ap country="United States" security=wpa3 ssid="<ssid-vlan-10>" security.passphrase="<password-vlan-10>"
   add name=vlan11 mode=ap country="United States" security=wpa3 ssid="<ssid-vlan-11>" security.passphrase="<password-vlan-11>"
   add name=vlan14 mode=ap country="United States" security=wpa3 ssid="<ssid-vlan-14>" security.passphrase="<password-vlan-14>"
   ```

   VLAN 2 is the guest network. `client-isolation` stops guests on the same band from reaching each other.

### Put them on the radios

Each radio carries one network itself, and the other seven as virtual interfaces. VLAN 6 is on the radios themselves, so **turning off `wifi-2g` or `wifi-5g` turns off all eight networks on that band.**

```
/interface/wifi
set wifi-2g configuration=vlan6 channel=ch-2g
set wifi-5g configuration=vlan6 channel=ch-5g
add name=wifi-2g-vlan2 master-interface=wifi-2g configuration=vlan2 disabled=no
add name=wifi-2g-vlan5 master-interface=wifi-2g configuration=vlan5 disabled=no
add name=wifi-2g-vlan7 master-interface=wifi-2g configuration=vlan7 disabled=no
add name=wifi-2g-vlan9 master-interface=wifi-2g configuration=vlan9 disabled=no
add name=wifi-2g-vlan10 master-interface=wifi-2g configuration=vlan10 disabled=no
add name=wifi-2g-vlan11 master-interface=wifi-2g configuration=vlan11 disabled=no
add name=wifi-2g-vlan14 master-interface=wifi-2g configuration=vlan14 disabled=no
add name=wifi-5g-vlan2 master-interface=wifi-5g configuration=vlan2 disabled=no
add name=wifi-5g-vlan5 master-interface=wifi-5g configuration=vlan5 disabled=no
add name=wifi-5g-vlan7 master-interface=wifi-5g configuration=vlan7 disabled=no
add name=wifi-5g-vlan9 master-interface=wifi-5g configuration=vlan9 disabled=no
add name=wifi-5g-vlan10 master-interface=wifi-5g configuration=vlan10 disabled=no
add name=wifi-5g-vlan11 master-interface=wifi-5g configuration=vlan11 disabled=no
add name=wifi-5g-vlan14 master-interface=wifi-5g configuration=vlan14 disabled=no
```

### Join each one to its VLAN

`pvid` puts each Wi-Fi interface in its VLAN. **A wrong number here puts devices on the wrong network,** so check this block carefully:

```
/interface/bridge/port
add bridge=bridge interface=wifi-2g pvid=6 frame-types=admit-only-untagged-and-priority-tagged edge=yes
add bridge=bridge interface=wifi-5g pvid=6 frame-types=admit-only-untagged-and-priority-tagged edge=yes
add bridge=bridge interface=wifi-2g-vlan2 pvid=2 frame-types=admit-only-untagged-and-priority-tagged edge=yes horizon=2
add bridge=bridge interface=wifi-5g-vlan2 pvid=2 frame-types=admit-only-untagged-and-priority-tagged edge=yes horizon=2
add bridge=bridge interface=wifi-2g-vlan5 pvid=5 frame-types=admit-only-untagged-and-priority-tagged edge=yes
add bridge=bridge interface=wifi-5g-vlan5 pvid=5 frame-types=admit-only-untagged-and-priority-tagged edge=yes
add bridge=bridge interface=wifi-2g-vlan7 pvid=7 frame-types=admit-only-untagged-and-priority-tagged edge=yes
add bridge=bridge interface=wifi-5g-vlan7 pvid=7 frame-types=admit-only-untagged-and-priority-tagged edge=yes
add bridge=bridge interface=wifi-2g-vlan9 pvid=9 frame-types=admit-only-untagged-and-priority-tagged edge=yes
add bridge=bridge interface=wifi-5g-vlan9 pvid=9 frame-types=admit-only-untagged-and-priority-tagged edge=yes
add bridge=bridge interface=wifi-2g-vlan10 pvid=10 frame-types=admit-only-untagged-and-priority-tagged edge=yes
add bridge=bridge interface=wifi-5g-vlan10 pvid=10 frame-types=admit-only-untagged-and-priority-tagged edge=yes
add bridge=bridge interface=wifi-2g-vlan11 pvid=11 frame-types=admit-only-untagged-and-priority-tagged edge=yes
add bridge=bridge interface=wifi-5g-vlan11 pvid=11 frame-types=admit-only-untagged-and-priority-tagged edge=yes
add bridge=bridge interface=wifi-2g-vlan14 pvid=14 frame-types=admit-only-untagged-and-priority-tagged edge=yes
add bridge=bridge interface=wifi-5g-vlan14 pvid=14 frame-types=admit-only-untagged-and-priority-tagged edge=yes
```

- `horizon=2` on the two guest interfaces stops guests on 2.4 GHz and 5 GHz from reaching each other.
- **Do not also set a VLAN in the Wi-Fi `datapath`.** The bridge does that job here. MikroTik's notes for test version 7.26 describe a fault that drops some smart home devices when the Wi-Fi side does it.

Then turn the radios on:

```
/interface/wifi/enable wifi-2g,wifi-5g
```

**Check:** `/interface/wifi/print` shows 16 interfaces besides `mld1`, and none of the 16 has the `X` (disabled) or `I` (inactive) flag after a minute or so. Leave `mld1` disabled. `/interface/bridge/port/print` lists `bond-fs` and the 16 Wi-Fi interfaces, but not `mgmt`.

## Step 6: Set the FS switch ports

Use the switch's web page. The menu paths are from this switch. FS's guide uses different names for some of them. **Do this before connecting the cables:** three cables without a bond form a loop.

1. **Port 37:** in **L2 Config → VLAN Config**, make it an access port in VLAN 67.
2. **Ports 46, 47 and 48:** check that no other group or device uses 46 and 47, and clear any old settings on them.
3. In **L2 Config → Port Channel**, choose **New**. Pick a group number that is not in use, add ports 46, 47 and 48, and set the mode to **LACP Active**.
4. In **L2 Config → VLAN Config**, make the new group a trunk that carries only 2, 5, 6, 7, 9, 10, 11 and 14, all tagged. FS requires the three ports to have the same VLAN settings as the group. **Use a default VLAN that is not one of the eight,** because the switch sends the default VLAN untagged, and the access point drops untagged traffic.
5. In **Port Config → POE Mgr**, turn PoE off on ports 37, 46, 47 and 48. The access point does not use it.
6. Choose **Save All**. Settings that are only applied are lost when the switch restarts.

**Check:** on the switch's command line, `show aggregator-group` lists the three ports in the new group, and `show vlan` shows the eight VLANs on it.

## Step 7: Connect and test

Connect port 37 to `ether1` (`mgmt`) first, then 46 to `ether2`, 47 to `ether3` and 48 to `ether4`.

**Management**

- [ ] From a computer in the management VLAN, WinBox opens `<management-address>`.
- [ ] From a phone on any of the new Wi-Fi networks that should not have access, WinBox and SSH to it fail.
- [ ] `/system/ntp/client/print` shows `status: synchronized`.

**Bond**

- [ ] `ether2`, `ether3` and `ether4` are all listed under `active-ports`, and `lacp-partner-system-id` is not all zeros:

  ```
  /interface/bonding/monitor bond-fs once
  ```

- [ ] All four ports show `status: link-ok` and `rate: 1Gbps`:

  ```
  /interface/ethernet/monitor mgmt,ether2,ether3,ether4 once
  ```

- [ ] With a ping running from a Wi-Fi device to its gateway, unplug one bond cable. The ping carries on, or recovers within a few seconds. Plug it back in and check that all three ports are active again.

**Wi-Fi**

- [ ] A phone or laptop joins **each** of the eight networks, and gets an address from the subnet that matches its VLAN.
- [ ] The device shows as `wpa3-psk` here. On VLAN 7, the Nintendo Switch shows as `wpa2-psk`:

  ```
  /interface/wifi/registration-table/print detail
  ```

- [ ] Two devices on the guest network cannot ping each other, both on the same band and on different bands.
- [ ] A guest device reaches the internet, but none of the other networks.
- [ ] A speed test on 5 GHz near the access point is good enough in **both** directions. `/system/resource/print` during the test shows whether `cpu-load` is the limit. Some owners report slow uploads on this model.

## Step 8: Move the devices over

1. Join each device to its new network. Then make it forget the old one, whose name starts with `FS`.
2. **Update the DHCP reservations for the Apple devices.** By default an iPhone, iPad or Mac uses a different private Wi-Fi address on each network, so the firewalls see a new device and do not give it its usual address. In the device's settings for the new network, set **Private Wi-Fi Address** to **Fixed** or **Off**, then put the address that it shows in the reservation on the primary firewall and sync the secondary. Windows does the same if **Random hardware addresses** is on.
3. For a device that cannot join, see the next section.

## Allowing WPA2 on one network

VLAN 7 is already set up this way in Step 5. If a device on another network cannot use WPA3, allow both on **that network only**. For VLAN 9:

```
/interface/wifi/configuration/set vlan9 security.authentication-types=wpa2-psk,wpa3-psk security.management-protection=allowed
```

- Newer devices still use WPA3, but the password is then open to the guessing attacks that WPA3 prevents. Use a long random one, not shared with another network.
- To go back to WPA3 only, for example on VLAN 7 once nothing there needs WPA2:

  ```
  /interface/wifi/configuration/unset vlan7 security.authentication-types
  /interface/wifi/configuration/unset vlan7 security.management-protection
  ```

## Step 9: Back it up

```
/export file=wifi-access-point-config
/system/backup/save name=wifi-access-point password=<backup-password>
```

Copy both from **Files** to a private place. **Never commit either to this repository.** The export leaves out the Wi-Fi passwords, so keep those in a password manager. The backup holds them and the user accounts.

## Changing a password

This disconnects everything on that network until each device has the new password:

```
/interface/wifi/configuration/set vlan5 security.passphrase="<new-password>"
```

## Updating the access point

All Wi-Fi goes down for a few minutes.

1. Make a fresh backup, as in Step 9.
2. In **System → Packages**, choose **Check For Updates**, with the **stable** channel, then install. This needs a firewall rule that lets the access point reach the internet. Otherwise, copy **both** packages into **Files** and restart, as in Step 2.
3. After the restart, run `/system/routerboard/upgrade` and restart once more.
4. Repeat the bond and Wi-Fi checks in Step 7.

## Troubleshooting

| Symptom | Try |
| --- | --- |
| Locked out | Connect a laptop to `ether1` (`mgmt`) and use WinBox by MAC address. As a last resort, hold the reset button while powering on until the green LED flashes, then restore the backup |
| `/interface/wifi/print` is empty | The `wifi-mediatek` package is missing, or its version differs from `routeros` |
| `no such item`, or `input does not match any value of master-interface` | The radios are not named `wifi-2g` and `wifi-5g`. Do item 2 under [Radios](#radios), then paste the block again |
| The bond has no active ports | Check that ports 46 to 48 are one LACP group on the FS switch, not three separate ports |
| Only some bond ports are active | Check that port's cable, and that its VLAN settings on the FS switch match the group's |
| Devices join but get no address | The VLAN is missing on the way: the bridge VLAN list, the FS group, the FS bond to the CRS326, or the CRS326's bonds to the firewalls |
| A device gets an address from the wrong network | Check `pvid` for its interface in `/interface/bridge/port/print` |
| One device cannot join, others can | It probably has no WPA3. See [Allowing WPA2 on one network](#allowing-wpa2-on-one-network) |
| An older device does not see a network or cannot stay on it | Wi-Fi 7 mode can confuse it. Set `band=2ghz-ax` on `ch-2g` for its band, and `5ghz-ax` on `ch-5g` |
| The 5 GHz networks do not start | Check for version 7.25.3 or later, and that the country is right. `/interface/wifi/monitor wifi-5g once` shows the state |
| `mld-interface not enabled` in `/interface/wifi/print` | The radios are still attached to `mld1`. Do item 3 under [Radios](#radios) |
| Wi-Fi freezes while wired links stay up | Owners report this on 7.25 to 7.25.2, and one on 7.24.5. Save `/log/print` before restarting. If it keeps happening on 7.25, try long-term 7.24.8 |

## Sources

- hAP be lite: [product page](https://mikrotik.com/product/hap_be_lite), [manual](https://manual.mikrotik.com/hardware/hap-be-lite/), and from third parties, [port names](https://netboxlabs.com/ndx/mikrotik/mikrotik-hap-be-lite/) and a [review covering power](https://networkdevicesinc.com/community/blog/mikrotik-hap-be-lite-review)
- RouterOS: [Wi-Fi](https://manual.mikrotik.com/docs/wireless/wifi/), [Wi-Fi command reference](https://manual.mikrotik.com/docs/cli-reference/interface/wifi/), [bridging and switching](https://manual.mikrotik.com/docs/bridging-and-switching/), [7.25 changes](https://download.mikrotik.com/routeros/7.25/CHANGELOG), [7.25.2 changes](https://download.mikrotik.com/routeros/7.25.2/CHANGELOG) and the [7.26 test version](https://forum.mikrotik.com/t/7-26rc-testing-is-released/274918), with owners' speed reports
- Owner reports: [Wi-Fi stops on 7.25](https://forum.mikrotik.com/t/wifi-stops-working-on-hap-be-lite-after-an-hour-and-a-half/274036), [Wi-Fi freezes on 7.24.5](https://forum.mikrotik.com/t/hap-be-lite-wifi-is-breaking/274312) and [multi-link disconnects](https://forum.mikrotik.com/t/mlo-causes-rapid-client-disconnects-with-non-wifi7-clients-happens-both-standalone-and-via-capsman-known-issue/272357)
- FS S5500-48T8SP: [web configuration guide](https://img-en.fs.com/file/user_manual/s5500-48t8sp-web-configuration-guide.pdf) and [link aggregation guide](https://img-en.fs.com/file/user_manual/s5500-48t8sp-link-aggregation-configuration.pdf)
- Devices: [Nintendo wireless security types](https://en-americas-support.nintendo.com/app/answers/detail/a_id/498/~/compatible-wireless-modes-and-wireless-security-types) and [Apple private Wi-Fi addresses](https://support.apple.com/en-nz/102509)
- The bond, management layout and test list follow this repository's other runbooks. They are not taken from vendor documentation
