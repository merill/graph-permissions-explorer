# IdentityRiskEvent.ReadWrite.All

> Allows the app to read and update identity risk event information for all users in your organization on behalf of the signed-in user. Update operations include confirming risk event detections.

Source: https://graphpermissions.merill.net/permission/IdentityRiskEvent.ReadWrite.All.html
Last changed: 2026-12-24 (2 APIs added)
Data checked: 2026-12-26

## Permission types

### Application

- Display name: Read and write all risk detection information
- Description: Allows the app to read and update identity risk detection information for your organization without a signed-in user. Update operations include confirming risk event detections. 
- ID: db06fb33-1953-4b7b-a2ac-f1e2c854f7ae
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write identity risk event information
- Description: Allows the app to read and update identity risk event information for all users in your organization on behalf of the signed-in user. Update operations include confirming risk event detections.
- ID: 9e4862a5-b68f-479e-848a-4e07e25c9916
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (8)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/auditLogs/signIns/confirmCompromised` | v1.0, beta | Application | Application |  | Confirm-MgAuditLogSignInCompromised, Confirm-MgBetaAuditLogSignInCompromised |
| POST | `/auditLogs/signIns/confirmSafe` | v1.0, beta | Application | Application |  | Confirm-MgAuditLogSignInSafe, Confirm-MgBetaAuditLogSignInSafe |
| POST | `/auditLogs/signIns/dismiss` | v1.0, beta | Application | Application |  | Invoke-MgDismissAuditLogSignIn, Invoke-MgBetaDismissAuditLogSignIn |
| POST | `/identityProtection/agentRiskDetections/dismiss` | beta | Delegated | Delegated |  |  |
| GET | `/identityProtection/agentRiskDetections/ownerContext` | beta | Delegated | Delegated |  |  |
| POST | `/identityProtection/agentRiskDetections/submit` | beta | Application | Application |  |  |
| GET | `/identityProtection/settings/agentNotifications` | beta | Application, Delegated |  | IdentityRiskEvent.Read.All (Application) |  |
| PATCH | `/identityProtection/settings/agentNotifications` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [signIn](https://learn.microsoft.com/graph/api/resources/signin?view=graph-rest-1.0)
