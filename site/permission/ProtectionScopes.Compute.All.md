# ProtectionScopes.Compute.All

> Allows the app to identify Purview data protection, compliance and governance policy scopes defined for all users across tenant.

Source: https://graphpermissions.merill.net/permission/ProtectionScopes.Compute.All.html
Last changed: 2026-12-16 (1 API added)
Data checked: 2026-12-18

## Permission types

### Application

- Display name: Compute Purview policies at tenant scope
- Description: Allows the app to identify Purview data protection, compliance and governance policy scopes defined for all users across tenant.
- ID: e5a76501-dbb0-492c-ab55-5d09e8837263
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Compute Purview policies at tenant scope
- Description: Allows the app to identify Purview data protection, compliance and governance policy scopes defined for all users across tenant.
- ID: 98f5a27a-539a-48bc-a597-f78e9e1e76bf
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (5)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/me/dataSecurityAndGovernance/protectionScopes/compute` | v1.0, beta | Application, Delegated |  | ProtectionScopes.Compute.User (Application) |  |
| POST | `/security/dataSecurityAndGovernance/protectionScopes/compute` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgComputeSecurityDataSecurityAndGovernanceProtectionScope, Invoke-MgBetaComputeSecurityDataSecurityAndGovernanceProtectionScope |
| POST | `/security/dataSecurityAndGovernance/protectionScopes/computePolicyXml` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/users/{id}/dataSecurityAndGovernance/protectionScopes/compute` | v1.0, beta | Application, Delegated |  | ProtectionScopes.Compute.User (Application) |  |
| POST | `/users/{id}/dataSecurityAndGovernance/protectionScopes/computePolicyXml` | v1.0, beta | Application, Delegated |  | ProtectionScopes.Compute.User (Application) |  |

## Data it exposes

- [deviceMetadata](https://learn.microsoft.com/graph/api/resources/devicemetadata?view=graph-rest-1.0)
- [enums-security](https://learn.microsoft.com/graph/api/resources/enums-security?view=graph-rest-1.0)
- [evaluationScope](https://learn.microsoft.com/graph/api/resources/evaluationscope?view=graph-rest-1.0)
- [integratedApplicationMetadata](https://learn.microsoft.com/graph/api/resources/integratedapplicationmetadata?view=graph-rest-1.0)
- [policyLocation](https://learn.microsoft.com/graph/api/resources/policylocation?view=graph-rest-1.0)
- [policyLocationAgent](https://learn.microsoft.com/graph/api/resources/policylocationagent?view=graph-rest-1.0)
- [policyLocationApplication](https://learn.microsoft.com/graph/api/resources/policylocationapplication?view=graph-rest-1.0)
- [policyLocationDomain](https://learn.microsoft.com/graph/api/resources/policylocationdomain?view=graph-rest-1.0)
- [policyLocationUrl](https://learn.microsoft.com/graph/api/resources/policylocationurl?view=graph-rest-1.0)
- [policyTenantScope](https://learn.microsoft.com/graph/api/resources/policytenantscope?view=graph-rest-1.0)
- [policyUserScope](https://learn.microsoft.com/graph/api/resources/policyuserscope?view=graph-rest-1.0)
