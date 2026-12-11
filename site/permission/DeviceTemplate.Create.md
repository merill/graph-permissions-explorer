# DeviceTemplate.Create

> Allows the app to create device templates on behalf of the signed in user. The user is marked as owners of the created device template. As a member of owners, the user will be allowed to manage devices created from the template.

Source: https://graphpermissions.merill.net/permission/DeviceTemplate.Create.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Create device template
- Description: Allows the app to create device templates. The app is marked as owner of the created device template. As a member of owners, the app will be allowed to manage devices created from the template.
- ID: abf6441f-0772-4932-96e7-0191478dd73a
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Create device templates
- Description: Allows the app to create device templates on behalf of the signed in user. The user is marked as owners of the created device template. As a member of owners, the user will be allowed to manage devices created from the template.
- ID: 0b1717ff-3e42-4a73-8c29-e6b2e1093960
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/directory/templates/deviceTemplates` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaDirectoryTemplateDeviceTemplate |

## Data it exposes

- [deviceTemplate](https://learn.microsoft.com/graph/api/resources/devicetemplate?view=graph-rest-1.0)
- [directoryObject](https://learn.microsoft.com/graph/api/resources/directoryobject?view=graph-rest-1.0)
- [mutualTlsOauthConfiguration](https://learn.microsoft.com/graph/api/resources/mutualtlsoauthconfiguration?view=graph-rest-1.0)
