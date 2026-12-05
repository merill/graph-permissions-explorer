# BusinessScenarioConfig.Read.All

> Allows the app to read the configurations of your organization's business scenarios, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/BusinessScenarioConfig.Read.All.html
Data checked: 2026-12-05

## Permission types


### Delegated

- Display name: Read business scenario configurations
- Description: Allows the app to read the configurations of your organization's business scenarios, on behalf of the signed-in user.
- ID: d16480b2-e469-4118-846b-d3d177327bee
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (10)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/solutions/businessScenarios` | beta | Delegated |  | BusinessScenarioConfig.Read.OwnedBy (Delegated) | Get-MgBetaSolutionBusinessScenario |
| GET | `/solutions/businessscenarios(uniquename={id})` | beta | Delegated |  | BusinessScenarioConfig.Read.OwnedBy (Delegated) | Get-MgBetaSolutionBusinessScenarioByUniqueName |
| GET | `/solutions/businessscenarios(uniquename={id})/planner/planconfiguration/localizations` | beta | Delegated |  | BusinessScenarioConfig.Read.OwnedBy (Delegated) |  |
| GET | `/solutions/businessscenarios(uniquename={id})/planner/planconfiguration/localizations/{id}` | beta | Delegated |  | BusinessScenarioConfig.Read.OwnedBy (Delegated) |  |
| GET | `/solutions/businessScenarios/{id}` | beta | Delegated |  | BusinessScenarioConfig.Read.OwnedBy (Delegated) | Get-MgBetaSolutionBusinessScenario |
| GET | `/solutions/businessScenarios/{id}/planner` | beta | Delegated |  | BusinessScenarioConfig.Read.OwnedBy (Delegated) | Get-MgBetaSolutionBusinessScenarioPlanner |
| GET | `/solutions/businessScenarios/{id}/planner/planConfiguration` | beta | Delegated |  | BusinessScenarioConfig.Read.OwnedBy (Delegated) | Get-MgBetaSolutionBusinessScenarioPlannerPlanConfiguration |
| GET | `/solutions/businessScenarios/{id}/planner/planConfiguration/localizations` | beta | Delegated |  | BusinessScenarioConfig.Read.OwnedBy (Delegated) | Get-MgBetaSolutionBusinessScenarioPlannerPlanConfigurationLocalization |
| GET | `/solutions/businessscenarios/{id}/planner/planconfiguration/localizations/{id}` | beta | Delegated |  | BusinessScenarioConfig.Read.OwnedBy (Delegated) | Get-MgBetaSolutionBusinessScenarioPlannerPlanConfigurationLocalization |
| GET | `/solutions/businessScenarios/{id}/planner/taskConfiguration` | beta | Delegated |  | BusinessScenarioConfig.Read.OwnedBy (Delegated) | Get-MgBetaSolutionBusinessScenarioPlannerTaskConfiguration |

## Data it exposes

- [businessScenario](https://learn.microsoft.com/graph/api/resources/businessscenario?view=graph-rest-1.0)
- [businessScenarioPlanner](https://learn.microsoft.com/graph/api/resources/businessscenarioplanner?view=graph-rest-1.0)
- [plannerPlanConfiguration](https://learn.microsoft.com/graph/api/resources/plannerplanconfiguration?view=graph-rest-1.0)
- [plannerPlanConfigurationLocalization](https://learn.microsoft.com/graph/api/resources/plannerplanconfigurationlocalization?view=graph-rest-1.0)
- [plannerTaskConfiguration](https://learn.microsoft.com/graph/api/resources/plannertaskconfiguration?view=graph-rest-1.0)
