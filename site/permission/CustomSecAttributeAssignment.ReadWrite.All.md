# CustomSecAttributeAssignment.ReadWrite.All

> Allows the app to read and write custom security attribute assignments for all principals in the tenant on behalf of a signed in user.

Source: https://graphpermissions.merill.net/permission/CustomSecAttributeAssignment.ReadWrite.All.html
Data checked: 2026-12-18

## Permission types

### Application

- Display name: Read and write custom security attribute assignments
- Description: Allows the app to read and write custom security attribute assignments for all principals in the tenant without a signed in user.
- ID: de89b5e4-5b8f-48eb-8925-29c2b33bd8bd
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

### Delegated

- Display name: Read and write custom security attribute assignments
- Description: Allows the app to read and write custom security attribute assignments for all principals in the tenant on behalf of a signed in user.
- ID: ca46335e-8453-47cd-a001-8459884efeae
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

## APIs (7)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| PATCH | `/me` | v1.0, beta | Application, Delegated |  | User-Mail.ReadWrite.All (Application), User.ReadWrite (Delegated) | Update-MgUser, Update-MgBetaUser |
| PATCH | `/servicePrincipals(appId='{id}')` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application), Application.ReadWrite.All (Delegated) | Update-MgServicePrincipalByAppId, Update-MgBetaServicePrincipalByAppId |
| PATCH | `/servicePrincipals/{id}` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application), Application.ReadWrite.All (Delegated) | Update-MgServicePrincipal, Update-MgBetaServicePrincipal |
| PATCH | `/servicePrincipals/{id}/graph.agentIdentityBlueprintPrincipal` | beta | Application, Delegated |  | AgentIdentityBlueprintPrincipal.EnableDisable.All (Application) |  |
| PATCH | `/servicePrincipals/{id}/microsoft.graph.agentIdentity` | v1.0, beta | Application, Delegated |  | AgentIdentity.CreateAsManager (Application), AgentIdentity.EnableDisable.All (Delegated) |  |
| PATCH | `/servicePrincipals/{id}/microsoft.graph.agentIdentityBlueprintPrincipal` | v1.0 | Application, Delegated |  | AgentIdentityBlueprintPrincipal.EnableDisable.All (Application) |  |
| PATCH | `/users/microsoft.graph.agentUser/{id}` | v1.0, beta | Application, Delegated |  | User-Mail.ReadWrite.All (Application) |  |

## Data it exposes

- [addIn](https://learn.microsoft.com/graph/api/resources/addin?view=graph-rest-1.0)
- [agentIdentity](https://learn.microsoft.com/graph/api/resources/agentidentity?view=graph-rest-1.0)
- [agentIdentityBlueprintPrincipal](https://learn.microsoft.com/graph/api/resources/agentidentityblueprintprincipal?view=graph-rest-1.0)
- [agentUser](https://learn.microsoft.com/graph/api/resources/agentuser?view=graph-rest-1.0)
- [application](https://learn.microsoft.com/graph/api/resources/application?view=graph-rest-1.0)
- [appRole](https://learn.microsoft.com/graph/api/resources/approle?view=graph-rest-1.0)
- [assignedLicense](https://learn.microsoft.com/graph/api/resources/assignedlicense?view=graph-rest-1.0)
- [customSecurityAttributeValue](https://learn.microsoft.com/graph/api/resources/customsecurityattributevalue?view=graph-rest-1.0)
- [employeeOrgData](https://learn.microsoft.com/graph/api/resources/employeeorgdata?view=graph-rest-1.0)
- [keyCredential](https://learn.microsoft.com/graph/api/resources/keycredential?view=graph-rest-1.0)
- [objectIdentity](https://learn.microsoft.com/graph/api/resources/objectidentity?view=graph-rest-1.0)
- [onPremisesExtensionAttributes](https://learn.microsoft.com/graph/api/resources/onpremisesextensionattributes?view=graph-rest-1.0)
- [organization](https://learn.microsoft.com/graph/api/resources/organization?view=graph-rest-1.0)
- [passwordCredential](https://learn.microsoft.com/graph/api/resources/passwordcredential?view=graph-rest-1.0)
- [passwordProfile](https://learn.microsoft.com/graph/api/resources/passwordprofile?view=graph-rest-1.0)
- [samlSingleSignOnSettings](https://learn.microsoft.com/graph/api/resources/samlsinglesignonsettings?view=graph-rest-1.0)
- [servicePrincipal](https://learn.microsoft.com/graph/api/resources/serviceprincipal?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
- [users](https://learn.microsoft.com/graph/api/resources/users?view=graph-rest-1.0)
