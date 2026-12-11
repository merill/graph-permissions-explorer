# AuditActivity.Write

> Allows the application to upload bulk activity audit logs to the audit store.

Source: https://graphpermissions.merill.net/permission/AuditActivity.Write.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Upload activity audit logs to the audit store.
- Description: Allows the application to upload bulk activity audit logs to the audit store.
- ID: f6318678-2713-4bb6-b123-233e7336c1bd
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

### Delegated

- Display name: Upload activity audit logs to the audit store.
- Description: Allows the application to upload bulk activity audit logs to the audit store.
- ID: a78fd341-0672-4792-a8ae-a5925b2546eb
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/security/dataSecurityAndGovernance/activities/auditActivities` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/users/{id}/dataSecurityAndGovernance/activities/auditActivities` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
