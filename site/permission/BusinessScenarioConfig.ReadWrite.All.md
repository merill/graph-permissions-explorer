# BusinessScenarioConfig.ReadWrite.All

> Allows the app to read and write the configurations of your organization's business scenarios, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/BusinessScenarioConfig.ReadWrite.All.html
Data checked: 2026-12-05

## Permission types


### Delegated

- Display name: Read and write business scenario configurations
- Description: Allows the app to read and write the configurations of your organization's business scenarios, on behalf of the signed-in user.
- ID: 755e785b-b658-446f-bb22-5a46abd029ea
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (23)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/solutions/businessScenarios` | beta | Delegated |  | BusinessScenarioConfig.Read.OwnedBy (Delegated) | Get-MgBetaSolutionBusinessScenario |
| POST | `/solutions/businessScenarios` | beta | Delegated |  | BusinessScenarioConfig.ReadWrite.OwnedBy (Delegated) | New-MgBetaSolutionBusinessScenario |
| GET | `/solutions/businessscenarios(uniquename={id})` | beta | Delegated |  | BusinessScenarioConfig.Read.OwnedBy (Delegated) | Get-MgBetaSolutionBusinessScenarioByUniqueName |
| PATCH | `/solutions/businessscenarios(uniquename={id})` | beta | Delegated |  | BusinessScenarioConfig.ReadWrite.OwnedBy (Delegated) | Update-MgBetaSolutionBusinessScenarioByUniqueName |
| PATCH | `/solutions/businessscenarios(uniquename={id})/planner/planconfiguration` | beta | Delegated |  | BusinessScenarioConfig.ReadWrite.OwnedBy (Delegated) |  |
| GET | `/solutions/businessscenarios(uniquename={id})/planner/planconfiguration/localizations` | beta | Delegated |  | BusinessScenarioConfig.Read.OwnedBy (Delegated) |  |
| POST | `/solutions/businessscenarios(uniquename={id})/planner/planconfiguration/localizations` | beta | Delegated |  | BusinessScenarioConfig.ReadWrite.OwnedBy (Delegated) |  |
| GET | `/solutions/businessscenarios(uniquename={id})/planner/planconfiguration/localizations/{id}` | beta | Delegated |  | BusinessScenarioConfig.Read.OwnedBy (Delegated) |  |
| PATCH | `/solutions/businessscenarios(uniquename={id})/planner/planconfiguration/localizations/{id}` | beta | Delegated |  | BusinessScenarioConfig.ReadWrite.OwnedBy (Delegated) |  |
| DELETE | `/solutions/businessscenarios(uniquename={id})/planner/planconfiguration/localizations/{id}` | beta | Delegated |  | BusinessScenarioConfig.ReadWrite.OwnedBy (Delegated) |  |
| GET | `/solutions/businessScenarios/{id}` | beta | Delegated |  | BusinessScenarioConfig.Read.OwnedBy (Delegated) | Get-MgBetaSolutionBusinessScenario |
| PATCH | `/solutions/businessScenarios/{id}` | beta | Delegated |  | BusinessScenarioConfig.ReadWrite.OwnedBy (Delegated) | Update-MgBetaSolutionBusinessScenario |
| DELETE | `/solutions/businessScenarios/{id}` | beta | Delegated |  | BusinessScenarioConfig.ReadWrite.OwnedBy (Delegated) | Remove-MgBetaSolutionBusinessScenario |
| GET | `/solutions/businessScenarios/{id}/planner` | beta | Delegated |  | BusinessScenarioConfig.Read.OwnedBy (Delegated) | Get-MgBetaSolutionBusinessScenarioPlanner |
| GET | `/solutions/businessScenarios/{id}/planner/planConfiguration` | beta | Delegated |  | BusinessScenarioConfig.Read.OwnedBy (Delegated) | Get-MgBetaSolutionBusinessScenarioPlannerPlanConfiguration |
| PATCH | `/solutions/businessScenarios/{id}/planner/planConfiguration` | beta | Delegated |  | BusinessScenarioConfig.ReadWrite.OwnedBy (Delegated) | Update-MgBetaSolutionBusinessScenarioPlannerPlanConfiguration |
| POST | `/solutions/businessscenarios/{id}/planner/planconfiguration/localizations` | beta | Delegated |  | BusinessScenarioConfig.ReadWrite.OwnedBy (Delegated) | New-MgBetaSolutionBusinessScenarioPlannerPlanConfigurationLocalization |
| GET | `/solutions/businessScenarios/{id}/planner/planConfiguration/localizations` | beta | Delegated |  | BusinessScenarioConfig.Read.OwnedBy (Delegated) | Get-MgBetaSolutionBusinessScenarioPlannerPlanConfigurationLocalization |
| GET | `/solutions/businessscenarios/{id}/planner/planconfiguration/localizations/{id}` | beta | Delegated |  | BusinessScenarioConfig.Read.OwnedBy (Delegated) | Get-MgBetaSolutionBusinessScenarioPlannerPlanConfigurationLocalization |
| PATCH | `/solutions/businessscenarios/{id}/planner/planconfiguration/localizations/{id}` | beta | Delegated |  | BusinessScenarioConfig.ReadWrite.OwnedBy (Delegated) | Update-MgBetaSolutionBusinessScenarioPlannerPlanConfigurationLocalization |
| DELETE | `/solutions/businessscenarios/{id}/planner/planconfiguration/localizations/{id}` | beta | Delegated |  | BusinessScenarioConfig.ReadWrite.OwnedBy (Delegated) | Remove-MgBetaSolutionBusinessScenarioPlannerPlanConfigurationLocalization |
| GET | `/solutions/businessScenarios/{id}/planner/taskConfiguration` | beta | Delegated |  | BusinessScenarioConfig.Read.OwnedBy (Delegated) | Get-MgBetaSolutionBusinessScenarioPlannerTaskConfiguration |
| PATCH | `/solutions/businessScenarios/{id}/planner/taskConfiguration` | beta | Delegated |  | BusinessScenarioConfig.ReadWrite.OwnedBy (Delegated) | Update-MgBetaSolutionBusinessScenarioPlannerTaskConfiguration |

## Data it exposes

- [businessScenario](https://learn.microsoft.com/graph/api/resources/businessscenario?view=graph-rest-1.0)
- [businessScenarioPlanner](https://learn.microsoft.com/graph/api/resources/businessscenarioplanner?view=graph-rest-1.0)
- [plannerPlanConfiguration](https://learn.microsoft.com/graph/api/resources/plannerplanconfiguration?view=graph-rest-1.0)
- [plannerPlanConfigurationBucketDefinition](https://learn.microsoft.com/graph/api/resources/plannerplanconfigurationbucketdefinition?view=graph-rest-1.0)
- [plannerPlanConfigurationLocalization](https://learn.microsoft.com/graph/api/resources/plannerplanconfigurationlocalization?view=graph-rest-1.0)
- [plannerTaskConfiguration](https://learn.microsoft.com/graph/api/resources/plannertaskconfiguration?view=graph-rest-1.0)
- [plannerTaskPolicy](https://learn.microsoft.com/graph/api/resources/plannertaskpolicy?view=graph-rest-1.0)
