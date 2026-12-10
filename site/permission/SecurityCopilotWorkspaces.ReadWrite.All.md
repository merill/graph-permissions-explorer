# SecurityCopilotWorkspaces.ReadWrite.All

> Allows the app to read and write Security Copilot resources owned by the signed-in user on their behalf.

Source: https://graphpermissions.merill.net/permission/SecurityCopilotWorkspaces.ReadWrite.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: 
- Description: 
- ID: n/a
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

### Delegated

- Display name: Read and write individually owned Security Copilot resources of the signed-in user
- Description: Allows the app to read and write Security Copilot resources owned by the signed-in user on their behalf.
- ID: 206291b0-2167-47a7-a640-6cdc1df710ba
- Admin consent required: No
- Microsoft privilege level: 3 (High)

## APIs (18)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/security/securityCopilot/workspaces/{id}/sessions` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaSecurityCopilotWorkspaceSession |
| PUT | `/security/securityCopilot/workspaces/{id}/sessions` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/security/securityCopilot/workspaces/{id}/sessions` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/security/securityCopilot/workspaces/{id}/sessions/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| PUT | `/security/securityCopilot/workspaces/{id}/sessions/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/security/securityCopilot/workspaces/{id}/sessions/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaSecurityCopilotWorkspaceSession |
| POST | `/security/securityCopilot/workspaces/{id}/sessions/{id}/prompts` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaSecurityCopilotWorkspaceSessionPrompt |
| PUT | `/security/securityCopilot/workspaces/{id}/sessions/{id}/prompts` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/security/securityCopilot/workspaces/{id}/sessions/{id}/prompts` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/security/securityCopilot/workspaces/{id}/sessions/{id}/prompts/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| PUT | `/security/securityCopilot/workspaces/{id}/sessions/{id}/prompts/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/security/securityCopilot/workspaces/{id}/sessions/{id}/prompts/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaSecurityCopilotWorkspaceSessionPrompt |
| POST | `/security/securityCopilot/workspaces/{id}/sessions/{id}/prompts/{id}/evaluations` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaSecurityCopilotWorkspaceSessionPromptEvaluation |
| PUT | `/security/securityCopilot/workspaces/{id}/sessions/{id}/prompts/{id}/evaluations` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/security/securityCopilot/workspaces/{id}/sessions/{id}/prompts/{id}/evaluations` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/security/securityCopilot/workspaces/{id}/sessions/{id}/prompts/{id}/evaluations/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| PUT | `/security/securityCopilot/workspaces/{id}/sessions/{id}/prompts/{id}/evaluations/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/security/securityCopilot/workspaces/{id}/sessions/{id}/prompts/{id}/evaluations/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaSecurityCopilotWorkspaceSessionPromptEvaluation |

## Data it exposes

- [evaluation](https://learn.microsoft.com/graph/api/resources/security-securitycopilot-evaluation?view=graph-rest-1.0)
- [security-securitycopilot-prompt](https://learn.microsoft.com/graph/api/resources/security-securitycopilot-prompt?view=graph-rest-1.0)
- [session](https://learn.microsoft.com/graph/api/resources/security-securitycopilot-session?view=graph-rest-1.0)
