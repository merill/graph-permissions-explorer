# ApprovalSolution.ReadWrite

> Allows the app to provision, read, create, and respond to approvals on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/ApprovalSolution.ReadWrite.html
Data checked: 2026-12-09

## Permission types


### Delegated

- Display name: Read, create, and respond to approvals
- Description: Allows the app to provision, read, create, and respond to approvals on behalf of the signed-in user.
- ID: 6768d3af-4562-48ff-82d2-c5e19eb21b9c
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (12)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/solutions/approval` | beta | Delegated |  | ApprovalSolution.Read (Delegated) |  |
| GET | `/solutions/approval/approvalItems` | beta | Delegated | Delegated |  |  |
| POST | `/solutions/approval/approvalItems` | beta | Delegated | Delegated |  |  |
| GET | `/solutions/approval/approvalItems/{id}` | beta | Delegated |  | ApprovalSolution.Read (Delegated) |  |
| POST | `/solutions/approval/approvalItems/{id}/cancel` | beta | Delegated | Delegated |  |  |
| GET | `/solutions/approval/approvalItems/{id}/requests` | beta | Delegated |  | ApprovalSolution.Read (Delegated) |  |
| GET | `/solutions/approval/approvalItems/{id}/requests/{id}` | beta | Delegated |  | ApprovalSolution.Read (Delegated) |  |
| GET | `/solutions/approval/approvalItems/{id}/responses` | beta | Delegated | Delegated |  |  |
| POST | `/solutions/approval/approvalItems/{id}/responses` | beta | Delegated | Delegated |  |  |
| GET | `/solutions/approval/approvalItems/{id}/responses/{id}` | beta | Delegated |  | ApprovalSolution.Read (Delegated) |  |
| GET | `/solutions/approval/operations/{id}` | beta | Delegated |  | ApprovalSolution.Read (Delegated) |  |
| POST | `/solutions/approval/provision` | beta | Delegated |  | ApprovalSolution.Read (Delegated) |  |

## Data it exposes

- [approvalIdentitySet](https://learn.microsoft.com/graph/api/resources/approvalidentityset?view=graph-rest-1.0)
- [approvalItem](https://learn.microsoft.com/graph/api/resources/approvalitem?view=graph-rest-1.0)
- [approvalItemRequest](https://learn.microsoft.com/graph/api/resources/approvalitemrequest?view=graph-rest-1.0)
- [approvalItemResponse](https://learn.microsoft.com/graph/api/resources/approvalitemresponse?view=graph-rest-1.0)
- [approvalOperation](https://learn.microsoft.com/graph/api/resources/approvaloperation?view=graph-rest-1.0)
- [approvalSolution](https://learn.microsoft.com/graph/api/resources/approvalsolution?view=graph-rest-1.0)
