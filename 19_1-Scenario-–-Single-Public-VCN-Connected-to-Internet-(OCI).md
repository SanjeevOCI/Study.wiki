## Scenario – Single Public VCN Connected to Internet (OCI)

### **1. Create a Compartment**
Start by creating a compartment, if one doesn’t already exist.  
This helps logically organize and isolate resources.

---

### **2. Create a New VCN**
Create a new Virtual Cloud Network with a non-overlapping CIDR block.  
This ensures there’s no IP conflict with other networks.

---

### **3. Create a Public Subnet**
Create a public subnet with a smaller CIDR range based on the network or number of services you need to configure.  
I will create a public subnet, as I need a **public IP** for my resource (compute instance in this case) so that it can connect to the internet.

---

### **4. Create an Internet Gateway**
Within the VCN, create an **Internet Gateway**.  
This component will allow instances in the public subnet to connect to the internet.

---

### **5. Create an Instance**
In the public subnet, create a compute instance **with a public IP**.

---

### **6. Add Route to the Subnet**
Go to the route table associated with the public subnet and create a route rule to the internet gateway.  
In the route, set destination as `0.0.0.0/0` because the internet does not have a fixed IP series.

- **Destination CIDR Block:** `0.0.0.0/0`  
- **Target:** Internet Gateway  

This rule allows outbound traffic to any external address.

---

### **7. Configure Security Rules (Security List or NSG)**

Once the route is connected, update the **Security List** attached to the public subnet.  
Create **two rules** – one for egress and one for ingress.

#### **Egress Rule**
I will add a rule for `0.0.0.0/0` towards the internet.  
As this is egress, I’ll allow all ports (traffic is going out, so lower risk).  
**Note:** In OCI, this egress rule is created by default when a VCN and subnet are created.

- **Destination:** `0.0.0.0/0`  
- **Protocol:** All (or TCP for specific services)  
- **Purpose:** Allow all outbound traffic

#### **Ingress Rule**
Allow only required inbound ports.

- For SSH access: Allow **TCP port 22** from **your public IP** only.
- For web access: Allow **port 80 (HTTP)** and/or **443 (HTTPS)** from `0.0.0.0/0`.

---

**Default Security List Rules in OCI:**

- **Default Ingress:**
  - Source CIDR: VCN CIDR block (e.g., `10.0.0.0/16`)
  - Protocol: All
  - Purpose: Allows east-west traffic within the VCN

- **Default Egress:**
  - Destination CIDR: `0.0.0.0/0`
  - Protocol: All
  - Purpose: Allows all outbound traffic

---

### **8. Harden with a Firewall**
As the instance is internet-facing, ensure firewall protection.  
Recommend **Palo Alto** or other next-gen firewall for Layer 7 inspection and threat prevention.

---

### **9. Storage Configuration**
- Boot Volume (automatically created with instance)
- Attach additional block volumes if needed
- Enable backup policy if required

---

### **10. Verify Access**
- SSH into the VM using its public IP
- Host a simple app or web server and test connectivity from the internet
