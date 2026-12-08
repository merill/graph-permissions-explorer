# Presence.ReadWrite

> Allows the app to read the presence information and write activity and availability on behalf of the signed-in user. Presence information includes activity, availability, status note, calendar out-of-office message, timezone and location.

Source: https://graphpermissions.merill.net/permission/Presence.ReadWrite.html
Last changed: 2026-12-05 (4 APIs added)
Data checked: 2026-12-08

## Permission types


### Delegated

- Display name: Read and write a user's presence information
- Description: Allows the app to read the presence information and write activity and availability on behalf of the signed-in user. Presence information includes activity, availability, status note, calendar out-of-office message, timezone and location.
- ID: 8d3c54a7-cf58-4773-bf81-c0cd6ad522bb
- Admin consent required: No
- Microsoft privilege level: 2 (Medium)

## APIs (13)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/me/presence/clearAutomaticLocation` | v1.0, beta | Delegated | Delegated |  | Clear-MgUserPresenceAutomaticLocation, Clear-MgBetaUserPresenceAutomaticLocation |
| POST | `/me/presence/clearLocation` | v1.0, beta | Delegated | Delegated |  | Clear-MgUserPresenceLocation, Clear-MgBetaUserPresenceLocation |
| POST | `/me/presence/setAutomaticLocation` | v1.0, beta | Delegated | Delegated |  | Set-MgUserPresenceAutomaticLocation, Set-MgBetaUserPresenceAutomaticLocation |
| POST | `/me/presence/setManualLocation` | v1.0, beta | Delegated | Delegated |  | Set-MgUserPresenceManualLocation, Set-MgBetaUserPresenceManualLocation |
| POST | `/users/{id}/presence/clearautomaticlocation` | v1.0, beta | Delegated | Delegated |  | Clear-MgUserPresenceAutomaticLocation, Clear-MgBetaUserPresenceAutomaticLocation |
| POST | `/users/{id}/presence/clearlocation` | v1.0, beta | Delegated | Delegated |  | Clear-MgUserPresenceLocation, Clear-MgBetaUserPresenceLocation |
| POST | `/users/{id}/presence/clearPresence` | v1.0, beta | Delegated | Delegated |  | Clear-MgUserPresence, Clear-MgBetaUserPresence |
| POST | `/users/{id}/presence/clearUserPreferredPresence` | v1.0, beta | Delegated | Delegated |  | Clear-MgUserPresenceUserPreferredPresence, Clear-MgBetaUserPresenceUserPreferredPresence |
| POST | `/users/{id}/presence/setautomaticlocation` | v1.0, beta | Delegated | Delegated |  | Set-MgUserPresenceAutomaticLocation, Set-MgBetaUserPresenceAutomaticLocation |
| POST | `/users/{id}/presence/setmanuallocation` | v1.0, beta | Delegated | Delegated |  | Set-MgUserPresenceManualLocation, Set-MgBetaUserPresenceManualLocation |
| POST | `/users/{id}/presence/setPresence` | v1.0, beta | Delegated | Delegated |  | Set-MgUserPresence, Set-MgBetaUserPresence |
| POST | `/users/{id}/presence/setStatusMessage` | v1.0, beta | Delegated | Delegated |  | Set-MgUserPresenceStatusMessage, Set-MgBetaUserPresenceStatusMessage |
| POST | `/users/{id}/presence/setUserPreferredPresence` | v1.0, beta | Delegated | Delegated |  | Set-MgUserPresenceUserPreferredPresence, Set-MgBetaUserPresenceUserPreferredPresence |

## Data it exposes

- [presenceStatusMessage](https://learn.microsoft.com/graph/api/resources/presencestatusmessage?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
