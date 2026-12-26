# OPNsense configuration runbook

_Last updated: December 26, 2026_

This runbook configures an OPNsense 26.7 firewall after it has been installed. It starts where the [encrypted install runbook](opnsense-encrypted-zfs-install-runbook.md) reaches the setup wizard (Phase 5), and replaces the wizard and update instructions there. Keep using the install runbook for its cold start and disk tests.

It is written for the secondary server first. Repeat it on the primary once the secondary passes the final checks.

**This repository is public.** Keep addresses, VLAN lists, hostnames, serial numbers and configuration backups out of this file. Record the real values in a private place, using the worksheet in Step 4.

## Progress

| Step | Secondary | Primary |
| --- | --- | --- |
| 1. Setup wizard | Done | |
| 2. Firmware update, then a snapshot | Done | |
| 3. Reboot to clear the old LAN address | Done | |
| 4. Plan and check the interfaces | In progress: `bge1` added as Synchronization with a `/29` address. The other assignments and the address plan are still to confirm | |
| 4b. Internet connections | | |
| 5. LACP bond | | |
| 6. VLANs | | |
| 7. Management access | In progress: administrator created, root disabled. Console access still to confirm | |
| 8. DHCP and DNS | | |
| 9. Firewall rules | Deferred until after the interfaces are set up | |
| 10. Maintenance settings | | |
| 11. Backup and final checks | | |
| 12. Link the two firewalls | In progress: `config-sync` group and user created. Group membership and Source Networks still to confirm | |

Steps 1 to 3 and parts of Steps 4, 7 and 12 have been carried out. The rest is the plan, checked against the OPNsense 26.7 documentation and source code but not yet tried on these servers.

