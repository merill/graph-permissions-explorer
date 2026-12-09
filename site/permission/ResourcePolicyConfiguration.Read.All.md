# ResourcePolicyConfiguration.Read.All

> Allows the app to read the tenant-wide resource policy configuration, including the configured privileged-read app ID, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/ResourcePolicyConfiguration.Read.All.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Read tenant resource policy configuration
- Description: Allows the app to read the tenant-wide resource policy configuration, including the configured privileged-read app ID, without a signed-in user.
- ID: f5d5d13d-82db-4ee7-b7c9-4b9bc48299dc
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read tenant resource policy configuration
- Description: Allows the app to read the tenant-wide resource policy configuration, including the configured privileged-read app ID, on behalf of the signed-in user.
- ID: 6c6ae21d-90c1-4bb4-bde9-a8c5aec7879d
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/admin/resourcePolicy/configuration` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/resourcePolicy/configuration/getFederatedIdentityCredentialSubject(appId='{id}')` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [resourcePolicyConfiguration](https://learn.microsoft.com/graph/api/resources/resourcepolicyconfiguration?view=graph-rest-1.0)
