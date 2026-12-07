# BusinessScenarioData.ReadWrite.OwnedBy

> Allows the app to fully manage all data associated with the business scenarios it owns. Data access and changes will be attributed to the signed-in user.

Source: https://graphpermissions.merill.net/permission/BusinessScenarioData.ReadWrite.OwnedBy.html
Data checked: 2026-12-07

## Permission types

### Application

- Display name: Read and write data for all business scenarios this app creates or owns
- Description: Allows the app to fully manage the data associated with the business scenarios it owns, without a signed-in user.
- ID: f2d21f22-5d80-499e-91cc-0a8a4ce16f54
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write all data for business scenarios this app creates or owns
- Description: Allows the app to fully manage all data associated with the business scenarios it owns. Data access and changes will be attributed to the signed-in user.
- ID: 19932d57-2952-4c60-8634-3655c79fc527
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (8)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/solutions/businessScenarios/{id}/planner/getPlan` | beta | Application, Delegated |  | BusinessScenarioData.Read.OwnedBy (Application) | Get-MgBetaSolutionBusinessScenarioPlannerPlan |
| POST | `/solutions/businessScenarios/{id}/planner/tasks` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaSolutionBusinessScenarioPlannerTask |
| GET | `/solutions/businessScenarios/{id}/planner/tasks?$filter=businessScenarioProperties/externalContextIdeq'{id}'` | beta | Application, Delegated |  | BusinessScenarioData.Read.OwnedBy (Application) | Get-MgBetaSolutionBusinessScenarioPlannerTask |
| GET | `/solutions/businessScenarios/{id}/planner/tasks?$filter=businessScenarioProperties/externalObjectIdeq'{id}'` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSolutionBusinessScenarioPlannerTask |
| GET | `/solutions/businessScenarios/{id}/planner/tasks?$filter=target/microsoft.graph.businessScenarioGroupTarget/groupIdeq'{id}'` | beta | Application, Delegated |  | BusinessScenarioData.Read.OwnedBy (Application) | Get-MgBetaSolutionBusinessScenarioPlannerTask |
| GET | `/solutions/businessScenarios/{id}/planner/tasks/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSolutionBusinessScenarioPlannerTask |
| PATCH | `/solutions/businessScenarios/{id}/planner/tasks/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaSolutionBusinessScenarioPlannerTask |
| DELETE | `/solutions/businessScenarios/{id}/planner/tasks/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaSolutionBusinessScenarioPlannerTask |

## Data it exposes

- [businessScenario](https://learn.microsoft.com/graph/api/resources/businessscenario?view=graph-rest-1.0)
- [businessScenarioPlanReference](https://learn.microsoft.com/graph/api/resources/businessscenarioplanreference?view=graph-rest-1.0)
- [businessScenarioProperties](https://learn.microsoft.com/graph/api/resources/businessscenarioproperties?view=graph-rest-1.0)
- [businessScenarioTask](https://learn.microsoft.com/graph/api/resources/businessscenariotask?view=graph-rest-1.0)
- [businessScenarioTaskTargetBase](https://learn.microsoft.com/graph/api/resources/businessscenariotasktargetbase?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [planner-order-hint-format](https://learn.microsoft.com/graph/api/resources/planner-order-hint-format?view=graph-rest-1.0)
- [plannerAppliedCategories](https://learn.microsoft.com/graph/api/resources/plannerappliedcategories?view=graph-rest-1.0)
- [plannerAssignments](https://learn.microsoft.com/graph/api/resources/plannerassignments?view=graph-rest-1.0)
- [plannerPlan](https://learn.microsoft.com/graph/api/resources/plannerplan?view=graph-rest-1.0)
- [plannerTask](https://learn.microsoft.com/graph/api/resources/plannertask?view=graph-rest-1.0)
- [tasks-identifiers-disclaimer](https://learn.microsoft.com/graph/api/resources/tasks-identifiers-disclaimer?view=graph-rest-1.0)
