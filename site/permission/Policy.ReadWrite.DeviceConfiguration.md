# Policy.ReadWrite.DeviceConfiguration

> Allows the app to read and write your organization's device configuration policies on behalf of the signed-in user.  For example, device registration policy can limit initial provisioning controls using quota restrictions, additional authentication and authorization checks.

Source: https://graphpermissions.merill.net/permission/Policy.ReadWrite.DeviceConfiguration.html
Data checked: 2026-12-08

## Permission types

### Application

- Display name: Read and write your organization's device configuration policies
- Description: Allows the application to read and write your organization's device configuration policies without a signed-in user.  For example, device registration policy can limit initial provisioning controls using quota restrictions, additional authentication and authorization checks.
- ID: 230fb2d5-aa21-49c1-bfa7-ae1be179d867
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write your organization's device configuration policies
- Description: Allows the app to read and write your organization's device configuration policies on behalf of the signed-in user.  For example, device registration policy can limit initial provisioning controls using quota restrictions, additional authentication and authorization checks.
- ID: 40b534c3-9552-4550-901b-23879c90bcf9
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (3)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| PATCH | `/policies/deviceregistrationpolicy` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/deviceRegistrationPolicy` | v1.0, beta | Application, Delegated |  | Policy.Read.DeviceConfiguration (Application) | Get-MgPolicyDeviceRegistrationPolicy, Get-MgBetaPolicyDeviceRegistrationPolicy |
| PUT | `/policies/deviceRegistrationPolicy` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [azureADJoinPolicy](https://learn.microsoft.com/graph/api/resources/azureadjoinpolicy?view=graph-rest-1.0)
- [azureADRegistrationPolicy](https://learn.microsoft.com/graph/api/resources/azureadregistrationpolicy?view=graph-rest-1.0)
- [deviceRegistrationPolicy](https://learn.microsoft.com/graph/api/resources/deviceregistrationpolicy?view=graph-rest-1.0)
- [localAdminPasswordSettings](https://learn.microsoft.com/graph/api/resources/localadminpasswordsettings?view=graph-rest-1.0)
