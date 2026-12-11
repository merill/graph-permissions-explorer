# SecurityCopilotWorkspaces.Read.All

> Allows the app to read all Security Copilot signed-in user's resources on behalf of the signed-in user

Source: https://graphpermissions.merill.net/permission/SecurityCopilotWorkspaces.Read.All.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: 
- Description: 
- ID: n/a
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read all Security Copilot resources for the signed-in user
- Description: Allows the app to read all Security Copilot signed-in user's resources on behalf of the signed-in user
- ID: 84499c31-ac2e-44d3-a0cf-a6c386d4dfe8
- Admin consent required: No
- Microsoft privilege level: 2 (Medium)

## APIs (8)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/security/securityCopilot/workspaces` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSecurityCopilotWorkspace |
| GET | `/security/securityCopilot/workspaces/{id}/plugins` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSecurityCopilotWorkspacePlugin |
| GET | `/security/securityCopilot/workspaces/{id}/sessions` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSecurityCopilotWorkspaceSession |
| GET | `/security/securityCopilot/workspaces/{id}/sessions/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSecurityCopilotWorkspaceSession |
| GET | `/security/securityCopilot/workspaces/{id}/sessions/{id}/prompts` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSecurityCopilotWorkspaceSessionPrompt |
| GET | `/security/securityCopilot/workspaces/{id}/sessions/{id}/prompts/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSecurityCopilotWorkspaceSessionPrompt |
| GET | `/security/securityCopilot/workspaces/{id}/sessions/{id}/prompts/{id}/evaluations` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSecurityCopilotWorkspaceSessionPromptEvaluation |
| GET | `/security/securityCopilot/workspaces/{id}/sessions/{id}/prompts/{id}/evaluations/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSecurityCopilotWorkspaceSessionPromptEvaluation |

## Data it exposes

- [evaluation](https://learn.microsoft.com/graph/api/resources/security-securitycopilot-evaluation?view=graph-rest-1.0)
- [plugin](https://learn.microsoft.com/graph/api/resources/security-securitycopilot-plugin?view=graph-rest-1.0)
- [security-securitycopilot-prompt](https://learn.microsoft.com/graph/api/resources/security-securitycopilot-prompt?view=graph-rest-1.0)
- [session](https://learn.microsoft.com/graph/api/resources/security-securitycopilot-session?view=graph-rest-1.0)
- [security-securitycopilot-workspace](https://learn.microsoft.com/graph/api/resources/security-securitycopilot-workspace?view=graph-rest-1.0)
