# CopilotCostManagement-CreditReq.ReadWrite.All

> Allows the app to read, approve, and reject credit requests in the organization, on behalf of the signed-in user. Approving a request records the decision but does not itself assign credits.

Source: https://graphpermissions.merill.net/permission/CopilotCostManagement-CreditReq.ReadWrite.All.html
Data checked: 2026-12-11

## Permission types


### Delegated

- Display name: Read and decide Copilot credit requests
- Description: Allows the app to read, approve, and reject credit requests in the organization, on behalf of the signed-in user. Approving a request records the decision but does not itself assign credits.
- ID: 29dc273e-f551-4fe3-a672-05bea406787f
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/copilot/costManagement/creditRequests` | beta | Delegated |  | CopilotCostManagement-CreditReq.Read.All (Delegated) |  |
| GET | `/copilot/costManagement/creditRequests/{id}` | beta | Delegated |  | CopilotCostManagement-CreditReq.Read.All (Delegated) |  |
| PATCH | `/copilot/costManagement/creditRequests/{id}` | beta | Delegated | Delegated |  |  |
| POST | `/copilot/costManagement/creditRequests/batchRecordDecisions` | beta | Delegated | Delegated |  |  |
