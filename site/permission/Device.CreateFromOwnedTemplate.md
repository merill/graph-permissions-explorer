# Device.CreateFromOwnedTemplate

> Allows the app to create device objects based on device templates owned by the signed-in user, on behalf of the signed in user.

Source: https://graphpermissions.merill.net/permission/Device.CreateFromOwnedTemplate.html
Data checked: 2026-12-07

## Permission types


### Delegated

- Display name: Create devices based on owned device templates
- Description: Allows the app to create device objects based on device templates owned by the signed-in user, on behalf of the signed in user.
- ID: edc92e89-a987-48a9-911a-a7b1967dd7b1
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/directory/templates/deviceTemplates/{id}/createDeviceFromTemplate` | beta | Delegated | Delegated |  | New-MgBetaDirectoryTemplateDeviceFromTemplate |

## Data it exposes

- [device](https://learn.microsoft.com/graph/api/resources/device?view=graph-rest-1.0)
- [deviceTemplate](https://learn.microsoft.com/graph/api/resources/devicetemplate?view=graph-rest-1.0)
- [keyCredential](https://learn.microsoft.com/graph/api/resources/keycredential?view=graph-rest-1.0)
