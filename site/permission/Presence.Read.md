# Presence.Read

> Allows the app to read presence information on behalf of the signed-in user. Presence information includes activity, availability, status note, calendar out-of-office message, timezone and location.

Source: https://graphpermissions.merill.net/permission/Presence.Read.html
Data checked: 2026-12-07

## Permission types


### Delegated

- Display name: Read user's presence information
- Description: Allows the app to read presence information on behalf of the signed-in user. Presence information includes activity, availability, status note, calendar out-of-office message, timezone and location.
- ID: 76bc735e-aecd-4a1d-8b4c-2b915deabb79
- Admin consent required: No
- Microsoft privilege level: 2 (Medium)

## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/communications/presences` | v1.0, beta | Delegated | Delegated |  | Get-MgCommunicationPresence, Get-MgBetaCommunicationPresence |
| GET | `/communications/presences/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgCommunicationPresence, Get-MgBetaCommunicationPresence |
| GET | `/me/presence` | v1.0, beta | Delegated | Delegated |  | Get-MgUserPresence, Get-MgBetaUserPresence |
| GET | `/users/{id}/presence` | v1.0, beta | Delegated | Delegated |  | Get-MgUserPresence, Get-MgBetaUserPresence |

## Data it exposes

- [presence](https://learn.microsoft.com/graph/api/resources/presence?view=graph-rest-1.0)
