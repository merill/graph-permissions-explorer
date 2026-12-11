# ApprovalSolutionResponse.ReadWrite

> Allows the app to read and respond to approvals on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/ApprovalSolutionResponse.ReadWrite.html
Data checked: 2026-12-11

## Permission types


### Delegated

- Display name: Read and respond to approvals assigned to the current user
- Description: Allows the app to read and respond to approvals on behalf of the signed-in user.
- ID: 89d944f2-2011-44ad-830c-aa9bf5ef2319
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (10)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/solutions/approval` | beta | Delegated |  | ApprovalSolution.Read (Delegated) |  |
| GET | `/solutions/approval/approvalItems` | beta | Delegated |  | ApprovalSolution.Read (Delegated) |  |
| GET | `/solutions/approval/approvalItems/{id}` | beta | Delegated |  | ApprovalSolution.Read (Delegated) |  |
| GET | `/solutions/approval/approvalItems/{id}/requests` | beta | Delegated |  | ApprovalSolution.Read (Delegated) |  |
| GET | `/solutions/approval/approvalItems/{id}/requests/{id}` | beta | Delegated |  | ApprovalSolution.Read (Delegated) |  |
| GET | `/solutions/approval/approvalItems/{id}/responses` | beta | Delegated |  | ApprovalSolution.Read (Delegated) |  |
| POST | `/solutions/approval/approvalItems/{id}/responses` | beta | Delegated |  | ApprovalSolution.ReadWrite (Delegated) |  |
| GET | `/solutions/approval/approvalItems/{id}/responses/{id}` | beta | Delegated |  | ApprovalSolution.Read (Delegated) |  |
| GET | `/solutions/approval/operations/{id}` | beta | Delegated |  | ApprovalSolution.Read (Delegated) |  |
| POST | `/solutions/approval/provision` | beta | Delegated |  | ApprovalSolution.Read (Delegated) |  |

## Data it exposes

- [approvalItem](https://learn.microsoft.com/graph/api/resources/approvalitem?view=graph-rest-1.0)
- [approvalItemRequest](https://learn.microsoft.com/graph/api/resources/approvalitemrequest?view=graph-rest-1.0)
- [approvalItemResponse](https://learn.microsoft.com/graph/api/resources/approvalitemresponse?view=graph-rest-1.0)
- [approvalOperation](https://learn.microsoft.com/graph/api/resources/approvaloperation?view=graph-rest-1.0)
- [approvalSolution](https://learn.microsoft.com/graph/api/resources/approvalsolution?view=graph-rest-1.0)
