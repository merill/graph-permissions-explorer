# Group-OnPremisesSyncBehavior.ReadWrite.All

> Allows the app to read and update the on-premises sync behavior of groups on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/Group-OnPremisesSyncBehavior.ReadWrite.All.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Read and update the on-premises sync behavior of groups
- Description: Allows the app to update the on-premises sync behavior of all groups without a signed-in user.
- ID: 2d9bd318-b883-40be-9df7-63ec4fcdc424
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and update the on-premises sync behavior of groups
- Description: Allows the app to read and update the on-premises sync behavior of groups on behalf of the signed-in user.
- ID: 37e00479-5776-4659-aecf-4841ec5d590a
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (8)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/contacts/{id}/onPremisesSyncBehavior` | beta | Application, Delegated | Delegated |  | Get-MgBetaContactOnPremiseSyncBehavior |
| PATCH | `/contacts/{id}/onPremisesSyncBehavior` | beta | Application, Delegated | Delegated |  | Update-MgBetaContactOnPremiseSyncBehavior |
| GET | `/groups/{id}/onPremisesSyncBehavior` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaGroupOnPremiseSyncBehavior |
| PATCH | `/groups/{id}/onPremisesSyncBehavior` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaGroupOnPremiseSyncBehavior |
| GET | `/groups/onPremisesSyncBehavior` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/groups/onPremisesSyncBehavior` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/onPremisesSyncBehavior` | beta | Application, Delegated | Delegated | User-OnPremisesSyncBehavior.ReadWrite.All (Application) | Get-MgBetaUserOnPremiseSyncBehavior |
| PATCH | `/users/{id}/onPremisesSyncBehavior` | beta | Application, Delegated | Delegated | User-OnPremisesSyncBehavior.ReadWrite.All (Application) | Update-MgBetaUserOnPremiseSyncBehavior |

## Data it exposes

- [contact](https://learn.microsoft.com/graph/api/resources/contact?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [onPremisesSyncBehavior](https://learn.microsoft.com/graph/api/resources/onpremisessyncbehavior?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
