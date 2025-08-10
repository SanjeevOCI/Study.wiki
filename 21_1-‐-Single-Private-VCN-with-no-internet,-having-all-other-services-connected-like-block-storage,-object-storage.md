# Single Private VCN with No Internet – OCI

## 1. Create a Compartment
Create a compartment if it doesn’t already exist. This helps logically organize and isolate resources.

---

## 2. Create a New VCN
- Create a **Virtual Cloud Network (VCN)** with a **non-overlapping CIDR block** to avoid IP conflicts.

---

## 3. Create a Private Subnet
- Define a smaller CIDR range based on the number of workloads.
- **No public IP** assigned to instances.
- Subnet is **not associated** with an Internet Gateway.

---

## 4. Gateways Setup

### 4.1 Service Gateway
For accessing OCI services like:
- Object Storage
- OSMS (Oracle OS Management Service)
- Other regional services within Oracle’s private network

**Route Table Entry:**
- **Destination CIDR Block:** `all-oci-services-in-oracle-services-network`
- **Target:** Service Gateway

### 4.2 NAT Gateway *(Optional)*
Only if you need outbound internet access for:
- OS updates
- Patching from repositories outside Oracle’s network

**Route Table Entry:**
- **Destination CIDR Block:** `0.0.0.0/0`
- **Target:** NAT Gateway

---

## 5. Create a Compute Instance
Deploy in the private subnet:
- No public IP assigned

**Can access:**
- Block Volumes
- Object Storage (via Service Gateway)
- External patch repositories (via NAT Gateway, if configured)

---

## 6. Update Route Tables
- **Service Gateway Route:**  
  `all-oci-services-in-oracle-services-network` → Service Gateway
- **NAT Gateway Route:**  
  `0.0.0.0/0` → NAT
