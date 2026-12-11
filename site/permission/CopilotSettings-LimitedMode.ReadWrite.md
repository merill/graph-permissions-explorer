# CopilotSettings-LimitedMode.ReadWrite

> Allows the app to read and write organization-wide copilot limited mode setting on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/CopilotSettings-LimitedMode.ReadWrite.html
Data checked: 2026-12-11

## Permission types


### Delegated

- Display name: Read and write organization-wide copilot limited mode setting
- Description: Allows the app to read and write organization-wide copilot limited mode setting on behalf of the signed-in user.
- ID: 4704e5b2-0ada-4aa0-b18c-00ad7525bc06
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/copilot/admin/settings/limitedMode` | v1.0, beta | Delegated | Delegated |  |  |
| PATCH | `/copilot/admin/settings/limitedMode` | v1.0, beta | Delegated | Delegated |  |  |
