# OPNsense configuration runbook

_Last updated: December 30, 2026_

This runbook configures an OPNsense 26.7 firewall after it has been installed. It starts where the [encrypted install runbook](opnsense-encrypted-zfs-install-runbook.md) reaches the setup wizard (Phase 5), and replaces the wizard and update instructions there. Keep using the install runbook for its cold start and disk tests.

It is written for the secondary server first. Repeat it on the primary once the secondary passes the final checks.

**This repository is public.** Keep internal addresses, VLAN names, hostnames, serial numbers and configuration backups out of this file. The real names and addresses are in the [network plan](https://github.com/justingarfield/home-operations-private/blob/main/docs/layer-3-network-plan.md), in a separate private repository. Only the VLAN numbers appear here.

## Progress

| Step | Secondary | Primary |
| --- | --- | --- |
| 1. Setup wizard | Done | |
| 2. Firmware update, then a snapshot | Done | |
| 3. Reboot to clear the old LAN address | Done | |
| 4. Plan and check the interfaces | In progress: `bge1` added as Synchronization with a `/29` address. The other assignments and the address plan are still to confirm | |
| 4b. Internet connections | Part A (interfaces) can be done now. The MikroTik router is installed. Part B waits until it has an address from both providers | |
| 5. LACP bond | | |
| 6. VLANs | | |
| 7. Management access | In progress: administrator created, root disabled. Console access still to confirm | |
| 8. DHCP and DNS | | |
| 9. Firewall rules | Deferred until after the interfaces are set up | |
| 10. Maintenance settings | | |
| 11. Backup and final checks | | |
| 12. Link the two firewalls | In progress: `config-sync` group and user created. Group membership and Source Networks still to confirm | |

Steps 1 to 3 and parts of Steps 4, 7 and 12 have been carried out. The rest is the plan, checked against the OPNsense 26.7 documentation and source code but not yet tried on these servers.

**How the two firewalls work together:** the primary is always on. The secondary is off, and is started by hand for maintenance or when the primary fails. While both are on, CARP moves the shared addresses between them, so either one can carry all traffic, including both internet connections. While the secondary is off, nothing takes over by itself. See [Changes and upgrades](#changes-and-upgrades) and [If the primary fails](#if-the-primary-fails).

## Before you start

- [ ] Someone can reach the server's monitor and keyboard. Every reboot stops at the disk encryption passphrase, and the console is the way back in if a network change locks you out.
- [ ] A laptop is connected to the port that carries the web interface.
- [ ] You know how to reach the console menu once root is disabled. Log in as your administrator and run `sudo /usr/local/sbin/opnsense-shell`. Commands in this runbook need root, so run them from **8) Shell** in that menu. Step 7 sets this up.
- [ ] No other firewall on the same network uses the addresses you are about to assign.

## Step 1: Setup wizard

The wizard opens at the first login to the web interface. To run it again, go to **System → Configuration → Wizard**.

| Screen | What to set |
| --- | --- |
| General Information | A hostname that is different on each firewall, an internal domain such as `home.arpa`, and the correct time zone |
| Network [WAN] | The connection type your internet provider uses. Leave both **Block** options on, unless WAN sits behind another router with a private address |
| Network [LAN] | The management address of this firewall. Leave **Configure DHCP server** off if something else already serves that network |
| Deployment type | Leave **Optimize for Multiwan** off with a single internet connection |
| Set initial password | A strong root password, or leave empty to keep the one set during installation |

Nothing changes until you select **Apply** on the last screen. If you changed the LAN address, reconnect at the new one.

## Step 2: Firmware update

1. In **System → Snapshots**, create a snapshot named `before-update`.
2. In **System → Firmware → Status**, check for updates and install them. Repeat until none are offered.
3. If the update restarts the server, enter the encryption passphrase at the console.
4. Once the server is back up and working, create a second snapshot in **System → Snapshots**, named `after-update`. This is the clean, updated system to return to if a later step goes wrong. **Create it, but do not activate it.** See [Snapshots and reboots](#snapshots-and-reboots).

**Check:** `opnsense-version` in the shell shows the version you expect. Both firewalls should end up on the same version.

If the update included a new base system, refresh the boot loader on both disks as described in Phase 6 of the install runbook.

### Snapshots and reboots

**Reboots keep your settings.** You do not need a snapshot before each one.

A snapshot in OPNsense is a complete copy of the system that the server can start from. The one you normally run is called `default`. Your changes are saved only in the copy that is running, and a snapshot stays as it was when you made it.

**Creating a snapshot is safe. Activating one (the ✓ button) makes the server start from it at the next reboot,** with the settings it had when it was made. Only activate a snapshot when you want to go back to it.

The **Active** column in **System → Snapshots**, or `bectl list` in the shell, shows which copy is in use:

| Active | Meaning |
| --- | --- |
| `NR` | Running now, and used at the next reboot. This is normal for the copy you work in |
| `N` | Running now, but the next reboot starts a different one |
| `R` | Not running, but the next reboot starts it |
| `-` | Not in use |

**Check before every planned reboot, and after creating a snapshot:** `default` shows `NR`.

**If your settings look old after a reboot,** the server probably started from a snapshot. Your later work is still in `default`, so do not delete it. This happened on the secondary after a power outage, and these steps brought the settings back:

1. In the shell, run `bectl list`. If a snapshot shows `NR` instead of `default`, continue.
2. If you have changed anything since the reboot, download the configuration from **System → Configuration → Backups** to look at later. Do not restore it, because that would overwrite the settings you are recovering.
3. Run `bectl activate default`, then `bectl list` again. `default` now shows `R`.
4. Reboot, and enter the encryption passphrase.
5. Check that `default` shows `NR` and that your settings are back. Then repeat any changes from step 2 that you still need.

## Step 3: Reboot to clear the old LAN address

**What happened on the secondary:** `ixl0` was already a member of the bond `lagg0`, but the console still showed it with OPNsense's default LAN address, `192.168.1.1/24`, and a route to `192.168.1.0/24`. A reboot cleared it.

**Likely cause:** OPNsense gave the default LAN address to `ixl0` at first boot. In the 26.7 source, reassigning LAN at the console changes the saved setting without removing the address from the port it leaves, so the old address stays until a restart.

1. Check that nothing in the saved configuration still uses the port. In the shell:

   ```
   grep -E '<(wan|lan|opt[0-9]+)>|<if>|<ipaddr>' /conf/config.xml
   ```

   If `<lan>` still shows `<if>ixl0</if>`, reassign LAN first. A reboot will not fix that.
2. Choose **6) Reboot system** at the console, and enter the passphrase when it stops.
3. Check the result:

   ```
   ifconfig ixl0
   netstat -rn -f inet | grep 192.168.1
   ```

**Check:** `ixl0` has no `inet` line, and the old route is gone. If your management network really is 192.168.1.0/24, its route should be on the management port only.

## Step 4: Plan and check the interfaces

### Target layout

| Port | Use | Assigned in OPNsense |
| --- | --- | --- |
| `igc0` (2.5 Gbps) | Both internet connections, through the MikroTik router, as two tagged VLANs | WAN is the Xfinity VLAN, WAN2 is the Starlink VLAN. Not `igc0` itself, once Step 4b is done |
| 4 × SFP+, starting at `ixl0` | LACP bond `lagg0`, carrying the VLANs as tagged traffic | No. Neither the ports nor `lagg0` itself |
| `bge0` (1 Gbps) | Management, on an untagged switch port | LAN, renamed to MGMT |
| `bge1` (1 Gbps) | Direct cable to the other firewall, for copying settings and live connections | Synchronization |

Management belongs on the interface OPNsense calls **LAN** because the automatic anti-lockout rule, which always allows the web interface and SSH, applies to LAN when it exists. You can change the description to MGMT; the rule follows the interface, not its name.

The management VLAN stays off the bond to the firewalls, because OPNsense should not have the same network on two interfaces.

### Address plan

Each VLAN needs three addresses. Devices always use the shared one as their gateway and DNS server, so nothing on the network has to change when the secondary takes over.

| Address | Use |
| --- | --- |
| `.1` | Shared gateway address, held by whichever firewall is in charge |
| `.2` | Primary's own address |
| `.3` | Secondary's own address |

The separate addresses let both firewalls be on at once during maintenance without a conflict. The two WAN networks follow a different pattern, shown in Step 4b. The management network follows the pattern too, on `bge0` instead of a VLAN interface. VLAN 1 does not; see [VLAN 1](#vlan-1).

The [network plan](https://github.com/justingarfield/home-operations-private/blob/main/docs/layer-3-network-plan.md) has the name, network and addresses of each VLAN. If this runbook and the plan disagree, the plan is right.

### VLAN list

**Add the VLANs in this order on both firewalls,** so that the identifiers match. The VHID is the VLAN number plus 100, which keeps every number different, including from WAN and WAN2 (1 and 2).

| Order | VLAN | Identifier | VHID | On the access point's trunk |
| --- | --- | --- | --- | --- |
| 1 | 2 | `opt3` | 102 | Yes |
| 2 | 5 | `opt4` | 105 | Yes |
| 3 | 6 | `opt5` | 106 | Yes |
| 4 | 7 | `opt6` | 107 | Yes |
| 5 | 8 | `opt7` | 108 | |
| 6 | 9 | `opt8` | 109 | Yes |
| 7 | 10 | `opt9` | 110 | Yes |
| 8 | 11 | `opt10` | 111 | Yes |
| 9 | 12 | `opt11` | 112 | |
| 10 | 13 | `opt12` | 113 | |
| 11 | 14 | `opt13` | 114 | Yes |
| 12 | 16 | `opt14` | 116 | |
| 13 | 1 | `opt15` | 101 and 201 | |

- **VLAN 67 (management) is not in the list,** because it arrives untagged on `bge0`. Its VHID is 167.
- **The WireGuard networks have no VLAN,** no DHCP range and no CARP address. Do not create them here.
- **VLANs 901 and 902** belong to `igc0` only.
- A VLAN you add later goes at the end, whatever its number.

### Sync link

The two `bge1` ports are joined by a cable, with nothing else on that link. Set this up **before adding VLANs**, so that Synchronization gets the same internal number (`opt1`) on both firewalls.

1. In **Interfaces → Assignments**, add `bge1` with **Enabled** on, the description `Synchronization`, and **Static IPv4**.
2. Give each firewall its own static address in the same small network, for example `169.254.X.2/29` on the primary and `169.254.X.3/29` on the secondary, with the same number for `X`. Record the real addresses privately.

   **The prefix length differs between the two places you enter it:**

   | Where | Prefix | Why |
   | --- | --- | --- |
   | The interface's own address, on both firewalls | `/29` | It must cover both addresses. With `/32`, the firewall has no route to the other one. With `/30`, `.3` is the broadcast address and cannot be used |
   | **Source Networks** of the `config-sync` group | `/32` | It should match exactly one address, the primary's |

3. Leave **Block private networks** and **Block bogon networks** off for this interface. **Both would block 169.254 addresses.**

The link carries no traffic until its firewall rule is added in Step 9.

The 169.254 range works here because the link only carries traffic between the two firewalls. OPNsense never forwards these addresses between networks, which also keeps the link private. Use a small private subnet instead if anything beyond the cable ever needs to reach it.

**Check now:** in the shell, `ifconfig bge1` shows the address with netmask `0xfffffff8`, and **Interfaces → Assignments** shows the identifier `opt1`.

### Check the assignments

Go to **Interfaces → Assignments** and compare them with the target layout.

**Avoid the console's 1) Assign interfaces from here on.** It removes every optional interface you do not enter again, sets WAN back to DHCP, and clears all bonds or VLANs if you answer yes to those questions. Use the web interface instead, and keep the console for emergencies.

**Check:** WAN is `igc0` (until Step 4b moves it to the Xfinity VLAN), LAN is `bge0`, Synchronization is `bge1`, and no `ixl` port or `lagg0` is assigned.

## Step 4b: Internet connections

Xfinity and Starlink are both in use at the same time. **OPNsense decides which connection each kind of traffic uses,** through the firewall rules in Step 9, and moves it to the other one when a provider fails.

The MikroTik is a router in front of both firewalls. It holds the addresses from Xfinity and Starlink, and gives the firewalls a separate small private network for each. Whatever arrives on one of these networks leaves through that provider only. Its setup is in the [gateways and switch runbook](wan-gateways-and-switch-runbook.md).

This is what lets CARP work on WAN. Each provider gives out one address by DHCP, which two running firewalls cannot share. A private network has room for an address for each firewall and a shared one that moves between them.

| | Xfinity (WAN) | Starlink (WAN2) |
| --- | --- | --- |
| VLAN tag on `igc0` | `901` | `902` |
| Network (example) | `172.31.255.0/29` | `172.31.255.8/29` |
| MikroTik router, the gateway | `172.31.255.1` | `172.31.255.9` |
| Primary's own address | `172.31.255.2` | `172.31.255.10` |
| Secondary's own address | `172.31.255.3` | `172.31.255.11` |
| Shared address (CARP) | `172.31.255.4` | `172.31.255.12` |
| VHID | `1` | `2` |

The addresses are examples. Choose networks that do not overlap any of your internal ones, and record the real addresses privately. The tags exist only between the router and `igc0`. Check that neither is used for an internal VLAN.

**Both WAN cables stay plugged in at all times.**

### Order of the interfaces

OPNsense numbers extra interfaces in the order you add them. Rules copied between the firewalls only fit if the numbers match on both.

| Identifier | Interface |
| --- | --- |
| `wan` | Xfinity |
| `lan` | Management, `bge0` |
| `opt1` | Synchronization, `bge1` |
| `opt2` | Starlink (WAN2) |
| `opt3` onwards | The internal VLANs, in the order of the [VLAN list](#vlan-list) |

**Follow this order on each firewall:**

1. Synchronization (Step 4).
2. Part A below, which adds WAN2.
3. The bond and internal VLANs (Steps 5 and 6).
4. Part B below, once the MikroTik router works. This can also come before the internal VLANs.

### Part A: Add the interfaces

You can do this before the router is ready. It does not touch your current internet connection.

1. In **Interfaces → Devices → VLAN**, add two entries with **Parent** `igc0`: tag `901`, described as Xfinity, and tag `902`, described as Starlink. Select **Apply**.
2. In **Interfaces → Assignments**, add the Starlink VLAN:

   | Option | Value |
   | --- | --- |
   | Description | `WAN2` |
   | Enabled, Lock | On |
   | IPv4 Configuration Type | Static IPv4 |
   | IPv4 address | This firewall's own Starlink link address, with `/29` |
   | IPv6 Configuration Type | None |
   | Block private networks, Block bogon networks | **Off,** because this is a private network |

3. **Check:** the identifier beside WAN2 is `opt2`.

**If you set something up from an earlier version of this step:**

| What you have | What to do |
| --- | --- |
| Both VLANs and `WAN2` | Keep them. Change `WAN2` from DHCP to the static settings above, and clear **Reject Leases From** |
| You removed them again | Add them as above |
| Internal VLANs already added, starting at `opt2` | Keep them, and add WAN2 now. It gets the next free number. Then **add everything in that same order on the other firewall**, so that the numbers match |

### Part B: Connect to the router

**Wait until the MikroTik router is working.** This part cuts off the firewall's internet connection if the router is not there yet. Management is on another port, so you stay connected to the web interface.

1. In **System → Gateways → Configuration**, add two gateways:

   | Option | Xfinity | Starlink |
   | --- | --- | --- |
   | Name | `XFINITY` | `STARLINK` |
   | Interface | WAN | WAN2 |
   | Address Family | IPv4 | IPv4 |
   | IP Address | `172.31.255.1` | `172.31.255.9` |
   | Upstream Gateway | On | On |
   | Priority (lower is preferred) | `200` | `210` |
   | Disable Gateway Monitoring | **Off** | **Off** |
   | Monitor IP | `208.67.222.222` | `208.67.220.220` |
   | Failover States | On | On |
   | Failback States | **Off** | **Off** |

   - **The monitor addresses must be on the internet.** The router still answers on its own addresses when a provider is down. Each monitor address is reached only through its own connection, so do not use either as a DNS server.
   - **Failover States** makes devices reconnect over the other provider when one fails.
   - **Leave Failback States off.** It would cut every Starlink connection each time Xfinity came back, including traffic that belongs on Starlink.
2. Edit WAN: set **Device** to the Xfinity VLAN and **IPv4 Configuration Type** to Static IPv4, with this firewall's own Xfinity link address and `/29`. Set **IPv4 gateway rules** to `XFINITY`, IPv6 to None, and both **Block** options off.
3. Edit WAN2: set **IPv4 gateway rules** to `STARLINK`. This setting also makes replies leave through the connection they came in on.
4. In **System → Gateways → Configuration**, delete any gateway left over from the DHCP setup.
5. In **System → Settings → General**, turn on **Gateway switching**. The firewall's own traffic, such as DNS lookups and updates, uses the default gateway, and this moves it when Xfinity fails.
6. In **System → Gateways → Group**, add two groups:

   | Option | First group | Second group |
   | --- | --- | --- |
   | Name | `XFINITY_FIRST` | `STARLINK_FIRST` |
   | Tier 1 | `XFINITY` | `STARLINK` |
   | Tier 2 | `STARLINK` | `XFINITY` |
   | Trigger Level | Packet Loss | Packet Loss |

7. In **Interfaces → Virtual IPs → Settings**, add the two shared addresses:

   | Option | Xfinity | Starlink |
   | --- | --- | --- |
   | Mode | CARP | CARP |
   | Interface | WAN | WAN2 |
   | Network / Address | `172.31.255.4/29` | `172.31.255.12/29` |
   | Password | A random password, the same on both firewalls. Store it privately | Another one |
   | VHID Group | `1` | `2` |
   | Advbase | `1` | `1` |
   | Advskew | `0` on the primary, `100` on the secondary | The same |

OPNsense allows the CARP messages by itself, so WAN and WAN2 need no rules for them.

**Check:**

- [ ] **System → Gateways → Configuration** shows both gateways online, with `XFINITY` marked **(active)**.
- [ ] **Interfaces → Virtual IPs → Status** shows both shared addresses as MASTER while this is the only firewall on.

### Turn off address translation

The MikroTik router translates internal addresses to the provider's address. OPNsense passes them on unchanged, so that traffic is translated only once in your home.

1. In **Firewall → NAT → Source NAT**, choose **Disable Source NAT rule generation** and apply it.
2. Delete any Source NAT rules you added from an earlier version of this step, and the `internal_networks` alias with them.

**Do this on both firewalls, before you rely on failover.** The default, automatic mode uses the firewall's own address, and connections would then break whenever the other firewall takes over.

**How replies find their way back:** the router sends everything for your internal networks to the **shared** address of the connection it came from. Whichever firewall is in charge holds those addresses. The router already covers all private ranges (`10.0.0.0/8`, `172.16.0.0/12` and `192.168.0.0/16`), so **a new VLAN needs no change on the router** as long as its network is inside one of them.

**Check:** after Step 9, open a website from a device on a VLAN. **Firewall → Diagnostics → States** shows the connection leaving through the expected WAN with the device's own address, not translated.

To let people reach a server from the internet, see [Publish a game server](#publish-a-game-server).

## Step 5: LACP bond

Skip to the check if `lagg0` already has all four ports.

1. Go to **Interfaces → Devices → LAGG** and add or edit the bond:

   | Option | Value |
   | --- | --- |
   | Parent | All four `ixl` ports |
   | Proto | `lacp` |
   | Fast timeout | Off, unless the switch also uses the fast setting. Both sides must match |
   | Hash Layers | Leave at the default to begin with |
   | Description | `trunk` |

   A port that is missing from the list is still assigned somewhere. Remove that assignment first.
2. Select **Apply**.
3. On the switch, put the four matching ports in one LACP group in active mode, set as a trunk that carries only the VLANs in the [VLAN list](#vlan-list): 1, 2, 5 to 14 and 16. Every VLAN is tagged, with no untagged (native) VLAN. If the switch requires one, use an otherwise unused VLAN. The commands for the MikroTik CRS326 are in the [aggregation switch runbook](aggregation-switch-runbook.md).

   Many switches send VLAN 1 untagged unless told otherwise, so check that it is tagged here. Leave VLAN 67 off this trunk.
4. **Check the whole path to the access point.** The links between the switches must carry its VLANs too: 2, 5, 6, 7, 9, 10, 11 and 14, tagged. A VLAN missing on any one link does not work on Wi-Fi.

**Check:** in the shell, `ifconfig lagg0` shows `status: active` and four `laggport` lines, each with `ACTIVE,COLLECTING,DISTRIBUTING`.

Then unplug one SFP+ link at a time. The bond must stay active, and the port must rejoin when you plug it back in.

The 40 Gbps is a combined total. Any single connection is still limited to one 10 Gbps link.

## Step 6: VLANs

Work through the [VLAN list](#vlan-list) from top to bottom, with the names and addresses from the private network plan. For each VLAN except 1:

1. In **Interfaces → Devices → VLAN**, add an entry with **Parent** `lagg0`, the **VLAN tag**, and a clear description. For **Device**, a name such as `vlan0.5` for tag 5 makes it easy to recognise. Select **Apply**.
2. In **Interfaces → Assignments**, add an interface:

   | Option | Value |
   | --- | --- |
   | Device | The VLAN you just created |
   | Enabled | On |
   | Lock | On, to guard against removing it by accident |
   | Description | The VLAN name |
   | IPv4 Configuration Type | Static IPv4 |
   | IPv4 address | This server's address from the plan, with **that network's prefix length**. VLAN 16 is larger than the others. The network must be in a private range, or the router drops its traffic |

3. Select **Save**, then **Apply**.
4. In **Interfaces → Virtual IPs → Settings**, add the shared gateway address:

   | Option | Value |
   | --- | --- |
   | Mode | CARP |
   | Interface | The VLAN |
   | Network / Address | The `.1` address, with the same prefix length as the interface |
   | Password | A random password, the same on both firewalls. Store it privately |
   | VHID Group | From the VLAN list, the same on both firewalls |
   | Advbase | `1` |
   | Advskew | `0` on the primary, `100` on the secondary. The lower number wins when both are on |

Create and test one VLAN before adding the rest. After each one, check that its identifier matches the VLAN list. If you already have internal VLANs with other identifiers, keep them, and use the same order on the other firewall instead.

**Check:** a device with a static address in the VLAN appears in **Interfaces → Diagnostics → ARP Table** on the right interface after you ping the firewall from it. The ping itself fails until Step 9, because a new interface has no rules allowing traffic in. **Interfaces → Virtual IPs → Status** shows the shared address as MASTER while this is the only firewall on.

### Management network

The firewalls are the gateway for the management network too. In **Interfaces → Virtual IPs → Settings**, add its shared address with the same options as above, on the management interface (LAN), with VHID `167`. Keep using each firewall's own address to open its web interface, so that you always know which one you are on.

### VLAN 1

VLAN 1 is only for setting up new devices that arrive with a factory address. It carries **two networks**, and the firewalls deliberately use high addresses there instead of `.1` to `.3`, because many new devices arrive with those. Take all of its addresses from the plan.

1. Add the VLAN and its interface as above, with this firewall's own address in the **first** network.
2. In **Interfaces → Virtual IPs → Settings**, add this firewall's own address in the **second** network, with the mode **IP Alias** and no VHID. OPNsense does not copy these addresses, so do this on each firewall.
3. Add a CARP address for each network: VHID `101` for the first and `201` for the second.
4. Leave this VLAN out of the DHCP steps.

**Before you do this,** make sure that no other interface still has an address in either network, such as OPNsense's default `192.168.1.1`.

## Step 7: Management access

### Personal administrator

1. In **System → Access → Users**, add a personal administrator and make it a member of the `admins` group.
2. Set **Login shell** to `/bin/csh`. **Without a login shell, the account works only in the web interface,** not at the console or over SSH.
3. If you will use SSH, paste your public key into **Authorized keys**.

### Administration settings

1. In **System → Settings → Administration**, set:

   | Option | Value |
   | --- | --- |
   | Protocol | HTTPS |
   | Web GUI Listen Interfaces | All, the recommended default. Firewall rules restrict access instead |
   | Secure Shell Server | On only if you will use it |
   | Permit root user login | Off |
   | Permit password login | Off, so that only keys work |
   | Password protect the console menu | On |
   | Sudo | **Ask password.** The default, **Disallow**, leaves your administrator without root rights at the console |

2. In **Firewall → Settings → Advanced**, leave **Disable anti-lockout** unticked.

### Test the console, then disable root

1. Log out of the web interface, and log in as the new administrator.
2. At the server's own keyboard, log in as the new administrator and run:

   ```
   sudo /usr/local/sbin/opnsense-shell
   ```

   **Check:** after you enter your own password, the usual numbered menu appears, and **8) Shell** opens a root shell. Your administrator gets a plain prompt at login, because OPNsense does not offer the menu as a login shell.
3. Only then edit `root` in **System → Access → Users**, and turn on **Disabled**.

**If root is already disabled,** do the console test now, while you can still change settings in the web interface. If it fails, turn root back on until it works.

Disabling root blocks its login in the web interface, at the console and over SSH. The account stays in place underneath, so scheduled jobs keep running. **3) Reset the root password** in the console menu turns root back on, so disable it again afterwards.

### If nobody can log in

1. Restart the server and enter the encryption passphrase.
2. At the OPNsense boot menu, choose **Boot Single User**, and press Enter when asked for a shell.
3. Run these commands. They set a new root password and turn root back on:

   ```
   /sbin/mount -u /
   /sbin/zfs mount -a
   /usr/local/sbin/opnsense-shell password
   reboot
   ```

## Step 8: DHCP and DNS

OPNsense uses **Dnsmasq** for DHCP by default and recommends it below about 1,000 devices. **Unbound** answers DNS queries.

1. **Make sure nothing else hands out addresses on the VLAN.** Two DHCP servers on one network cause faults that are hard to trace.
2. In **Services → Dnsmasq DNS & DHCP → General**, add the VLAN interfaces and the management interface to **Interface**, except VLAN 1, and leave **DHCP register firewall rules** on so that DHCP works without a rule of your own.
3. In **DHCP ranges**, add a range for each of these networks, with **Disable HA sync** on. **Give the two firewalls ranges that do not overlap,** because they do not share their lists of issued addresses. The plan has one range for each network, so split it:

   | Network | Primary | Secondary |
   | --- | --- | --- |
   | VLANs 2 and 5 to 14 | `.100` to `.199` | `.200` to `.254` |
   | VLAN 16 | The lower half of its range | The upper half |
   | Management (67) | The lower half of its range | The upper half |
   | VLAN 1 and WireGuard | None | None |

   Fixed addresses in the plan stay outside all of these ranges.
4. In **DHCP options**, set `router[3]` and `dns-server[6]` for each network to its shared `.1` address. By default, Dnsmasq hands out the firewall's own address, which stops working after a takeover.
5. In **General**, turn on **Disable HA sync**. On the secondary only, set **DHCP reply delay** to `10`, so that the primary answers first when both are on.
6. In **DHCP ranges**, check for leftover ranges from the wizard or first boot, such as `192.168.1.100` to `192.168.1.199`. Delete any you do not want.
7. In **Services → Unbound DNS → General**, check that the resolver is enabled.

**Check:** after Step 9, a device on each VLAN gets an address in the right range, and the shared `.1` address as its gateway and DNS server.

## Step 9: Firewall rules

A new VLAN interface has no rules, so everything its devices send is blocked. Only LAN starts with a rule that allows everything.

### Synchronization

In **Firewall → Rules**, add these two rules for the Synchronization interface **on both firewalls**. Copying the rules in Step 12 replaces the secondary's with the primary's, so a rule that exists only on the secondary would disappear.

| Action, direction | Protocol | Source | Destination and port | Purpose |
| --- | --- | --- | --- | --- |
| Pass, in | TCP | Synchronization net | This Firewall, 443 (or the web interface port, if you changed it) | Copying settings |
| Pass, in | PFSYNC | Synchronization net | Any | Copying live connections |

### VLANs

The first matching rule wins. In **Firewall → Rules**, add these for every VLAN in the [VLAN list](#vlan-list), in this order, with direction **in** and the VLAN's own network as the source:

| Order | Action | Destination | Protocol and port | Gateway | Purpose |
| --- | --- | --- | --- | --- | --- |
| 1 | Pass | This Firewall | TCP/UDP, port 53 | Default | DNS |
| 2 | Pass | This Firewall | ICMP | Default | Ping, for testing |
| 3 | Block | This Firewall | Any | | Keeps the web interface and SSH out of reach |
| 4 | Pass | Specific hosts in other VLANs | As needed | Default | Your exceptions |
| 5 | Block | An alias holding all private networks | Any | | Keeps VLANs apart |
| 6 | Pass | Any | Any | `XFINITY_FIRST` or `STARLINK_FIRST` | Internet access |

**VLAN 1 is different:** devices there still have factory passwords. Give it rules 1 to 3 and 5 only, and turn rule 6 on just while a new device needs the internet.

For rule 5, first create the alias in **Firewall → Aliases**, with type **Network(s)** and the contents `10.0.0.0/8`, `172.16.0.0/12` and `192.168.0.0/16`.

Rule 3 matters because rule 6 would otherwise let every VLAN reach the web interface on the firewall's other addresses, including its WAN ones.

**Choosing the connection:** the **Gateway** in rule 6 decides which provider the VLAN uses. To treat some traffic differently, add a copy of rule 6 just above it, with the other group and a narrower match:

| To choose by | Set in the extra rule |
| --- | --- |
| Device | **Source**: the device's fixed address, or an alias with several |
| Destination | **Destination**: an alias with the addresses or networks |
| Kind of traffic | **Protocol** and **Destination port** |

- **Never set a gateway on rules 1 to 4, and keep rule 5 above every rule that has one.** A rule with a gateway skips normal routing, so it would send traffic for your other VLANs out to the internet.
- Use the groups for traffic that should move to the other provider in an outage. A single gateway does not do that reliably. For traffic that must **not** move, see below.
- A changed rule affects new connections only. Existing ones stay on their old path until they end, or until you clear them in **Firewall → Diagnostics → States**.

### Keep traffic on one provider

Some traffic should wait for its own provider instead of moving to the other one, for example a server's large nightly backup that would fill the slower connection. That takes two rules, directly above rule 6 and below rule 5:

| Order | Action | Source | Destination | Gateway |
| --- | --- | --- | --- | --- |
| 5a | Pass | The backup server | Any | `XFINITY`, the single gateway and **not** the group |
| 5b | Block | The backup server | Any | |

1. Give the device a fixed address, and use that as the source in both rules. Matching by device is more dependable than by port, because many programs change ports.
2. **On both firewalls,** go to **Firewall → Settings → Advanced** and turn on **Skip rules when gateway is down**. This setting is not copied between them.

**Why both are needed:** OPNsense's documentation says that a rule whose gateway is down normally uses the default gateway, which would be Starlink. With the setting on, rule 5a is left out instead, and rule 5b stops the traffic from reaching rule 6. In the 26.7 source, a gateway that only fails its monitoring seems to stay in the rule, so the traffic keeps going to Xfinity and fails there. Either way, it does not reach Starlink.

**Check:** unplug Xfinity at the router. The device loses internet access while others on the same VLAN move to Starlink. Plug it back in, and the device reconnects over Xfinity.

DNS lookups are not affected, because the firewall makes those itself.

### Before you test the VLANs

These rules are for IPv4. If you turn on IPv6 for a VLAN, it needs equivalent rules, because rule 5 does not match IPv6 addresses.

**Check from a device on each VLAN:**

- [ ] It resolves names and reaches the internet.
- [ ] It cannot open the web interface on **any** of the firewall's addresses.
- [ ] It cannot reach other VLANs, apart from your exceptions.
- [ ] A website that shows your public address reports the provider you chose for that VLAN.
- [ ] Unplug that provider at the router. After a short pause, the internet works again through the other provider. Plug it back in and check that new connections return.

**Firewall → Log Files → Live View** shows which rule allowed or blocked each attempt.

### Reach the modem and Starlink pages

Both devices use `192.168.100.1`. The dish keeps that address, because the Starlink app looks for it there. The router gives the modem a stand-in address instead:

| Device | Address | Connection | Who may reach it |
| --- | --- | --- | --- |
| Starlink dish | `http://192.168.100.1`, and the Starlink app | Starlink only | The management network, and the VLAN your phone is on |
| Cable modem | `http://192.168.101.1` | Xfinity only | The management network |

**Do not use `192.168.100.0/24` or `192.168.101.0/24` for an internal network.**

1. In **System → Routes → Configuration**, add two routes. They send each address to the right provider, also while that provider is down, which is when you need the pages most:

   | Network Address | Gateway |
   | --- | --- |
   | `192.168.100.1/32` | `STARLINK` |
   | `192.168.101.1/32` | `XFINITY` |

2. In **Firewall → Rules**, add these for the management interface (LAN), above any rule that blocks private networks or sets a gateway:

   | Action | Source | Destination | Port | Gateway |
   | --- | --- | --- | --- | --- |
   | Pass | LAN net | `192.168.100.1` | TCP 80, 9200 and 9201 | Default |
   | Pass | LAN net | `192.168.101.1` | TCP 80 and 443 | Default |

   **Leave the gateway at the default.** The routes already choose the connection, and a gateway here could make the rule disappear during an outage if **Skip rules when gateway is down** is on.

3. For the Starlink app, add the first of these rules to the VLAN your phone is on, as an exception (rule 4), with that VLAN's network as the source. To limit it to certain phones, use their fixed addresses instead.

The app uses ports 9200 and 9201, according to community reports rather than Starlink's documentation. All other VLANs stay locked out, because their rule 5 blocks both addresses.

**Check:** open the app on your phone while it is on Wi-Fi, and both pages from a computer on the management network. Its gateway must be the management network's shared address, not one firewall's own, because the router sends replies to whichever firewall is MASTER.

### Publish a game server

Only while you need it, and only after the VLAN rules above work. **The port forward itself is on the MikroTik router,** as described in the [gateways and switch runbook](wan-gateways-and-switch-runbook.md). It sends players straight to the server's internal address. OPNsense only needs a rule that lets them in, and no port forward.

1. **Give game servers their own VLAN,** with the rules above. A server that is open to the internet is the most likely way in, and rule 5 then keeps an intruder away from your other networks. Do not add exceptions (rule 4) from this VLAN to the others.
2. Give the server a fixed address in that VLAN, outside both DHCP ranges, with the shared `.1` address as its gateway.
3. In **Firewall → Rules**, add a rule for the **WAN** interface:

   | Option | Value |
   | --- | --- |
   | Action, direction | Pass, in |
   | Version | IPv4 |
   | Protocol, Destination Port | Exactly what the game's documentation lists |
   | Source | Any |
   | Destination Address | The **server's own address**, not the shared WAN address |
   | Gateway, Reply-to | Leave at the default |

   With those defaults, replies leave through Xfinity, where the players came in, whatever rule 6 says.

4. On the primary, synchronize, so that the port also works while the secondary is in charge.

**Check:** someone outside your network can join. Players reach the server over Xfinity only, so it is unreachable while Xfinity is down. Use `XFINITY_FIRST` in rule 6 for this VLAN, so that the server's own connections normally show the same public address. Inside your network, connect to the server's own address.

**When you stop hosting,** disable the rule here and the port forward on the router, then synchronize. That only stops new connections. To disconnect players who are still connected, clear the connections to the server's address on the router, with the command in its runbook, or in **Firewall → Diagnostics → States** here.

## Step 10: Maintenance settings

1. **Hardware offloading:** in **Interfaces → Settings**, leave the three **Disable hardware…** options ticked and **VLAN Hardware Filtering** disabled. These are the defaults, and OPNsense advises keeping them.
2. **Disk scrub:** in **System → Settings → Cron**, add a monthly job with the command **ZFS pool scrub** and the parameter `zroot`. It runs only while the server is on, so on a server that is usually off, run `zpool scrub zroot` each time you start it for maintenance.
3. **Time:** in **Services → Network Time → Status**, check that a server is selected. Wrong time breaks certificates and one-time passwords.
4. **Connection limit:** in **Firewall → Settings → Advanced**, leave **Firewall Maximum States** empty. OPNsense then sets the limit from the amount of memory, and these servers have plenty. The help text beside the field shows the number. The MikroTik router keeps its own list of connections, and will reach its limits first.

## Step 11: Backup and final checks

1. In **System → Configuration → Backups**, select **Encrypt this configuration file**, set a password and download the configuration.
2. Store it off the server. **Never commit it to this repository, even encrypted.** It contains password hashes and keys.
3. In **System → Snapshots**, create a snapshot named `configured`. Do not activate it. `default` must still show `NR`.
4. Reboot from the console and enter the passphrase.

**Check after the reboot:**

- [ ] `ifconfig ixl0` shows no address, and `lagg0` has four active ports.
- [ ] Every VLAN in the [VLAN list](#vlan-list) has its address and the right identifier in **Interfaces → Overview**.
- [ ] The Step 9 checks still pass.
- [ ] `zpool status zroot` shows ONLINE with no errors.

## Step 12: Link the two firewalls

### Sync account, on the secondary

The primary logs in to the secondary to copy settings across, so the account must exist on the **secondary**. The primary only stores its username and password.

1. In **System → Access → Groups**, add the group:

   | Option | Value |
   | --- | --- |
   | Group name | `config-sync` |
   | Description | Used for synchronizing configuration between Primary and Secondary OPNsense instance. |
   | Privileges | **XMLRPC Library** only |
   | Source Networks | The primary's address on the Synchronization link, as a `/32`. The privilege then works only from the primary, over that cable |

2. In **System → Access → Users**, add the user:

   | Option | Value |
   | --- | --- |
   | Username | `config-sync` |
   | Password | A long random password, stored privately |
   | Full name | Configuration Synchronization |
   | Comment | Used for synchronizing configuration between Primary and Secondary OPNsense instance. |
   | Group membership | `config-sync` only, **not** `admins` |
   | Login shell, Authorized keys | Empty, so that it cannot use the console or SSH |

**Check:**

- [x] The group and user are on the secondary.
- [ ] The user is a member of `config-sync` and no other group.
- [ ] The group's **Source Networks** is set to the primary's Synchronization address, as a `/32`.

**Protect this password like an administrator's.** The account cannot open the normal web pages, but its one privilege lets it replace most of the firewall's settings, including user accounts. The primary's configuration backups contain the password, which is another reason to encrypt them.

Copying live connections (pfsync) does not log in and does not use this account.

### Connect them

Do this once both firewalls have passed Step 11, and both have the Synchronization rules from Step 9.

1. Start the secondary, enter its passphrase, and check **Interfaces → Virtual IPs → Status** on both. **Check:** every shared address, including the two for WAN and WAN2, is MASTER on the primary and BACKUP on the secondary. If both say MASTER, they cannot see each other on that network. Shut the secondary down and check the switch or router.
2. **On both firewalls,** go to **System → High Availability → Settings** and turn on the copying of live connections:

   | Option | Primary | Secondary |
   | --- | --- | --- |
   | Synchronize all states via | Synchronization | Synchronization |
   | Sync compatibility | OPNsense 26.7 or above | The same |
   | Synchronize Peer IP | The secondary's Synchronization address | The primary's Synchronization address |
   | Disable preempt (advanced) | Off | Off |

   With **Disable preempt** off, all shared addresses move together.
3. **On the primary only,** fill in the rest of the same page. Set **Synchronize Config** to the secondary's address on the Synchronization link, enter the `config-sync` user in **Remote System Username** and **Remote System Password**, and choose the services to copy. Start with aliases, firewall rules, NAT (which includes its disabled setting), virtual IPs, Unbound DNS and **Static Routes**. Static Routes includes the gateways, gateway groups and the routes to the modem and dish, which the copied rules need. Leave **Users and Groups** out: it replaces the secondary's accounts with the primary's, which would delete the sync account unless the primary has it too. Both firewalls must use the same web interface protocol and port.
4. On the primary, go to **System → High Availability → Status** and synchronize. **Check:** the primary's rules and aliases appear on the secondary, and its shared addresses have Advskew `100`. OPNsense adds 100 to the primary's number when it copies them.

**Never fill in Synchronize Config on the secondary.** It could then overwrite the primary. Interfaces, VLANs and the bond are not copied, so make those changes on both by hand.

### Test the failover

Do this at a quiet time, with both firewalls on.

1. From a device on a VLAN, start a long download or a video call, and a continuous ping to `1.1.1.1`.
2. On the primary, in **Interfaces → Virtual IPs → Status**, select **Enter Persistent CARP Maintenance Mode**.
3. **Check:** every shared address is MASTER on the secondary, the ping misses a few replies at most, and the download continues.
4. On the primary, select **Leave Persistent CARP Maintenance Mode**. **Check:** every shared address returns to the primary, and the download still continues.

If the internet stops but the addresses moved, check that Source NAT is disabled on both firewalls, and that the router sends replies to the shared addresses. If only existing connections drop, check the PFSYNC rule and the peer addresses.

## Changes and upgrades

Do this regularly. The secondary can only replace the primary with the settings and firmware it last received.

### Start the secondary

1. Turn it on and enter its encryption passphrase at the console.
2. In **Interfaces → Virtual IPs → Status**, check that every shared address is BACKUP on the secondary and MASTER on the primary.

### Change settings

1. Make the change on the primary and test it.
2. In **System → High Availability → Status** on the primary, synchronize. If the change was to an interface, VLAN or the bond, make it on the secondary by hand.

### Upgrade the firmware

The firewall being updated is never the one carrying traffic. Each one downloads updates through its own WAN address, so this also works while it is the backup. **Every reboot stops at the encryption passphrase, so stay near the console.**

1. On the primary, synchronize the settings.
2. **Secondary first:** create a snapshot in **System → Snapshots**, install the updates, and enter the passphrase when it restarts. Check that it is BACKUP again for every address.
3. On the primary, select **Enter Persistent CARP Maintenance Mode** in **Interfaces → Virtual IPs → Status**. The secondary takes over.
4. Test on the secondary: internet access over both providers, DNS, a new DHCP lease and access between VLANs. **If something is wrong,** select **Leave Persistent CARP Maintenance Mode** on the primary, which is still on the old version, and go back to the secondary's snapshot by activating it and rebooting.
5. **Then the primary:** create a snapshot, install the updates, and enter the passphrase. Maintenance mode survives the restart, so it comes back as BACKUP.
6. Check the primary, then select **Leave Persistent CARP Maintenance Mode**. It takes over again.
7. Check that both show the same version, and synchronize once more.

Between steps 2 and 5 the versions differ. After a major upgrade, connections may not carry over from one to the other. If that happens, devices only have to reconnect.

### Shut the secondary down

1. Run `zpool scrub zroot`, and wait until `zpool status zroot` shows that it finished without errors.
2. Download a fresh configuration backup.
3. Check that the primary is MASTER for every address and that maintenance mode is off, then shut the secondary down.

## If the primary fails

**If the secondary is already on,** it takes over by itself. Go to step 3.

**If it is off,** the network is down until you finish these steps, so keep a printed copy with the servers. No cable has to move, and the modem and router need no restart.

1. **Turn the primary off completely**, so that it cannot come back halfway through.
2. Turn on the secondary and enter its encryption passphrase at the console. If you need the console menu, log in as your administrator and run `sudo /usr/local/sbin/opnsense-shell`.
3. In **Interfaces → Virtual IPs → Status**, check that every shared address is MASTER, including WAN and WAN2. In **System → Gateways → Configuration**, check that both gateways are online.
4. Test the internet from a device on a VLAN. Connections that were open when the primary failed drop if the secondary was off. Devices do not need new settings.

### Going back to the primary

**The primary takes over by itself as soon as it has started,** with the settings it had when it failed.

1. If the primary may still be faulty, or was reinstalled, unplug its WAN and SFP+ cables before you turn it on, and check it over its management port first. Plug them back in once it is ready to take over.
2. Leave the secondary on. Turn on the primary, enter its passphrase and check that every shared address returns to it.
3. Make any changes you made on the secondary again on the primary. The next synchronization overwrites them.
4. Synchronize, then shut the secondary down.

**Test the whole takeover once, at a quiet time,** before relying on it.

## Sources

- [Setup wizard](https://docs.opnsense.org/manual/wizard.html), [VLAN and LAGG setup](https://docs.opnsense.org/manual/how-tos/vlan_and_lagg.html), [devices](https://docs.opnsense.org/manual/other-interfaces.html) and [interface settings](https://docs.opnsense.org/manual/interfaces_settings.html)
- [Administration settings](https://docs.opnsense.org/manual/settingsmenu.html), [DHCP](https://docs.opnsense.org/manual/dhcp.html), [firewall rules](https://docs.opnsense.org/manual/firewall.html), [snapshots](https://docs.opnsense.org/manual/snapshots.html) and [backups](https://docs.opnsense.org/manual/backups.html)
- [Two internet connections](https://docs.opnsense.org/manual/how-tos/multiwan.html), [gateways](https://docs.opnsense.org/manual/gateways.html), [skipping rules when a gateway is down](https://docs.opnsense.org/manual/firewall_settings.html) and [address translation](https://docs.opnsense.org/manual/nat.html)
- [High availability](https://docs.opnsense.org/manual/hacarp.html) and [CARP setup](https://docs.opnsense.org/manual/how-tos/carp.html), including the upgrade order. That guide translates outbound traffic to the shared address, which this setup leaves to the router
- OPNsense 26.7 source: [console interface assignment](https://github.com/opnsense/core/blob/stable/26.7/src/etc/inc/console.inc) and [anti-lockout rule](https://github.com/opnsense/core/blob/stable/26.7/src/etc/inc/filter.lib.inc), and [account handling](https://github.com/opnsense/core/blob/stable/26.7/src/etc/inc/auth.inc)
- OPNsense 26.7 kernel source: [handling of 169.254 addresses](https://github.com/opnsense/src/blob/stable/26.7/sys/netinet/ip_input.c)
- OPNsense 26.7 source for the sync account: [login check](https://github.com/opnsense/core/blob/stable/26.7/src/www/xmlrpc.php), [privilege definition](https://github.com/opnsense/core/blob/stable/26.7/src/opnsense/mvc/app/models/OPNsense/Core/ACL/ACL.xml) and [what a sync may change](https://github.com/opnsense/core/blob/stable/26.7/src/etc/inc/xmlrpc/legacy.inc)
- OPNsense 26.7 source for high availability: [the higher Advskew on the secondary](https://github.com/opnsense/core/blob/stable/26.7/src/etc/rc.filter_synchronize) [the automatic CARP rule](https://github.com/opnsense/core/blob/stable/26.7/src/etc/inc/filter.lib.inc) and [dropping connections when a gateway fails or returns](https://github.com/opnsense/core/blob/stable/26.7/src/etc/inc/filter.inc)
- [Root password reset](https://docs.opnsense.org/troubleshooting/password_reset.html)
- [Dnsmasq with two firewalls](https://docs.opnsense.org/manual/dnsmasq.html): separate ranges and the reply delay
- The address plan, the manual takeover steps, the firewall rule set and the switch advice beyond the VLAN guide are general practice, not taken from OPNsense's documentation
