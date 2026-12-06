# OrgSettings-DynamicsVoice.Read.All

> Allows the app to read organization-wide Dynamics customer voice settings on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/OrgSettings-DynamicsVoice.Read.All.html
Data checked: 2026-12-06

## Permission types

### Application

- Display name: Read organization-wide Dynamics customer voice settings
- Description: Allows the app to read organization-wide Dynamics customer voice settings, without a signed-in user.
- ID: c18ae2dc-d9f3-4495-a93f-18980a0e159f
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read organization-wide Dynamics customer voice settings
- Description: Allows the app to read organization-wide Dynamics customer voice settings on behalf of the signed-in user.
- ID: 9862d930-5aec-4a98-8d4f-7277a8db9bcb
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/admin/dynamics` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [adminDynamics](https://learn.microsoft.com/graph/api/resources/admindynamics?view=graph-rest-1.0)
