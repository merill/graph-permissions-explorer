# ApprovalSolution.Read

> Allows the app to read approvals on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/ApprovalSolution.Read.html
Data checked: 2026-12-09

## Permission types


### Delegated

- Display name: Read approvals
- Description: Allows the app to read approvals on behalf of the signed-in user.
- ID: b0df437d-d341-4df0-aa3e-89ca81a1207f
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (9)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/solutions/approval` | beta | Delegated | Delegated |  |  |
| GET | `/solutions/approval/approvalItems` | beta | Delegated | Delegated |  |  |
| GET | `/solutions/approval/approvalItems/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/solutions/approval/approvalItems/{id}/requests` | beta | Delegated | Delegated |  |  |
| GET | `/solutions/approval/approvalItems/{id}/requests/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/solutions/approval/approvalItems/{id}/responses` | beta | Delegated | Delegated |  |  |
| GET | `/solutions/approval/approvalItems/{id}/responses/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/solutions/approval/operations/{id}` | beta | Delegated | Delegated |  |  |
| POST | `/solutions/approval/provision` | beta | Delegated | Delegated |  |  |

## Data it exposes

- [approvalItem](https://learn.microsoft.com/graph/api/resources/approvalitem?view=graph-rest-1.0)
- [approvalItemRequest](https://learn.microsoft.com/graph/api/resources/approvalitemrequest?view=graph-rest-1.0)
- [approvalItemResponse](https://learn.microsoft.com/graph/api/resources/approvalitemresponse?view=graph-rest-1.0)
- [approvalOperation](https://learn.microsoft.com/graph/api/resources/approvaloperation?view=graph-rest-1.0)
- [approvalSolution](https://learn.microsoft.com/graph/api/resources/approvalsolution?view=graph-rest-1.0)
