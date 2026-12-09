# ProtectionScopes.Compute.User

> Allows the app to identify Purview data protection, compliance and governance policy scopes defined for an individual user.

Source: https://graphpermissions.merill.net/permission/ProtectionScopes.Compute.User.html
Last changed: 2026-12-05 (1 API added)
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Compute Purview policies for an individual user
- Description: Allows the app to identify Purview data protection, compliance and governance policy scopes defined for an individual user.
- ID: fe696d63-5e1f-4515-8232-cccc316903c6
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

### Delegated

- Display name: Compute Purview policies for an individual user
- Description: Allows the app to identify Purview data protection, compliance and governance policy scopes defined for an individual user.
- ID: 4fc04d16-a9fc-4c5e-8da4-79b6c33638a4
- Admin consent required: Yes
- Microsoft privilege level: 1 (Low)

## APIs (3)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/me/dataSecurityAndGovernance/protectionScopes/compute` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/users/{id}/dataSecurityAndGovernance/protectionScopes/compute` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/users/{id}/dataSecurityAndGovernance/protectionScopes/computePolicyXml` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [deviceMetadata](https://learn.microsoft.com/graph/api/resources/devicemetadata?view=graph-rest-1.0)
- [integratedApplicationMetadata](https://learn.microsoft.com/graph/api/resources/integratedapplicationmetadata?view=graph-rest-1.0)
- [policyLocation](https://learn.microsoft.com/graph/api/resources/policylocation?view=graph-rest-1.0)
- [policyLocationApplication](https://learn.microsoft.com/graph/api/resources/policylocationapplication?view=graph-rest-1.0)
- [policyLocationDomain](https://learn.microsoft.com/graph/api/resources/policylocationdomain?view=graph-rest-1.0)
- [policyLocationUrl](https://learn.microsoft.com/graph/api/resources/policylocationurl?view=graph-rest-1.0)
- [policyUserScope](https://learn.microsoft.com/graph/api/resources/policyuserscope?view=graph-rest-1.0)
