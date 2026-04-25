## 🔒 Network & Connectivity Requirements

To ensure the NGINX service is reachable externally and that Ansible can manage the node, the following **AWS Security Group Inbound Rules** must be configured:

| Type | Port | Source | Purpose |
| :--- | :--- | :--- | :--- |
| **SSH** | 22 | `Your-Public-IP/32` | Remote management via Ansible |
| **HTTP** | 80 | `0.0.0.0/0` | Public web traffic (NGINX) |
| **HTTPS** | 443 | `0.0.0.0/0` | Secure web traffic (SSL/TLS) |

> **DevOps Note:** In production environments, identifying these "Network Gaps" is critical. While the Ansible playbook automates the internal server state, the cloud provider's security layer (Security Groups) must be aligned to allow traffic flow.
