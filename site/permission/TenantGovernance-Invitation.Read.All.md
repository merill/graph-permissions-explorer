# TenantGovernance-Invitation.Read.All

> Allows the application to list and read all Tenant Governance invitations on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/TenantGovernance-Invitation.Read.All.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Read Tenant Governance invitations
- Description: Allows the application to list and read all Tenant Governance invitations without a signed-in user.
- ID: 3f4f98e9-6faf-4e5f-814b-ed2ed8a4ec9e
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read Tenant Governance invitations
- Description: Allows the application to list and read all Tenant Governance invitations on behalf of the signed-in user.
- ID: fda068e8-0524-485e-8d7f-b5bc29b0dae9
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/directory/tenantGovernance/governanceInvitations` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDirectoryTenantGovernanceInvitation, Get-MgBetaDirectoryTenantGovernanceInvitation |
| GET | `/directory/tenantGovernance/governanceInvitations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDirectoryTenantGovernanceInvitation, Get-MgBetaDirectoryTenantGovernanceInvitation |

## Data it exposes

- [governanceInvitation](https://learn.microsoft.com/graph/api/resources/tenantgovernanceservices-governanceinvitation?view=graph-rest-1.0)
