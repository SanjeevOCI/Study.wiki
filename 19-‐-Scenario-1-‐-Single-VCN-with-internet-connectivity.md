**Scenario:** You have only one virtual network (VCN) connected to the internet. The service deployed should be reachable from the internet. All components must be infrastructure services—**no PaaS** should be used. The solution must be built using plain compute, and your approach should reflect your understanding of networking, compute, and storage in OCI.

---

**1. Create a Compartment**
Start by creating a compartment, if one doesn’t already exist. This helps logically organize and isolate resources.

**2. Create a New VCN**
Create a new Virtual Cloud Network with a non-overlapping CIDR block. This ensures there’s no IP conflict with other networks.

**3. Create a Public Subnet**
Design a public subnet with a smaller CIDR range depending on how many services or instances you plan to deploy. Since the instance needs a public IP to be reachable from the internet, choose the option to assign a public IP during subnet or instance creation.

**4. Create an Internet Gateway**
Within the VCN, create an Internet Gateway. This component will allow instances in the public subnet to connect to the internet.

**5. Add Route to the Subnet**
Go to the route table associated with the public subnet. Create a route rule:

* **Destination CIDR Block:** `0.0.0.0/0`
* **Target:** Internet Gateway

This rule allows outbound traffic to any external address, since internet destinations don’t have fixed IP ranges.

**6. Configure Security Rules (Security List or NSG)**
Update the security list or Network Security Group attached to the subnet/instance:

* **Egress Rule:**

  * Destination: `0.0.0.0/0`
  * Protocol: All (or TCP for specific services)
  * Allow all outbound traffic since it poses low risk

* **Ingress Rule:**

  * If accessing the instance via SSH, allow TCP port **22**
  * Restrict the source to your specific laptop/desktop’s **public IP** for security
  * If the application needs to be accessible over the internet (web traffic), allow **port 80 (HTTP)** and/or **443 (HTTPS)**
  * Source CIDR for public web access: `0.0.0.0/0`

**7. Harden with a Firewall**
Since the instance is exposed to the internet, it's important to protect it at the perimeter. Recommend to the client to deploy a **Palo Alto firewall** or similar next-gen firewall within the network.

This firewall will provide Layer 7 (application-level) protection, detect threats, and help prevent attacks. As the service is publicly accessible, the risk of external threats is higher, so firewall protection is essential to secure the infrastructure.

---

**Conclusion:**
By following this approach, you ensure the compute instance is internet-reachable using only infrastructure services, while also enforcing secure access controls and recommending proper firewall deployment to mitigate potential risks.
