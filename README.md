# Building a Secure 2-Tier Web Application on Azure


## Live Website

[watch the video](www)

---

## Overview

This lab walks through deploying a classic **Infrastructure-as-a-Service (IaaS)** 2-tier architecture on Azure. I will build a simple two-server setup on Azure; one server that handles web traffic(front-end) and a privately isolated database server(backend). The goal is to enforce network-layer access controls using Network Security Groups (NSGs) to ensure the database is never directly reachable from the internet.

Project goals

- Deploy a segmented Azure Virtual Network with multiple subnets
- Provision Linux VMs into specific subnets with controlled inbound rules
- Isolate a backend server by removing its public IP
- Write an NSG inbound rule scoped to a specific CIDR source
- Validate internal VNet connectivity using a jump host pattern
  
---

## Architecture

```
                        ┌─────────────────────────────────────────────┐
                        │         vnet-lab02  (10.0.0.0/16)           │
                        │                   East US                   │
                        │                                             │
    [ Internet ]  ──────┤──►  ┌───────────────────────────────-──┐    │
    HTTP / SSH          │     │  snet-web  (10.0.1.0/24)         │    │
                        │     │  PUBLIC SUBNET                   │    │
                        │     │                                  │    │
                        │     │   ┌────────────────────────┐     │    │
                        │     │   │  vm-web-01              │    │    │
                        │     │   │  Ubuntu 20.04 LTS       │    │    │
                        │     │   │  Public IP assigned     │    │    │
                        │     │   │  Ports: 80, 22 open     │    │    │
                        │     │   └──────────┬─────────────┘     │    │
                        │     └──────────────┼────────────────-──┘    │
                        │                   │ Internal VNet traffic   │
                        │     ┌─────────────▼────────────────--──┐    │
                        │     │  snet-db   (10.0.2.0/24)         │    │
                        │     │  PRIVATE SUBNET                  │    │
                        │     │                                  │    │
                        │     │   ┌────────────────────────┐     │    │
                        │     │   │  vm-db-01               │    │    │
                        │     │   │  Ubuntu 20.04 LTS       │    │    │
                        │     │   │  No public IP           │    │    │
                        │     │   │  Private IP: 10.0.2.4   │    │    │
                        │     │   └────────────────────────┘     │    │
                        │     │                                  │    │
                        │     │   [NSG] Allow-Web-Subnet         │    │
                        │     │   Source: 10.0.1.0/24 only       │    │
                        │     └──────────────────────────────────┘    │
                        └─────────────────────────────────────────────┘
```

### Traffic Flow Summary

| Source | Destination | Port(s) | Allowed? |
|---|---|---|---|
| Internet | vm-web-01 | 80 (HTTP), 22 (SSH) | ✅ Yes |
| Internet | vm-db-01 | Any | ❌ No (no public IP) |
| vm-web-01 (10.0.1.0/24) | vm-db-01 | Any | ✅ Yes (NSG rule) |
| Any other source | vm-db-01 | Any | ❌ Denied by NSG |

---

## Step-by-Step Instructions

## 1 — Build the Network Foundation

The Virtual Network (VNet) is the backbone of everything. Create it first before any compute resources.

<img width="794" height="629" alt="Screenshot 2026-05-07 at 3 28 49 PM" src="https://github.com/user-attachments/assets/5feab677-e724-4471-839d-4daa23bd408d" />
<br>
<img width="785" height="634" alt="Screenshot 2026-05-07 at 3 29 05 PM" src="https://github.com/user-attachments/assets/b4913461-20e4-464d-9eea-44ee1678a236" />
<br>

---

## 2 — Deploy the Web Server (Front End)

This VM sits in the public subnet and is the only resource that faces the internet, and **Download the private key (`.pem`)** when prompted — you will need this to SSH in. Do not lose it.

