# Policy.Read.DeviceConfiguration

> Allows the app to read your organization's device configuration policies on behalf of the signed-in user.  For example, device registration policy can limit initial provisioning controls using quota restrictions, additional authentication and authorization checks.

Source: https://graphpermissions.merill.net/permission/Policy.Read.DeviceConfiguration.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read your organization's device configuration policies
- Description: Allows the application to read your organization's device configuration policies without a signed-in user.  For example, device registration policy can limit initial provisioning controls using quota restrictions, additional authentication and authorization checks.
- ID: bdba4817-6ba1-4a7c-8a01-be9bc7c242dd
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read your organization's device configuration policies
- Description: Allows the app to read your organization's device configuration policies on behalf of the signed-in user.  For example, device registration policy can limit initial provisioning controls using quota restrictions, additional authentication and authorization checks.
- ID: 3616a4b0-6746-49c4-a678-4c237599074d
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/policies/deviceRegistrationPolicy` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPolicyDeviceRegistrationPolicy, Get-MgBetaPolicyDeviceRegistrationPolicy |

## Data it exposes

- [deviceRegistrationPolicy](https://learn.microsoft.com/graph/api/resources/deviceregistrationpolicy?view=graph-rest-1.0)
