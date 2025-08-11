# 22_1 – Single Private VNet (no inbound internet) + Blob via Private Endpoint + NAT Gateway for Updates

## Architecture
- **VNet**: `10.10.0.0/16`
- **Private Subnet (workloads)**: `10.10.1.0/24` (no public IPs)
- **NAT Gateway**: outbound-only SNAT for OS/package updates
- **Private Endpoint (PE)**: Blob/Azure Files (Private Link) for storage without internet
- **Admin access**: Azure Bastion / VPN / ExpressRoute (no public inbound)

---

## 1) Route Tables (UDR)

### 1.1 Private Subnet – Route Table
| Address Prefix | Next Hop Type | Next Hop | Purpose |
|---|---|---|---|
| `0.0.0.0/0` | NAT Gateway | `<NATGW>` | Outbound internet via NAT for OS/package updates (egress only) |
| *(Disable internet alternative)* | **None** | — | Replace default with a **blackhole** to drop all internet-bound traffic |
| *(Blob PE traffic)* | — | — | **No explicit route needed** — PE is reached via DNS to its **private IP** |

> **Attach this Route Table to the Private Subnet.**

---

## 2) NSG – Private Subnet (workloads)

### 2.1 Outbound (Egress)
| Priority | Name | Source | Destination | Protocol | Port(s) | Action | Purpose |
|---|---|---|---|---|---|---|---|
| 100 | **Allow-BlobPE-HTTPS** | VirtualNetwork | **Storage (Service Tag)** | TCP | 443 | Allow | Blob/Azure Files via **Private Endpoint** |
| 110 | **Allow-NATGW-HTTPS** | VirtualNetwork | `0.0.0.0/0` | TCP | 443 | Allow | Outbound to internet via **NAT GW** for updates/repos |
| 4000 | **Deny-All-Outbound** | * | `0.0.0.0/0` | Any | * | Deny | Explicitly block everything else outbound |

### 2.2 Inbound (Ingress)
| Priority | Name | Source | Destination | Protocol | Port(s) | Action | Purpose |
|---|---|---|---|---|---|---|---|
| 100 | **Allow-Admin** | Bastion/VPN Subnet or VirtualNetwork | VirtualNetwork | TCP | 22,3389 | Allow | Admin via Bastion/VPN only (open only what you need) |
| 4096 | **Deny-All-Inbound** | * | * | Any | * | Deny | Block all other inbound |

> If you use **Azure Bastion**, you typically **don’t** expose 22/3389 from the internet; Bastion uses 443 and connects from inside the VNet.

---

## 3) Private Endpoint (Blob/Azure Files)
- Create **Private Endpoint** for the Storage Account (Blob/Azure Files).
- Place PE in the Private Subnet (or a dedicated **PE subnet** for scale/governance).
- **DNS**: Use a **Private DNS Zone** for `privatelink.blob.core.windows.net` (and/or files) and **link** it to your VNet.
  - Validate: `nslookup <account>.blob.core.windows.net` → **private IP** from your VNet.

---

## 4) NAT Gateway
- Create **NAT Gateway** and assign a **Public IP** or **Public IP Prefix**.
- **Associate** the NAT Gateway with the **Private Subnet**.
- Ensure the Private Subnet’s UDR has `0.0.0.0/0 → NAT Gateway`.

---

## 5) Subtle Azure Networking Points (interview gold)
- **Default internet route**: Every subnet has a system route `0.0.0.0/0 → Internet`.  
  To keep a subnet private, override with a **custom UDR** (either **blackhole** or **send to NVA/Azure Firewall**).
- **NAT Gateway vs default SNAT**: NAT GW provides **dedicated outbound IPs** + scales better; avoids ephemeral port exhaustion seen with default SNAT.
- **PE beats public**: With Private DNS Zone linked, **PE overrides public DNS**, keeping traffic on the Microsoft backbone.
- **Service Tags**: Using **Storage** in NSGs avoids hardcoding changing IP ranges.
- **PE without internet**: Even if you blackhole `0.0.0.0/0`, PE still works—Azure injects host routes (/32) to the PE private IP.
- **Effective routes**: Always check **NIC → Effective routes** to confirm `0.0.0.0/0 → NAT GW` and the PE host route exist.
- **Scope**: NAT GW is **subnet-bound** in Azure (unlike OCI’s VCN-level NAT).

---

## 6) Hardening & Ops Tips
- Prefer **Azure Bastion** (no jump hosts with public IPs).
- If you must restrict to specific update domains (e.g., Windows Update, Linux repos), insert **Azure Firewall** and us
