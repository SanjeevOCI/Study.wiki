Use Case: SSH Password Authentication Not Working on OCI Instance

Issue:
Unable to log in via SSH using password authentication for root or opc users on an OCI instance.
SSH only offers public key authentication, even after enabling PasswordAuthentication yes and PermitRootLogin yes in /etc/ssh/sshd_config.

Root Cause:
A config file (/etc/ssh/sshd_config.d/50-cloud-init.conf) contained PasswordAuthentication no, which overrides the main SSH config and disables password login.

Resolution Steps:

Edit /etc/ssh/sshd_config.d/50-cloud-init.conf and set PasswordAuthentication yes (or comment out the line).
Ensure main /etc/ssh/sshd_config has:
PermitRootLogin yes
AllowUsers root opc
UsePAM yes
Restart SSHD: sudo systemctl restart sshd
Test SSH login with password.
Result:
Password authentication for root and opc works as expected.