# Lab Architecture

## Overview

This lab simulates a common network scenario where an attacker gains
a Man-in-the-Middle (MITM) position between a client and a web server.

The architecture is intentionally simple to clearly demonstrate
how transport-layer security affects session confidentiality.

---

## Systems

| System | Role |
|------|------|
| Web Server | Hosts a vulnerable web application |
| Client | Authenticates to the web application |
| Attacker | Intercepts and inspects network traffic |

---

## Network Design

- All systems run as virtual machines
- Connected via an internal virtual network
- No external routing or NAT
- Traffic visibility limited to lab systems only

All HTTPS communication within the lab uses a self-signed certificate,
reflecting common practices in isolated and internal environments.

---

## Topology Diagram

📐 *Network topology illustration:*
 
> ![DIAGRAM PLACEHOLDER](diagrams/mitm-topology.png)

The diagram shows traffic flowing from the client through the attacker-controlled
interception point before reaching the web server.
