# TenantGovernance-Invitation.ReadWrite.All

> Allows the application to list, read, create, and delete Tenant Governance invitations on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/TenantGovernance-Invitation.ReadWrite.All.html
Data checked: 2026-12-10

## Permission types


### Delegated

- Display name: Read and write Tenant Governance invitations
- Description: Allows the application to list, read, create, and delete Tenant Governance invitations on behalf of the signed-in user.
- ID: 42b91635-3803-4af2-a2d5-e91127f9c488
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/directory/tenantGovernance/governanceInvitations` | v1.0, beta | Delegated |  | TenantGovernance-Invitation.Read.All (Delegated) | Get-MgDirectoryTenantGovernanceInvitation, Get-MgBetaDirectoryTenantGovernanceInvitation |
| POST | `/directory/tenantGovernance/governanceInvitations` | v1.0, beta | Delegated | Delegated |  | New-MgDirectoryTenantGovernanceInvitation, New-MgBetaDirectoryTenantGovernanceInvitation |
| GET | `/directory/tenantGovernance/governanceInvitations/{id}` | v1.0, beta | Delegated |  | TenantGovernance-Invitation.Read.All (Delegated) | Get-MgDirectoryTenantGovernanceInvitation, Get-MgBetaDirectoryTenantGovernanceInvitation |
| DELETE | `/directory/tenantGovernance/governanceInvitations/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgDirectoryTenantGovernanceInvitation, Remove-MgBetaDirectoryTenantGovernanceInvitation |

## Data it exposes

- [governanceInvitation](https://learn.microsoft.com/graph/api/resources/tenantgovernanceservices-governanceinvitation?view=graph-rest-1.0)
