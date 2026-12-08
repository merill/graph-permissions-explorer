# CopilotCostManagement-CreditReq.Read.All

> Allows the app to read credit requests submitted in the organization, on behalf of the signed-in user. This exposes request details and the identities associated with each request.

Source: https://graphpermissions.merill.net/permission/CopilotCostManagement-CreditReq.Read.All.html
Data checked: 2026-12-08

## Permission types


### Delegated

- Display name: Read Copilot credit requests
- Description: Allows the app to read credit requests submitted in the organization, on behalf of the signed-in user. This exposes request details and the identities associated with each request.
- ID: 0696c9ff-8589-4687-8015-58a87d0ae29f
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/copilot/costManagement/creditRequests` | beta | Delegated | Delegated |  |  |
| GET | `/copilot/costManagement/creditRequests/{id}` | beta | Delegated | Delegated |  |  |
