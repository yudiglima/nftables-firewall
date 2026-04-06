# 🔥 Firewall — nftables

> Host-based firewall with allowlist policy, multicast filtering and real-time block logging — running natively on Arch Linux.

![nftables](https://img.shields.io/badge/nftables-firewall-orange?style=for-the-badge&logo=linux&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Arch Linux](https://img.shields.io/badge/Arch_Linux-1793D1?style=for-the-badge&logo=arch-linux&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-green?style=for-the-badge)

---

## Overview

**nftables Firewall** implements a host-based packet filtering policy on Arch Linux using nftables — the modern replacement for iptables in the Linux kernel. The ruleset follows a **default-deny** approach: all inbound traffic is dropped unless explicitly allowed, and suspicious outbound connections to known reverse shell ports are logged and blocked.

The firewall is managed as a systemd service and persists across reboots.

---

## Policy

| Direction | Default policy | Exceptions |
|-----------|---------------|------------|
| Input | DROP | Loopback, established connections, ICMP, SSH (LAN only), DNS/Pi-hole, Grafana, Prometheus |
| Output | ACCEPT | Blocks outbound to known reverse shell ports (4444, 6666, 1337, 31337) |
| Forward | DROP | None |

---

## Architecture

```mermaid
graph TD
    A[Inbound packet] --> B{ct state\nestablished/related?}
    B -->|Yes| C[✅ Accept]
    B -->|No| D{Loopback\nor ICMP?}
    D -->|Yes| C
    D -->|No| E{Source in\nlocal_network?}
    E -->|No| G[📝 Log + DROP]
    E -->|Yes| F{Port in\nallowlist?}
    F -->|Yes| C
    F -->|No| G
```

---

## Ruleset

```nft
table inet filter {

    set local_network {
        type ipv4_addr
        flags interval
        elements = { 192.168.15.0/24 }
    }

    chain input {
        type filter hook input priority filter; policy drop;

        ct state invalid drop
        ct state { established, related } accept
        iif lo accept
        meta l4proto { icmp, ipv6-icmp } accept

        # services allowed from local network only
        ip saddr @local_network tcp dport 22   accept  # SSH
        ip saddr @local_network udp dport 53   accept  # Pi-hole DNS
        ip saddr @local_network tcp dport 53   accept  # Pi-hole DNS
        ip saddr @local_network tcp dport 8080 accept  # Pi-hole admin
        ip saddr @local_network tcp dport 3000 accept  # Grafana
        ip saddr @local_network tcp dport 9090 accept  # Prometheus

        log prefix "[nftables BLOCKED IN] " flags all
        drop
    }

    chain output {
        type filter hook output priority filter; policy accept;

        # block known reverse shell / C2 ports
        tcp dport { 1337, 4444, 6666, 31337 } log prefix "[nftables SUSPECT OUT] " flags all drop
    }

    chain forward {
        type filter hook forward priority filter; policy drop;
    }
}
```

---

## Setup

### 1. Install nftables

```bash
sudo pacman -S nftables
```

### 2. Apply the ruleset

```bash
sudo cp nftables.conf /etc/nftables.conf
sudo nft -f /etc/nftables.conf
```

Verify the rules were loaded:

```bash
sudo nft list ruleset
```

### 3. Enable as systemd service

```bash
sudo systemctl enable --now nftables
sudo systemctl status nftables
```

> **Note:** nftables runs as a `oneshot` systemd service — it loads the rules and exits. `inactive (dead)` status is normal and expected. The rules remain active in the kernel.

### 4. Adjust network range

Edit `nftables.conf` and update `local_network` to match your subnet:

```bash
ip route  # find your network range
```

---

## Usage

**Reload rules after changes:**
```bash
sudo nft -f /etc/nftables.conf
```

**Watch blocked connections in real time:**
```bash
sudo journalctl -k -f | grep "nftables BLOCKED"
```

**View recent blocked connections:**
```bash
sudo journalctl -k | grep "nftables BLOCKED" | tail -20
```

**Check active ruleset:**
```bash
sudo nft list ruleset
```

**Temporarily allow a port (without editing the file):**
```bash
sudo nft add rule inet filter input tcp dport 8443 accept
```

---

## Validation

### Test blocked port from local machine
```bash
nc -zv 192.168.15.22 8888 2>&1
# Expected: No route to host (packet dropped by firewall)
```

### Test from mobile device
Access `http://192.168.15.22:9999` from a browser on any device connected to the network. The connection will time out and the device's IP will appear in the kernel log:

```bash
sudo journalctl -k | grep "nftables BLOCKED" | grep "YOUR_DEVICE_IP"
```

### Sample log output
```
kernel: [nftables BLOCKED IN] IN=wlp4s0 SRC=192.168.15.20 DST=192.168.15.22
        PROTO=UDP SPT=5353 DPT=5353
```

This shows a device at `192.168.15.20` attempting mDNS discovery — blocked because multicast traffic is not in the allowlist.

---

## Troubleshooting

**Module `ip_tables` not found**
> Recent Arch Linux kernels may not include legacy iptables modules. Boot into the LTS kernel: `sudo pacman -S linux-lts linux-lts-headers`, then select it in GRUB. The nftables module itself is built into the mainline kernel — the issue only affects Docker, which depends on iptables for NAT.

**Service shows `inactive (dead)`**
> This is normal for nftables. It is a oneshot service — it loads rules and exits. Verify rules are active with `sudo nft list ruleset`.

**SSH locked out after applying rules**
> The ruleset allows SSH only from `local_network`. If you're connecting from outside that range, temporarily disable the firewall: `sudo systemctl stop nftables && sudo nft flush ruleset`.

**Docker stops working after enabling nftables**
> Docker requires the `ip_tables`, `iptable_nat`, and `br_netfilter` kernel modules. Load them: `sudo modprobe ip_tables iptable_nat br_netfilter`. Add to `/etc/modules-load.d/docker.conf` for persistence.

---

## Security value

From a defense-in-depth perspective, this firewall operates at the **network layer** of the host:

- **Reduces attack surface** — only explicitly needed ports are open; everything else is silently dropped
- **Detects lateral movement** — any device on the network attempting to connect to unexpected ports is logged
- **Blocks C2 beaconing** — outbound connections to common reverse shell ports (4444, 6666) are blocked and logged
- **Complements Pi-hole** — Pi-hole blocks at DNS layer; nftables blocks at network layer. A malware using hardcoded IPs (bypassing DNS) is still stopped by the firewall if targeting blocked ports

---

## Skills Demonstrated

- Packet filtering with nftables (modern Linux netfilter framework)
- Default-deny security policy design
- Network set-based allowlisting (`set local_network`)
- Stateful connection tracking (`ct state`)
- Kernel-level logging with structured log prefixes
- systemd service management (oneshot pattern)
- Defense in Depth — integration with Pi-hole DNS filtering and Prometheus monitoring

---

## Related Projects

This project is part of a homelab cybersecurity portfolio built in preparation for the **MS Cybersécurité des Infrastructures et des Données** at Télécom SudParis.

Other projects in the series:
- [x] Network Watcher — real-time device detection with Telegram alerts
- [x] Network Dashboard — Grafana + Prometheus monitoring stack
- [x] Secure DNS — Pi-hole with query logging and malware blocking
- [x] Firewall — nftables with allowlists and block logging
- [x] DevSecOps Pipeline — automated security scanning with GitHub Actions
- [ ] IDS — Suricata with port scan detection
- [ ] SIEM — Wazuh for centralized log analysis
- [ ] Honeypot — Cowrie SSH trap
- [ ] AWS IAM lab — least privilege and role management
- [ ] AWS GuardDuty — cloud threat detection

---

## License

MIT
