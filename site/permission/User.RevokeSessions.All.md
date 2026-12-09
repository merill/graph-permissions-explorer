# User.RevokeSessions.All

> Allow the app to revoke all sign in sessions for a user, on behalf of a signed-in user.

Source: https://graphpermissions.merill.net/permission/User.RevokeSessions.All.html
Last changed: 2026-12-05 (1 API added)
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Revoke all sign in sessions for a user
- Description: Allow the app to revoke all sign in sessions for a user, without a signed-in user.
- ID: 77f3a031-c388-4f99-b373-dc68676a979e
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Revoke all sign in sessions for a user
- Description: Allow the app to revoke all sign in sessions for a user, on behalf of a signed-in user.
- ID: fc30e98b-8810-4501-81f5-c20a3196387b
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (6)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/me/agentSignInSessions/{id}/revoke` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/me/invalidateAllRefreshTokens` | beta | Application, Delegated | Application, Delegated |  | Invoke-MgBetaInvalidateAllUserRefreshToken |
| POST | `/me/revokeSignInSessions` | v1.0, beta | Application, Delegated | Application, Delegated |  | Revoke-MgUserSignInSession, Revoke-MgBetaUserSignInSession |
| POST | `/users/{id}/agentSignInSessions/{id}/revoke` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/users/{id}/invalidateAllRefreshTokens` | beta | Application, Delegated | Application, Delegated |  | Invoke-MgBetaInvalidateAllUserRefreshToken |
| POST | `/users/{id}/revokeSignInSessions` | v1.0, beta | Application, Delegated | Application, Delegated |  | Revoke-MgUserSignInSession, Revoke-MgBetaUserSignInSession |
