# CopilotCostManagement-Assignment.Read.All

> Allows the app to read which users and security groups each Copilot spending policy applies to, on behalf of the signed-in user. This exposes the identifiers of the security groups and the users that are targeted by each policy.

Source: https://graphpermissions.merill.net/permission/CopilotCostManagement-Assignment.Read.All.html
Data checked: 2026-12-08

## Permission types

### Application

- Display name: Read Copilot spending policy assignments
- Description: Allows the app to read which users and security groups each Copilot spending policy applies to, without a signed-in user. This exposes the identifiers of the security groups and the users that are targeted by each policy.
- ID: 8e41e0e4-d03a-475a-8ece-129d8cde33f2
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read Copilot spending policy assignments
- Description: Allows the app to read which users and security groups each Copilot spending policy applies to, on behalf of the signed-in user. This exposes the identifiers of the security groups and the users that are targeted by each policy.
- ID: fa5c8c5b-5aef-4d37-a426-02fdbb9c4a74
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/copilot/costManagement/spendingPolicies/{id}/microsoft.graph.selectedGroupsSpendingPolicy/assignedGroups` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/copilot/costManagement/spendingPolicies/{id}/microsoft.graph.selectedGroupsSpendingPolicy/assignedGroups/$ref` | beta | Application, Delegated | Application, Delegated |  |  |