<img width="788" height="638" alt="Screenshot 2026-05-07 at 3 33 56 PM" src="https://github.com/user-attachments/assets/897c8f7f-7857-43d8-bbb6-1bcc252dae01" />
<br>
<img width="808" height="528" alt="Screenshot 2026-05-07 at 3 34 11 PM" src="https://github.com/user-attachments/assets/87d39614-6cd8-4224-a691-eccafa31e8a6" />
<br>
<img width="826" height="651" alt="Screenshot 2026-05-07 at 3 34 29 PM" src="https://github.com/user-attachments/assets/00d47563-9d45-40ff-9b1e-8dd780624d9e" />
<br>
<img width="1447" height="680" alt="Screenshot 2026-05-07 at 3 35 36 PM" src="https://github.com/user-attachments/assets/87a6eb69-310c-4b9c-a3b1-19a65c4e723e" />
<br>

---

## 3 — Deploy the Database Server (Back End)

**Critical:** This VM must have **no public IP**. It should only be reachable from inside the VNet.

<img width="787" height="647" alt="Screenshot 2026-05-07 at 3 48 16 PM" src="https://github.com/user-attachments/assets/c9073b1a-cb1d-4a8f-a43a-e349e58d9d52" />
<br>
<img width="835" height="646" alt="Screenshot 2026-05-07 at 3 48 50 PM" src="https://github.com/user-attachments/assets/d7381437-93d5-46f7-b179-1427efd30e66" />
<br>
<img width="779" height="632" alt="Screenshot 2026-05-07 at 3 49 22 PM" src="https://github.com/user-attachments/assets/edd7163c-57a9-4a5e-9df7-36923db73c11" />
<br>

---

## 4 — Validate Connectivity (The Jump)

Because `vm-db-01` has no public IP, you cannot reach it directly from your laptop. You must first SSH into the web server and then test connectivity to the database server from there. This pattern is known as a **jump host** or **bastion** pattern.

Get the private IP of `vm-db-01`, SSH into the web server, and then Ping the database server from the web server

<img width="626" height="332" alt="Screenshot 2026-05-07 at 8 50 42 PM" src="https://github.com/user-attachments/assets/05a97335-d0ad-41ae-a1c0-866888b1dc3e" />
<br>
<img width="489" height="368" alt="Screenshot 2026-05-07 at 8 50 58 PM" src="https://github.com/user-attachments/assets/cf2f4c9e-afaf-43a1-b7df-d8bc8e556ad7" />
<br>

---

## 5 — Configure the NSG (Firewall Rule)

By default, `vm-db-01` will accept traffic from anywhere within the VNet. We need to lock this down so that **only the web subnet** (`10.0.1.0/24`) can communicate with it by adding an inbound security rule -> **Allow-Web-Subnet**.

<img width="1452" height="643" alt="Screenshot 2026-05-07 at 8 57 18 PM" src="https://github.com/user-attachments/assets/08fba66b-b183-4b4f-948d-7627129be021" />
<br>

**Note:** Because `vm-db-01` has no public IP, internet traffic is already blocked at the network level. This NSG rule explicitly permits the web tier to communicate with the database tier — and nothing else.

---

## Troubleshooting

**Ping fails between VMs**

Check that `vm-db-01` was deployed into `snet-db`, not `snet-web`. Both VMs must be within the same VNet (`vnet-lab02`). Navigate to each VM → Networking tab and confirm the subnet assignment.

**Cannot SSH into vm-db-01 directly**

This is expected behavior. `vm-db-01` has no public IP by design. You must SSH into `vm-web-01` first (the jump host) and then test connectivity from there. Direct SSH from your local machine to the DB server will never work in this setup.

**SSH key permission error**

If you see a `WARNING: UNPROTECTED PRIVATE KEY FILE!` error, run:

```bash
chmod 600 key-lab02.pem
```

Then retry the SSH command.

---

## Security Concepts Demonstrated

| Concept | How It Applies in This Lab |
|---|---|
| **Network segmentation** | Two subnets divide the architecture into a public tier and a private tier |
| **Least privilege networking** | The NSG ensures only `snet-web` can reach `vm-db-01` |
| **No public IP on backend** | `vm-db-01` has no internet-routable address — it is unreachable from outside the VNet |
| **Jump host pattern** | `vm-web-01` acts as the only entry point, simulating a bastion host |
| **Inbound rule scoping** | NSG rules are scoped to a CIDR range, not individual IPs, making the rule maintainable as the web tier scales |

---

## Author

Rachel Aitaru | Cloud | IT | Automation
