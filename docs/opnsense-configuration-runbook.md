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
| 4. Plan and check the interfaces | | |
| 5. LACP bond | | |
| 6. VLANs | | |
| 7. Management access | | |
| 8. DHCP and DNS | | |
| 9. Firewall rules | | |
| 10. Maintenance settings | | |
| 11. Backup and final checks | | |

Steps 1 to 3 have been carried out. Steps 4 to 11 are the plan, checked against the OPNsense 26.7 documentation and source code but not yet tried on these servers.

## Before you start

- [ ] Someone can reach the server's monitor and keyboard. Every reboot stops at the disk encryption passphrase, and the console is the way back in if a network change locks you out.
- [ ] A laptop is connected to the port that carries the web interface.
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
| `igc0` (2.5 Gbps) | WAN | WAN |
| 4 × SFP+, starting at `ixl0` | LACP bond `lagg0`, carrying the VLANs as tagged traffic | No. Neither the ports nor `lagg0` itself |
| `bge0` (1 Gbps) | Management, on an untagged switch port | LAN, renamed to MGMT |
| `bge1` (1 Gbps) | Free. Possible direct link between the two firewalls | Not yet |

Management belongs on the interface OPNsense calls **LAN** because the automatic anti-lockout rule, which always allows the web interface and SSH, applies to LAN when it exists. You can change the description to MGMT; the rule follows the interface, not its name.

The management VLAN stays off the bond to the firewalls, because OPNsense should not have the same network on two interfaces.

### Address plan

Decide this before creating VLANs. If both firewalls are on at once with the same VLAN addresses, they conflict. Reserving three addresses per VLAN avoids renumbering later:

| Address | Use |
| --- | --- |
| `.1` | Shared gateway address, if you set up failover |
| `.2` | Primary |
| `.3` | Secondary |

Copy this worksheet to a private place and fill it in there:

| VLAN name | Tag | Network | Primary | Secondary | Gateway | DHCP range | May reach |
| --- | --- | --- | --- | --- | --- | --- | --- |
| | | | | | | | |

### Check the assignments

Go to **Interfaces → Assignments** and compare them with the target layout.

**Avoid the console's 1) Assign interfaces from here on.** It removes every optional interface you do not enter again, sets WAN back to DHCP, and clears all bonds or VLANs if you answer yes to those questions. Use the web interface instead, and keep the console for emergencies.

**Check:** WAN is `igc0`, LAN is `bge0`, and no `ixl` port or `lagg0` is assigned.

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

Create and test one VLAN before adding the rest. **Create them in the same order on both firewalls.** OPNsense numbers them `opt1`, `opt2` and so on, and settings copied between the two only fit if those numbers match.

**Check:** a device with a static address in the VLAN appears in **Interfaces → Diagnostics → ARP Table** on the right interface after you ping the firewall from it. The ping itself fails until Step 9, because a new interface has no rules allowing traffic in.

## Step 7: Management access

1. In **System → Access → Users**, add a personal administrator in the `admins` group. Paste your SSH public key into **Authorized keys**, and choose a login shell if you will use SSH.
2. In **System → Settings → Administration**, set:

   | Option | Value |
   | --- | --- |
   | Protocol | HTTPS |
   | Web GUI Listen Interfaces | All, the recommended default. Firewall rules restrict access instead |
   | Secure Shell Server | On only if you will use it |
   | Permit root user login | Off |
   | Permit password login | Off, so that only keys work |
   | Password protect the console menu | On |

3. In **Firewall → Settings → Advanced**, leave **Disable anti-lockout** unticked.

**Check:** before closing your current session, log in as the new user in a private browser window and over SSH. Keep the root password for the console.

## Step 8: DHCP and DNS

OPNsense uses **Dnsmasq** for DHCP by default and recommends it below about 1,000 devices. **Unbound** answers DNS queries.

1. **Make sure nothing else hands out addresses on the VLAN.** Two DHCP servers on one network cause faults that are hard to trace.
2. In **Services → Dnsmasq DNS & DHCP → General**, add the VLAN interfaces to **Interface**, and leave **DHCP register firewall rules** on so that DHCP works without a rule of your own.
3. In **DHCP ranges**, add a range for each VLAN. Leave out the addresses reserved in Step 4.
4. In **DHCP ranges**, check for leftover ranges from the wizard or first boot, such as `192.168.1.100` to `192.168.1.199`. Delete any you do not want.
5. In **Services → Unbound DNS → General**, check that the resolver is enabled.

**Check:** after Step 9, a device on each VLAN gets an address in the right range, and the firewall's address in that VLAN as its gateway and DNS server.

If you add a shared gateway address later, DHCP must hand out that address instead.

## Step 9: Firewall rules

A new VLAN interface has no rules, so everything its devices send is blocked. Only LAN starts with a rule that allows everything.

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

## Still to decide

**How the two firewalls take over from each other.** The plan is for the primary to stay on, and for the secondary to start only for changes or after a failure. Settle this before configuring the primary:

- **Manual takeover:** you start the secondary and enter its passphrase when the primary fails. This fits the plan, but the network is down until you do.
- **Automatic failover (CARP):** the shared gateway address moves by itself, but only if the secondary is already running and unlocked.

Either way:

- **Do not run both with the same addresses.** This includes restoring one firewall's backup onto the other.
- **WAN:** the usual CARP design needs three public addresses. With one address from the provider, only one firewall can use it at a time, so keep the secondary's WAN cable unplugged while the primary is online.
- **Copying settings:** **System → High Availability** can push changes from the primary to the secondary while both are on. Set this up on the primary only.

## Sources

- [Setup wizard](https://docs.opnsense.org/manual/wizard.html), [VLAN and LAGG setup](https://docs.opnsense.org/manual/how-tos/vlan_and_lagg.html), [devices](https://docs.opnsense.org/manual/other-interfaces.html) and [interface settings](https://docs.opnsense.org/manual/interfaces_settings.html)
- [Administration settings](https://docs.opnsense.org/manual/settingsmenu.html), [DHCP](https://docs.opnsense.org/manual/dhcp.html), [firewall rules](https://docs.opnsense.org/manual/firewall.html), [snapshots](https://docs.opnsense.org/manual/snapshots.html) and [backups](https://docs.opnsense.org/manual/backups.html)
- [High availability](https://docs.opnsense.org/manual/hacarp.html) and [CARP setup](https://docs.opnsense.org/manual/how-tos/carp.html)
- OPNsense 26.7 source: [console interface assignment](https://github.com/opnsense/core/blob/stable/26.7/src/etc/inc/console.inc) and [anti-lockout rule](https://github.com/opnsense/core/blob/stable/26.7/src/etc/inc/filter.lib.inc)
- The address plan, the firewall rule set and the switch advice beyond the VLAN guide are general practice, not taken from OPNsense's documentation
