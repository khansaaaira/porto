# Project Case Study — Small Office Network Infrastructure

**Owner:** Khansa Humaira  
**Area:** Teknik Jaringan Komputer dan Telekomunikasi (TJKT)  
**Project type:** Personal lab simulation  
**Platform:** Cisco Packet Tracer  
**Status:** Design / lab build — update after implementation

## 1. Background

A small office needs a structured local network for its Admin and Operations teams, while providing limited connectivity for Guest devices. The network should be segmented, easy to manage, and supported by basic network services.

This project models the scenario in Cisco Packet Tracer. All device names, IP addresses, and services are fictional and intended for a personal learning lab.

## 2. Objectives

1. Separate logical networks using VLANs.
2. Configure 802.1Q trunk links between the router and switches.
3. Enable inter-VLAN routing with Router-on-a-Stick.
4. Provide automatic IPv4 configuration through DHCP.
5. Configure internal DNS and an external HTTP test server.
6. Configure a default route and NAT overload for outbound connectivity.
7. Restrict Guest access to internal subnets using an extended ACL.
8. Verify each requirement and document troubleshooting cases.

## 3. Logical design

| VLAN | Name | Subnet | Default gateway |
|---:|---|---|---|
| 10 | ADMIN | 192.168.10.0/24 | 192.168.10.1 |
| 20 | OPERASIONAL | 192.168.20.0/24 | 192.168.20.1 |
| 30 | GUEST | 192.168.30.0/24 | 192.168.30.1 |
| 40 | SERVER | 192.168.40.0/24 | 192.168.40.1 |
| 99 | MANAGEMENT | 192.168.99.0/24 | 192.168.99.1 |

WAN and external test network use documentation-only IP ranges:

- R1 WAN: `203.0.113.2/30`
- ISP router: `203.0.113.1/30`
- External test server: `198.51.100.10/24`
- ISP LAN gateway: `198.51.100.1/24`

## 4. Planned technologies

- VLAN and access/trunk port configuration
- 802.1Q tagging
- Router-on-a-Stick
- DHCP pools for client VLANs
- Internal DNS record for `portal.kantor.lab`
- Static default route
- NAT overload (PAT)
- Extended ACL for Guest network restrictions

## 5. Verification plan

| Test | Expected result | Actual result | Status | Evidence |
|---|---|---|---|---|
| Admin DHCP lease | Address from 192.168.10.0/24 | To be completed | Not tested | To be added |
| Operations DHCP lease | Address from 192.168.20.0/24 | To be completed | Not tested | To be added |
| Guest DHCP lease | Address from 192.168.30.0/24 | To be completed | Not tested | To be added |
| Client to own gateway | Ping succeeds | To be completed | Not tested | To be added |
| Guest to restricted internal subnet | Access denied | To be completed | Not tested | To be added |
| DNS lookup | portal.kantor.lab resolves | To be completed | Not tested | To be added |
| External HTTP access | Allowed client opens test page | To be completed | Not tested | To be added |

## 6. Troubleshooting log

Create one entry for every issue actually encountered. Do not invent incidents.

### Incident template

- **Incident ID:**
- **Date:**
- **Symptom:**
- **Impact:**
- **Checks performed:**
- **Root cause:**
- **Corrective action:**
- **Verification after fix:**
- **Evidence:**

## 7. Deliverables

- Packet Tracer simulation file (`.pkt`)
- Router and switch configuration exports / notes
- VLAN and IP addressing plan
- Network topology diagram
- Completed verification matrix
- Troubleshooting log
- Final technical report in PDF

## 8. Scope and limitations

This is a learning simulation, not a production deployment. The design does not represent an actual company's network. Wireless access points, high availability, monitoring, centralized authentication, backup strategy, and production security hardening are outside the initial scope.

## 9. Conclusion

Complete this section only after implementation. Summarize which requirements worked, what needed troubleshooting, and what would be improved in a future version.
