# Application-RemoteDesktopConfig.ReadWrite.All

> Allows the app to read and write other apps' remote desktop security configuration, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/Application-RemoteDesktopConfig.ReadWrite.All.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Read and write the remote desktop security configuration for all apps
- Description: Allows the app to read and write the remote desktop security configuration for all apps in your organization, without a signed-in user.
- ID: 3be0012a-cc4e-426b-895b-f9c836bf6381
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write the remote desktop security configuration for apps
- Description: Allows the app to read and write other apps' remote desktop security configuration, on behalf of the signed-in user.
- ID: ffa91d43-2ad8-45cc-b592-09caddeb24bb
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (35)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/servicePrincipals(appId='{id}')/remoteDesktopSecurityConfiguration` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) |  |
| POST | `/servicePrincipals(appId='{id}')/remoteDesktopSecurityConfiguration` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/servicePrincipals(appId='{id}')/remoteDesktopSecurityConfiguration` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/servicePrincipals(appId='{id}')/remoteDesktopSecurityConfiguration/$ref` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/servicePrincipals(appId='{id}')/remoteDesktopSecurityConfiguration/approvedClientApps` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) |  |
| POST | `/servicePrincipals(appId='{id}')/remoteDesktopSecurityConfiguration/approvedClientApps` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/servicePrincipals(appId='{id}')/remoteDesktopSecurityConfiguration/approvedClientApps/{id}` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) |  |
| PATCH | `/servicePrincipals(appId='{id}')/remoteDesktopSecurityConfiguration/approvedClientApps/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/servicePrincipals(appId='{id}')/remoteDesktopSecurityConfiguration/approvedClientApps/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/servicePrincipals(appId='{id}')/remoteDesktopSecurityConfiguration/targetDeviceGroups` | beta | Application, Delegated |  | Application.Read.All (Application) |  |
| POST | `/servicePrincipals(appId='{id}')/remoteDesktopSecurityConfiguration/targetDeviceGroups` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/servicePrincipals(appId='{id}')/remoteDesktopSecurityConfiguration/targetDeviceGroups/{id}` | beta | Application, Delegated |  | Application.Read.All (Application) |  |
| DELETE | `/servicePrincipals(appId='{id}')/remoteDesktopSecurityConfiguration/targetDeviceGroups/{id}/$ref` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/serviceprincipals/{id}/remotedesktopsecurityconfiguration` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgServicePrincipalRemoteDesktopSecurityConfiguration, Remove-MgBetaServicePrincipalRemoteDesktopSecurityConfiguration |
| GET | `/servicePrincipals/{id}/remoteDesktopSecurityConfiguration` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgServicePrincipalRemoteDesktopSecurityConfiguration, Get-MgBetaServicePrincipalRemoteDesktopSecurityConfiguration |
| POST | `/servicePrincipals/{id}/remoteDesktopSecurityConfiguration` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/servicePrincipals/{id}/remoteDesktopSecurityConfiguration` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgBetaServicePrincipalRemoteDesktopSecurityConfiguration, Update-MgServicePrincipalRemoteDesktopSecurityConfiguration |
| DELETE | `/servicePrincipals/{id}/remoteDesktopSecurityConfiguration/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/serviceprincipals/{id}/remotedesktopsecurityconfiguration/approvedclientapps` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/serviceprincipals/{id}/remotedesktopsecurityconfiguration/approvedclientapps` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/servicePrincipals/{id}/remoteDesktopSecurityConfiguration/approvedClientApps` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgServicePrincipalRemoteDesktopSecurityConfigurationApprovedClientApp, Get-MgBetaServicePrincipalRemoteDesktopSecurityConfigurationApprovedClientApp |
| POST | `/servicePrincipals/{id}/remoteDesktopSecurityConfiguration/approvedClientApps` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgServicePrincipalRemoteDesktopSecurityConfigurationApprovedClientApp, New-MgBetaServicePrincipalRemoteDesktopSecurityConfigurationApprovedClientApp |
| POST | `/serviceprincipals/{id}/remotedesktopsecurityconfiguration/approvedclientapps/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/servicePrincipals/{id}/remoteDesktopSecurityConfiguration/approvedClientApps/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgServicePrincipalRemoteDesktopSecurityConfigurationApprovedClientApp, Get-MgBetaServicePrincipalRemoteDesktopSecurityConfigurationApprovedClientApp |
| PATCH | `/servicePrincipals/{id}/remoteDesktopSecurityConfiguration/approvedClientApps/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgServicePrincipalRemoteDesktopSecurityConfigurationApprovedClientApp, Update-MgBetaServicePrincipalRemoteDesktopSecurityConfigurationApprovedClientApp |
| DELETE | `/servicePrincipals/{id}/remoteDesktopSecurityConfiguration/approvedClientApps/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgServicePrincipalRemoteDesktopSecurityConfigurationApprovedClientApp, Remove-MgBetaServicePrincipalRemoteDesktopSecurityConfigurationApprovedClientApp |
| PATCH | `/serviceprincipals/{id}/remotedesktopsecurityconfiguration/targetdevicegroups` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/serviceprincipals/{id}/remotedesktopsecurityconfiguration/targetdevicegroups` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/servicePrincipals/{id}/remoteDesktopSecurityConfiguration/targetDeviceGroups` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgBetaServicePrincipalRemoteDesktopSecurityConfigurationTargetDeviceGroup, Get-MgServicePrincipalRemoteDesktopSecurityConfigurationTargetDeviceGroup |
| POST | `/servicePrincipals/{id}/remoteDesktopSecurityConfiguration/targetDeviceGroups` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgBetaServicePrincipalRemoteDesktopSecurityConfigurationTargetDeviceGroup, New-MgServicePrincipalRemoteDesktopSecurityConfigurationTargetDeviceGroup |
| POST | `/serviceprincipals/{id}/remotedesktopsecurityconfiguration/targetdevicegroups/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/serviceprincipals/{id}/remotedesktopsecurityconfiguration/targetdevicegroups/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgServicePrincipalRemoteDesktopSecurityConfigurationTargetDeviceGroup, Remove-MgBetaServicePrincipalRemoteDesktopSecurityConfigurationTargetDeviceGroup |
| GET | `/servicePrincipals/{id}/remoteDesktopSecurityConfiguration/targetDeviceGroups/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgBetaServicePrincipalRemoteDesktopSecurityConfigurationTargetDeviceGroup, Get-MgServicePrincipalRemoteDesktopSecurityConfigurationTargetDeviceGroup |
| PATCH | `/servicePrincipals/{id}/remoteDesktopSecurityConfiguration/targetDeviceGroups/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgServicePrincipalRemoteDesktopSecurityConfigurationTargetDeviceGroup, Update-MgBetaServicePrincipalRemoteDesktopSecurityConfigurationTargetDeviceGroup |
| DELETE | `/servicePrincipals/{id}/remoteDesktopSecurityConfiguration/targetDeviceGroups/{id}/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [application](https://learn.microsoft.com/graph/api/resources/application?view=graph-rest-1.0)
- [approvedClientApp](https://learn.microsoft.com/graph/api/resources/approvedclientapp?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [remoteDesktopSecurityConfiguration](https://learn.microsoft.com/graph/api/resources/remotedesktopsecurityconfiguration?view=graph-rest-1.0)
- [targetDeviceGroup](https://learn.microsoft.com/graph/api/resources/targetdevicegroup?view=graph-rest-1.0)
