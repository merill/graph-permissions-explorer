# CopilotCostManagement-Policy.Read.All

> Allows the app to read Copilot spending policies and their configuration on behalf of the signed-in user, including budget limits and alert thresholds. This also exposes the identities of the users who created and last modified each policy and of the users who receive its alert notifications.

Source: https://graphpermissions.merill.net/permission/CopilotCostManagement-Policy.Read.All.html
Last changed: 2026-12-16 (6 APIs added)
Data checked: 2026-12-16

## Permission types

### Application

- Display name: Read Copilot spending policies
- Description: Allows the app to read Copilot spending policies and their configuration without a signed-in user, including budget limits and alert thresholds. This also exposes the identities of the users who created and last modified each policy and of the users who receive its alert notifications.
- ID: 7f06c49d-bf28-43b5-bad0-0805f51d0bf7
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read Copilot spending policies
- Description: Allows the app to read Copilot spending policies and their configuration on behalf of the signed-in user, including budget limits and alert thresholds. This also exposes the identities of the users who created and last modified each policy and of the users who receive its alert notifications.
- ID: 7fe904eb-5276-4ddc-ab01-67e4d708b664
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (13)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/copilot/costManagement/modelTemplates` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/copilot/costManagement/modelTemplates/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/copilot/costManagement/spendingPolicies` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/copilot/costManagement/spendingPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/copilot/costManagement/spendingPolicies/{id}/emailThresholdSettings` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/copilot/costManagement/spendingPolicies/{id}/emailThresholdSettings/recipients` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/copilot/costManagement/spendingPolicies/{id}/emailThresholdSettings/recipients/$ref` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/copilot/costManagement/spendingPolicies/{id}/microsoft.graph.selectedEnvironmentsSpendingPolicy/assignedEnvironments` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/copilot/costManagement/spendingPolicies/{id}/microsoft.graph.specificPackagesSpendingPolicy/assignedPackages/$ref` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/copilot/costManagement/spendingPolicies/{id}/modelTemplate` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/copilot/costManagement/spendingPolicies/{id}/serviceSettings` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/copilot/costManagement/spendingPolicies/{id}/serviceSettings/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/copilot/costManagement/spendingPolicies/{id}/serviceSettings/{id}/service` | beta | Application, Delegated | Application, Delegated |  |  |
