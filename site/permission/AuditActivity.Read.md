# AuditActivity.Read

> Read activity audit log from the audit store.

Source: https://graphpermissions.merill.net/permission/AuditActivity.Read.html
Data checked: 2026-12-08

## Permission types

### Application

- Display name: Read activity audit log from the audit store.
- Description: Read activity audit log from the audit store.
- ID: 99bc85fb-e857-4220-9f8c-3a1c83148d2e
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

### Delegated

- Display name: Read activity audit log from the audit store.
- Description: Read activity audit log from the audit store.
- ID: 16786f81-40d2-4116-bb26-d1a753bf0b20
- Admin consent required: Yes
- Microsoft privilege level: 1 (Low)

## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/users/{id}/dataSecurityAndGovernance/activities/auditActivities/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
