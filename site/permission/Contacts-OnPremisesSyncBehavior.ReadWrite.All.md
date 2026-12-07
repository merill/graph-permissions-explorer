# Contacts-OnPremisesSyncBehavior.ReadWrite.All

> Allows the app to read and update the on-premises sync behavior of contacts a user has permissions to, including their own and shared contacts.

Source: https://graphpermissions.merill.net/permission/Contacts-OnPremisesSyncBehavior.ReadWrite.All.html
Last changed: 2026-12-05 (4 APIs added)
Data checked: 2026-12-07

## Permission types

### Application

- Display name: Read and update the on-premises sync behavior of contacts
- Description: Allows the app to update the on-premises sync behavior of all contacts in all mailboxes without a signed-in user.
- ID: c8948c23-e66b-42db-83fd-770b71ab78d2
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and update the on-premises sync behavior of contacts
- Description: Allows the app to read and update the on-premises sync behavior of contacts a user has permissions to, including their own and shared contacts.
- ID: 1e4c6c41-0803-4f52-85ef-0a5d63ad8670
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (14)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/contacts/{id}/onPremisesSyncBehavior` | beta | Application, Delegated | Delegated |  | Get-MgBetaContactOnPremiseSyncBehavior |
| PATCH | `/contacts/{id}/onPremisesSyncBehavior` | beta | Application, Delegated | Delegated |  | Update-MgBetaContactOnPremiseSyncBehavior |
| GET | `/groups/{id}/onPremisesSyncBehavior` | beta | Application, Delegated | Delegated | Group-OnPremisesSyncBehavior.ReadWrite.All (Application) | Get-MgBetaGroupOnPremiseSyncBehavior |
| PATCH | `/groups/{id}/onPremisesSyncBehavior` | beta | Application, Delegated | Delegated | Group-OnPremisesSyncBehavior.ReadWrite.All (Application) | Update-MgBetaGroupOnPremiseSyncBehavior |
| GET | `/me/contacts/{id}/onPremisesSyncBehavior` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/me/contacts/{id}/onPremisesSyncBehavior` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/me/contacts/onPremisesSyncBehavior` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/me/contacts/onPremisesSyncBehavior` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/contacts/{id}/onPremisesSyncBehavior` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/users/{id}/contacts/{id}/onPremisesSyncBehavior` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/contacts/onPremisesSyncBehavior` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/users/{id}/contacts/onPremisesSyncBehavior` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/onPremisesSyncBehavior` | beta | Application, Delegated | Delegated | User-OnPremisesSyncBehavior.ReadWrite.All (Application) | Get-MgBetaUserOnPremiseSyncBehavior |
| PATCH | `/users/{id}/onPremisesSyncBehavior` | beta | Application, Delegated | Delegated | User-OnPremisesSyncBehavior.ReadWrite.All (Application) | Update-MgBetaUserOnPremiseSyncBehavior |

## Data it exposes

- [contact](https://learn.microsoft.com/graph/api/resources/contact?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [onPremisesSyncBehavior](https://learn.microsoft.com/graph/api/resources/onpremisessyncbehavior?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
