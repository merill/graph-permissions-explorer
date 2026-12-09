# CopilotCostManagement-Assignment.ReadWrite.All

> Allows the app to read and change which users and security groups each Copilot spending policy applies to, on behalf of the signed-in user. Adding or removing an assignment immediately changes which users are subject to that policy's spending limits, and may grant or remove their ability to consume Copilot credits. This also exposes the identifiers of the security groups targeted by each policy.

Source: https://graphpermissions.merill.net/permission/CopilotCostManagement-Assignment.ReadWrite.All.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Read and write Copilot spending policy assignments
- Description: Allows the app to read and change which users and security groups each Copilot spending policy applies to, without a signed-in user. Adding or removing an assignment immediately changes which users are subject to that policy's spending limits, and may grant or remove their ability to consume Copilot credits. This also exposes the identifiers of the security groups targeted by each policy.
- ID: e8d341e1-ddd7-422e-83ee-b3cd34f21d0a
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write Copilot spending policy assignments
- Description: Allows the app to read and change which users and security groups each Copilot spending policy applies to, on behalf of the signed-in user. Adding or removing an assignment immediately changes which users are subject to that policy's spending limits, and may grant or remove their ability to consume Copilot credits. This also exposes the identifiers of the security groups targeted by each policy.
- ID: 95db0135-a8b4-4ca5-8121-8f693ff53402
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/copilot/costManagement/spendingPolicies/{id}/microsoft.graph.selectedGroupsSpendingPolicy/assignedGroups` | beta | Application, Delegated |  | CopilotCostManagement-Assignment.Read.All (Application) |  |
| DELETE | `/copilot/costManagement/spendingPolicies/{id}/microsoft.graph.selectedGroupsSpendingPolicy/assignedGroups/{id}/$ref` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/copilot/costManagement/spendingPolicies/{id}/microsoft.graph.selectedGroupsSpendingPolicy/assignedGroups/$ref` | beta | Application, Delegated |  | CopilotCostManagement-Assignment.Read.All (Application) |  |
| POST | `/copilot/costManagement/spendingPolicies/{id}/microsoft.graph.selectedGroupsSpendingPolicy/assignedGroups/$ref` | beta | Application, Delegated | Application, Delegated |  |  |
