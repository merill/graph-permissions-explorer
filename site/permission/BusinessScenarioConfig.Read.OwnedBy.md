# BusinessScenarioConfig.Read.OwnedBy

> Allows the app to read the configurations of business scenarios it owns, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/BusinessScenarioConfig.Read.OwnedBy.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Read all business scenario configurations this app creates or owns
- Description: Allows the app to read the configurations of business scenarios it owns, without a signed-in user.
- ID: acc0fc4d-2cd6-4194-8700-1768d8423d86
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read business scenario configurations this app creates or owns
- Description: Allows the app to read the configurations of business scenarios it owns, on behalf of the signed-in user.
- ID: c47e7b6e-d6f1-4be9-9ffd-1e00f3e32892
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (10)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/solutions/businessScenarios` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSolutionBusinessScenario |
| GET | `/solutions/businessscenarios(uniquename={id})` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSolutionBusinessScenarioByUniqueName |
| GET | `/solutions/businessscenarios(uniquename={id})/planner/planconfiguration/localizations` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/solutions/businessscenarios(uniquename={id})/planner/planconfiguration/localizations/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/solutions/businessScenarios/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSolutionBusinessScenario |
| GET | `/solutions/businessScenarios/{id}/planner` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSolutionBusinessScenarioPlanner |
| GET | `/solutions/businessScenarios/{id}/planner/planConfiguration` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSolutionBusinessScenarioPlannerPlanConfiguration |
| GET | `/solutions/businessScenarios/{id}/planner/planConfiguration/localizations` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSolutionBusinessScenarioPlannerPlanConfigurationLocalization |
| GET | `/solutions/businessscenarios/{id}/planner/planconfiguration/localizations/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSolutionBusinessScenarioPlannerPlanConfigurationLocalization |
| GET | `/solutions/businessScenarios/{id}/planner/taskConfiguration` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSolutionBusinessScenarioPlannerTaskConfiguration |

## Data it exposes

- [businessScenario](https://learn.microsoft.com/graph/api/resources/businessscenario?view=graph-rest-1.0)
- [businessScenarioPlanner](https://learn.microsoft.com/graph/api/resources/businessscenarioplanner?view=graph-rest-1.0)
- [plannerPlanConfiguration](https://learn.microsoft.com/graph/api/resources/plannerplanconfiguration?view=graph-rest-1.0)
- [plannerPlanConfigurationLocalization](https://learn.microsoft.com/graph/api/resources/plannerplanconfigurationlocalization?view=graph-rest-1.0)
- [plannerTaskConfiguration](https://learn.microsoft.com/graph/api/resources/plannertaskconfiguration?view=graph-rest-1.0)
