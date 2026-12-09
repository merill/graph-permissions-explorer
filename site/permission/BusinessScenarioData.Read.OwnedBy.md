# BusinessScenarioData.Read.OwnedBy

> Allows the app to read all data associated with the business scenarios it owns. Data access will be attributed to the signed-in user.

Source: https://graphpermissions.merill.net/permission/BusinessScenarioData.Read.OwnedBy.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Read data for all business scenarios this app creates or owns
- Description: Allows the app to read the data associated with the business scenarios it owns, without a signed-in user.
- ID: 6c0257fd-cffe-415b-8239-2d0d70fdaa9c
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read all data for business scenarios this app creates or owns
- Description: Allows the app to read all data associated with the business scenarios it owns. Data access will be attributed to the signed-in user.
- ID: 25b265c4-5d34-4e44-952d-b567f6d3b96d
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (5)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/solutions/businessScenarios/{id}/planner/getPlan` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSolutionBusinessScenarioPlannerPlan |
| GET | `/solutions/businessScenarios/{id}/planner/tasks?$filter=businessScenarioProperties/externalContextIdeq'{id}'` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSolutionBusinessScenarioPlannerTask |
| GET | `/solutions/businessScenarios/{id}/planner/tasks?$filter=businessScenarioProperties/externalObjectIdeq'{id}'` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSolutionBusinessScenarioPlannerTask |
| GET | `/solutions/businessScenarios/{id}/planner/tasks?$filter=target/microsoft.graph.businessScenarioGroupTarget/groupIdeq'{id}'` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSolutionBusinessScenarioPlannerTask |
| GET | `/solutions/businessScenarios/{id}/planner/tasks/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSolutionBusinessScenarioPlannerTask |

## Data it exposes

- [businessScenario](https://learn.microsoft.com/graph/api/resources/businessscenario?view=graph-rest-1.0)
- [businessScenarioPlanReference](https://learn.microsoft.com/graph/api/resources/businessscenarioplanreference?view=graph-rest-1.0)
- [businessScenarioTask](https://learn.microsoft.com/graph/api/resources/businessscenariotask?view=graph-rest-1.0)
- [businessScenarioTaskTargetBase](https://learn.microsoft.com/graph/api/resources/businessscenariotasktargetbase?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [plannerPlan](https://learn.microsoft.com/graph/api/resources/plannerplan?view=graph-rest-1.0)
