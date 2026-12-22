# DeviceTemplate.ReadWrite.All

> Allows the app to create, read, update and delete the device template, on behalf of the signed in user. It also allows the app to add or remove owners on any device template.

Source: https://graphpermissions.merill.net/permission/DeviceTemplate.ReadWrite.All.html
Data checked: 2026-12-22

## Permission types

### Application

- Display name: Read and write all device templates
- Description: Allows the app to create, read, update and delete any device template, without a signed-in user. It also allows the app to add or remove owners on any device template.
- ID: 9fadb66e-6421-4744-aede-4ab6fb98a884
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write all device templates
- Description: Allows the app to create, read, update and delete the device template, on behalf of the signed in user. It also allows the app to add or remove owners on any device template.
- ID: 2d372e98-f1ae-406c-a157-2ea83f6f5e4a
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (8)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/directory/templates/deviceTemplates` | beta | Application, Delegated |  | DeviceTemplate.Read.All (Application) | Get-MgBetaDirectoryTemplateDeviceTemplate |
| POST | `/directory/templates/deviceTemplates` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaDirectoryTemplateDeviceTemplate |
| GET | `/directory/templates/deviceTemplates/{id}` | beta | Application, Delegated |  | DeviceTemplate.Read.All (Application) | Get-MgBetaDirectoryTemplateDeviceTemplate |
| DELETE | `/directory/templates/deviceTemplates/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaDirectoryTemplateDeviceTemplate |
| GET | `/directory/templates/deviceTemplates/{id}/deviceinstances` | beta | Application, Delegated |  | DeviceTemplate.Read.All (Application) | Get-MgBetaDirectoryTemplateDeviceInstance |
| GET | `/directory/templates/deviceTemplates/{id}/owners` | beta | Application, Delegated |  | DeviceTemplate.Read.All (Application) | Get-MgBetaDirectoryTemplateDeviceTemplateOwner |
| DELETE | `/directory/templates/deviceTemplates/{id}/owners/{id}/$ref` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/directory/templates/deviceTemplates/{id}/owners/$ref` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [application](https://learn.microsoft.com/graph/api/resources/application?view=graph-rest-1.0)
- [deviceTemplate](https://learn.microsoft.com/graph/api/resources/devicetemplate?view=graph-rest-1.0)
- [directoryObject](https://learn.microsoft.com/graph/api/resources/directoryobject?view=graph-rest-1.0)
- [mutualTlsOauthConfiguration](https://learn.microsoft.com/graph/api/resources/mutualtlsoauthconfiguration?view=graph-rest-1.0)
- [servicePrincipal](https://learn.microsoft.com/graph/api/resources/serviceprincipal?view=graph-rest-1.0)
- [users](https://learn.microsoft.com/graph/api/resources/users?view=graph-rest-1.0)