**How the two firewalls work together:** the primary is always on. The secondary is off, and is started by hand for maintenance or when the primary fails. See [If the primary fails](#if-the-primary-fails).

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
4. Once the server is back up and working, create a second snapshot in **System → Snapshots**, named `after-update`. This is the clean, updated system to return to if a later step goes wrong.

**Check:** `opnsense-version` in the shell shows the version you expect. Both firewalls should end up on the same version.

If the update included a new base system, refresh the boot loader on both disks as described in Phase 6 of the install runbook.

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
| `igc0` (2.5 Gbps) | Both internet connections, through the MikroTik switch as two tagged VLANs | WAN is the Xfinity VLAN, WAN2 is the Starlink VLAN. Not `igc0` itself, once Step 4b is done |
| 4 × SFP+, starting at `ixl0` | LACP bond `lagg0`, carrying the VLANs as tagged traffic | No. Neither the ports nor `lagg0` itself |
| `bge0` (1 Gbps) | Management, on an untagged switch port | LAN, renamed to MGMT |
| `bge1` (1 Gbps) | Direct cable to the other firewall, for copying settings | Synchronization |

Management belongs on the interface OPNsense calls **LAN** because the automatic anti-lockout rule, which always allows the web interface and SSH, applies to LAN when it exists. You can change the description to MGMT; the rule follows the interface, not its name.

The management VLAN stays off the bond to the firewalls, because OPNsense should not have the same network on two interfaces.

### Address plan

Each VLAN needs three addresses. Devices always use the shared one as their gateway and DNS server, so nothing on the network has to change when the secondary takes over.

| Address | Use |
| --- | --- |
| `.1` | Shared gateway address, held by whichever firewall is in charge |
| `.2` | Primary's own address |
| `.3` | Secondary's own address |

The separate addresses let both firewalls be on at once during maintenance without a conflict. The management network needs only `.2` and `.3`, unless the firewalls are also its gateway.

Copy this worksheet to a private place and fill it in there:

| VLAN name | Tag | Network | Primary | Secondary | Shared gateway | VHID | Primary DHCP range | Secondary DHCP range | May reach |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| | | | | | | | | | |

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

Xfinity is the main connection, and Starlink takes over when Xfinity is down. Both reach the firewall through one cable from the MikroTik switch to `igc0`, each on its own tagged VLAN. The modem, Starlink and switch are covered in the [gateways and switch runbook](wan-gateways-and-switch-runbook.md).

| Connection | VLAN tag |
| --- | --- |
| Xfinity | `901` |
| Starlink | `902` |

These tags exist only between the switch and `igc0`. Check that neither is used for an internal VLAN.

### Order of the interfaces

| Identifier | Interface |
| --- | --- |
| `wan` | Xfinity |
| `lan` | Management, `bge0` |
| `opt1` | Synchronization, `bge1` |
| `opt2` | Starlink (WAN2) |
| `opt3` onwards | The internal VLANs from Step 6 |

**Add Starlink before any internal VLAN, on both firewalls,** even if the dish or switch is not ready. It then holds `opt2`, and the rules copied between the firewalls keep fitting.

### Create the two WAN interfaces

1. In **Interfaces → Devices → VLAN**, add two entries with **Parent** `igc0`: one with tag `901`, described as Xfinity, and one with tag `902`, described as Starlink. Select **Apply**.
2. In **Interfaces → Assignments**, add the Starlink VLAN with the description `WAN2`:

   | Option | Value |
   | --- | --- |
   | Enabled, Lock | On |
   | IPv4 Configuration Type | DHCP |
   | Reject Leases From | `192.168.100.1`, so that WAN2 ignores the temporary address the dish can hand out while it is offline |
   | IPv6 Configuration Type | None |
   | Block private networks, Block bogon networks | On |

3. **Once the switch is configured,** edit WAN and change its **Device** from `igc0` to the Xfinity VLAN. Until the switch sends that tag, this would cut off the internet connection. Management is on another port, so you stay connected to the web interface.

**Check:** both interfaces have an address in **Interfaces → Overview**. Starlink's normally starts with `100.64` to `100.127`, because Starlink shares public addresses between customers. Connections from the internet to your network therefore only work over Xfinity.

Leave IPv6 off on both connections, and on LAN if it tracks WAN, until failover works for IPv4. Each provider hands out different IPv6 networks, so failover would change the addresses of every device.

### Failover

1. In **System → Gateways → Configuration**, edit the two IPv4 gateways, which OPNsense created automatically:

   | Option | Xfinity | Starlink |
   | --- | --- | --- |
   | Upstream Gateway | On | On |
   | Priority (lower is preferred) | `253` | `254` |
   | Disable Gateway Monitoring | **Off.** It is on by default, and failover does not work without monitoring | **Off** |
   | Monitor IP | `8.8.8.8` | `8.8.4.4` |
   | Failover States | On, so that connections restart on Starlink straight away | Off |
   | Failback States | Off | On, so that connections return to Xfinity |

   Each monitor address is reached only through its own connection. Do not use either one as a DNS server.
2. In **System → Settings → General**, turn on **Gateway switching**.

This is all that failover needs. The rules in Step 9 stay as they are, with **Gateway** left at the default.

**Gateway groups are optional.** They are for sending particular networks over a particular connection, or for sharing traffic between both. You create one in **System → Gateways → Group** and select it as the **Gateway** in a firewall rule. Such a rule skips normal routing, so it must come after the rules that allow DNS and access to other VLANs.

**Check:**

- [ ] **System → Gateways → Configuration** shows both gateways online, with Xfinity marked **(active)**.
- [ ] Unplug the Xfinity modem from the switch. Starlink becomes active, and `netstat -rn -f inet` in the shell shows its gateway as the default. After Step 9, test from a device on a VLAN too.
- [ ] Plug the modem back in. Xfinity becomes active again.

**The modem and the Starlink dish both use `192.168.100.1` for their status pages,** so OPNsense can reach only one of them at a time. By default, that is the one on the active connection. Use Starlink's app for the dish.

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
3. On the switch, put the four matching ports in one LACP group in active mode, set as a trunk that carries only the VLANs you need. Every VLAN is tagged, with no untagged (native) VLAN. If the switch requires one, use an otherwise unused VLAN.

**Check:** in the shell, `ifconfig lagg0` shows `status: active` and four `laggport` lines, each with `ACTIVE,COLLECTING,DISTRIBUTING`.

Then unplug one SFP+ link at a time. The bond must stay active, and the port must rejoin when you plug it back in.

The 40 Gbps is a combined total. Any single connection is still limited to one 10 Gbps link.

## Step 6: VLANs

For each VLAN in the worksheet:

1. In **Interfaces → Devices → VLAN**, add an entry with **Parent** `lagg0`, the **VLAN tag**, and a clear description. For **Device**, a name such as `vlan0.20` for tag 20 makes it easy to recognise. Select **Apply**.
2. In **Interfaces → Assignments**, add an interface:

   | Option | Value |
   | --- | --- |
   | Device | The VLAN you just created |
   | Enabled | On |
   | Lock | On, to guard against removing it by accident |
   | Description | The VLAN name |
   | IPv4 Configuration Type | Static IPv4 |
   | IPv4 address | This server's address from the worksheet, with its prefix length |

3. Select **Save**, then **Apply**.
4. In **Interfaces → Virtual IPs → Settings**, add the shared gateway address:

   | Option | Value |
   | --- | --- |
   | Mode | CARP |
   | Interface | The VLAN |
   | Network / Address | The `.1` address, with the same prefix length as the interface |
   | Password | A random password, the same on both firewalls. Store it privately |
   | VHID Group | A number from 1 to 255, different for each VLAN and the same on both firewalls |
   | Advbase | `1` |
   | Advskew | `0` on the primary, `100` on the secondary. The lower number wins when both are on |

Create and test one VLAN before adding the rest. **Create them in the same order on both firewalls.** OPNsense numbers them `opt1`, `opt2` and so on, and settings copied between the two only fit if those numbers match.

**Check:** a device with a static address in the VLAN appears in **Interfaces → Diagnostics → ARP Table** on the right interface after you ping the firewall from it. The ping itself fails until Step 9, because a new interface has no rules allowing traffic in. **Interfaces → Virtual IPs → Status** shows the shared address as MASTER while this is the only firewall on.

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
2. In **Services → Dnsmasq DNS & DHCP → General**, add the VLAN interfaces to **Interface**, and leave **DHCP register firewall rules** on so that DHCP works without a rule of your own.
3. In **DHCP ranges**, add a range for each VLAN, with **Disable HA sync** on. Leave out the addresses reserved in Step 4. **Give the two firewalls ranges that do not overlap,** because they do not share their lists of issued addresses.
4. In **DHCP options**, set `router[3]` and `dns-server[6]` for each VLAN to its shared `.1` address. By default, Dnsmasq hands out the firewall's own address, which stops working after a takeover.
5. In **General**, turn on **Disable HA sync**. On the secondary only, set **DHCP reply delay** to `10`, so that the primary answers first when both are on.
6. In **DHCP ranges**, check for leftover ranges from the wizard or first boot, such as `192.168.1.100` to `192.168.1.199`. Delete any you do not want.
7. In **Services → Unbound DNS → General**, check that the resolver is enabled.

**Check:** after Step 9, a device on each VLAN gets an address in the right range, and the shared `.1` address as its gateway and DNS server.

## Step 9: Firewall rules

A new VLAN interface has no rules, so everything its devices send is blocked. Only LAN starts with a rule that allows everything.

### Synchronization

In **Firewall → Rules**, add this rule for the Synchronization interface **on both firewalls**. Copying the rules in Step 12 replaces the secondary's with the primary's, so a rule that exists only on the secondary would disappear.

| Option | Value |
| --- | --- |
| Action, direction | Pass, in |
| Protocol | TCP |
| Source | Synchronization net |
| Destination, port | This Firewall, 443 (or the web interface port, if you changed it) |

### VLANs

The first matching rule wins. In **Firewall → Rules**, add these for each VLAN, in this order, with direction **in** and the VLAN's own network as the source:

| Order | Action | Destination | Protocol and port | Purpose |
| --- | --- | --- | --- | --- |
| 1 | Pass | This Firewall | TCP/UDP, port 53 | DNS |
| 2 | Pass | This Firewall | ICMP | Ping, for testing |
| 3 | Block | This Firewall | Any | Keeps the web interface and SSH out of reach |
| 4 | Pass | Specific hosts in other VLANs | As needed | Your exceptions |
| 5 | Block | An alias holding all private networks | Any | Keeps VLANs apart |
| 6 | Pass | Any | Any | Internet access |

For rule 5, first create the alias in **Firewall → Aliases**, with type **Network(s)** and the contents `10.0.0.0/8`, `172.16.0.0/12` and `192.168.0.0/16`.

Rule 3 matters because rule 6 would otherwise let every VLAN reach the web interface on the firewall's other addresses, including its public one.

These rules are for IPv4. If you turn on IPv6 for a VLAN, it needs equivalent rules, because rule 5 does not match IPv6 addresses.

Outbound address translation (NAT) is automatic by default and covers new VLANs. You can see it in **Firewall → NAT → Source NAT**.

**Check from a device on each VLAN:**

- [ ] It resolves names and reaches the internet.
- [ ] It cannot open the web interface on **any** of the firewall's addresses.
- [ ] It cannot reach other VLANs, apart from your exceptions.

**Firewall → Log Files → Live View** shows which rule allowed or blocked each attempt.

## Step 10: Maintenance settings

1. **Hardware offloading:** in **Interfaces → Settings**, leave the three **Disable hardware…** options ticked and **VLAN Hardware Filtering** disabled. These are the defaults, and OPNsense advises keeping them.
2. **Disk scrub:** in **System → Settings → Cron**, add a monthly job with the command **ZFS pool scrub** and the parameter `zroot`. It runs only while the server is on, so on a server that is usually off, run `zpool scrub zroot` each time you start it for maintenance.
3. **Time:** in **Services → Network Time → Status**, check that a server is selected. Wrong time breaks certificates and one-time passwords.

## Step 11: Backup and final checks

1. In **System → Configuration → Backups**, select **Encrypt this configuration file**, set a password and download the configuration.
2. Store it off the server. **Never commit it to this repository, even encrypted.** It contains password hashes and keys.
3. In **System → Snapshots**, create a snapshot named `configured`.
4. Reboot from the console and enter the passphrase.

**Check after the reboot:**

- [ ] `ifconfig ixl0` shows no address, and `lagg0` has four active ports.
- [ ] Every VLAN interface has its address in **Interfaces → Overview**.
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

The separate pfsync feature, which copies live connections, does not log in and does not use this account.

### Connect them

Do this once both firewalls have passed Step 11, and both have the Synchronization rule from Step 9. Each firewall has its own cable to its own port on the MikroTik switch. **The secondary's cable stays plugged in at the switch but unplugged from `igc0` whenever the primary is on.** Otherwise both firewalls ask the modem and Starlink for an address, and the secondary could take the one the primary needs. This assumes each provider gives you one address.

1. Start the secondary, enter its passphrase, and check **Interfaces → Virtual IPs → Status** on both. **Check:** every shared address is MASTER on the primary and BACKUP on the secondary. If both say MASTER, they cannot see each other on that VLAN. Shut the secondary down and check the switch.
2. On the **primary only**, go to **System → High Availability → Settings**. Set **Synchronize Config** to the secondary's address on the Synchronization link, enter the `config-sync` user in **Remote System Username** and **Remote System Password**, and choose the services to copy. Start with aliases, firewall rules, NAT, virtual IPs and Unbound DNS. Leave **Users and Groups** out: it replaces the secondary's accounts with the primary's, which would delete the sync account unless the primary has it too. Both firewalls must use the same web interface protocol and port. Leave **Synchronize all states via** unset, because it only helps when both firewalls are always on.
3. On the primary, go to **System → High Availability → Status** and synchronize. **Check:** the primary's rules and aliases appear on the secondary.

**Never enter synchronization settings on the secondary.** It could then overwrite the primary. Interfaces, VLANs and the bond are not copied, so make those changes on both by hand.

### Routine maintenance

1. Start the secondary with its `igc0` cable unplugged, and enter the passphrase.
2. Make changes on the primary, then synchronize.
3. Update the secondary's firmware. It needs internet access through the primary for this. **Not yet tested:** in **System → Gateways → Configuration** on the secondary, add a gateway on MGMT with the primary's management address, **Upstream Gateway** off, and a higher **Priority** number than both internet gateways.
4. Run `zpool scrub zroot`, download a fresh configuration backup, and shut the secondary down.

Do this regularly. The secondary can only replace the primary with the settings and firmware it last received.

## If the primary fails

The network is down until you finish these steps, so keep a printed copy with the servers.

1. **Turn the primary off completely**, so that it cannot come back halfway through.
2. Plug the secondary's own cable from the MikroTik switch into its `igc0`. It carries both connections, so nothing has to move from the primary.
3. Turn on the secondary and enter its encryption passphrase at the console. If you need the console menu, log in as your administrator and run `sudo /usr/local/sbin/opnsense-shell`.
4. In **Interfaces → Virtual IPs → Status**, check that every shared address is MASTER.
5. Check that WAN and WAN2 have addresses in **Interfaces → Overview**. If one does not, restart that provider's equipment. Cable modems often only accept the device they saw first after starting, so expect to restart the Xfinity modem.
6. Test the internet from a device on a VLAN. Existing connections drop, but devices do not need new settings.

### Going back to the primary

1. Shut the secondary down.
2. Unplug the cable from the secondary's `igc0`.
3. Turn on the primary, enter its passphrase and repeat the checks above, restarting the modem if needed.
4. Make any changes you made on the secondary again on the primary. The next synchronization overwrites them.

**Do not start the primary while the secondary is in charge.** It takes over the shared addresses straight away, and both firewalls compete for the internet connections.

**Test the whole takeover once, at a quiet time,** before relying on it.

## Sources

- [Setup wizard](https://docs.opnsense.org/manual/wizard.html), [VLAN and LAGG setup](https://docs.opnsense.org/manual/how-tos/vlan_and_lagg.html), [devices](https://docs.opnsense.org/manual/other-interfaces.html) and [interface settings](https://docs.opnsense.org/manual/interfaces_settings.html)
- [Administration settings](https://docs.opnsense.org/manual/settingsmenu.html), [DHCP](https://docs.opnsense.org/manual/dhcp.html), [firewall rules](https://docs.opnsense.org/manual/firewall.html), [snapshots](https://docs.opnsense.org/manual/snapshots.html) and [backups](https://docs.opnsense.org/manual/backups.html)
- [Two internet connections](https://docs.opnsense.org/manual/how-tos/multiwan.html) and [gateways](https://docs.opnsense.org/manual/gateways.html)
- [High availability](https://docs.opnsense.org/manual/hacarp.html) and [CARP setup](https://docs.opnsense.org/manual/how-tos/carp.html)
- OPNsense 26.7 source: [console interface assignment](https://github.com/opnsense/core/blob/stable/26.7/src/etc/inc/console.inc) and [anti-lockout rule](https://github.com/opnsense/core/blob/stable/26.7/src/etc/inc/filter.lib.inc), and [account handling](https://github.com/opnsense/core/blob/stable/26.7/src/etc/inc/auth.inc)
- OPNsense 26.7 kernel source: [handling of 169.254 addresses](https://github.com/opnsense/src/blob/stable/26.7/sys/netinet/ip_input.c)
- OPNsense 26.7 source for the sync account: [login check](https://github.com/opnsense/core/blob/stable/26.7/src/www/xmlrpc.php), [privilege definition](https://github.com/opnsense/core/blob/stable/26.7/src/opnsense/mvc/app/models/OPNsense/Core/ACL/ACL.xml) and [what a sync may change](https://github.com/opnsense/core/blob/stable/26.7/src/etc/inc/xmlrpc/legacy.inc)
- [Root password reset](https://docs.opnsense.org/troubleshooting/password_reset.html)
- [Dnsmasq with two firewalls](https://docs.opnsense.org/manual/dnsmasq.html): separate ranges and the reply delay
- The address plan, the manual takeover steps, the firewall rule set and the switch advice beyond the VLAN guide are general practice, not taken from OPNsense's documentation
