# ResourcePolicyConfiguration.ReadWrite.All

> Allows the app to read and write the tenant-wide resource policy configuration, including setting the privileged-read app ID used by all fetch() calls during policy evaluation, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/ResourcePolicyConfiguration.ReadWrite.All.html
Data checked: 2026-12-06

## Permission types

### Application

- Display name: Read and write tenant resource policy configuration
- Description: Allows the app to read and write the tenant-wide resource policy configuration, including setting the privileged-read app ID used by all fetch() calls during policy evaluation, without a signed-in user.
- ID: f415468b-cf6a-4567-867d-a965e4d31e87
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

### Delegated

- Display name: Read and write tenant resource policy configuration
- Description: Allows the app to read and write the tenant-wide resource policy configuration, including setting the privileged-read app ID used by all fetch() calls during policy evaluation, on behalf of the signed-in user.
- ID: 5c14c2cb-d32d-45ce-8026-96ce3eb78aaf
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (3)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/admin/resourcePolicy/configuration` | beta | Application, Delegated |  | ResourcePolicyConfiguration.Read.All (Application) |  |
| PATCH | `/admin/resourcePolicy/configuration` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/resourcePolicy/configuration/getFederatedIdentityCredentialSubject(appId='{id}')` | beta | Application, Delegated |  | ResourcePolicyConfiguration.Read.All (Application) |  |

## Data it exposes

- [privilegedReadSetting](https://learn.microsoft.com/graph/api/resources/privilegedreadsetting?view=graph-rest-1.0)
- [resourcePolicyConfiguration](https://learn.microsoft.com/graph/api/resources/resourcepolicyconfiguration?view=graph-rest-1.0)
