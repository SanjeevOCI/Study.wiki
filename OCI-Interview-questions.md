After removing duplicates, we are left with 50 unique OCI interview questions. Here's a refined list of the questions along with concise answers for each:

🔧 Infrastructure & DR
How to set up full stack - DR?
Use OCI DR strategies with data guard for DB, Object Storage replication, Terraform for IaaC, and traffic routing via Global DNS/Load Balancer.

How to setup DR?
Deploy standby infrastructure in a secondary region, configure Data Guard, replicate storage, and automate failover via health checks.

There is a requirement to create a DR in Jeddah and Riyadh with RTO/RPO <15 mins. What’s the approach?
Use Active Data Guard, Object Storage replication, DNS steering, and automation scripts for failover/failback.

If prod DB crashes, how will OCI analyze and how to use Terraform?
Use Monitoring/Logging, Alarms to detect crash; use Terraform for auto recovery or redeployment.

🔄 Migration & Upgrade
How to migrate 12c DB to 19c in multitenant architecture?
Use RMAN/Datapump to export 12c PDB, upgrade via DBUA or manual SQL steps, import to 19c CDB.

Migration steps end-to-end?
Assess → Plan → Provision OCI infra → Data Transfer → Validation → Cutover → Monitor.

Migration steps from On-Prem to OCI?
Use tools like Data Pump, GoldenGate, or Zero Downtime Migration (ZDM); validate and cutover.

Tell me data migration steps from On-Prem to OCI with 0/minimal downtime?
Use GoldenGate for real-time sync, switch at low-traffic time, ensure DNS/app pointing post cutover.

Tell me 1 example of real-time migration using Terraform (VCN, compute)?
Use Terraform to create OCI resources: VCN, subnets, compute, and storage. Integrate with Ansible for config management.

What are the steps for upgrading 12c to 19c and how to recover?
Pre-checks → Backup → Run DBUA/manual scripts → Validate → Reapply patches/data.

🔐 Security & IAM
How do we secure Object Storage bucket?
Use bucket policies, pre-authenticated requests, encryption keys, and compartment isolation.

How to configure OCI Vault?
Create Vault → Add master key → Assign permissions → Use with block volumes, DB, and Object Storage.

How to encrypt boot volume?
Enable encryption with OCI Vault keys during instance creation.

What type of policies are there and when to use?
Resource, Identity, Tag-based policies. Use least privilege principle; eg. Read-only access:

pgsql
Copy
Edit
Allow group Readers to inspect all-resources in compartment Demo
Policy to allow only running instances?

vbnet
Copy
Edit
Allow group Developers to manage instances in compartment Development 
where target.instance.lifecycleState = 'RUNNING'
How to allow IAM identity like Azure AD to manage OCI resources?
Use federated identity via Identity Providers. Integrate OCI with Azure AD for SSO and role-based access.

How AD Integration is done?
Use OCI Identity Federation → Register AD as IdP → Map AD groups to OCI policies.

🛡️ Network & Security Architecture
What is a Web Application Firewall (WAF)?
Protects apps from common web exploits (OWASP), supports rate limiting, bot protection, and access rules.

How to isolate a network but allow specific services internet access?
Use private subnets + Service Gateway or NAT Gateway, and configure security list + route table.

How to set up secure inter-region communication?
Use FastConnect with encryption, setup DRG peering, configure route tables and security lists.

How to connect 2 spoke VCNs in same region?
Use Hub-and-Spoke model with DRG, route tables, and local peering.

What is asymmetric routing and how does OCI handle it?
Happens when response traffic takes a different path. OCI enforces symmetric routing by default for security.

How does transit routing work in hub & spoke across regions?
DRG peering enables traffic routing via hub VCN across regions. Use route rules for direction control.

OCI to Azure connectivity?
Use VPN/IPSec or FastConnect + ExpressRoute for hybrid cloud. Setup via DRG and Azure VPN Gateway.

If route table, NSG, and security list are combined, what’s the order?
Traffic hits NSG → Security List → Route Table → Gateway. All must allow traffic for access.

💽 Storage & Compute
Two types of block volume attachments?

ISCSI (manual attach, needs iSCSI commands)

Paravirtualized (auto attach, OCI managed)

Difference between ISCSI & Paravirtualized?
ISCSI: More control but manual setup.
Paravirtualized: Simple, fast setup with reduced overhead.

How to access VM when keys are lost?
Use serial console or reattach volume to another instance to reset SSH config.

When credentials fail & keys are lost – how to recover?
Use OCI Console → Stop instance → Boot volume attach to another VM → Reset password/keys → Reboot.

How to troubleshoot compute issues?
Check Monitoring/Logs → Console connection → Event logs → Check storage/network health.

Hardening in Oracle Linux?
Disable root SSH, update packages, configure firewall, set auditd, and secure SELinux settings.

☁️ OCI Services
What is patching service in OCI?
OCI OS Management Service automates patching for compute and DB systems.

Notification service & subject line?
OCI Notifications service sends alerts via email, Slack, or custom endpoints. Subject line is customizable.

Load Balancer
Distributes traffic across backend sets, supports health checks, SSL, and custom routing.

Docker, Terraform, Ansible, Exadata, Autonomous DB
Docker: Container runtime.
Terraform: IaC tool for OCI resources.
Ansible: Config mgmt.
Exadata: High-perf DB infra.
Autonomous DB: Self-driving DB on OCI.

What are activities in Oracle DB management?
Backup, patching, monitoring, replication, tuning, user/role mgmt, and DR setup.

Current backup policy – full vs incremental?
Full: Complete DB backup.
Incremental: Only changes since last backup. Policy varies by RPO needs.

How to recover missing logs from backup?
Use RMAN to restore archivelogs from backup and apply on standby.

If there is archive gap between prod & standby, how to fix?
Identify gap via v$archive_gap, fetch logs from RMAN or prod and apply manually.

📉 Performance & Cost
How to analyze and resolve DB performance in OCI?
Use AWR/ASH reports, monitor metrics, optimize queries/indexes, scale resources.

How to do cost optimization in OCI?
Use OCI Cost Analysis tool, identify underutilized resources, shut down idle instances, use auto-scaling and budgets.

If cost alert received, how to analyze resource usage?
Check Billing → Cost Analysis → Filter by service/date → Tag high-usage resources.

⚙️ Operations & Troubleshooting
What are day-to-day tasks as OCI architect?
Infra provisioning, cost control, automation, DR, IAM policies, migrations, security audits, and support.

What type of tickets are received for OCI access?
Login issues, key resets, policy changes, VM/network access, performance queries.

POC and client issues in POC?
Performance, security compliance, app integration, latency concerns.

If Terraform apply fails midway, what to do?
Check state file, fix code/config, run terraform refresh, then re-apply.

Docker, Terraform, Ansible, Exadata, Autonomous DB (Already covered)

What is the size & backup extension of DB moved?
Depends on DB. Common extension: .dmp (Data Pump), RMAN uses .bak, .arc, .ctl.

How to troubleshoot when users can’t login?
Verify user status, IAM policies, reset keys, use serial console for recovery.

How to recover logs using backup? (Covered earlier)