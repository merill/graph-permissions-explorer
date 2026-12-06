# CopilotPolicySettings.ReadWrite

> Allows the app to read and write Copilot policy settings for the organization, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/CopilotPolicySettings.ReadWrite.html
Data checked: 2026-12-06

## Permission types

### Application

- Display name: Read and write Copilot policy settings
- Description: Allows the app to read and write Copilot policy settings for the organization, without a signed-in user.
- ID: cc147c17-b8e8-4d3f-9f94-aa9e279a079a
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write Copilot policy settings
- Description: Allows the app to read and write Copilot policy settings for the organization, on behalf of the signed-in user.
- ID: e2edbde8-4448-4e49-8ebb-d53ba72df0f3
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/copilot/admin/policySettings/{id}` | beta | Application, Delegated |  | CopilotPolicySettings.Read (Application) |  |
| PATCH | `/copilot/admin/policySettings/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
