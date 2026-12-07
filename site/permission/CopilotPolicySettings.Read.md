# CopilotPolicySettings.Read

> Allows the app to read Copilot policy settings for the organization, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/CopilotPolicySettings.Read.html
Data checked: 2026-12-07

## Permission types

### Application

- Display name: Read Copilot policy settings
- Description: Allows the app to read Copilot policy settings for the organization, without a signed-in user.
- ID: 556d5e2e-1081-4452-8147-26c3a1b06f58
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read Copilot policy settings
- Description: Allows the app to read Copilot policy settings for the organization, on behalf of the signed-in user.
- ID: b7281c63-cd4d-40c3-b721-73aa8ee7c3a8
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/copilot/admin/policySettings/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
