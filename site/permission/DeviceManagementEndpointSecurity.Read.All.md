# DeviceManagementEndpointSecurity.Read.All

> **Hidden permission.** Microsoft has set it up but not released it yet. It is not on the Microsoft Graph service principal, so apps cannot request or be granted it today. It might show up in the future, or not at all. Listed for reference only.

Source: https://graphpermissions.merill.net/permission/DeviceManagementEndpointSecurity.Read.All.html
Data checked: 2026-12-21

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

## APIs (10)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/deviceManagement/configurationPolicies` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementConfigurationPolicy |
| GET | `/deviceManagement/configurationPolicies/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementConfigurationPolicy |
| GET | `/deviceManagement/configurationPolicies/{id}/retrieveLatestUpgradeDefaultBaselinePolicy` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementConfigurationPolicyLatestUpgradeDefaultBaselinePolicy |
| GET | `/deviceManagement/configurationPolicyTemplates` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementConfigurationPolicyTemplate |
| GET | `/deviceManagement/configurationPolicyTemplates/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementConfigurationPolicyTemplate |
| GET | `/deviceManagement/reusablePolicySettings` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/reusablePolicySettings/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/reusablePolicySettings/{id}/referencingConfigurationPolicies` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/reusablePolicySettings/{id}/referencingConfigurationPolicies/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/reusablePolicySettings/{id}/referencingConfigurationPolicies/{id}/retrieveLatestUpgradeDefaultBaselinePolicy` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |

## Data it exposes

- [deviceManagementConfigurationPolicy](https://learn.microsoft.com/graph/api/resources/intune-deviceconfigv2-devicemanagementconfigurationpolicy?view=graph-rest-1.0)
- [deviceManagementConfigurationPolicyTemplate](https://learn.microsoft.com/graph/api/resources/intune-deviceconfigv2-devicemanagementconfigurationpolicytemplate?view=graph-rest-1.0)
- [deviceManagementReusablePolicySetting](https://learn.microsoft.com/graph/api/resources/intune-deviceconfigv2-devicemanagementreusablepolicysetting?view=graph-rest-1.0)
