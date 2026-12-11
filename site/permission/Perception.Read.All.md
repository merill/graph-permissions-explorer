# Perception.Read.All

> Allows the app to read Agentic Security playbook definitions, sessions, agent runs, inputs, outputs and messages on behalf of the signed-in user, subject to the user's access.

Source: https://graphpermissions.merill.net/permission/Perception.Read.All.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: 
- Description: 
- ID: n/a
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read Agentic Security resources you can access
- Description: Allows the app to read Agentic Security playbook definitions, sessions, agent runs, inputs, outputs and messages on behalf of the signed-in user, subject to the user's access.
- ID: 51c03e79-bb86-4250-a33f-16ea4a002076
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (12)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/security/agenticSecurity/playbookDefinitions` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/agenticSecurity/playbookDefinitions/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/agenticSecurity/sessions` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/agenticSecurity/sessions/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/agenticSecurity/sessions/{id}/agentRuns` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/agenticSecurity/sessions/{id}/agentRuns/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/agenticSecurity/sessions/{id}/inputs` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/agenticSecurity/sessions/{id}/inputs/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/agenticSecurity/sessions/{id}/outputs` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/agenticSecurity/sessions/{id}/outputs/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/agenticSecurity/sessions/{id}/outputs/{id}/content` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/agenticSecurity/sessions/{id}/playbookDefinition` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [agentRun](https://learn.microsoft.com/graph/api/resources/agentrun?view=graph-rest-1.0)
- [agentRunFailureInfo](https://learn.microsoft.com/graph/api/resources/agentrunfailureinfo?view=graph-rest-1.0)
- [investigationInput](https://learn.microsoft.com/graph/api/resources/investigationinput?view=graph-rest-1.0)
- [investigationOutput](https://learn.microsoft.com/graph/api/resources/investigationoutput?view=graph-rest-1.0)
- [investigationSession](https://learn.microsoft.com/graph/api/resources/investigationsession?view=graph-rest-1.0)
- [playbookDefinition](https://learn.microsoft.com/graph/api/resources/playbookdefinition?view=graph-rest-1.0)
