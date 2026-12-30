# Two-Site Company Network (Packet Tracer Capstone)

**Author:** Anam Parwez  |  **Tool:** Cisco Packet Tracer  |  **Status:** Phase 1 complete (network + hardening)

A small company network with a Head Office (HQ) and a Branch Office (BR), each connected to an ISP.
Departments are separated by VLANs, and access between them is controlled with ACLs.
Phase 1 added device hardening: SSH, port security, and shutdown of unused ports.

![Topology](topology.png)

## What is in this project

| Area | What was done |
|---|---|
| Switching | VLANs 10 (Staff), 20 (Guest), 30 (Server, HQ only); trunk between switch and router |
| Inter-VLAN routing | Router-on-a-stick (sub-interfaces `g0/0.10`, `.20`, `.30` on HQ-R, `.10`, `.20` on BR-R) |
| IP assignment | DHCP for Staff and Guest on both sites; HQ-Server uses a static IP |
| Routing / Internet | OSPF (process 1) between HQ-R and BR-R (neighbor state FULL); PAT (NAT overload) on both routers using standard ACL 1 (`10.1.0.0/16` at HQ, `10.2.0.0/16` at BR), translating to the ISP-facing addresses `203.0.113.2` (HQ-R) and `203.0.113.6` (BR-R) |
| Access control | Extended ACLs `GUEST-HQ` and `GUEST-BR`: Guest cannot reach internal `10.0.0.0/8`; DHCP and internet still allowed |
| Management security | SSH v2 only (no Telnet), `enable secret`, encrypted passwords, login banner, SSH allowed only from the Staff network (`access-class SSH-ADMIN` on VTY) |
| Layer 2 security | Port security (sticky, max 1 MAC, violation `shutdown`) on used ports; unused ports shut down |

## Addressing

### VLANs

| VLAN | Name | Site | Subnet | Gateway |
|---|---|---|---|---|
| 10 | Staff | HQ | 10.1.10.0/24 | 10.1.10.1 |
| 20 | Guest | HQ | 10.1.20.0/24 | 10.1.20.1 |
| 30 | Server | HQ | 10.1.30.0/24 | 10.1.30.1 |
| 10 | Staff | BR | 10.2.10.0/24 | 10.2.10.1 |
| 20 | Guest | BR | 10.2.20.0/24 | 10.2.20.1 |

### Router interfaces

| Device | Interface | IP | Connects to |
|---|---|---|---|
| HQ-R | g0/1 | 10.0.0.1 | BR-R |
| HQ-R | g0/2 | 203.0.113.2 | ISP-R |
| BR-R | g0/1 | 10.0.0.2 | HQ-R |
| BR-R | g0/2 | 203.0.113.6 | ISP-R |
| ISP-R | g0/0 | 198.51.100.1 | Web Server |
| ISP-R | g0/1 | 203.0.113.1 | HQ-R |
| ISP-R | g0/2 | 203.0.113.5 | BR-R |

HQ-Server: `10.1.30.10/24`, gateway `10.1.30.1` (static).

### Switch ports

| Switch | Ports | Use |
|---|---|---|
| HQ-SW | Fa0/1, Fa0/2 | Staff (VLAN 10) |
| HQ-SW | Fa0/3 | Guest (VLAN 20) |
| HQ-SW | Fa0/4 | Server (VLAN 30) |
| HQ-SW | Gig0/1 | Trunk to HQ-R |
| BR-SW | Fa0/1 | Staff (VLAN 10) |
| BR-SW | Fa0/2 | Guest (VLAN 20) |
| All others | | Shut down |

## Security design

- **Guest isolation:** Guest users get an IP and internet access, but cannot reach any internal `10.x.x.x` network. ACLs are applied inbound on the Guest sub-interface (close to the source).
- **Management access:** only SSH, only from the Staff network. This is enforced on the VTY lines, so it also covers the router's ISP-side address.
- **Port security:** each used access port learns one MAC address; a second device puts the port in `err-disabled`.

## Tests

16 tests, all passing. Full table: [docs/tests.md](docs/tests.md)

## Troubleshooting log

Problems found during testing and how they were fixed: [docs/troubleshooting-log.md](docs/troubleshooting-log.md)

## Repository layout

```
.
├── README.md
├── topology.png
├── capstone.pkt
├── docs/
│   ├── tests.md
│   └── troubleshooting-log.md
└── configs/          # running-config of every device (passwords removed)
```

## How to reproduce

1. Open `capstone.pkt` in Cisco Packet Tracer.
2. Passwords in the configs are replaced with `<hidden>`; set your own `enable secret` and SSH user before testing.
3. Run the tests in `docs/tests.md` from the PCs.

## What I learned

- ACLs are stateless: a rule that blocks Guest to Staff also blocks the reply to a Staff ping. This needed an explicit `echo-reply` rule.
- Restricting management access on the VTY lines is safer than relying on an interface ACL alone.
- Take a baseline before changing anything, and keep a test table for every change.
- OSPF and NAT can be checked quickly: `show ip ospf neighbor`, `show ip route ospf`, `show ip nat translations`.
- Save the configuration after every change (`copy running-config startup-config`).

## Next phases

Windows Server and Active Directory, a helpdesk (ticketing) system, Python automation for config backup, monitoring, and CI checks on the configs.
