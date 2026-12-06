# CopilotCostManagement-UserData.Read.All

> Allows the app to read identity-attributed Copilot cost management data for the organization on behalf of the signed-in user, including any named user's Copilot credit balance, per-user consumption rankings, and usage aggregated by security group. This exposes individual users' Copilot consumption and the identifiers of the security groups used to scope Copilot spending.

Source: https://graphpermissions.merill.net/permission/CopilotCostManagement-UserData.Read.All.html
Data checked: 2026-12-06

## Permission types


### Delegated

- Display name: Read Copilot cost data for all users and groups
- Description: Allows the app to read identity-attributed Copilot cost management data for the organization on behalf of the signed-in user, including any named user's Copilot credit balance, per-user consumption rankings, and usage aggregated by security group. This exposes individual users' Copilot consumption and the identifiers of the security groups used to scope Copilot spending.
- ID: d3f39420-6eec-4e63-98ba-b2866ef3ba99
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (11)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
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
