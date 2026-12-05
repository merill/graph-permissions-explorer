# CopilotSettings-LimitedMode.Read

> Allows the app to read organization-wide copilot limited mode setting on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/CopilotSettings-LimitedMode.Read.html
Data checked: 2026-12-05

## Permission types


### Delegated

- Display name: Read organization-wide copilot limited mode setting
- Description: Allows the app to read organization-wide copilot limited mode setting on behalf of the signed-in user.
- ID: aeb2982d-632d-4155-b533-18756ab6fdd8
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/copilot/admin/settings/limitedMode` | v1.0, beta | Delegated | Delegated |  |  |
