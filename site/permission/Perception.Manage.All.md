# Perception.Manage.All

> Allows the app to read Agentic Security resources, create sessions and request cancellation on behalf of the signed-in user, subject to the user's access.

Source: https://graphpermissions.merill.net/permission/Perception.Manage.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: 
- Description: 
- ID: n/a
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and manage Agentic Security sessions you can access
- Description: Allows the app to read Agentic Security resources, create sessions and request cancellation on behalf of the signed-in user, subject to the user's access.
- ID: 71c43817-a289-4216-ad88-2455ed77701b
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (14)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/security/agenticSecurity/playbookDefinitions` | beta | Application, Delegated |  | Perception.Read.All (Application) |  |
| GET | `/security/agenticSecurity/playbookDefinitions/{id}` | beta | Application, Delegated |  | Perception.Read.All (Application) |  |
| GET | `/security/agenticSecurity/sessions` | beta | Application, Delegated |  | Perception.Read.All (Application) |  |
| POST | `/security/agenticSecurity/sessions` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/agenticSecurity/sessions/{id}` | beta | Application, Delegated |  | Perception.Read.All (Application) |  |
| GET | `/security/agenticSecurity/sessions/{id}/agentRuns` | beta | Application, Delegated |  | Perception.Read.All (Application) |  |
| GET | `/security/agenticSecurity/sessions/{id}/agentRuns/{id}` | beta | Application, Delegated |  | Perception.Read.All (Application) |  |
| POST | `/security/agenticSecurity/sessions/{id}/cancel` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/agenticSecurity/sessions/{id}/inputs` | beta | Application, Delegated |  | Perception.Read.All (Application) |  |
| GET | `/security/agenticSecurity/sessions/{id}/inputs/{id}` | beta | Application, Delegated |  | Perception.Read.All (Application) |  |
| GET | `/security/agenticSecurity/sessions/{id}/outputs` | beta | Application, Delegated |  | Perception.Read.All (Application) |  |
| GET | `/security/agenticSecurity/sessions/{id}/outputs/{id}` | beta | Application, Delegated |  | Perception.Read.All (Application) |  |
| GET | `/security/agenticSecurity/sessions/{id}/outputs/{id}/content` | beta | Application, Delegated |  | Perception.Read.All (Application) |  |
| GET | `/security/agenticSecurity/sessions/{id}/playbookDefinition` | beta | Application, Delegated |  | Perception.Read.All (Application) |  |

## Data it exposes

- [agentRun](https://learn.microsoft.com/graph/api/resources/agentrun?view=graph-rest-1.0)
- [agentRunFailureInfo](https://learn.microsoft.com/graph/api/resources/agentrunfailureinfo?view=graph-rest-1.0)
- [investigationInput](https://learn.microsoft.com/graph/api/resources/investigationinput?view=graph-rest-1.0)
- [investigationOutput](https://learn.microsoft.com/graph/api/resources/investigationoutput?view=graph-rest-1.0)
- [investigationSession](https://learn.microsoft.com/graph/api/resources/investigationsession?view=graph-rest-1.0)
- [playbookDefinition](https://learn.microsoft.com/graph/api/resources/playbookdefinition?view=graph-rest-1.0)
