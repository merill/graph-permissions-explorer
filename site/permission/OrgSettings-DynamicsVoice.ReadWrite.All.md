# OrgSettings-DynamicsVoice.ReadWrite.All

> Allows the app to read and write organization-wide Dynamics customer voice settings on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/OrgSettings-DynamicsVoice.ReadWrite.All.html
Data checked: 2026-12-07

## Permission types

### Application

- Display name: Read and write organization-wide Dynamics customer voice settings
- Description: Allows the app to read and write organization-wide Dynamics customer voice settings, without a signed-in user.
- ID: c3f1cc32-8bbd-4ab6-bd33-f270e0d9e041
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write organization-wide Dynamics customer voice settings
- Description: Allows the app to read and write organization-wide Dynamics customer voice settings on behalf of the signed-in user.
- ID: 4cea26fb-6967-4234-82c4-c044414743f8
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/admin/dynamics` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/admin/dynamics` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [adminDynamics](https://learn.microsoft.com/graph/api/resources/admindynamics?view=graph-rest-1.0)
- [customerVoiceSettings](https://learn.microsoft.com/graph/api/resources/customervoicesettings?view=graph-rest-1.0)
