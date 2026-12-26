# DeviceManagementEndpointSecurity.ReadWrite.All

> **Hidden permission.** Microsoft has set it up but not released it yet. It is not on the Microsoft Graph service principal, so apps cannot request or be granted it today. It might show up in the future, or not at all. Listed for reference only.

Source: https://graphpermissions.merill.net/permission/DeviceManagementEndpointSecurity.ReadWrite.All.html
Data checked: 2026-12-26

## Permission types

### Application

- Display name: 
- Description: 
- ID: n/a
- Admin consent required: Yes
- Microsoft privilege level: unknown

### Delegated

- Display name: 
- Description: 
- ID: n/a
- Admin consent required: No
- Microsoft privilege level: unknown

## APIs (21)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/deviceManagement/configurationPolicies` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementConfigurationPolicy |
| POST | `/deviceManagement/configurationPolicies` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | New-MgBetaDeviceManagementConfigurationPolicy |
| GET | `/deviceManagement/configurationPolicies/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementConfigurationPolicy |
| PATCH | `/deviceManagement/configurationPolicies/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | Update-MgBetaDeviceManagementConfigurationPolicy |
| DELETE | `/deviceManagement/configurationPolicies/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | Remove-MgBetaDeviceManagementConfigurationPolicy |
| POST | `/deviceManagement/configurationPolicies/{id}/createCopy` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | New-MgBetaDeviceManagementConfigurationPolicyCopy |
| POST | `/deviceManagement/configurationPolicies/{id}/reorder` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Application) | Invoke-MgBetaReorderDeviceManagementConfigurationPolicy |
| GET | `/deviceManagement/configurationPolicies/{id}/retrieveLatestUpgradeDefaultBaselinePolicy` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementConfigurationPolicyLatestUpgradeDefaultBaselinePolicy |
| GET | `/deviceManagement/reusablePolicySettings` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/reusablePolicySettings` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/deviceManagement/reusablePolicySettings/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| DELETE | `/deviceManagement/reusablePolicySettings/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| POST | `/deviceManagement/reusablePolicySettings/{id}/clone` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Application) |  |
| GET | `/deviceManagement/reusablePolicySettings/{id}/referencingConfigurationPolicies` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/reusablePolicySettings/{id}/referencingConfigurationPolicies` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/deviceManagement/reusablePolicySettings/{id}/referencingConfigurationPolicies/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| PATCH | `/deviceManagement/reusablePolicySettings/{id}/referencingConfigurationPolicies/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| DELETE | `/deviceManagement/reusablePolicySettings/{id}/referencingConfigurationPolicies/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| POST | `/deviceManagement/reusablePolicySettings/{id}/referencingConfigurationPolicies/{id}/createCopy` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| POST | `/deviceManagement/reusablePolicySettings/{id}/referencingConfigurationPolicies/{id}/reorder` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Application) |  |
| GET | `/deviceManagement/reusablePolicySettings/{id}/referencingConfigurationPolicies/{id}/retrieveLatestUpgradeDefaultBaselinePolicy` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |

## Data it exposes

- [intune-deviceconfigv2-devicemanagementconfigurationplatforms](https://learn.microsoft.com/graph/api/resources/intune-deviceconfigv2-devicemanagementconfigurationplatforms?view=graph-rest-1.0)
- [deviceManagementConfigurationPolicy](https://learn.microsoft.com/graph/api/resources/intune-deviceconfigv2-devicemanagementconfigurationpolicy?view=graph-rest-1.0)
- [deviceManagementConfigurationPolicyTemplateReference](https://learn.microsoft.com/graph/api/resources/intune-deviceconfigv2-devicemanagementconfigurationpolicytemplatereference?view=graph-rest-1.0)
- [deviceManagementConfigurationSettingInstance](https://learn.microsoft.com/graph/api/resources/intune-deviceconfigv2-devicemanagementconfigurationsettinginstance?view=graph-rest-1.0)
- [intune-deviceconfigv2-devicemanagementconfigurationtechnologies](https://learn.microsoft.com/graph/api/resources/intune-deviceconfigv2-devicemanagementconfigurationtechnologies?view=graph-rest-1.0)
- [deviceManagementPriorityMetaData](https://learn.microsoft.com/graph/api/resources/intune-deviceconfigv2-devicemanagementprioritymetadata?view=graph-rest-1.0)
- [deviceManagementReusablePolicySetting](https://learn.microsoft.com/graph/api/resources/intune-deviceconfigv2-devicemanagementreusablepolicysetting?view=graph-rest-1.0)
