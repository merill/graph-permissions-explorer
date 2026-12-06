# ContentActivity.Read

> Read contents activity audit log from the audit store.

Source: https://graphpermissions.merill.net/permission/ContentActivity.Read.html
Data checked: 2026-12-06

## Permission types

### Application

- Display name: Read contents activity audit log from the audit store.
- Description: Read contents activity audit log from the audit store.
- ID: 368425e7-6954-4f5a-9d92-90b75bd580c9
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

### Delegated

- Display name: Read contents activity audit log from the audit store.
- Description: Read contents activity audit log from the audit store.
- ID: 62c55b2f-a2b1-4312-8385-be57afd901b4
- Admin consent required: Yes
- Microsoft privilege level: 1 (Low)

## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/users/{id}/dataSecurityAndGovernance/activities/contentActivities/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
