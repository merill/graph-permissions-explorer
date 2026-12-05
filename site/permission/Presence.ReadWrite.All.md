# Presence.ReadWrite.All

> Allows the app to read all presence information and write activity and availability of all users in the directory without a signed-in user. Presence information includes activity, availability, status note, calendar out-of-office message, time zone and location.

Source: https://graphpermissions.merill.net/permission/Presence.ReadWrite.All.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Read and write presence information for all users
- Description: Allows the app to read all presence information and write activity and availability of all users in the directory without a signed-in user. Presence information includes activity, availability, status note, calendar out-of-office message, time zone and location.
- ID: 83cded22-8297-4ff6-a7fa-e97e9545a259
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (10)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/communications/getPresencesByUserId` | v1.0, beta | Application |  | Presence.Read.All (Application) | Get-MgCommunicationPresenceByUserId, Get-MgBetaCommunicationPresenceByUserId |
| GET | `/communications/presences` | v1.0, beta | Application |  | Presence.Read.All (Application) | Get-MgCommunicationPresence, Get-MgBetaCommunicationPresence |
| GET | `/communications/presences/{id}` | v1.0, beta | Application |  | Presence.Read.All (Application) | Get-MgCommunicationPresence, Get-MgBetaCommunicationPresence |
| GET | `/me/presence` | v1.0, beta | Application |  | Presence.Read.All (Application) | Get-MgUserPresence, Get-MgBetaUserPresence |
| GET | `/users/{id}/presence` | v1.0, beta | Application |  | Presence.Read.All (Application) | Get-MgUserPresence, Get-MgBetaUserPresence |
| POST | `/users/{id}/presence/clearPresence` | v1.0, beta | Application | Application |  | Clear-MgUserPresence, Clear-MgBetaUserPresence |
| POST | `/users/{id}/presence/clearUserPreferredPresence` | v1.0, beta | Application | Application |  | Clear-MgUserPresenceUserPreferredPresence, Clear-MgBetaUserPresenceUserPreferredPresence |
| POST | `/users/{id}/presence/setPresence` | v1.0, beta | Application | Application |  | Set-MgUserPresence, Set-MgBetaUserPresence |
| POST | `/users/{id}/presence/setStatusMessage` | v1.0, beta | Application | Application |  | Set-MgUserPresenceStatusMessage, Set-MgBetaUserPresenceStatusMessage |
| POST | `/users/{id}/presence/setUserPreferredPresence` | v1.0, beta | Application | Application |  | Set-MgUserPresenceUserPreferredPresence, Set-MgBetaUserPresenceUserPreferredPresence |

## Data it exposes

- [presence](https://learn.microsoft.com/graph/api/resources/presence?view=graph-rest-1.0)
- [presenceStatusMessage](https://learn.microsoft.com/graph/api/resources/presencestatusmessage?view=graph-rest-1.0)
