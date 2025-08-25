# Steps to Prepare OCI Instance for Web and SSH Access

## 1. Network Setup in OCI Console
- **Create Internet Gateway** for your VCN.
- **Update Route Table** for your App Subnet to route `0.0.0.0/0` traffic to the Internet Gateway.
- **Add Security List Rule** to App Subnet:
  - Ingress rule: Source CIDR `0.0.0.0/0`, Destination Port `80` (TCP), Allow HTTP traffic.

## 2. SSH Access Setup
- **Login via SSH** using Putty and your private key.
- **Edit `/etc/ssh/sshd_config`**:

PasswordAuthentication yes PermitRootLogin yes AllowUsers opc root UsePAM yes

- **Restart SSH service**:
```bash
sudo systemctl restart sshd

