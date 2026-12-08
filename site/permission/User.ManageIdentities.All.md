# User.ManageIdentities.All

> Allows the app to read, update and delete identities that are associated with a user's account that the signed-in user has access to. This controls the identities users can sign-in with.

Source: https://graphpermissions.merill.net/permission/User.ManageIdentities.All.html
Last changed: 2026-12-05 (1 API added)
Data checked: 2026-12-08

## Permission types

### Application

- Display name: Manage all users' identities
- Description: Allows the app to read, update and delete identities that are associated with a user's account, without a signed in user. This controls the identities users can sign-in with.
- ID: c529cfca-c91b-489c-af2b-d92990b66ce6
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Manage  user identities
- Description: Allows the app to read, update and delete identities that are associated with a user's account that the signed-in user has access to. This controls the identities users can sign-in with.
- ID: 637d7bec-b31e-4deb-acc9-24275642a2c9
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| PATCH | `/me` | v1.0, beta | Application, Delegated |  | User-Mail.ReadWrite.All (Application), User.ReadWrite (Delegated) | Update-MgUser, Update-MgBetaUser |
| PATCH | `/users/{id}` | v1.0, beta | Application, Delegated |  |  | Update-MgUser, Update-MgBetaUser |
| POST | `/users/{id}/retryServiceProvisioning` | v1.0, beta | Application, Delegated | Application | User.ReadWrite (Delegated) | Invoke-MgRetryUserServiceProvisioning, Invoke-MgBetaRetryUserServiceProvisioning |
| PATCH | `/users/microsoft.graph.agentUser/{id}` | v1.0, beta | Application, Delegated |  | User-Mail.ReadWrite.All (Application) |  |

## Data it exposes

- [agentUser](https://learn.microsoft.com/graph/api/resources/agentuser?view=graph-rest-1.0)
- [assignedLicense](https://learn.microsoft.com/graph/api/resources/assignedlicense?view=graph-rest-1.0)
- [customSecurityAttributeValue](https://learn.microsoft.com/graph/api/resources/customsecurityattributevalue?view=graph-rest-1.0)
- [employeeOrgData](https://learn.microsoft.com/graph/api/resources/employeeorgdata?view=graph-rest-1.0)
- [objectIdentity](https://learn.microsoft.com/graph/api/resources/objectidentity?view=graph-rest-1.0)
- [onPremisesExtensionAttributes](https://learn.microsoft.com/graph/api/resources/onpremisesextensionattributes?view=graph-rest-1.0)
- [organization](https://learn.microsoft.com/graph/api/resources/organization?view=graph-rest-1.0)
- [passwordProfile](https://learn.microsoft.com/graph/api/resources/passwordprofile?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
- [users](https://learn.microsoft.com/graph/api/resources/users?view=graph-rest-1.0)
