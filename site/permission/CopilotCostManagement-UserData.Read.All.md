# CopilotCostManagement-UserData.Read.All

> Allows the app to read organizational Copilot cost data on behalf of the signed-in user: any named user's credit balance, per-user consumption rankings, usage by security group, and raw per-user consumption by service or activity session. This exposes users' consumption, group identifiers, native session identifiers when available, and first and last activity timestamps.

Source: https://graphpermissions.merill.net/permission/CopilotCostManagement-UserData.Read.All.html
Last changed: 2026-12-16 (3 APIs added)
Data checked: 2026-12-17

## Permission types

### Application

- Display name: Read Copilot cost data for all users and groups
- Description: Allows the app to read organizational Copilot cost data without a signed-in user: any named user's credit balance, per-user consumption rankings, usage by security group, and raw per-user consumption by service or activity session. This exposes users' consumption, group identifiers, native session identifiers when available, and first and last activity timestamps.
- ID: 1e10acef-60ab-47bf-bf88-7fd8d39f7faa
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read Copilot cost data for all users and groups
- Description: Allows the app to read organizational Copilot cost data on behalf of the signed-in user: any named user's credit balance, per-user consumption rankings, usage by security group, and raw per-user consumption by service or activity session. This exposes users' consumption, group identifiers, native session identifiers when available, and first and last activity timestamps.
- ID: d3f39420-6eec-4e63-98ba-b2866ef3ba99
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (14)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/copilot/costManagement/spendingPolicyBalances` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/copilot/costManagement/spendingPolicyBalances/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/copilot/costManagement/usageReports/groupUsageRecords` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/copilot/costManagement/usageReports/groupUsageRecords/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/copilot/costManagement/usageReports/userUsageDetails/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/copilot/costManagement/usageReports/userUsageDetails/{id}/services` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/copilot/costManagement/usageReports/userUsageDetails/{id}/sessions` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/copilot/costManagement/usageReports/userUsageRecords` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/copilot/costManagement/usageReports/userUsageRecords/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/copilot/costManagement/userBalances` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/copilot/costManagement/userBalances/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/copilot/costManagement/userBalances/{id}/serviceBalances` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/copilot/costManagement/userBalances/{id}/serviceBalances/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/copilot/costManagement/userBalances/{id}/serviceBalances/{id}/service` | beta | Application, Delegated | Application, Delegated |  |  |
