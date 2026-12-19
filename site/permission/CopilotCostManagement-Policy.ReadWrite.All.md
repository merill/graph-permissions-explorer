# CopilotCostManagement-Policy.ReadWrite.All

> Allows the app to read, create, update, and delete Copilot spending policies on behalf of the signed-in user. It can set the initial audience, read and change alert recipients, and select a billing method. New or changed policies may take effect immediately and restrict user spending. The app can also see who created and last modified each policy.

Source: https://graphpermissions.merill.net/permission/CopilotCostManagement-Policy.ReadWrite.All.html
Last changed: 2026-12-16 (14 APIs added)
Data checked: 2026-12-19

## Permission types

### Application

- Display name: Read and write Copilot spending policies
- Description: Allows the app to read, create, and update Copilot spending policies without a signed-in user. It can manage alert settings and recipients, set the initial audience, and select a billing method. New or changed policies may take effect immediately and restrict user spending. The app can also see who created and last modified each policy. Deleting a policy requires a signed-in administrator.
- ID: 14b35599-28a4-4a40-bc65-7cdca3d4e141
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write Copilot spending policies
- Description: Allows the app to read, create, update, and delete Copilot spending policies on behalf of the signed-in user. It can set the initial audience, read and change alert recipients, and select a billing method. New or changed policies may take effect immediately and restrict user spending. The app can also see who created and last modified each policy.
- ID: f6a3c1c2-c894-40f2-94e9-0eb3bca89847
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (30)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/copilot/costManagement/modelTemplates` | beta | Application, Delegated |  | CopilotCostManagement-Policy.Read.All (Application) |  |
| POST | `/copilot/costManagement/modelTemplates` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/copilot/costManagement/modelTemplates/{id}` | beta | Application, Delegated |  | CopilotCostManagement-Policy.Read.All (Application) |  |
| PATCH | `/copilot/costManagement/modelTemplates/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/copilot/costManagement/modelTemplates/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/copilot/costManagement/spendingPolicies` | beta | Application, Delegated |  | CopilotCostManagement-Policy.Read.All (Application) |  |
| POST | `/copilot/costManagement/spendingPolicies` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/copilot/costManagement/spendingPolicies/{id}` | beta | Application, Delegated |  | CopilotCostManagement-Policy.Read.All (Application) |  |
| PATCH | `/copilot/costManagement/spendingPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/copilot/costManagement/spendingPolicies/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/copilot/costManagement/spendingPolicies/{id}/emailThresholdSettings` | beta | Application, Delegated |  | CopilotCostManagement-Policy.Read.All (Application) |  |
| PATCH | `/copilot/costManagement/spendingPolicies/{id}/emailThresholdSettings` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/copilot/costManagement/spendingPolicies/{id}/emailThresholdSettings` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/copilot/costManagement/spendingPolicies/{id}/emailThresholdSettings/recipients` | beta | Application, Delegated |  | CopilotCostManagement-Policy.Read.All (Application) |  |
| DELETE | `/copilot/costManagement/spendingPolicies/{id}/emailThresholdSettings/recipients/{id}/$ref` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/copilot/costManagement/spendingPolicies/{id}/emailThresholdSettings/recipients/$ref` | beta | Application, Delegated |  | CopilotCostManagement-Policy.Read.All (Application) |  |
| POST | `/copilot/costManagement/spendingPolicies/{id}/emailThresholdSettings/recipients/$ref` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/copilot/costManagement/spendingPolicies/{id}/microsoft.graph.selectedEnvironmentsSpendingPolicy/assignedEnvironments` | beta | Application, Delegated |  | CopilotCostManagement-Policy.Read.All (Application) |  |
| POST | `/copilot/costManagement/spendingPolicies/{id}/microsoft.graph.selectedEnvironmentsSpendingPolicy/assignedEnvironments` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/copilot/costManagement/spendingPolicies/{id}/microsoft.graph.selectedEnvironmentsSpendingPolicy/assignedEnvironments/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/copilot/costManagement/spendingPolicies/{id}/microsoft.graph.specificPackagesSpendingPolicy/assignedPackages/{id}/$ref` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/copilot/costManagement/spendingPolicies/{id}/microsoft.graph.specificPackagesSpendingPolicy/assignedPackages/$ref` | beta | Application, Delegated |  | CopilotCostManagement-Policy.Read.All (Application) |  |
| POST | `/copilot/costManagement/spendingPolicies/{id}/microsoft.graph.specificPackagesSpendingPolicy/assignedPackages/$ref` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/copilot/costManagement/spendingPolicies/{id}/modelTemplate` | beta | Application, Delegated |  | CopilotCostManagement-Policy.Read.All (Application) |  |
| DELETE | `/copilot/costManagement/spendingPolicies/{id}/modelTemplate/$ref` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/copilot/costManagement/spendingPolicies/{id}/serviceSettings` | beta | Application, Delegated |  | CopilotCostManagement-Policy.Read.All (Application) |  |
| POST | `/copilot/costManagement/spendingPolicies/{id}/serviceSettings` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/copilot/costManagement/spendingPolicies/{id}/serviceSettings/{id}` | beta | Application, Delegated |  | CopilotCostManagement-Policy.Read.All (Application) |  |
| PATCH | `/copilot/costManagement/spendingPolicies/{id}/serviceSettings/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/copilot/costManagement/spendingPolicies/{id}/serviceSettings/{id}/service` | beta | Application, Delegated |  | CopilotCostManagement-Policy.Read.All (Application) |  |
