# Access Control

> **[POLICY]** Access to all systems follows the principle of least privilege.

---

## Principle of Least Privilege

Every user, service, and automation task gets only the minimum permissions required to perform its function — nothing more. Access is:

- **Explicit:** granted deliberately, not by default
- **Scoped:** limited to specific resources, not global
- **Time-limited:** temporary elevated access expires automatically
- **Audited:** all access is logged

---

## Azure — Azure Active Directory & RBAC

### Human Access

**[POLICY]** All human access to Azure resources is managed through Azure AD groups and Azure RBAC:

| Role | Azure RBAC Role | Scope |
|---|---|---|
| Developer | Reader | Dev resource group |
| Senior Dev / Tech Lead | Contributor | Staging resource group |
| DevOps Engineer | Contributor | All resource groups |
| Engineering Lead | Owner | All resource groups |
| On-call Engineer | Limited Contributor (custom role) | Production resource group |

**No individual user accounts have direct access to production resources.** Access is granted via AD groups. **[POLICY]**

### Service-to-Service Access (Managed Identities)

**[POLICY]** All Azure services authenticate to other Azure services using **Managed Identities** — never service principal credentials:

| Service | Resource | Permission granted |
|---|---|---|
| Container App (user-service) | Azure SQL | `db_datareader`, `db_datawriter` |
| Container App (user-service) | Key Vault | Key Vault Secrets User |
| Container App (user-service) | Service Bus | Service Bus Data Sender/Receiver |
| Azure DevOps Pipeline | ACR | AcrPush (via service connection with OIDC) |
| Azure DevOps Pipeline | Container App | Contributor (scoped to RG) |

```bash
# Grant Key Vault access to a Container App's system-assigned identity
az keyvault set-policy \
  --name my-keyvault \
  --object-id $(az containerapp show --name user-service --resource-group myRG --query "identity.principalId" -o tsv) \
  --secret-permissions get list
```

### Privileged Identity Management (PIM)

For production environments, use **Azure AD Privileged Identity Management (PIM)**:

- Production Owner/Contributor access is **just-in-time** — approved and time-limited (max 8 hours)
- All PIM activations are logged and sent to the security team
- Standing permanent admin access to production is prohibited **[POLICY]**

---

## Multi-Factor Authentication

**[POLICY]** MFA is required for:
- All Azure portal access
- Azure DevOps
- Source code repositories
- Any admin console or management plane

Enforce via Azure AD Conditional Access policies.

---

## On-Premises Access Control

### Docker Host Access

| Role | Access level | Method |
|---|---|---|
| Developer | No direct access | Deploy via CI/CD pipeline only |
| DevOps Engineer | SSH (read) to investigate logs | SSH via bastion host |
| On-call Engineer | SSH (limited) for emergency intervention | SSH via bastion host with audit log |
| CI/CD Pipeline | Docker socket access for deploys | Deploy user (no login shell) |

**[POLICY]** All SSH access goes through a bastion/jump host. Direct SSH from internet to Docker hosts is blocked at the network firewall.

SSH configuration on Docker hosts:
```
# /etc/ssh/sshd_config
PermitRootLogin no
PasswordAuthentication no   # Key-based auth only
MaxAuthTries 3
AllowUsers deploy devops-*  # whitelist only
```

### Application Access Control (On-Prem)

Services running on-prem authenticate to databases and other services using:
- Dedicated service accounts with minimal database permissions (not `sa` / `postgres` superuser)
- Passwords stored in Docker secrets or environment variables injected at runtime
- Accounts specific to each service — no shared accounts between services **[POLICY]**

---

## Azure DevOps Access Control

| Role | Azure DevOps Permission |
|---|---|
| Developer | Contributor (own project) |
| Tech Lead | Project Administrator |
| Engineering Lead | Organisation Administrator |
| External contractor | Contributor (limited project scope, time-limited) |

**[POLICY]** Service connections (Azure, ACR, SSH) are:
- Not browsable by developers (only pipeline YAML can reference them)
- Scoped to specific pipelines where possible
- Reviewed and audited quarterly

---

## Access Review Process

**[POLICY]** Access is reviewed on this schedule:

| Access type | Review frequency | Owner |
|---|---|---|
| Azure RBAC roles | Quarterly | Engineering Lead |
| Azure DevOps permissions | Quarterly | Engineering Lead |
| Docker host SSH access | Quarterly | DevOps team |
| Service account passwords | On rotation (see Secrets Management) | DevOps team |
| Leaver/mover offboarding | Within 1 business day | Engineering Lead + HR |

When a team member leaves or changes role, their access is revoked **immediately** on their last day. This is a mandatory checklist item for offboarding. **[POLICY]**

---

## Audit Logging

**[POLICY]** The following access events are logged and retained for 12 months:

- Azure AD sign-in events (success and failure)
- PIM role activation events
- Azure resource changes (Azure Activity Log)
- Azure Key Vault access (audit logs)
- SSH sessions on Docker hosts (`/var/log/auth.log`)
- Azure DevOps pipeline runs and approvals

Logs are forwarded to Azure Monitor / Log Analytics (cloud) or Loki (on-prem) for centralised retention and alerting.
