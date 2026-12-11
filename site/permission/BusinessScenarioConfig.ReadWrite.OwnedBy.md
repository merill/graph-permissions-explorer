# BusinessScenarioConfig.ReadWrite.OwnedBy

> Allows the app to create new business scenarios and fully manage the configurations of scenarios it owns, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/BusinessScenarioConfig.ReadWrite.OwnedBy.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Read and write all business scenario configurations this app creates or owns
- Description: Allows the app to create new business scenarios and fully manage the configurations of scenarios it owns, without a signed-in user.
- ID: bbea195a-4c47-4a4f-bff2-cba399e11698
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write business scenario configurations this app creates or owns
- Description: Allows the app to create new business scenarios and fully manage the configurations of scenarios it owns, on behalf of the signed-in user.
- ID: b3b7fcff-b4d4-4230-bf6f-90bd91285395
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (23)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/solutions/businessScenarios` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSolutionBusinessScenario |
| POST | `/solutions/businessScenarios` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaSolutionBusinessScenario |
| GET | `/solutions/businessscenarios(uniquename={id})` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSolutionBusinessScenarioByUniqueName |
| PATCH | `/solutions/businessscenarios(uniquename={id})` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaSolutionBusinessScenarioByUniqueName |
| PATCH | `/solutions/businessscenarios(uniquename={id})/planner/planconfiguration` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/solutions/businessscenarios(uniquename={id})/planner/planconfiguration/localizations` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/solutions/businessscenarios(uniquename={id})/planner/planconfiguration/localizations` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/solutions/businessscenarios(uniquename={id})/planner/planconfiguration/localizations/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/solutions/businessscenarios(uniquename={id})/planner/planconfiguration/localizations/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/solutions/businessscenarios(uniquename={id})/planner/planconfiguration/localizations/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/solutions/businessScenarios/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSolutionBusinessScenario |
| PATCH | `/solutions/businessScenarios/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaSolutionBusinessScenario |
| DELETE | `/solutions/businessScenarios/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaSolutionBusinessScenario |
| GET | `/solutions/businessScenarios/{id}/planner` | beta | Application, Delegated |  | BusinessScenarioConfig.Read.OwnedBy (Application) | Get-MgBetaSolutionBusinessScenarioPlanner |
| GET | `/solutions/businessScenarios/{id}/planner/planConfiguration` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSolutionBusinessScenarioPlannerPlanConfiguration |
| PATCH | `/solutions/businessScenarios/{id}/planner/planConfiguration` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaSolutionBusinessScenarioPlannerPlanConfiguration |
| POST | `/solutions/businessscenarios/{id}/planner/planconfiguration/localizations` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaSolutionBusinessScenarioPlannerPlanConfigurationLocalization |
| GET | `/solutions/businessScenarios/{id}/planner/planConfiguration/localizations` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSolutionBusinessScenarioPlannerPlanConfigurationLocalization |
| GET | `/solutions/businessscenarios/{id}/planner/planconfiguration/localizations/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSolutionBusinessScenarioPlannerPlanConfigurationLocalization |
| PATCH | `/solutions/businessscenarios/{id}/planner/planconfiguration/localizations/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaSolutionBusinessScenarioPlannerPlanConfigurationLocalization |
| DELETE | `/solutions/businessscenarios/{id}/planner/planconfiguration/localizations/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaSolutionBusinessScenarioPlannerPlanConfigurationLocalization |
| GET | `/solutions/businessScenarios/{id}/planner/taskConfiguration` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSolutionBusinessScenarioPlannerTaskConfiguration |
| PATCH | `/solutions/businessScenarios/{id}/planner/taskConfiguration` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaSolutionBusinessScenarioPlannerTaskConfiguration |

## Data it exposes

- [businessScenario](https://learn.microsoft.com/graph/api/resources/businessscenario?view=graph-rest-1.0)
- [businessScenarioPlanner](https://learn.microsoft.com/graph/api/resources/businessscenarioplanner?view=graph-rest-1.0)
- [plannerPlanConfiguration](https://learn.microsoft.com/graph/api/resources/plannerplanconfiguration?view=graph-rest-1.0)
- [plannerPlanConfigurationBucketDefinition](https://learn.microsoft.com/graph/api/resources/plannerplanconfigurationbucketdefinition?view=graph-rest-1.0)
- [plannerPlanConfigurationLocalization](https://learn.microsoft.com/graph/api/resources/plannerplanconfigurationlocalization?view=graph-rest-1.0)
- [plannerTaskConfiguration](https://learn.microsoft.com/graph/api/resources/plannertaskconfiguration?view=graph-rest-1.0)
- [plannerTaskPolicy](https://learn.microsoft.com/graph/api/resources/plannertaskpolicy?view=graph-rest-1.0)
