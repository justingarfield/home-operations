# OPNsense installed plugins

_Last updated: January 2, 2027_

This file lists the plugins shown in OPNsense under **System → Firmware → Plugins**. Setup steps are in the [OPNsense configuration runbook](opnsense-configuration-runbook.md).

**This list may be incomplete.** It was taken from a screenshot that ends at `os-udpbroadcastrelay`, so any plugins further down are not recorded yet.

**This repository is public,** so version numbers are left out. They also change with updates. The Plugins page shows the current ones.

## Installed

| Plugin | Purpose | Tier |
| --- | --- | --- |
| `os-c-icap` | Connects the web proxy with a virus scanner | 3 |
| `os-clamav` | Antivirus engine for detecting malicious threats | 3 |
| `os-dmidecode` | Shows hardware information on the dashboard | 3 |
| `os-frr` | The FRRouting routing protocol suite | 2 |
| `os-haproxy` | TCP/HTTP load balancer | 3 |
| `os-isc-dhcp` | ISC DHCPv4/v6 server | 2 |
| `os-maltrail` | Malicious traffic detection system | 3 |
| `os-mdns-repeater` | Passes multicast DNS between networks | 3 |
| `os-nginx` | Nginx HTTP server and reverse proxy | 3 |
| `os-node_exporter` | Prometheus exporter for machine metrics | 3 |
| `os-redis` | Redis database | 3 |
| `os-squid` | Caching web proxy | 3 |
| `os-theme-rebellion` | Dark theme | 3 |
| `os-udpbroadcastrelay` | Controls udpbroadcastrelay processes | 3 |

All of these come from the `OPNsense` repository.

**Tier** is the [support level](https://docs.opnsense.org/support.html): 2 is supplemental, 3 is community supported, and 4 is development or unknown.

## Missing

| Plugin | Tier |
| --- | --- |
| `os-sensei-agent` | 4 |

"Missing" means the OPNsense configuration lists the plugin, but it is not installed.
