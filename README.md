# Network Troubleshooting Labs

A collection of hands-on Cisco Packet Tracer troubleshooting exercises. Each lab documents the observed symptoms, diagnostic commands, evidence, root cause, configuration correction, and verification.

## Labs

### 1. OSPF Multi-Router Troubleshooting

[Open the OSPF lab](./OSPF/README.md)

Five-router OSPF environment covering:
- OSPF network-type mismatch on a point-to-point transit link.
- Hello and Dead timer mismatch preventing neighbor adjacency.
- Static default-route configuration and OSPF default-route origination.
- Verification of learned routes, OSPF neighbor states, syslog transitions, and the link-state database.
- End-to-end ping and traceroute testing to an external destination.

### 2. Inter-VLAN Routing Troubleshooting

[Open the Inter-VLAN lab](./INTER%20VLAN/README.md)

Two-network switching and router-on-a-stick troubleshooting covering:
- Incorrect access-port VLAN assignment.
- Incorrect router subinterface IP address for a VLAN.
- Switch uplink not configured as a trunk.
- Verification using VLAN tables, interface status, and before-and-after PC ping tests.

## Troubleshooting approach

The write-ups follow a consistent workflow:

**Symptom → Evidence → Root Cause → Correction → Verification**

The focus is on showing the actual diagnostic process and supporting conclusions with captured device output and connectivity tests, rather than listing configuration commands without context.

More scenarios will be added as they are completed.
