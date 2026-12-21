# CopilotCostManagement.Read.All

> Allows the app to read all Copilot cost data on behalf of the signed-in user: any user's credit balance, rankings, raw usage by service or activity session, native session identifiers when available, first and last activity timestamps, security-group usage, spending policies, configuration, assignments, and creator, modifier and alert-recipient identities. This is the broadest read permission.

Source: https://graphpermissions.merill.net/permission/CopilotCostManagement.Read.All.html
Last changed: 2026-12-16 (19 APIs added)
Data checked: 2026-12-21

## Permission types

### Application

- Display name: Read all Copilot cost management data
- Description: Allows the app to read all organizational Copilot cost data without a signed-in user: tenant and user credit balances, service and funding-class reports, per-user rankings, raw usage by service or session, native session IDs when available, first and last activity timestamps, security-group usage, spending policies, configuration, assignments, and creator, modifier and alert-recipient identities.
- ID: f033faa1-6d51-46ba-824a-ad86f514eed1
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read all Copilot cost management data
- Description: Allows the app to read all Copilot cost data on behalf of the signed-in user: any user's credit balance, rankings, raw usage by service or activity session, native session identifiers when available, first and last activity timestamps, security-group usage, spending policies, configuration, assignments, and creator, modifier and alert-recipient identities. This is the broadest read permission.
- ID: c0fcd4f8-e2a8-4162-892c-652d9bb651fd
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (43)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/copilot/costManagement/getTenantCreditBalance` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/copilot/costManagement/modelProviders` | beta | Application, Delegated |  |  |  |
| GET | `/copilot/costManagement/modelProviders/{id}` | beta | Application, Delegated |  |  |  |
| GET | `/copilot/costManagement/modelProviders/{id}/baseModelFamily` | beta | Application, Delegated |  |  |  |
| GET | `/copilot/costManagement/modelProviders/{id}/modelFamilies` | beta | Application, Delegated |  |  |  |
| GET | `/copilot/costManagement/modelProviders/{id}/modelFamilies/{id}` | beta | Application, Delegated |  |  |  |
| GET | `/copilot/costManagement/modelTemplates` | beta | Application, Delegated |  | CopilotCostManagement-Policy.Read.All (Application) |  |
| GET | `/copilot/costManagement/modelTemplates/{id}` | beta | Application, Delegated |  | CopilotCostManagement-Policy.Read.All (Application) |  |
| GET | `/copilot/costManagement/services` | beta | Application, Delegated |  |  |  |
| GET | `/copilot/costManagement/services/{id}` | beta | Application, Delegated |  |  |  |
| GET | `/copilot/costManagement/spendingPolicies` | beta | Application, Delegated |  | CopilotCostManagement-Policy.Read.All (Application) |  |
| GET | `/copilot/costManagement/spendingPolicies/{id}` | beta | Application, Delegated |  | CopilotCostManagement-Policy.Read.All (Application) |  |
| GET | `/copilot/costManagement/spendingPolicies/{id}/emailThresholdSettings` | beta | Application, Delegated |  | CopilotCostManagement-Policy.Read.All (Application) |  |
| GET | `/copilot/costManagement/spendingPolicies/{id}/emailThresholdSettings/recipients` | beta | Application, Delegated |  | CopilotCostManagement-Policy.Read.All (Application) |  |
| GET | `/copilot/costManagement/spendingPolicies/{id}/emailThresholdSettings/recipients/$ref` | beta | Application, Delegated |  | CopilotCostManagement-Policy.Read.All (Application) |  |
| GET | `/copilot/costManagement/spendingPolicies/{id}/microsoft.graph.selectedEnvironmentsSpendingPolicy/assignedEnvironments` | beta | Application, Delegated |  | CopilotCostManagement-Policy.Read.All (Application) |  |
| GET | `/copilot/costManagement/spendingPolicies/{id}/microsoft.graph.selectedGroupsSpendingPolicy/assignedGroups` | beta | Application, Delegated |  | CopilotCostManagement-Assignment.Read.All (Application) |  |
| GET | `/copilot/costManagement/spendingPolicies/{id}/microsoft.graph.selectedGroupsSpendingPolicy/assignedGroups/$ref` | beta | Application, Delegated |  | CopilotCostManagement-Assignment.Read.All (Application) |  |
| GET | `/copilot/costManagement/spendingPolicies/{id}/microsoft.graph.specificPackagesSpendingPolicy/assignedPackages/$ref` | beta | Application, Delegated |  | CopilotCostManagement-Policy.Read.All (Application) |  |
| GET | `/copilot/costManagement/spendingPolicies/{id}/modelTemplate` | beta | Application, Delegated |  | CopilotCostManagement-Policy.Read.All (Application) |  |
| GET | `/copilot/costManagement/spendingPolicies/{id}/serviceSettings` | beta | Application, Delegated |  | CopilotCostManagement-Policy.Read.All (Application) |  |
| GET | `/copilot/costManagement/spendingPolicies/{id}/serviceSettings/{id}` | beta | Application, Delegated |  | CopilotCostManagement-Policy.Read.All (Application) |  |
| GET | `/copilot/costManagement/spendingPolicies/{id}/serviceSettings/{id}/service` | beta | Application, Delegated |  | CopilotCostManagement-Policy.Read.All (Application) |  |
| GET | `/copilot/costManagement/spendingPolicyBalances` | beta | Application, Delegated |  | CopilotCostManagement-UserData.Read.All (Application) |  |
| GET | `/copilot/costManagement/spendingPolicyBalances/{id}` | beta | Application, Delegated |  | CopilotCostManagement-UserData.Read.All (Application) |  |
| GET | `/copilot/costManagement/usageReports/fundingUsageRecords` | beta | Application, Delegated |  |  |  |
| GET | `/copilot/costManagement/usageReports/groupUsageRecords` | beta | Application, Delegated |  | CopilotCostManagement-UserData.Read.All (Application) |  |
| GET | `/copilot/costManagement/usageReports/groupUsageRecords/{id}` | beta | Application, Delegated |  | CopilotCostManagement-UserData.Read.All (Application) |  |
| GET | `/copilot/costManagement/usageReports/serviceUsageRecords` | beta | Application, Delegated |  |  |  |
| GET | `/copilot/costManagement/usageReports/serviceUsageRecords/{id}` | beta | Application, Delegated |  |  |  |
| GET | `/copilot/costManagement/usageReports/serviceUsageRecords/{id}/service` | beta | Application, Delegated |  |  |  |
| GET | `/copilot/costManagement/usageReports/spendingPolicyUsageRecords` | beta | Application, Delegated |  |  |  |
| GET | `/copilot/costManagement/usageReports/spendingPolicyUsageRecords/{id}` | beta | Application, Delegated |  |  |  |
| GET | `/copilot/costManagement/usageReports/userUsageDetails/{id}` | beta | Application, Delegated |  | CopilotCostManagement-UserData.Read.All (Application) |  |
| GET | `/copilot/costManagement/usageReports/userUsageDetails/{id}/services` | beta | Application, Delegated |  | CopilotCostManagement-UserData.Read.All (Application) |  |
| GET | `/copilot/costManagement/usageReports/userUsageDetails/{id}/sessions` | beta | Application, Delegated |  | CopilotCostManagement-UserData.Read.All (Application) |  |
| GET | `/copilot/costManagement/usageReports/userUsageRecords` | beta | Application, Delegated |  | CopilotCostManagement-UserData.Read.All (Application) |  |
| GET | `/copilot/costManagement/usageReports/userUsageRecords/{id}` | beta | Application, Delegated |  | CopilotCostManagement-UserData.Read.All (Application) |  |
| GET | `/copilot/costManagement/userBalances` | beta | Application, Delegated |  | CopilotCostManagement-UserData.Read.All (Application) |  |
| GET | `/copilot/costManagement/userBalances/{id}` | beta | Application, Delegated |  | CopilotCostManagement-UserData.Read.All (Application) |  |
| GET | `/copilot/costManagement/userBalances/{id}/serviceBalances` | beta | Application, Delegated |  | CopilotCostManagement-UserData.Read.All (Application) |  |
| GET | `/copilot/costManagement/userBalances/{id}/serviceBalances/{id}` | beta | Application, Delegated |  | CopilotCostManagement-UserData.Read.All (Application) |  |
| GET | `/copilot/costManagement/userBalances/{id}/serviceBalances/{id}/service` | beta | Application, Delegated |  | CopilotCostManagement-UserData.Read.All (Application) |  |
