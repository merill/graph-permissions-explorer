# User-OnPremisesSyncBehavior.ReadWrite.All

> Allows the app to read and update the on-premises sync behavior of users on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/User-OnPremisesSyncBehavior.ReadWrite.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read and update the on-premises sync behavior of users
- Description: Allows the app to update the on-premises sync behavior of all users without a signed-in user.
- ID: a94a502d-0281-4d15-8cd2-682ac9362c4c
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and update the on-premises sync behavior of users
- Description: Allows the app to read and update the on-premises sync behavior of users on behalf of the signed-in user.
- ID: 7ff9afdd-0cdb-439d-a61c-fea3e9339e89
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (8)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/contacts/{id}/onPremisesSyncBehavior` | beta | Application, Delegated | Delegated |  | Get-MgBetaContactOnPremiseSyncBehavior |
| PATCH | `/contacts/{id}/onPremisesSyncBehavior` | beta | Application, Delegated | Delegated |  | Update-MgBetaContactOnPremiseSyncBehavior |
| GET | `/groups/{id}/onPremisesSyncBehavior` | beta | Application, Delegated | Delegated | Group-OnPremisesSyncBehavior.ReadWrite.All (Application) | Get-MgBetaGroupOnPremiseSyncBehavior |
| PATCH | `/groups/{id}/onPremisesSyncBehavior` | beta | Application, Delegated | Delegated | Group-OnPremisesSyncBehavior.ReadWrite.All (Application) | Update-MgBetaGroupOnPremiseSyncBehavior |
| GET | `/users/{id}/onPremisesSyncBehavior` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaUserOnPremiseSyncBehavior |
| PATCH | `/users/{id}/onPremisesSyncBehavior` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaUserOnPremiseSyncBehavior |
| GET | `/users/onPremisesSyncBehavior` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/users/onPremisesSyncBehavior` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [contact](https://learn.microsoft.com/graph/api/resources/contact?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [onPremisesSyncBehavior](https://learn.microsoft.com/graph/api/resources/onpremisessyncbehavior?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
