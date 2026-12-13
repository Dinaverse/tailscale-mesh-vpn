# 🔐 Tailscale Mesh VPN: Zero-Config Remote Access Across the Lab

> *How a flat, full-mesh WireGuard overlay ties every physical and virtual node in the lab together, with no port-forwarding and no subnet routers.*

---

## 📋 Overview

| Field | Detail |
|---|---|
| **Stack** | Tailscale (WireGuard-based mesh VPN), DERP relay fallback |
| **Topology** | Full mesh, every device peers directly; no subnet router, no exit node |
| **Scope** | Lab infrastructure nodes (hypervisor, VMs/LXCs, workstations, network appliances) |
| **Status** | ✅ Active, in daily use |

This lab runs entirely behind a home router with no inbound ports forwarded for remote access. Every physical and virtual node, the Proxmox hypervisor, its guest VMs and containers, the workstation used to administer it, and a couple of remote work boxes, joins the same Tailscale tailnet instead. That gives every device a stable, routable address reachable from anywhere, authenticated by device enrollment rather than a firewall rule.

---

## 🗺️ Why a Mesh, Not a Hub-and-Spoke VPN

A traditional VPN setup puts one box in the middle (a VPN server/concentrator) and routes all traffic through it. Tailscale instead gives every enrolled device a direct peer-to-peer tunnel to every other device it's authorized to reach:

- **Direct connection first.** Tailscale attempts NAT traversal (STUN-style hole punching) so two devices on different networks talk to each other directly, without a middle hop, whenever the NAT types involved allow it.
- **DERP relay fallback.** When direct hole-punching fails (symmetric NAT, restrictive firewalls), traffic falls back to Tailscale's own relay infrastructure (DERP), encrypted end-to-end the whole time, just routed rather than direct. This lab's nearest DERP region consistently resolves to the US East Coast.
- **No subnet router, no exit node configured.** Every lab host runs its own Tailscale client directly rather than having one gateway box advertise routes for the others. Simpler to reason about, at the cost of needing the client installed on each node individually rather than just once at a router.

## 🖥️ Lab Nodes on the Tailnet

| Node | Role | Notes |
|---|---|---|
| Kali Station | Primary workstation | Admin/audit box, SSH jump host for the rest of the lab |
| Proxmox host (`dina`) | Hypervisor | Runs every VM/LXC below; see [proxmox-homelab-setup](https://github.com/Dinaverse/proxmox-homelab-setup) |
| OMV VM | NAS / media storage | USB-passthrough drive, intermittent reachability under load; see [lab-troubleshooting](https://github.com/Dinaverse/lab-troubleshooting) |
| Arch Cluster | Compute node | GPU/LLM workloads; see [arch-linux-multi-gpu-llm](https://github.com/Dinaverse/arch-linux-multi-gpu-llm) |
| Raspberry Pi (`pi-hole`) | DNS sinkhole + Corosync QDevice tiebreaker | Lightweight always-on node |
| CT106 (`openjarvis`) | LLM inference container | Ollama + Phi-3.5; see [jarvis-homelab](https://github.com/Dinaverse/jarvis-homelab) |
| opnsense | Firewall / router VM | Edge of the virtual network, inside Proxmox |
| Remote work nodes (`canwork164`, `canwork189`) | Secondary access points | Reachable the same way as everything else on the tailnet, no VPN client reconfiguration needed when switching locations |

Real Tailscale addresses aren't published here; where an address matters for context in another repo's diagrams, it's shown as a placeholder (e.g. `<PROXMOX_HOST_TAILSCALE_IP>`), consistent with how the rest of this portfolio handles infrastructure addresses.

## 🔑 Design Decisions

- **MagicDNS over hardcoded IPs.** Every node resolves by hostname on the tailnet automatically; nothing in scripts or configs should ever hardcode a Tailscale IP that could change if a device re-enrolls.
- **Device approval required.** New devices don't join silently; each has to be approved from the tailnet admin console before it can reach anything.
- **No Funnel/public Serve exposure.** Nothing on this tailnet is deliberately exposed to the public internet through Tailscale's own Funnel feature; the one service that is reachable from outside the tailnet (the J.A.R.V.I.S. HUD's Ollama endpoint) goes through an explicit `iptables` DNAT rule on the Proxmox host instead, documented in [jarvis-homelab](https://github.com/Dinaverse/jarvis-homelab).
- **Per-process VPN isolation where it matters.** A separate, unrelated VPN client (for torrenting) runs scoped to a single process rather than system-wide, so it can't interfere with or leak onto the Tailscale interface; full writeup in [lab-troubleshooting](https://github.com/Dinaverse/lab-troubleshooting).

## 🧯 Related Incidents

Two real failures traced back to this mesh are documented in depth in the [lab-troubleshooting](https://github.com/Dinaverse/lab-troubleshooting) collection rather than duplicated here:

- **WSL2 + Tailscale MTU blackhole**, traffic silently dropped rather than erroring, traced to an MTU mismatch between WSL2's virtual NIC and the Tailscale interface.
- **Per-process VPN isolation for qBittorrent**, keeping an unrelated VPN client from fighting with the Tailscale route table.

---

*Part of the [Dinaverse](https://github.com/Dinaverse/Dinaverse) portfolio, documenting the real networking layer underneath every other repo here.*

## License

See [LICENSING.md](LICENSING.md) for the exact scope.
