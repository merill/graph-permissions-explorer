# DeviceManagementApps.ReadWrite.All

> Allows the app to read and write the properties, group assignments and status of apps, app configurations and app protection policies managed by Microsoft Intune.

Source: https://graphpermissions.merill.net/permission/DeviceManagementApps.ReadWrite.All.html
Data checked: 2026-12-08

## Permission types

### Application

- Display name: Read and write Microsoft Intune apps
- Description: Allows the app to read and write the properties, group assignments and status of apps, app configurations and app protection policies managed by Microsoft Intune, without a signed-in user.
- ID: 78145de6-330d-4800-a6ce-494ff2d33d07
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write Microsoft Intune apps
- Description: Allows the app to read and write the properties, group assignments and status of apps, app configurations and app protection policies managed by Microsoft Intune.
- ID: 7b3f05d5-f68c-4b8d-8c59-a2ecd12f24af
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## Notes

Using the Microsoft Graph APIs to configure Intune controls and policies still requires that the Intune service is [correctly licensed](https://docs.microsoft.com/mem/intune/fundamentals/licenses) by the customer.

These permissions aren't supported for personal Microsoft accounts.

## APIs (558)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `**CollectionURIformicrosoft.management.services.api.appVulnerabilityManagedDevicenotfound` | beta | Application, Delegated |  |  |  |
| POST | `**CollectionURIformicrosoft.management.services.api.appVulnerabilityManagedDevicenotfound` | beta | Application, Delegated |  |  |  |
| GET | `**CollectionURIformicrosoft.management.services.api.appVulnerabilityMobileAppnotfound` | beta | Application, Delegated |  |  |  |
| POST | `**CollectionURIformicrosoft.management.services.api.appVulnerabilityMobileAppnotfound` | beta | Application, Delegated |  |  |  |
| GET | `**CollectionURIformicrosoft.management.services.api.vulnerableManagedDevicenotfound` | beta | Application, Delegated |  |  |  |
| POST | `**CollectionURIformicrosoft.management.services.api.vulnerableManagedDevicenotfound` | beta | Application, Delegated |  |  |  |
| GET | `**EntityURIformicrosoft.management.services.api.appVulnerabilityManagedDevicenotfound` | beta | Application, Delegated |  |  |  |
| PATCH | `**EntityURIformicrosoft.management.services.api.appVulnerabilityManagedDevicenotfound` | beta | Application, Delegated |  |  |  |
| DELETE | `**EntityURIformicrosoft.management.services.api.appVulnerabilityManagedDevicenotfound` | beta | Application, Delegated |  |  |  |
| GET | `**EntityURIformicrosoft.management.services.api.appVulnerabilityMobileAppnotfound` | beta | Application, Delegated |  |  |  |
| PATCH | `**EntityURIformicrosoft.management.services.api.appVulnerabilityMobileAppnotfound` | beta | Application, Delegated |  |  |  |
| DELETE | `**EntityURIformicrosoft.management.services.api.appVulnerabilityMobileAppnotfound` | beta | Application, Delegated |  |  |  |
| GET | `**EntityURIformicrosoft.management.services.api.vulnerableManagedDevicenotfound` | beta | Application, Delegated |  |  |  |
| PATCH | `**EntityURIformicrosoft.management.services.api.vulnerableManagedDevicenotfound` | beta | Application, Delegated |  |  |  |
| DELETE | `**EntityURIformicrosoft.management.services.api.vulnerableManagedDevicenotfound` | beta | Application, Delegated |  |  |  |
| GET | `/deviceAppManagement` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagement, Get-MgBetaDeviceAppManagement |
| PATCH | `/deviceAppManagement` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDeviceAppManagement, Update-MgBetaDeviceAppManagement |
| GET | `/deviceAppManagement/androidManagedAppProtections` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementAndroidManagedAppProtection, Get-MgBetaDeviceAppManagementAndroidManagedAppProtection |
| POST | `/deviceAppManagement/androidManagedAppProtections` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgDeviceAppManagementAndroidManagedAppProtection, New-MgBetaDeviceAppManagementAndroidManagedAppProtection |
| GET | `/deviceAppManagement/androidManagedAppProtections/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementAndroidManagedAppProtection, Get-MgBetaDeviceAppManagementAndroidManagedAppProtection |
| PATCH | `/deviceAppManagement/androidManagedAppProtections/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDeviceAppManagementAndroidManagedAppProtection, Update-MgBetaDeviceAppManagementAndroidManagedAppProtection |
| DELETE | `/deviceAppManagement/androidManagedAppProtections/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgDeviceAppManagementAndroidManagedAppProtection, Remove-MgBetaDeviceAppManagementAndroidManagedAppProtection |
| GET | `/deviceAppManagement/androidManagedAppProtections/{id}/apps` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementAndroidManagedAppProtectionApp, Get-MgBetaDeviceAppManagementAndroidManagedAppProtectionApp |
| POST | `/deviceAppManagement/androidManagedAppProtections/{id}/apps` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgDeviceAppManagementAndroidManagedAppProtectionApp, New-MgBetaDeviceAppManagementAndroidManagedAppProtectionApp |
| GET | `/deviceAppManagement/androidManagedAppProtections/{id}/apps/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementAndroidManagedAppProtectionApp, Get-MgBetaDeviceAppManagementAndroidManagedAppProtectionApp |
| PATCH | `/deviceAppManagement/androidManagedAppProtections/{id}/apps/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDeviceAppManagementAndroidManagedAppProtectionApp, Update-MgBetaDeviceAppManagementAndroidManagedAppProtectionApp |
| DELETE | `/deviceAppManagement/androidManagedAppProtections/{id}/apps/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgDeviceAppManagementAndroidManagedAppProtectionApp, Remove-MgBetaDeviceAppManagementAndroidManagedAppProtectionApp |
| GET | `/deviceAppManagement/androidManagedAppProtections/{id}/assignments` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementAndroidManagedAppProtectionAssignment, Get-MgBetaDeviceAppManagementAndroidManagedAppProtectionAssignment |
| GET | `/deviceAppManagement/androidManagedAppProtections/{id}/assignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementAndroidManagedAppProtectionAssignment, Get-MgBetaDeviceAppManagementAndroidManagedAppProtectionAssignment |
| PATCH | `/deviceAppManagement/androidManagedAppProtections/{id}/assignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDeviceAppManagementAndroidManagedAppProtectionAssignment, Update-MgBetaDeviceAppManagementAndroidManagedAppProtectionAssignment |
| DELETE | `/deviceAppManagement/androidManagedAppProtections/{id}/assignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgDeviceAppManagementAndroidManagedAppProtectionAssignment, Remove-MgBetaDeviceAppManagementAndroidManagedAppProtectionAssignment |
| GET | `/deviceAppManagement/androidManagedAppProtections/{id}/deploymentSummary` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementAndroidManagedAppProtectionDeploymentSummary, Get-MgBetaDeviceAppManagementAndroidManagedAppProtectionDeploymentSummary |
| PATCH | `/deviceAppManagement/androidManagedAppProtections/{id}/deploymentSummary` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDeviceAppManagementAndroidManagedAppProtectionDeploymentSummary, Update-MgBetaDeviceAppManagementAndroidManagedAppProtectionDeploymentSummary |
| POST | `/deviceAppManagement/androidManagedAppProtections/hasPayloadLinks` | beta | Application, Delegated |  |  | Invoke-MgBetaHasDeviceAppManagementAndroidManagedAppProtectionPayloadLink |
| GET | `/deviceAppManagement/defaultManagedAppProtections` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementDefaultManagedAppProtection, Get-MgBetaDeviceAppManagementDefaultManagedAppProtection |
| POST | `/deviceAppManagement/defaultManagedAppProtections` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgDeviceAppManagementDefaultManagedAppProtection, New-MgBetaDeviceAppManagementDefaultManagedAppProtection |
| GET | `/deviceAppManagement/defaultManagedAppProtections/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementDefaultManagedAppProtection, Get-MgBetaDeviceAppManagementDefaultManagedAppProtection |
| PATCH | `/deviceAppManagement/defaultManagedAppProtections/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDeviceAppManagementDefaultManagedAppProtection, Update-MgBetaDeviceAppManagementDefaultManagedAppProtection |
| DELETE | `/deviceAppManagement/defaultManagedAppProtections/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgDeviceAppManagementDefaultManagedAppProtection, Remove-MgBetaDeviceAppManagementDefaultManagedAppProtection |
| GET | `/deviceAppManagement/defaultManagedAppProtections/{id}/apps` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementDefaultManagedAppProtectionApp, Get-MgBetaDeviceAppManagementDefaultManagedAppProtectionApp |
| POST | `/deviceAppManagement/defaultManagedAppProtections/{id}/apps` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgDeviceAppManagementDefaultManagedAppProtectionApp, New-MgBetaDeviceAppManagementDefaultManagedAppProtectionApp |
| GET | `/deviceAppManagement/defaultManagedAppProtections/{id}/apps/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementDefaultManagedAppProtectionApp, Get-MgBetaDeviceAppManagementDefaultManagedAppProtectionApp |
| PATCH | `/deviceAppManagement/defaultManagedAppProtections/{id}/apps/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDeviceAppManagementDefaultManagedAppProtectionApp, Update-MgBetaDeviceAppManagementDefaultManagedAppProtectionApp |
| DELETE | `/deviceAppManagement/defaultManagedAppProtections/{id}/apps/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgDeviceAppManagementDefaultManagedAppProtectionApp, Remove-MgBetaDeviceAppManagementDefaultManagedAppProtectionApp |
| GET | `/deviceAppManagement/defaultManagedAppProtections/{id}/deploymentSummary` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementDefaultManagedAppProtectionDeploymentSummary, Get-MgBetaDeviceAppManagementDefaultManagedAppProtectionDeploymentSummary |
| PATCH | `/deviceAppManagement/defaultManagedAppProtections/{id}/deploymentSummary` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDeviceAppManagementDefaultManagedAppProtectionDeploymentSummary, Update-MgBetaDeviceAppManagementDefaultManagedAppProtectionDeploymentSummary |
| GET | `/deviceAppManagement/deviceAppManagementTasks` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceAppManagementTask |
| POST | `/deviceAppManagement/deviceAppManagementTasks` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | New-MgBetaDeviceAppManagementTask |
| GET | `/deviceAppManagement/deviceAppManagementTasks/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceAppManagementTask |
| PATCH | `/deviceAppManagement/deviceAppManagementTasks/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | Update-MgBetaDeviceAppManagementTask |
| DELETE | `/deviceAppManagement/deviceAppManagementTasks/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | Remove-MgBetaDeviceAppManagementTask |
| POST | `/deviceAppManagement/deviceAppManagementTasks/{id}/updateStatus` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | Update-MgBetaDeviceAppManagementTaskStatus |
| GET | `/deviceappmanagement/enterprisecodesigningcertificates` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementEnterpriseCodeSigningCertificate |
| POST | `/deviceappmanagement/enterprisecodesigningcertificates` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaDeviceAppManagementEnterpriseCodeSigningCertificate |
| GET | `/deviceAppManagement/enterpriseCodeSigningCertificates/{id}` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/deviceAppManagement/enterpriseCodeSigningCertificates/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgBetaDeviceAppManagementEnterpriseCodeSigningCertificate |
| DELETE | `/deviceAppManagement/enterpriseCodeSigningCertificates/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaDeviceAppManagementEnterpriseCodeSigningCertificate |
| GET | `/deviceAppManagement/iosLobAppProvisioningConfigurations` | beta | Application, Delegated |  |  | Get-MgBetaDeviceAppManagementiOSLobAppProvisioningConfiguration |
| POST | `/deviceAppManagement/iosLobAppProvisioningConfigurations` | beta | Application, Delegated |  |  | New-MgBetaDeviceAppManagementiOSLobAppProvisioningConfiguration |
| GET | `/deviceAppManagement/iosLobAppProvisioningConfigurations/{id}` | beta | Application, Delegated |  |  | Get-MgBetaDeviceAppManagementiOSLobAppProvisioningConfiguration |
| PATCH | `/deviceAppManagement/iosLobAppProvisioningConfigurations/{id}` | beta | Application, Delegated |  |  | Update-MgBetaDeviceAppManagementiOSLobAppProvisioningConfiguration |
| DELETE | `/deviceAppManagement/iosLobAppProvisioningConfigurations/{id}` | beta | Application, Delegated |  |  | Remove-MgBetaDeviceAppManagementiOSLobAppProvisioningConfiguration |
| POST | `/deviceAppManagement/iosLobAppProvisioningConfigurations/{id}/assign` | beta | Application, Delegated |  |  | Set-MgBetaDeviceAppManagementIosLobAppProvisioningConfiguration |
| GET | `/deviceAppManagement/iosLobAppProvisioningConfigurations/{id}/assignments` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementiOSLobAppProvisioningConfigurationAssignment |
| POST | `/deviceAppManagement/iosLobAppProvisioningConfigurations/{id}/assignments` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgBetaDeviceAppManagementiOSLobAppProvisioningConfigurationAssignment |
| GET | `/deviceAppManagement/iosLobAppProvisioningConfigurations/{id}/assignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementiOSLobAppProvisioningConfigurationAssignment |
| PATCH | `/deviceAppManagement/iosLobAppProvisioningConfigurations/{id}/assignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgBetaDeviceAppManagementiOSLobAppProvisioningConfigurationAssignment |
| DELETE | `/deviceAppManagement/iosLobAppProvisioningConfigurations/{id}/assignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaDeviceAppManagementiOSLobAppProvisioningConfigurationAssignment |
| GET | `/deviceAppManagement/iosLobAppProvisioningConfigurations/{id}/deviceStatuses` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementiOSLobAppProvisioningConfigurationDeviceStatus |
| POST | `/deviceAppManagement/iosLobAppProvisioningConfigurations/{id}/deviceStatuses` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaDeviceAppManagementiOSLobAppProvisioningConfigurationDeviceStatus |
| GET | `/deviceAppManagement/iosLobAppProvisioningConfigurations/{id}/deviceStatuses/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementiOSLobAppProvisioningConfigurationDeviceStatus |
| PATCH | `/deviceAppManagement/iosLobAppProvisioningConfigurations/{id}/deviceStatuses/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaDeviceAppManagementiOSLobAppProvisioningConfigurationDeviceStatus |
| DELETE | `/deviceAppManagement/iosLobAppProvisioningConfigurations/{id}/deviceStatuses/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaDeviceAppManagementiOSLobAppProvisioningConfigurationDeviceStatus |
| GET | `/deviceAppManagement/iosLobAppProvisioningConfigurations/{id}/groupAssignments` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementiOSLobAppProvisioningConfigurationGroupAssignment |
| POST | `/deviceAppManagement/iosLobAppProvisioningConfigurations/{id}/groupAssignments` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaDeviceAppManagementiOSLobAppProvisioningConfigurationGroupAssignment |
| GET | `/deviceAppManagement/iosLobAppProvisioningConfigurations/{id}/groupAssignments/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementiOSLobAppProvisioningConfigurationGroupAssignment |
| PATCH | `/deviceAppManagement/iosLobAppProvisioningConfigurations/{id}/groupAssignments/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaDeviceAppManagementiOSLobAppProvisioningConfigurationGroupAssignment |
| DELETE | `/deviceAppManagement/iosLobAppProvisioningConfigurations/{id}/groupAssignments/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaDeviceAppManagementiOSLobAppProvisioningConfigurationGroupAssignment |
| GET | `/deviceAppManagement/iosLobAppProvisioningConfigurations/{id}/userStatuses` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementiOSLobAppProvisioningConfigurationUserStatus |
| POST | `/deviceAppManagement/iosLobAppProvisioningConfigurations/{id}/userStatuses` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaDeviceAppManagementiOSLobAppProvisioningConfigurationUserStatus |
| GET | `/deviceAppManagement/iosLobAppProvisioningConfigurations/{id}/userStatuses/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementiOSLobAppProvisioningConfigurationUserStatus |
| PATCH | `/deviceAppManagement/iosLobAppProvisioningConfigurations/{id}/userStatuses/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaDeviceAppManagementiOSLobAppProvisioningConfigurationUserStatus |
| DELETE | `/deviceAppManagement/iosLobAppProvisioningConfigurations/{id}/userStatuses/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaDeviceAppManagementiOSLobAppProvisioningConfigurationUserStatus |
| POST | `/deviceAppManagement/iosLobAppProvisioningConfigurations/hasPayloadLinks` | beta | Application, Delegated |  |  | Invoke-MgBetaHasDeviceAppManagementiOSLobAppProvisioningConfigurationPayloadLink |
| GET | `/deviceAppManagement/iosManagedAppProtections` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementiOSManagedAppProtection, Get-MgBetaDeviceAppManagementiOSManagedAppProtection |
| POST | `/deviceAppManagement/iosManagedAppProtections` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgDeviceAppManagementiOSManagedAppProtection, New-MgBetaDeviceAppManagementiOSManagedAppProtection |
| GET | `/deviceAppManagement/iosManagedAppProtections/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementiOSManagedAppProtection, Get-MgBetaDeviceAppManagementiOSManagedAppProtection |
| PATCH | `/deviceAppManagement/iosManagedAppProtections/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDeviceAppManagementiOSManagedAppProtection, Update-MgBetaDeviceAppManagementiOSManagedAppProtection |
| DELETE | `/deviceAppManagement/iosManagedAppProtections/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgDeviceAppManagementiOSManagedAppProtection, Remove-MgBetaDeviceAppManagementiOSManagedAppProtection |
| GET | `/deviceAppManagement/iosManagedAppProtections/{id}/apps` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementiOSManagedAppProtectionApp, Get-MgBetaDeviceAppManagementiOSManagedAppProtectionApp |
| POST | `/deviceAppManagement/iosManagedAppProtections/{id}/apps` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgDeviceAppManagementiOSManagedAppProtectionApp, New-MgBetaDeviceAppManagementiOSManagedAppProtectionApp |
| GET | `/deviceAppManagement/iosManagedAppProtections/{id}/apps/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementiOSManagedAppProtectionApp, Get-MgBetaDeviceAppManagementiOSManagedAppProtectionApp |
| PATCH | `/deviceAppManagement/iosManagedAppProtections/{id}/apps/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDeviceAppManagementiOSManagedAppProtectionApp, Update-MgBetaDeviceAppManagementiOSManagedAppProtectionApp |
| DELETE | `/deviceAppManagement/iosManagedAppProtections/{id}/apps/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgDeviceAppManagementiOSManagedAppProtectionApp, Remove-MgBetaDeviceAppManagementiOSManagedAppProtectionApp |
| GET | `/deviceAppManagement/iosManagedAppProtections/{id}/assignments` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementiOSManagedAppProtectionAssignment, Get-MgBetaDeviceAppManagementiOSManagedAppProtectionAssignment |
| GET | `/deviceAppManagement/iosManagedAppProtections/{id}/assignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementiOSManagedAppProtectionAssignment, Get-MgBetaDeviceAppManagementiOSManagedAppProtectionAssignment |
| PATCH | `/deviceAppManagement/iosManagedAppProtections/{id}/assignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDeviceAppManagementiOSManagedAppProtectionAssignment, Update-MgBetaDeviceAppManagementiOSManagedAppProtectionAssignment |
| DELETE | `/deviceAppManagement/iosManagedAppProtections/{id}/assignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgDeviceAppManagementiOSManagedAppProtectionAssignment, Remove-MgBetaDeviceAppManagementiOSManagedAppProtectionAssignment |
| GET | `/deviceAppManagement/iosManagedAppProtections/{id}/deploymentSummary` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementiOSManagedAppProtectionDeploymentSummary, Get-MgBetaDeviceAppManagementiOSManagedAppProtectionDeploymentSummary |
| PATCH | `/deviceAppManagement/iosManagedAppProtections/{id}/deploymentSummary` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDeviceAppManagementiOSManagedAppProtectionDeploymentSummary, Update-MgBetaDeviceAppManagementiOSManagedAppProtectionDeploymentSummary |
| POST | `/deviceAppManagement/iosManagedAppProtections/hasPayloadLinks` | beta | Application, Delegated |  |  | Invoke-MgBetaHasDeviceAppManagementiOSManagedAppProtectionPayloadLink |
| GET | `/deviceAppManagement/managedAppPolicies` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementManagedAppPolicy, Get-MgBetaDeviceAppManagementManagedAppPolicy |
| GET | `/deviceAppManagement/managedAppPolicies/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementManagedAppPolicy, Get-MgBetaDeviceAppManagementManagedAppPolicy |
| POST | `/deviceAppManagement/managedAppPolicies/{id}/assign` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceAppManagement/managedAppPolicies/{id}/targetApps` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgTargetDeviceAppManagementManagedAppPolicyApp, Invoke-MgBetaTargetDeviceAppManagementManagedAppPolicyApp |
| GET | `/deviceAppManagement/managedAppRegistrations` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementManagedAppRegistration, Get-MgBetaDeviceAppManagementManagedAppRegistration |
| POST | `/deviceAppManagement/managedAppRegistrations` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgDeviceAppManagementManagedAppRegistration, New-MgBetaDeviceAppManagementManagedAppRegistration |
| GET | `/deviceAppManagement/managedAppRegistrations/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementManagedAppRegistration, Get-MgBetaDeviceAppManagementManagedAppRegistration |
| PATCH | `/deviceAppManagement/managedAppRegistrations/{id}` | beta | Application, Delegated |  |  | Update-MgBetaDeviceAppManagementManagedAppRegistration |
| DELETE | `/deviceAppManagement/managedAppRegistrations/{id}` | beta | Application, Delegated |  |  | Remove-MgBetaDeviceAppManagementManagedAppRegistration |
| GET | `/deviceAppManagement/managedAppRegistrations/{id}/appliedPolicies` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementManagedAppRegistrationAppliedPolicy, Get-MgBetaDeviceAppManagementManagedAppRegistrationAppliedPolicy |
| GET | `/deviceAppManagement/managedAppRegistrations/{id}/appliedPolicies/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementManagedAppRegistrationAppliedPolicy, Get-MgBetaDeviceAppManagementManagedAppRegistrationAppliedPolicy |
| POST | `/deviceAppManagement/managedAppRegistrations/{id}/appliedPolicies/{id}/assign` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceAppManagement/managedAppRegistrations/{id}/appliedPolicies/{id}/targetApps` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgTargetDeviceAppManagementManagedAppRegistrationAppliedPolicyApp, Invoke-MgBetaTargetDeviceAppManagementManagedAppRegistrationAppliedPolicyApp |
| GET | `/deviceAppManagement/managedAppRegistrations/{id}/intendedPolicies` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementManagedAppRegistrationIntendedPolicy, Get-MgBetaDeviceAppManagementManagedAppRegistrationIntendedPolicy |
| GET | `/deviceAppManagement/managedAppRegistrations/{id}/intendedPolicies/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementManagedAppRegistrationIntendedPolicy, Get-MgBetaDeviceAppManagementManagedAppRegistrationIntendedPolicy |
| POST | `/deviceAppManagement/managedAppRegistrations/{id}/intendedPolicies/{id}/assign` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceAppManagement/managedAppRegistrations/{id}/intendedPolicies/{id}/targetApps` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgTargetDeviceAppManagementManagedAppRegistrationIntendedPolicyApp, Invoke-MgBetaTargetDeviceAppManagementManagedAppRegistrationIntendedPolicyApp |
| GET | `/deviceAppManagement/managedAppRegistrations/{id}/managedAppLogCollectionRequests` | beta | Application, Delegated |  |  | Get-MgBetaDeviceAppManagementManagedAppRegistrationManagedAppLogCollectionRequest |
| POST | `/deviceAppManagement/managedAppRegistrations/{id}/managedAppLogCollectionRequests` | beta | Application, Delegated |  |  | New-MgBetaDeviceAppManagementManagedAppRegistrationManagedAppLogCollectionRequest |
| GET | `/deviceAppManagement/managedAppRegistrations/{id}/managedAppLogCollectionRequests/{id}` | beta | Application, Delegated |  |  | Get-MgBetaDeviceAppManagementManagedAppRegistrationManagedAppLogCollectionRequest |
| PATCH | `/deviceAppManagement/managedAppRegistrations/{id}/managedAppLogCollectionRequests/{id}` | beta | Application, Delegated |  |  | Update-MgBetaDeviceAppManagementManagedAppRegistrationManagedAppLogCollectionRequest |
| DELETE | `/deviceAppManagement/managedAppRegistrations/{id}/managedAppLogCollectionRequests/{id}` | beta | Application, Delegated |  |  | Remove-MgBetaDeviceAppManagementManagedAppRegistrationManagedAppLogCollectionRequest |
| GET | `/deviceAppManagement/managedAppRegistrations/{id}/operations` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementManagedAppRegistrationOperation, Get-MgBetaDeviceAppManagementManagedAppRegistrationOperation |
| POST | `/deviceAppManagement/managedAppRegistrations/{id}/operations` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgDeviceAppManagementManagedAppRegistrationOperation, New-MgBetaDeviceAppManagementManagedAppRegistrationOperation |
| GET | `/deviceAppManagement/managedAppRegistrations/{id}/operations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementManagedAppRegistrationOperation, Get-MgBetaDeviceAppManagementManagedAppRegistrationOperation |
| PATCH | `/deviceAppManagement/managedAppRegistrations/{id}/operations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDeviceAppManagementManagedAppRegistrationOperation, Update-MgBetaDeviceAppManagementManagedAppRegistrationOperation |
| DELETE | `/deviceAppManagement/managedAppRegistrations/{id}/operations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgDeviceAppManagementManagedAppRegistrationOperation, Remove-MgBetaDeviceAppManagementManagedAppRegistrationOperation |
| GET | `/deviceAppManagement/managedAppRegistrations/getUserIdsWithFlaggedAppRegistration` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementManagedAppRegistrationUserIdWithFlaggedAppRegistration, Get-MgBetaDeviceAppManagementManagedAppRegistrationUserIdWithFlaggedAppRegistration |
| GET | `/deviceAppManagement/managedAppStatuses` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementManagedAppStatus, Get-MgBetaDeviceAppManagementManagedAppStatus |
| GET | `/deviceAppManagement/managedAppStatuses/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementManagedAppStatus, Get-MgBetaDeviceAppManagementManagedAppStatus |
| GET | `/deviceAppManagement/managedEBookCategories` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementManagedEBookCategory |
| POST | `/deviceAppManagement/managedEBookCategories` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaDeviceAppManagementManagedEBookCategory |
| GET | `/deviceAppManagement/managedEBookCategories/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementManagedEBookCategory |
| PATCH | `/deviceAppManagement/managedEBookCategories/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaDeviceAppManagementManagedEBookCategory |
| DELETE | `/deviceAppManagement/managedEBookCategories/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaDeviceAppManagementManagedEBookCategory |
| GET | `/deviceAppManagement/managedEBooks` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementManagedEBook, Get-MgBetaDeviceAppManagementManagedEBook |
| POST | `/deviceAppManagement/managedEBooks` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgDeviceAppManagementManagedEBook, New-MgBetaDeviceAppManagementManagedEBook |
| GET | `/deviceAppManagement/managedEBooks/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementManagedEBook, Get-MgBetaDeviceAppManagementManagedEBook |
| PATCH | `/deviceAppManagement/managedEBooks/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDeviceAppManagementManagedEBook, Update-MgBetaDeviceAppManagementManagedEBook |
| DELETE | `/deviceAppManagement/managedEBooks/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgDeviceAppManagementManagedEBook, Remove-MgBetaDeviceAppManagementManagedEBook |
| POST | `/deviceAppManagement/managedEBooks/{id}/assign` | v1.0, beta | Application, Delegated | Application, Delegated |  | Set-MgDeviceAppManagementManagedEBook, Set-MgBetaDeviceAppManagementManagedEBook |
| GET | `/deviceAppManagement/managedEBooks/{id}/assignments` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementManagedEBookAssignment, Get-MgBetaDeviceAppManagementManagedEBookAssignment |
| POST | `/deviceAppManagement/managedEBooks/{id}/assignments` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgDeviceAppManagementManagedEBookAssignment, New-MgBetaDeviceAppManagementManagedEBookAssignment |
| GET | `/deviceAppManagement/managedEBooks/{id}/assignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementManagedEBookAssignment, Get-MgBetaDeviceAppManagementManagedEBookAssignment |
| PATCH | `/deviceAppManagement/managedEBooks/{id}/assignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDeviceAppManagementManagedEBookAssignment, Update-MgBetaDeviceAppManagementManagedEBookAssignment |
| DELETE | `/deviceAppManagement/managedEBooks/{id}/assignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgDeviceAppManagementManagedEBookAssignment, Remove-MgBetaDeviceAppManagementManagedEBookAssignment |
| GET | `/deviceAppManagement/managedEBooks/{id}/categories` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceAppManagement/managedEBooks/{id}/categories` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceAppManagement/managedEBooks/{id}/categories/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/deviceAppManagement/managedEBooks/{id}/categories/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/deviceAppManagement/managedEBooks/{id}/categories/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceAppManagement/managedEBooks/{id}/deviceStates` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementManagedEBookDeviceState, Get-MgBetaDeviceAppManagementManagedEBookDeviceState |
| POST | `/deviceAppManagement/managedEBooks/{id}/deviceStates` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgDeviceAppManagementManagedEBookDeviceState, New-MgBetaDeviceAppManagementManagedEBookDeviceState |
| GET | `/deviceAppManagement/managedEBooks/{id}/deviceStates/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementManagedEBookDeviceState, Get-MgBetaDeviceAppManagementManagedEBookDeviceState |
| PATCH | `/deviceAppManagement/managedEBooks/{id}/deviceStates/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDeviceAppManagementManagedEBookDeviceState, Update-MgBetaDeviceAppManagementManagedEBookDeviceState |
| DELETE | `/deviceAppManagement/managedEBooks/{id}/deviceStates/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgDeviceAppManagementManagedEBookDeviceState, Remove-MgBetaDeviceAppManagementManagedEBookDeviceState |
| GET | `/deviceAppManagement/managedEBooks/{id}/installSummary` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementManagedEBookInstallSummary, Get-MgBetaDeviceAppManagementManagedEBookInstallSummary |
| PATCH | `/deviceAppManagement/managedEBooks/{id}/installSummary` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDeviceAppManagementManagedEBookInstallSummary, Update-MgBetaDeviceAppManagementManagedEBookInstallSummary |
| GET | `/deviceAppManagement/managedEBooks/{id}/userStateSummary` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementManagedEBookUserStateSummary, Get-MgBetaDeviceAppManagementManagedEBookUserStateSummary |
| POST | `/deviceAppManagement/managedEBooks/{id}/userStateSummary` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgDeviceAppManagementManagedEBookUserStateSummary, New-MgBetaDeviceAppManagementManagedEBookUserStateSummary |
| GET | `/deviceAppManagement/managedEBooks/{id}/userStateSummary/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementManagedEBookUserStateSummary, Get-MgBetaDeviceAppManagementManagedEBookUserStateSummary |
| PATCH | `/deviceAppManagement/managedEBooks/{id}/userStateSummary/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDeviceAppManagementManagedEBookUserStateSummary, Update-MgBetaDeviceAppManagementManagedEBookUserStateSummary |
| DELETE | `/deviceAppManagement/managedEBooks/{id}/userStateSummary/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgDeviceAppManagementManagedEBookUserStateSummary, Remove-MgBetaDeviceAppManagementManagedEBookUserStateSummary |
| GET | `/deviceAppManagement/managedEBooks/{id}/userStateSummary/{id}/deviceStates` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementManagedEBookUserStateSummaryDeviceState, Get-MgBetaDeviceAppManagementManagedEBookUserStateSummaryDeviceState |
| POST | `/deviceAppManagement/managedEBooks/{id}/userStateSummary/{id}/deviceStates` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgDeviceAppManagementManagedEBookUserStateSummaryDeviceState, New-MgBetaDeviceAppManagementManagedEBookUserStateSummaryDeviceState |
| GET | `/deviceAppManagement/managedEBooks/{id}/userStateSummary/{id}/deviceStates/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementManagedEBookUserStateSummaryDeviceState, Get-MgBetaDeviceAppManagementManagedEBookUserStateSummaryDeviceState |
| PATCH | `/deviceAppManagement/managedEBooks/{id}/userStateSummary/{id}/deviceStates/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDeviceAppManagementManagedEBookUserStateSummaryDeviceState, Update-MgBetaDeviceAppManagementManagedEBookUserStateSummaryDeviceState |
| DELETE | `/deviceAppManagement/managedEBooks/{id}/userStateSummary/{id}/deviceStates/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgDeviceAppManagementManagedEBookUserStateSummaryDeviceState, Remove-MgBetaDeviceAppManagementManagedEBookUserStateSummaryDeviceState |
| GET | `/deviceAppManagement/mdmWindowsInformationProtectionPolicies` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementMdmWindowsInformationProtectionPolicy, Get-MgBetaDeviceAppManagementMdmWindowsInformationProtectionPolicy |
| POST | `/deviceAppManagement/mdmWindowsInformationProtectionPolicies` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgDeviceAppManagementMdmWindowsInformationProtectionPolicy, New-MgBetaDeviceAppManagementMdmWindowsInformationProtectionPolicy |
| GET | `/deviceAppManagement/mdmWindowsInformationProtectionPolicies/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementMdmWindowsInformationProtectionPolicy, Get-MgBetaDeviceAppManagementMdmWindowsInformationProtectionPolicy |
| PATCH | `/deviceAppManagement/mdmWindowsInformationProtectionPolicies/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDeviceAppManagementMdmWindowsInformationProtectionPolicy, Update-MgBetaDeviceAppManagementMdmWindowsInformationProtectionPolicy |
| DELETE | `/deviceAppManagement/mdmWindowsInformationProtectionPolicies/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgDeviceAppManagementMdmWindowsInformationProtectionPolicy, Remove-MgBetaDeviceAppManagementMdmWindowsInformationProtectionPolicy |
| GET | `/deviceAppManagement/mdmWindowsInformationProtectionPolicies/{id}/assignments` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementMdmWindowsInformationProtectionPolicyAssignment, Get-MgBetaDeviceAppManagementMdmWindowsInformationProtectionPolicyAssignment |
| GET | `/deviceAppManagement/mdmWindowsInformationProtectionPolicies/{id}/assignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementMdmWindowsInformationProtectionPolicyAssignment, Get-MgBetaDeviceAppManagementMdmWindowsInformationProtectionPolicyAssignment |
| PATCH | `/deviceAppManagement/mdmWindowsInformationProtectionPolicies/{id}/assignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDeviceAppManagementMdmWindowsInformationProtectionPolicyAssignment, Update-MgBetaDeviceAppManagementMdmWindowsInformationProtectionPolicyAssignment |
| DELETE | `/deviceAppManagement/mdmWindowsInformationProtectionPolicies/{id}/assignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgDeviceAppManagementMdmWindowsInformationProtectionPolicyAssignment, Remove-MgBetaDeviceAppManagementMdmWindowsInformationProtectionPolicyAssignment |
| GET | `/deviceAppManagement/mdmWindowsInformationProtectionPolicies/{id}/exemptAppLockerFiles` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementMdmWindowsInformationProtectionPolicyExemptAppLockerFile, Get-MgBetaDeviceAppManagementMdmWindowsInformationProtectionPolicyExemptAppLockerFile |
| POST | `/deviceAppManagement/mdmWindowsInformationProtectionPolicies/{id}/exemptAppLockerFiles` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgDeviceAppManagementMdmWindowsInformationProtectionPolicyExemptAppLockerFile, New-MgBetaDeviceAppManagementMdmWindowsInformationProtectionPolicyExemptAppLockerFile |
| GET | `/deviceAppManagement/mdmWindowsInformationProtectionPolicies/{id}/exemptAppLockerFiles/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementMdmWindowsInformationProtectionPolicyExemptAppLockerFile, Get-MgBetaDeviceAppManagementMdmWindowsInformationProtectionPolicyExemptAppLockerFile |
| PATCH | `/deviceAppManagement/mdmWindowsInformationProtectionPolicies/{id}/exemptAppLockerFiles/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDeviceAppManagementMdmWindowsInformationProtectionPolicyExemptAppLockerFile, Update-MgBetaDeviceAppManagementMdmWindowsInformationProtectionPolicyExemptAppLockerFile |
| DELETE | `/deviceAppManagement/mdmWindowsInformationProtectionPolicies/{id}/exemptAppLockerFiles/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgDeviceAppManagementMdmWindowsInformationProtectionPolicyExemptAppLockerFile, Remove-MgBetaDeviceAppManagementMdmWindowsInformationProtectionPolicyExemptAppLockerFile |
| GET | `/deviceAppManagement/mdmWindowsInformationProtectionPolicies/{id}/protectedAppLockerFiles` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementMdmWindowsInformationProtectionPolicyProtectedAppLockerFile, Get-MgBetaDeviceAppManagementMdmWindowsInformationProtectionPolicyProtectedAppLockerFile |
| POST | `/deviceAppManagement/mdmWindowsInformationProtectionPolicies/{id}/protectedAppLockerFiles` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgDeviceAppManagementMdmWindowsInformationProtectionPolicyProtectedAppLockerFile, New-MgBetaDeviceAppManagementMdmWindowsInformationProtectionPolicyProtectedAppLockerFile |
| GET | `/deviceAppManagement/mdmWindowsInformationProtectionPolicies/{id}/protectedAppLockerFiles/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementMdmWindowsInformationProtectionPolicyProtectedAppLockerFile, Get-MgBetaDeviceAppManagementMdmWindowsInformationProtectionPolicyProtectedAppLockerFile |
| PATCH | `/deviceAppManagement/mdmWindowsInformationProtectionPolicies/{id}/protectedAppLockerFiles/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDeviceAppManagementMdmWindowsInformationProtectionPolicyProtectedAppLockerFile, Update-MgBetaDeviceAppManagementMdmWindowsInformationProtectionPolicyProtectedAppLockerFile |
| DELETE | `/deviceAppManagement/mdmWindowsInformationProtectionPolicies/{id}/protectedAppLockerFiles/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgDeviceAppManagementMdmWindowsInformationProtectionPolicyProtectedAppLockerFile, Remove-MgBetaDeviceAppManagementMdmWindowsInformationProtectionPolicyProtectedAppLockerFile |
| POST | `/deviceAppManagement/mdmWindowsInformationProtectionPolicies/hasPayloadLinks` | beta | Application, Delegated |  |  | Invoke-MgBetaHasDeviceAppManagementMdmWindowsInformationProtectionPolicyPayloadLink |
| GET | `/deviceAppManagement/mobileAppCategories` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementMobileAppCategory, Get-MgBetaDeviceAppManagementMobileAppCategory |
| POST | `/deviceAppManagement/mobileAppCategories` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgDeviceAppManagementMobileAppCategory, New-MgBetaDeviceAppManagementMobileAppCategory |
| GET | `/deviceAppManagement/mobileAppCategories/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementMobileAppCategory, Get-MgBetaDeviceAppManagementMobileAppCategory |
| PATCH | `/deviceAppManagement/mobileAppCategories/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDeviceAppManagementMobileAppCategory, Update-MgBetaDeviceAppManagementMobileAppCategory |
| DELETE | `/deviceAppManagement/mobileAppCategories/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgDeviceAppManagementMobileAppCategory, Remove-MgBetaDeviceAppManagementMobileAppCategory |
| GET | `/deviceAppManagement/mobileAppConfigurations` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementMobileAppConfiguration, Get-MgBetaDeviceAppManagementMobileAppConfiguration |
| POST | `/deviceAppManagement/mobileAppConfigurations` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgDeviceAppManagementMobileAppConfiguration, New-MgBetaDeviceAppManagementMobileAppConfiguration |
| GET | `/deviceAppManagement/mobileAppConfigurations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementMobileAppConfiguration, Get-MgBetaDeviceAppManagementMobileAppConfiguration |
| PATCH | `/deviceAppManagement/mobileAppConfigurations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDeviceAppManagementMobileAppConfiguration, Update-MgBetaDeviceAppManagementMobileAppConfiguration |
| DELETE | `/deviceAppManagement/mobileAppConfigurations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgDeviceAppManagementMobileAppConfiguration, Remove-MgBetaDeviceAppManagementMobileAppConfiguration |
| POST | `/deviceAppManagement/mobileAppConfigurations/{id}/assign` | v1.0, beta | Application, Delegated | Application, Delegated |  | Set-MgDeviceAppManagementMobileAppConfiguration, Set-MgBetaDeviceAppManagementMobileAppConfiguration |
| GET | `/deviceAppManagement/mobileAppConfigurations/{id}/assignments` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementMobileAppConfigurationAssignment, Get-MgBetaDeviceAppManagementMobileAppConfigurationAssignment |
| POST | `/deviceAppManagement/mobileAppConfigurations/{id}/assignments` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgDeviceAppManagementMobileAppConfigurationAssignment, New-MgBetaDeviceAppManagementMobileAppConfigurationAssignment |
| GET | `/deviceAppManagement/mobileAppConfigurations/{id}/assignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementMobileAppConfigurationAssignment, Get-MgBetaDeviceAppManagementMobileAppConfigurationAssignment |
| PATCH | `/deviceAppManagement/mobileAppConfigurations/{id}/assignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDeviceAppManagementMobileAppConfigurationAssignment, Update-MgBetaDeviceAppManagementMobileAppConfigurationAssignment |
| DELETE | `/deviceAppManagement/mobileAppConfigurations/{id}/assignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgDeviceAppManagementMobileAppConfigurationAssignment, Remove-MgBetaDeviceAppManagementMobileAppConfigurationAssignment |
| GET | `/deviceAppManagement/mobileAppConfigurations/{id}/deviceStatuses` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementMobileAppConfigurationDeviceStatus, Get-MgBetaDeviceAppManagementMobileAppConfigurationDeviceStatus |
| POST | `/deviceAppManagement/mobileAppConfigurations/{id}/deviceStatuses` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgDeviceAppManagementMobileAppConfigurationDeviceStatus, New-MgBetaDeviceAppManagementMobileAppConfigurationDeviceStatus |
| GET | `/deviceAppManagement/mobileAppConfigurations/{id}/deviceStatuses/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementMobileAppConfigurationDeviceStatus, Get-MgBetaDeviceAppManagementMobileAppConfigurationDeviceStatus |
| PATCH | `/deviceAppManagement/mobileAppConfigurations/{id}/deviceStatuses/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDeviceAppManagementMobileAppConfigurationDeviceStatus, Update-MgBetaDeviceAppManagementMobileAppConfigurationDeviceStatus |
| DELETE | `/deviceAppManagement/mobileAppConfigurations/{id}/deviceStatuses/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgDeviceAppManagementMobileAppConfigurationDeviceStatus, Remove-MgBetaDeviceAppManagementMobileAppConfigurationDeviceStatus |
| GET | `/deviceAppManagement/mobileAppConfigurations/{id}/deviceStatusSummary` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementMobileAppConfigurationDeviceStatusSummary, Get-MgBetaDeviceAppManagementMobileAppConfigurationDeviceStatusSummary |
| PATCH | `/deviceAppManagement/mobileAppConfigurations/{id}/deviceStatusSummary` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDeviceAppManagementMobileAppConfigurationDeviceStatusSummary, Update-MgBetaDeviceAppManagementMobileAppConfigurationDeviceStatusSummary |
| GET | `/deviceAppManagement/mobileAppConfigurations/{id}/userStatuses` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementMobileAppConfigurationUserStatus, Get-MgBetaDeviceAppManagementMobileAppConfigurationUserStatus |
| POST | `/deviceAppManagement/mobileAppConfigurations/{id}/userStatuses` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgDeviceAppManagementMobileAppConfigurationUserStatus, New-MgBetaDeviceAppManagementMobileAppConfigurationUserStatus |
| GET | `/deviceAppManagement/mobileAppConfigurations/{id}/userStatuses/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementMobileAppConfigurationUserStatus, Get-MgBetaDeviceAppManagementMobileAppConfigurationUserStatus |
| PATCH | `/deviceAppManagement/mobileAppConfigurations/{id}/userStatuses/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDeviceAppManagementMobileAppConfigurationUserStatus, Update-MgBetaDeviceAppManagementMobileAppConfigurationUserStatus |
| DELETE | `/deviceAppManagement/mobileAppConfigurations/{id}/userStatuses/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgDeviceAppManagementMobileAppConfigurationUserStatus, Remove-MgBetaDeviceAppManagementMobileAppConfigurationUserStatus |
| GET | `/deviceAppManagement/mobileAppConfigurations/{id}/userStatusSummary` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementMobileAppConfigurationUserStatusSummary, Get-MgBetaDeviceAppManagementMobileAppConfigurationUserStatusSummary |
| PATCH | `/deviceAppManagement/mobileAppConfigurations/{id}/userStatusSummary` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDeviceAppManagementMobileAppConfigurationUserStatusSummary, Update-MgBetaDeviceAppManagementMobileAppConfigurationUserStatusSummary |
| GET | `/deviceAppManagement/mobileAppRelationships` | v1.0, beta | Application, Delegated |  |  | Get-MgDeviceAppManagementMobileAppRelationship, Get-MgBetaDeviceAppManagementMobileAppRelationship |
| POST | `/deviceAppManagement/mobileAppRelationships` | beta | Application, Delegated |  |  | New-MgBetaDeviceAppManagementMobileAppRelationship |
| GET | `/deviceAppManagement/mobileAppRelationships/{id}` | v1.0, beta | Application, Delegated |  |  | Get-MgDeviceAppManagementMobileAppRelationship, Get-MgBetaDeviceAppManagementMobileAppRelationship |
| PATCH | `/deviceAppManagement/mobileAppRelationships/{id}` | beta | Application, Delegated |  |  |  |
| DELETE | `/deviceAppManagement/mobileAppRelationships/{id}` | beta | Application, Delegated |  |  | Remove-MgBetaDeviceAppManagementMobileAppRelationship |
| GET | `/deviceAppManagement/mobileApps` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementMobileApp, Get-MgBetaDeviceAppManagementMobileApp |
| POST | `/deviceAppManagement/mobileApps` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgDeviceAppManagementMobileApp, New-MgBetaDeviceAppManagementMobileApp |
| GET | `/deviceAppManagement/mobileApps/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementMobileApp, Get-MgBetaDeviceAppManagementMobileApp |
| PATCH | `/deviceAppManagement/mobileApps/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDeviceAppManagementMobileApp, Update-MgBetaDeviceAppManagementMobileApp |
| DELETE | `/deviceAppManagement/mobileApps/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgDeviceAppManagementMobileApp, Remove-MgBetaDeviceAppManagementMobileApp |
| POST | `/deviceAppManagement/mobileApps/{id}/assign` | v1.0, beta | Application, Delegated | Application, Delegated |  | Set-MgDeviceAppManagementMobileApp, Set-MgBetaDeviceAppManagementMobileApp |
| GET | `/deviceAppManagement/mobileApps/{id}/assignments` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementMobileAppAssignment, Get-MgBetaDeviceAppManagementMobileAppAssignment |
| POST | `/deviceAppManagement/mobileApps/{id}/assignments` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgDeviceAppManagementMobileAppAssignment, New-MgBetaDeviceAppManagementMobileAppAssignment |
| GET | `/deviceAppManagement/mobileApps/{id}/assignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementMobileAppAssignment, Get-MgBetaDeviceAppManagementMobileAppAssignment |
| PATCH | `/deviceAppManagement/mobileApps/{id}/assignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDeviceAppManagementMobileAppAssignment, Update-MgBetaDeviceAppManagementMobileAppAssignment |
| DELETE | `/deviceAppManagement/mobileApps/{id}/assignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgDeviceAppManagementMobileAppAssignment, Remove-MgBetaDeviceAppManagementMobileAppAssignment |
| GET | `/deviceAppManagement/mobileApps/{id}/categories` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceAppManagement/mobileApps/{id}/categories` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceAppManagement/mobileApps/{id}/categories/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/deviceAppManagement/mobileApps/{id}/categories/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/deviceAppManagement/mobileApps/{id}/categories/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceAppManagement/mobileApps/{id}/configureAssignments` | beta | Application, Delegated |  |  |  |
| GET | `/deviceAppManagement/mobileApps/{id}/contentVersions` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceAppManagement/mobileApps/{id}/contentVersions` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceAppManagement/mobileApps/{id}/contentVersions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/deviceAppManagement/mobileApps/{id}/contentVersions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/deviceAppManagement/mobileApps/{id}/contentVersions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceAppManagement/mobileApps/{id}/contentVersions/{id}/containedApps` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceAppManagement/mobileApps/{id}/contentVersions/{id}/containedApps` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceAppManagement/mobileApps/{id}/contentVersions/{id}/containedApps/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/deviceAppManagement/mobileApps/{id}/contentVersions/{id}/containedApps/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/deviceAppManagement/mobileApps/{id}/contentVersions/{id}/containedApps/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceAppManagement/mobileApps/{id}/contentVersions/{id}/files` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceAppManagement/mobileApps/{id}/contentVersions/{id}/files` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceAppManagement/mobileApps/{id}/contentVersions/{id}/files/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/deviceAppManagement/mobileApps/{id}/contentVersions/{id}/files/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/deviceAppManagement/mobileApps/{id}/contentVersions/{id}/files/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceAppManagement/mobileApps/{id}/contentVersions/{id}/files/{id}/commit` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceAppManagement/mobileApps/{id}/contentVersions/{id}/files/{id}/renewUpload` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceAppManagement/mobileApps/{id}/contentVersions/{id}/scripts` | beta | Application, Delegated |  |  |  |
| POST | `/deviceAppManagement/mobileApps/{id}/contentVersions/{id}/scripts` | beta | Application, Delegated |  |  |  |
| GET | `/deviceAppManagement/mobileApps/{id}/contentVersions/{id}/scripts/{id}` | beta | Application, Delegated |  |  |  |
| PATCH | `/deviceAppManagement/mobileApps/{id}/contentVersions/{id}/scripts/{id}` | beta | Application, Delegated |  |  |  |
| DELETE | `/deviceAppManagement/mobileApps/{id}/contentVersions/{id}/scripts/{id}` | beta | Application, Delegated |  |  |  |
| GET | `/deviceAppManagement/mobileApps/{id}/deviceStatuses` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceAppManagement/mobileApps/{id}/deviceStatuses` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceAppManagement/mobileApps/{id}/deviceStatuses/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/deviceAppManagement/mobileApps/{id}/deviceStatuses/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/deviceAppManagement/mobileApps/{id}/deviceStatuses/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/deviceappmanagement/mobileapps/{id}/devicestatuses/{id}/app` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/deviceappmanagement/mobileapps/{id}/devicestatuses/{id}/app` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceAppManagement/mobileApps/{id}/deviceStatuses/{id}/app` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceAppManagement/mobileApps/{id}/deviceStatuses/{id}/app/assign` | beta | Application, Delegated |  |  |  |
| GET | `/deviceAppManagement/mobileApps/{id}/deviceStatuses/{id}/app/getRelatedAppStates` | beta |  |  |  |  |
| POST | `/deviceappmanagement/mobileapps/{id}/devicestatuses/{id}/app/revokealllicenses` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceappmanagement/mobileapps/{id}/devicestatuses/{id}/app/revokedevicelicense` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceappmanagement/mobileapps/{id}/devicestatuses/{id}/app/revokeuserlicense` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceAppManagement/mobileApps/{id}/deviceStatuses/{id}/app/updateRelationships` | beta | Application, Delegated |  |  |  |
| GET | `/deviceAppManagement/mobileApps/{id}/getRelatedAppStates` | beta |  |  |  |  |
| GET | `/deviceAppManagement/mobileApps/{id}/installSummary` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/deviceAppManagement/mobileApps/{id}/installSummary` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.iosVppApp/assignedLicenses` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementMobileAppAsIoVppAppAssignedLicense |
| POST | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.iosVppApp/assignedLicenses` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaDeviceAppManagementMobileAppAsIoVppAppAssignedLicense |
| GET | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.iosVppApp/assignedLicenses/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementMobileAppAsIoVppAppAssignedLicense |
| PATCH | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.iosVppApp/assignedLicenses/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaDeviceAppManagementMobileAppAsIoVppAppAssignedLicense |
| DELETE | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.iosVppApp/assignedLicenses/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaDeviceAppManagementMobileAppAsIoVppAppAssignedLicense |
| GET | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.macOsVppApp/assignedLicenses` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.macOsVppApp/assignedLicenses` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.macOsVppApp/assignedLicenses/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.macOsVppApp/assignedLicenses/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.macOsVppApp/assignedLicenses/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.managedMobileLobApp/contentVersions` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementMobileAppAsManagedMobileLobAppContentVersion, Get-MgBetaDeviceAppManagementMobileAppAsManagedMobileLobAppContentVersion |
| POST | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.managedMobileLobApp/contentVersions` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgDeviceAppManagementMobileAppAsManagedMobileLobAppContentVersion, New-MgBetaDeviceAppManagementMobileAppAsManagedMobileLobAppContentVersion |
| GET | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.managedMobileLobApp/contentVersions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementMobileAppAsManagedMobileLobAppContentVersion, Get-MgBetaDeviceAppManagementMobileAppAsManagedMobileLobAppContentVersion |
| PATCH | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.managedMobileLobApp/contentVersions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDeviceAppManagementMobileAppAsManagedMobileLobAppContentVersion, Update-MgBetaDeviceAppManagementMobileAppAsManagedMobileLobAppContentVersion |
| DELETE | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.managedMobileLobApp/contentVersions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgDeviceAppManagementMobileAppAsManagedMobileLobAppContentVersion, Remove-MgBetaDeviceAppManagementMobileAppAsManagedMobileLobAppContentVersion |
| GET | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.microsoftStoreForBusinessApp/containedApps` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementMobileAppAsMicrosoftStoreForBusinessAppContainedApp |
| POST | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.microsoftStoreForBusinessApp/containedApps` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaDeviceAppManagementMobileAppAsMicrosoftStoreForBusinessAppContainedApp |
| GET | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.microsoftStoreForBusinessApp/containedApps/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementMobileAppAsMicrosoftStoreForBusinessAppContainedApp |
| PATCH | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.microsoftStoreForBusinessApp/containedApps/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaDeviceAppManagementMobileAppAsMicrosoftStoreForBusinessAppContainedApp |
| DELETE | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.microsoftStoreForBusinessApp/containedApps/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaDeviceAppManagementMobileAppAsMicrosoftStoreForBusinessAppContainedApp |
| GET | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.mobileLobApp/contentVersions` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.mobileLobApp/contentVersions` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.mobileLobApp/contentVersions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.mobileLobApp/contentVersions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.mobileLobApp/contentVersions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.windowsUniversalAppX/committedContainedApps` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementMobileAppAsWindowsUniversalAppXCommittedContainedApp, Get-MgBetaDeviceAppManagementMobileAppAsWindowsUniversalAppXCommittedContainedApp |
| POST | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.windowsUniversalAppX/committedContainedApps` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgDeviceAppManagementMobileAppAsWindowsUniversalAppXCommittedContainedApp, New-MgBetaDeviceAppManagementMobileAppAsWindowsUniversalAppXCommittedContainedApp |
| GET | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.windowsUniversalAppX/committedContainedApps/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementMobileAppAsWindowsUniversalAppXCommittedContainedApp, Get-MgBetaDeviceAppManagementMobileAppAsWindowsUniversalAppXCommittedContainedApp |
| PATCH | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.windowsUniversalAppX/committedContainedApps/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDeviceAppManagementMobileAppAsWindowsUniversalAppXCommittedContainedApp, Update-MgBetaDeviceAppManagementMobileAppAsWindowsUniversalAppXCommittedContainedApp |
| DELETE | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.windowsUniversalAppX/committedContainedApps/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgDeviceAppManagementMobileAppAsWindowsUniversalAppXCommittedContainedApp, Remove-MgBetaDeviceAppManagementMobileAppAsWindowsUniversalAppXCommittedContainedApp |
| GET | `/deviceAppManagement/mobileApps/{id}/relationships` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceAppManagement/mobileApps/{id}/relationships` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceAppManagement/mobileApps/{id}/relationships/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/deviceAppManagement/mobileApps/{id}/relationships/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/deviceAppManagement/mobileApps/{id}/relationships/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceAppManagement/mobileApps/{id}/revokeAllLicenses` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceAppManagement/mobileApps/{id}/revokeDeviceLicense` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceAppManagement/mobileApps/{id}/revokeUserLicense` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceAppManagement/mobileApps/{id}/targetAssignments` | beta | Application, Delegated |  |  |  |
| POST | `/deviceAppManagement/mobileApps/{id}/targetAssignments` | beta | Application, Delegated |  |  |  |
| GET | `/deviceAppManagement/mobileApps/{id}/targetAssignments/{id}` | beta | Application, Delegated |  |  |  |
| PATCH | `/deviceAppManagement/mobileApps/{id}/targetAssignments/{id}` | beta | Application, Delegated |  |  |  |
| DELETE | `/deviceAppManagement/mobileApps/{id}/targetAssignments/{id}` | beta | Application, Delegated |  |  |  |
| POST | `/deviceAppManagement/mobileApps/{id}/updateRelationships` | beta | Application, Delegated |  |  |  |
| GET | `/deviceAppManagement/mobileApps/{id}/userStatuses` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceAppManagement/mobileApps/{id}/userStatuses` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceAppManagement/mobileApps/{id}/userStatuses/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/deviceAppManagement/mobileApps/{id}/userStatuses/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/deviceAppManagement/mobileApps/{id}/userStatuses/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/deviceappmanagement/mobileapps/{id}/userstatuses/{id}/app` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/deviceappmanagement/mobileapps/{id}/userstatuses/{id}/app` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceAppManagement/mobileApps/{id}/userStatuses/{id}/app` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceAppManagement/mobileApps/{id}/userStatuses/{id}/app/assign` | beta | Application, Delegated |  |  |  |
| GET | `/deviceAppManagement/mobileApps/{id}/userStatuses/{id}/app/getRelatedAppStates` | beta |  |  |  |  |
| POST | `/deviceappmanagement/mobileapps/{id}/userstatuses/{id}/app/revokealllicenses` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceappmanagement/mobileapps/{id}/userstatuses/{id}/app/revokedevicelicense` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceappmanagement/mobileapps/{id}/userstatuses/{id}/app/revokeuserlicense` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceAppManagement/mobileApps/{id}/userStatuses/{id}/app/updateRelationships` | beta | Application, Delegated |  |  |  |
| GET | `/deviceAppManagement/mobileApps/{id}/userStatuses/{id}/deviceStatuses` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceAppManagement/mobileApps/{id}/userStatuses/{id}/deviceStatuses` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceAppManagement/mobileApps/{id}/userStatuses/{id}/deviceStatuses/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/deviceAppManagement/mobileApps/{id}/userStatuses/{id}/deviceStatuses/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/deviceAppManagement/mobileApps/{id}/userStatuses/{id}/deviceStatuses/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceAppManagement/mobileApps/createCatalogApp` | beta | Application, Delegated |  |  |  |
| GET | `/deviceAppManagement/mobileApps/getMobileAppCount` | beta |  |  |  |  |
| GET | `/deviceAppManagement/mobileApps/getPublishingConstraints` | beta | Application, Delegated |  |  |  |
| GET | `/deviceAppManagement/mobileApps/getTopMobileApps` | beta |  |  |  |  |
| POST | `/deviceAppManagement/mobileApps/hasPayloadLinks` | beta | Application, Delegated |  |  | Invoke-MgBetaHasDeviceAppManagementMobileAppPayloadLink |
| POST | `/deviceAppManagement/mobileApps/validateXml` | beta | Application, Delegated | Application, Delegated |  | Test-MgBetaDeviceAppManagementMobileAppXml |
| GET | `/deviceappmanagement/symanteccodesigningcertificate` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementSymantecCodeSigningCertificate |
| PATCH | `/deviceAppManagement/symantecCodeSigningCertificate` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaDeviceAppManagementSymantecCodeSigningCertificate |
| POST | `/deviceAppManagement/syncMicrosoftStoreForBusinessApps` | v1.0, beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | Sync-MgDeviceAppManagementMicrosoftStoreForBusinessApp, Sync-MgBetaDeviceAppManagementMicrosoftStoreForBusinessApp |
| GET | `/deviceAppManagement/targetedManagedAppConfigurations` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementTargetedManagedAppConfiguration, Get-MgBetaDeviceAppManagementTargetedManagedAppConfiguration |
| POST | `/deviceAppManagement/targetedManagedAppConfigurations` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgDeviceAppManagementTargetedManagedAppConfiguration, New-MgBetaDeviceAppManagementTargetedManagedAppConfiguration |
| GET | `/deviceAppManagement/targetedManagedAppConfigurations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementTargetedManagedAppConfiguration, Get-MgBetaDeviceAppManagementTargetedManagedAppConfiguration |
| PATCH | `/deviceAppManagement/targetedManagedAppConfigurations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDeviceAppManagementTargetedManagedAppConfiguration, Update-MgBetaDeviceAppManagementTargetedManagedAppConfiguration |
| DELETE | `/deviceAppManagement/targetedManagedAppConfigurations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgDeviceAppManagementTargetedManagedAppConfiguration, Remove-MgBetaDeviceAppManagementTargetedManagedAppConfiguration |
| GET | `/deviceAppManagement/targetedManagedAppConfigurations/{id}/apps` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementTargetedManagedAppConfigurationApp, Get-MgBetaDeviceAppManagementTargetedManagedAppConfigurationApp |
| POST | `/deviceAppManagement/targetedManagedAppConfigurations/{id}/apps` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgDeviceAppManagementTargetedManagedAppConfigurationApp, New-MgBetaDeviceAppManagementTargetedManagedAppConfigurationApp |
| GET | `/deviceAppManagement/targetedManagedAppConfigurations/{id}/apps/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementTargetedManagedAppConfigurationApp, Get-MgBetaDeviceAppManagementTargetedManagedAppConfigurationApp |
| PATCH | `/deviceAppManagement/targetedManagedAppConfigurations/{id}/apps/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDeviceAppManagementTargetedManagedAppConfigurationApp, Update-MgBetaDeviceAppManagementTargetedManagedAppConfigurationApp |
| DELETE | `/deviceAppManagement/targetedManagedAppConfigurations/{id}/apps/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgDeviceAppManagementTargetedManagedAppConfigurationApp, Remove-MgBetaDeviceAppManagementTargetedManagedAppConfigurationApp |
| POST | `/deviceAppManagement/targetedManagedAppConfigurations/{id}/assign` | v1.0, beta | Application, Delegated | Application, Delegated |  | Set-MgDeviceAppManagementTargetedManagedAppConfiguration, Set-MgBetaDeviceAppManagementTargetedManagedAppConfiguration |
| GET | `/deviceAppManagement/targetedManagedAppConfigurations/{id}/assignments` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementTargetedManagedAppConfigurationAssignment, Get-MgBetaDeviceAppManagementTargetedManagedAppConfigurationAssignment |
| GET | `/deviceAppManagement/targetedManagedAppConfigurations/{id}/assignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementTargetedManagedAppConfigurationAssignment, Get-MgBetaDeviceAppManagementTargetedManagedAppConfigurationAssignment |
| PATCH | `/deviceAppManagement/targetedManagedAppConfigurations/{id}/assignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDeviceAppManagementTargetedManagedAppConfigurationAssignment, Update-MgBetaDeviceAppManagementTargetedManagedAppConfigurationAssignment |
| DELETE | `/deviceAppManagement/targetedManagedAppConfigurations/{id}/assignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgDeviceAppManagementTargetedManagedAppConfigurationAssignment, Remove-MgBetaDeviceAppManagementTargetedManagedAppConfigurationAssignment |
| GET | `/deviceAppManagement/targetedManagedAppConfigurations/{id}/deploymentSummary` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementTargetedManagedAppConfigurationDeploymentSummary, Get-MgBetaDeviceAppManagementTargetedManagedAppConfigurationDeploymentSummary |
| PATCH | `/deviceAppManagement/targetedManagedAppConfigurations/{id}/deploymentSummary` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDeviceAppManagementTargetedManagedAppConfigurationDeploymentSummary, Update-MgBetaDeviceAppManagementTargetedManagedAppConfigurationDeploymentSummary |
| GET | `/deviceappmanagement/targetedmanagedappconfigurations/{id}/settings` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceAppManagementTargetedManagedAppConfigurationSetting |
| POST | `/deviceAppManagement/targetedManagedAppConfigurations/{id}/settings` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | New-MgBetaDeviceAppManagementTargetedManagedAppConfigurationSetting |
| GET | `/deviceAppManagement/targetedManagedAppConfigurations/{id}/settings/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceAppManagementTargetedManagedAppConfigurationSetting |
| PATCH | `/deviceAppManagement/targetedManagedAppConfigurations/{id}/settings/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | Update-MgBetaDeviceAppManagementTargetedManagedAppConfigurationSetting |
| DELETE | `/deviceAppManagement/targetedManagedAppConfigurations/{id}/settings/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | Remove-MgBetaDeviceAppManagementTargetedManagedAppConfigurationSetting |
| GET | `/deviceappmanagement/targetedmanagedappconfigurations/{id}/settings/{id}/settingdefinitions` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceAppManagementTargetedManagedAppConfigurationSettingDefinition |
| POST | `/deviceAppManagement/targetedManagedAppConfigurations/{id}/settings/{id}/settingDefinitions` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/deviceAppManagement/targetedManagedAppConfigurations/{id}/settings/{id}/settingDefinitions/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceAppManagementTargetedManagedAppConfigurationSettingDefinition |
| PATCH | `/deviceAppManagement/targetedManagedAppConfigurations/{id}/settings/{id}/settingDefinitions/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| DELETE | `/deviceAppManagement/targetedManagedAppConfigurations/{id}/settings/{id}/settingDefinitions/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| POST | `/deviceAppManagement/targetedManagedAppConfigurations/{id}/targetApps` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgTargetDeviceAppManagementTargetedManagedAppConfigurationApp, Invoke-MgBetaTargetDeviceAppManagementTargetedManagedAppConfigurationApp |
| POST | `/deviceAppManagement/targetedManagedAppConfigurations/hasPayloadLinks` | beta | Application, Delegated |  |  | Invoke-MgBetaHasDeviceAppManagementTargetedManagedAppConfigurationPayloadLink |
| GET | `/deviceAppManagement/vppTokens` | v1.0, beta | Application, Delegated |  | DeviceManagementServiceConfig.Read.All (Application) | Get-MgDeviceAppManagementVppToken, Get-MgBetaDeviceAppManagementVppToken |
| POST | `/deviceAppManagement/vppTokens` | v1.0, beta | Application, Delegated |  | DeviceManagementServiceConfig.ReadWrite.All (Application) | New-MgDeviceAppManagementVppToken, New-MgBetaDeviceAppManagementVppToken |
| GET | `/deviceAppManagement/vppTokens/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementServiceConfig.Read.All (Application) | Get-MgDeviceAppManagementVppToken, Get-MgBetaDeviceAppManagementVppToken |
| PATCH | `/deviceAppManagement/vppTokens/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementServiceConfig.ReadWrite.All (Application) | Update-MgDeviceAppManagementVppToken, Update-MgBetaDeviceAppManagementVppToken |
| DELETE | `/deviceAppManagement/vppTokens/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementServiceConfig.ReadWrite.All (Application) | Remove-MgDeviceAppManagementVppToken, Remove-MgBetaDeviceAppManagementVppToken |
| POST | `/deviceAppManagement/vppTokens/{id}/revokeLicenses` | beta | Application, Delegated |  | DeviceManagementServiceConfig.ReadWrite.All (Application) | Revoke-MgBetaDeviceAppManagementVppTokenLicense |
| POST | `/deviceAppManagement/vppTokens/{id}/syncLicenses` | v1.0, beta | Application, Delegated |  | DeviceManagementServiceConfig.ReadWrite.All (Application) | Sync-MgDeviceAppManagementVppTokenLicense, Sync-MgBetaDeviceAppManagementVppTokenLicense |
| POST | `/deviceAppManagement/vppTokens/syncLicenseCounts` | beta | Application, Delegated |  | DeviceManagementServiceConfig.ReadWrite.All (Application) | Sync-MgBetaDeviceAppManagementVppTokenLicenseCount |
| GET | `/deviceAppManagement/wdacSupplementalPolicies` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementWdacSupplementalPolicy |
| POST | `/deviceAppManagement/wdacSupplementalPolicies` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgBetaDeviceAppManagementWdacSupplementalPolicy |
| GET | `/deviceAppManagement/wdacSupplementalPolicies/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementWdacSupplementalPolicy |
| PATCH | `/deviceAppManagement/wdacSupplementalPolicies/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgBetaDeviceAppManagementWdacSupplementalPolicy |
| DELETE | `/deviceAppManagement/wdacSupplementalPolicies/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaDeviceAppManagementWdacSupplementalPolicy |
| POST | `/deviceAppManagement/wdacSupplementalPolicies/{id}/assign` | v1.0, beta | Application, Delegated | Application, Delegated |  | Set-MgBetaDeviceAppManagementWdacSupplementalPolicy |
| GET | `/deviceAppManagement/wdacSupplementalPolicies/{id}/assignments` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementWdacSupplementalPolicyAssignment |
| POST | `/deviceAppManagement/wdacSupplementalPolicies/{id}/assignments` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgBetaDeviceAppManagementWdacSupplementalPolicyAssignment |
| GET | `/deviceAppManagement/wdacSupplementalPolicies/{id}/assignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementWdacSupplementalPolicyAssignment |
| PATCH | `/deviceAppManagement/wdacSupplementalPolicies/{id}/assignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgBetaDeviceAppManagementWdacSupplementalPolicyAssignment |
| DELETE | `/deviceAppManagement/wdacSupplementalPolicies/{id}/assignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaDeviceAppManagementWdacSupplementalPolicyAssignment |

158 more APIs are listed in https://graphpermissions.merill.net/data/graph-permissions.json

## Data it exposes

- [agentUser](https://learn.microsoft.com/graph/api/resources/agentuser?view=graph-rest-1.0)
- [intune-apps-androidappcredentialproviderrolestate](https://learn.microsoft.com/graph/api/resources/intune-apps-androidappcredentialproviderrolestate?view=graph-rest-1.0)
- [androidForWorkApp](https://learn.microsoft.com/graph/api/resources/intune-apps-androidforworkapp?view=graph-rest-1.0)
- [androidForWorkMobileAppConfiguration](https://learn.microsoft.com/graph/api/resources/intune-apps-androidforworkmobileappconfiguration?view=graph-rest-1.0)
- [androidLobApp](https://learn.microsoft.com/graph/api/resources/intune-apps-androidlobapp?view=graph-rest-1.0)
- [androidManagedStoreApp](https://learn.microsoft.com/graph/api/resources/intune-apps-androidmanagedstoreapp?view=graph-rest-1.0)
- [androidManagedStoreAppConfiguration](https://learn.microsoft.com/graph/api/resources/intune-apps-androidmanagedstoreappconfiguration?view=graph-rest-1.0)
- [androidManagedStoreAppTrack](https://learn.microsoft.com/graph/api/resources/intune-apps-androidmanagedstoreapptrack?view=graph-rest-1.0)
- [androidManagedStoreWebApp](https://learn.microsoft.com/graph/api/resources/intune-apps-androidmanagedstorewebapp?view=graph-rest-1.0)
- [androidMinimumOperatingSystem](https://learn.microsoft.com/graph/api/resources/intune-apps-androidminimumoperatingsystem?view=graph-rest-1.0)
- [androidPermissionAction](https://learn.microsoft.com/graph/api/resources/intune-apps-androidpermissionaction?view=graph-rest-1.0)
- [intune-apps-androidprofileapplicability](https://learn.microsoft.com/graph/api/resources/intune-apps-androidprofileapplicability?view=graph-rest-1.0)
- [androidStoreApp](https://learn.microsoft.com/graph/api/resources/intune-apps-androidstoreapp?view=graph-rest-1.0)
- [intune-apps-androidtargetedplatforms](https://learn.microsoft.com/graph/api/resources/intune-apps-androidtargetedplatforms?view=graph-rest-1.0)
- [appConfigurationSettingItem](https://learn.microsoft.com/graph/api/resources/intune-apps-appconfigurationsettingitem?view=graph-rest-1.0)
- [intune-apps-appledevicedeliveryprotocol](https://learn.microsoft.com/graph/api/resources/intune-apps-appledevicedeliveryprotocol?view=graph-rest-1.0)
- [intune-apps-certificatestatus](https://learn.microsoft.com/graph/api/resources/intune-apps-certificatestatus?view=graph-rest-1.0)
- [deviceAndAppManagementDeploymentAssignment](https://learn.microsoft.com/graph/api/resources/intune-apps-deviceandappmanagementdeploymentassignment?view=graph-rest-1.0)
- [deviceAndAppManagementPayloadAssignment](https://learn.microsoft.com/graph/api/resources/intune-apps-deviceandappmanagementpayloadassignment?view=graph-rest-1.0)
- [enterpriseCodeSigningCertificate](https://learn.microsoft.com/graph/api/resources/intune-apps-enterprisecodesigningcertificate?view=graph-rest-1.0)
- [excludedApps](https://learn.microsoft.com/graph/api/resources/intune-apps-excludedapps?view=graph-rest-1.0)
- [fileEncryptionInfo](https://learn.microsoft.com/graph/api/resources/intune-apps-fileencryptioninfo?view=graph-rest-1.0)
- [iosDeviceType](https://learn.microsoft.com/graph/api/resources/intune-apps-iosdevicetype?view=graph-rest-1.0)
- [iosiPadOSWebClip](https://learn.microsoft.com/graph/api/resources/intune-apps-iosipadoswebclip?view=graph-rest-1.0)
- [iosLobApp](https://learn.microsoft.com/graph/api/resources/intune-apps-ioslobapp?view=graph-rest-1.0)
- [iosLobAppProvisioningConfigurationAssignment](https://learn.microsoft.com/graph/api/resources/intune-apps-ioslobappprovisioningconfigurationassignment?view=graph-rest-1.0)
- [iosMinimumOperatingSystem](https://learn.microsoft.com/graph/api/resources/intune-apps-iosminimumoperatingsystem?view=graph-rest-1.0)
- [iosMobileAppConfiguration](https://learn.microsoft.com/graph/api/resources/intune-apps-iosmobileappconfiguration?view=graph-rest-1.0)
- [iosStoreApp](https://learn.microsoft.com/graph/api/resources/intune-apps-iosstoreapp?view=graph-rest-1.0)
- [iosVppApp](https://learn.microsoft.com/graph/api/resources/intune-apps-iosvppapp?view=graph-rest-1.0)
- [iosVppAppAssignedDeviceLicense](https://learn.microsoft.com/graph/api/resources/intune-apps-iosvppappassigneddevicelicense?view=graph-rest-1.0)
- [iosVppAppAssignedLicense](https://learn.microsoft.com/graph/api/resources/intune-apps-iosvppappassignedlicense?view=graph-rest-1.0)
- [iosVppAppAssignedUserLicense](https://learn.microsoft.com/graph/api/resources/intune-apps-iosvppappassigneduserlicense?view=graph-rest-1.0)
- [iosVppAppRevokeLicensesActionResult](https://learn.microsoft.com/graph/api/resources/intune-apps-iosvppapprevokelicensesactionresult?view=graph-rest-1.0)
- [macOSAppScript](https://learn.microsoft.com/graph/api/resources/intune-apps-macosappscript?view=graph-rest-1.0)
- [macOSDmgApp](https://learn.microsoft.com/graph/api/resources/intune-apps-macosdmgapp?view=graph-rest-1.0)
- [macOSIncludedApp](https://learn.microsoft.com/graph/api/resources/intune-apps-macosincludedapp?view=graph-rest-1.0)
- [macOSLobApp](https://learn.microsoft.com/graph/api/resources/intune-apps-macoslobapp?view=graph-rest-1.0)
- [macOSLobChildApp](https://learn.microsoft.com/graph/api/resources/intune-apps-macoslobchildapp?view=graph-rest-1.0)
- [macOSMdatpApp](https://learn.microsoft.com/graph/api/resources/intune-apps-macosmdatpapp?view=graph-rest-1.0)
- [macOSMicrosoftDefenderApp](https://learn.microsoft.com/graph/api/resources/intune-apps-macosmicrosoftdefenderapp?view=graph-rest-1.0)
- [macOSMicrosoftEdgeApp](https://learn.microsoft.com/graph/api/resources/intune-apps-macosmicrosoftedgeapp?view=graph-rest-1.0)
- [macOSMinimumOperatingSystem](https://learn.microsoft.com/graph/api/resources/intune-apps-macosminimumoperatingsystem?view=graph-rest-1.0)
- [macOSOfficeSuiteApp](https://learn.microsoft.com/graph/api/resources/intune-apps-macosofficesuiteapp?view=graph-rest-1.0)
- [macOSPkgApp](https://learn.microsoft.com/graph/api/resources/intune-apps-macospkgapp?view=graph-rest-1.0)
- [macOsVppApp](https://learn.microsoft.com/graph/api/resources/intune-apps-macosvppapp?view=graph-rest-1.0)
- [macOsVppAppAssignedLicense](https://learn.microsoft.com/graph/api/resources/intune-apps-macosvppappassignedlicense?view=graph-rest-1.0)
- [macOsVppAppRevokeLicensesActionResult](https://learn.microsoft.com/graph/api/resources/intune-apps-macosvppapprevokelicensesactionresult?view=graph-rest-1.0)
- [macOSWebClip](https://learn.microsoft.com/graph/api/resources/intune-apps-macoswebclip?view=graph-rest-1.0)
- [managedAndroidLobApp](https://learn.microsoft.com/graph/api/resources/intune-apps-managedandroidlobapp?view=graph-rest-1.0)
- [managedAndroidStoreApp](https://learn.microsoft.com/graph/api/resources/intune-apps-managedandroidstoreapp?view=graph-rest-1.0)
- [managedApp](https://learn.microsoft.com/graph/api/resources/intune-apps-managedapp?view=graph-rest-1.0)
- [intune-apps-managedappavailability](https://learn.microsoft.com/graph/api/resources/intune-apps-managedappavailability?view=graph-rest-1.0)
- [managedDeviceMobileAppConfiguration](https://learn.microsoft.com/graph/api/resources/intune-apps-manageddevicemobileappconfiguration?view=graph-rest-1.0)
- [managedDeviceMobileAppConfigurationAssignment](https://learn.microsoft.com/graph/api/resources/intune-apps-manageddevicemobileappconfigurationassignment?view=graph-rest-1.0)
- [managedDeviceMobileAppConfigurationDeviceStatus](https://learn.microsoft.com/graph/api/resources/intune-apps-manageddevicemobileappconfigurationdevicestatus?view=graph-rest-1.0)
- [managedDeviceMobileAppConfigurationDeviceSummary](https://learn.microsoft.com/graph/api/resources/intune-apps-manageddevicemobileappconfigurationdevicesummary?view=graph-rest-1.0)
- [managedDeviceMobileAppConfigurationUserStatus](https://learn.microsoft.com/graph/api/resources/intune-apps-manageddevicemobileappconfigurationuserstatus?view=graph-rest-1.0)
- [managedDeviceMobileAppConfigurationUserSummary](https://learn.microsoft.com/graph/api/resources/intune-apps-manageddevicemobileappconfigurationusersummary?view=graph-rest-1.0)
- [managedIOSLobApp](https://learn.microsoft.com/graph/api/resources/intune-apps-managedioslobapp?view=graph-rest-1.0)
- [managedIOSStoreApp](https://learn.microsoft.com/graph/api/resources/intune-apps-managediosstoreapp?view=graph-rest-1.0)
- [managedMobileLobApp](https://learn.microsoft.com/graph/api/resources/intune-apps-managedmobilelobapp?view=graph-rest-1.0)
- [intune-apps-microsoftedgechannel](https://learn.microsoft.com/graph/api/resources/intune-apps-microsoftedgechannel?view=graph-rest-1.0)
- [microsoftStoreForBusinessApp](https://learn.microsoft.com/graph/api/resources/intune-apps-microsoftstoreforbusinessapp?view=graph-rest-1.0)
- [microsoftStoreForBusinessContainedApp](https://learn.microsoft.com/graph/api/resources/intune-apps-microsoftstoreforbusinesscontainedapp?view=graph-rest-1.0)
- [intune-apps-microsoftstoreforbusinesslicensetype](https://learn.microsoft.com/graph/api/resources/intune-apps-microsoftstoreforbusinesslicensetype?view=graph-rest-1.0)
- [mobileApp](https://learn.microsoft.com/graph/api/resources/intune-apps-mobileapp?view=graph-rest-1.0)
- [mobileAppAssignment](https://learn.microsoft.com/graph/api/resources/intune-apps-mobileappassignment?view=graph-rest-1.0)
- [mobileAppAssignmentSettings](https://learn.microsoft.com/graph/api/resources/intune-apps-mobileappassignmentsettings?view=graph-rest-1.0)
- [mobileAppCategory](https://learn.microsoft.com/graph/api/resources/intune-apps-mobileappcategory?view=graph-rest-1.0)
- [mobileAppContent](https://learn.microsoft.com/graph/api/resources/intune-apps-mobileappcontent?view=graph-rest-1.0)
- [mobileAppContentFile](https://learn.microsoft.com/graph/api/resources/intune-apps-mobileappcontentfile?view=graph-rest-1.0)
- [intune-apps-mobileappcontentfileuploadstate](https://learn.microsoft.com/graph/api/resources/intune-apps-mobileappcontentfileuploadstate?view=graph-rest-1.0)
- [mobileAppContentScript](https://learn.microsoft.com/graph/api/resources/intune-apps-mobileappcontentscript?view=graph-rest-1.0)
- [intune-apps-mobileappcontentscriptstate](https://learn.microsoft.com/graph/api/resources/intune-apps-mobileappcontentscriptstate?view=graph-rest-1.0)
- [mobileAppDependency](https://learn.microsoft.com/graph/api/resources/intune-apps-mobileappdependency?view=graph-rest-1.0)
- [intune-apps-mobileappdependencytype](https://learn.microsoft.com/graph/api/resources/intune-apps-mobileappdependencytype?view=graph-rest-1.0)
- [mobileAppInstallStatus](https://learn.microsoft.com/graph/api/resources/intune-apps-mobileappinstallstatus?view=graph-rest-1.0)
- [mobileAppInstallSummary](https://learn.microsoft.com/graph/api/resources/intune-apps-mobileappinstallsummary?view=graph-rest-1.0)
- [mobileAppProvisioningConfigGroupAssignment](https://learn.microsoft.com/graph/api/resources/intune-apps-mobileappprovisioningconfiggroupassignment?view=graph-rest-1.0)
- [mobileAppPublishingConstraints](https://learn.microsoft.com/graph/api/resources/intune-apps-mobileapppublishingconstraints?view=graph-rest-1.0)
- [intune-apps-mobileapppublishingstate](https://learn.microsoft.com/graph/api/resources/intune-apps-mobileapppublishingstate?view=graph-rest-1.0)
- [mobileAppRelationship](https://learn.microsoft.com/graph/api/resources/intune-apps-mobileapprelationship?view=graph-rest-1.0)
- [mobileAppRelationshipState](https://learn.microsoft.com/graph/api/resources/intune-apps-mobileapprelationshipstate?view=graph-rest-1.0)
- [intune-apps-mobileapprelationshiptype](https://learn.microsoft.com/graph/api/resources/intune-apps-mobileapprelationshiptype?view=graph-rest-1.0)
- [mobileAppScriptReference](https://learn.microsoft.com/graph/api/resources/intune-apps-mobileappscriptreference?view=graph-rest-1.0)
- [mobileAppSupersedence](https://learn.microsoft.com/graph/api/resources/intune-apps-mobileappsupersedence?view=graph-rest-1.0)
- [intune-apps-mobileappsupersedencetype](https://learn.microsoft.com/graph/api/resources/intune-apps-mobileappsupersedencetype?view=graph-rest-1.0)
- [mobileContainedApp](https://learn.microsoft.com/graph/api/resources/intune-apps-mobilecontainedapp?view=graph-rest-1.0)
- [mobileLobApp](https://learn.microsoft.com/graph/api/resources/intune-apps-mobilelobapp?view=graph-rest-1.0)
- [intune-apps-officeproductid](https://learn.microsoft.com/graph/api/resources/intune-apps-officeproductid?view=graph-rest-1.0)
- [officeSuiteApp](https://learn.microsoft.com/graph/api/resources/intune-apps-officesuiteapp?view=graph-rest-1.0)
- [intune-apps-officesuitedefaultfileformattype](https://learn.microsoft.com/graph/api/resources/intune-apps-officesuitedefaultfileformattype?view=graph-rest-1.0)
- [intune-apps-officesuiteinstallprogressdisplaylevel](https://learn.microsoft.com/graph/api/resources/intune-apps-officesuiteinstallprogressdisplaylevel?view=graph-rest-1.0)
- [intune-apps-officeupdatechannel](https://learn.microsoft.com/graph/api/resources/intune-apps-officeupdatechannel?view=graph-rest-1.0)
- [intune-apps-resultantappstatedetail](https://learn.microsoft.com/graph/api/resources/intune-apps-resultantappstatedetail?view=graph-rest-1.0)
- [symantecCodeSigningCertificate](https://learn.microsoft.com/graph/api/resources/intune-apps-symanteccodesigningcertificate?view=graph-rest-1.0)
- [userAppInstallStatus](https://learn.microsoft.com/graph/api/resources/intune-apps-userappinstallstatus?view=graph-rest-1.0)
- [vppLicensingType](https://learn.microsoft.com/graph/api/resources/intune-apps-vpplicensingtype?view=graph-rest-1.0)
- [webApp](https://learn.microsoft.com/graph/api/resources/intune-apps-webapp?view=graph-rest-1.0)
- [win32LobApp](https://learn.microsoft.com/graph/api/resources/intune-apps-win32lobapp?view=graph-rest-1.0)
- [win32LobAppDetection](https://learn.microsoft.com/graph/api/resources/intune-apps-win32lobappdetection?view=graph-rest-1.0)
- [win32LobAppInstallExperience](https://learn.microsoft.com/graph/api/resources/intune-apps-win32lobappinstallexperience?view=graph-rest-1.0)
- [win32LobAppInstallPowerShellScript](https://learn.microsoft.com/graph/api/resources/intune-apps-win32lobappinstallpowershellscript?view=graph-rest-1.0)
- [win32LobAppMsiInformation](https://learn.microsoft.com/graph/api/resources/intune-apps-win32lobappmsiinformation?view=graph-rest-1.0)
- [win32LobAppRequirement](https://learn.microsoft.com/graph/api/resources/intune-apps-win32lobapprequirement?view=graph-rest-1.0)
- [win32LobAppReturnCode](https://learn.microsoft.com/graph/api/resources/intune-apps-win32lobappreturncode?view=graph-rest-1.0)
- [win32LobAppRule](https://learn.microsoft.com/graph/api/resources/intune-apps-win32lobapprule?view=graph-rest-1.0)
- [win32LobAppScript](https://learn.microsoft.com/graph/api/resources/intune-apps-win32lobappscript?view=graph-rest-1.0)
- [win32LobAppUninstallPowerShellScript](https://learn.microsoft.com/graph/api/resources/intune-apps-win32lobappuninstallpowershellscript?view=graph-rest-1.0)
- [windowsAppX](https://learn.microsoft.com/graph/api/resources/intune-apps-windowsappx?view=graph-rest-1.0)
- [intune-apps-windowsarchitecture](https://learn.microsoft.com/graph/api/resources/intune-apps-windowsarchitecture?view=graph-rest-1.0)
- [windowsAutoUpdateCatalogApp](https://learn.microsoft.com/graph/api/resources/intune-apps-windowsautoupdatecatalogapp?view=graph-rest-1.0)
- [intune-apps-windowsdevicetype](https://learn.microsoft.com/graph/api/resources/intune-apps-windowsdevicetype?view=graph-rest-1.0)
- [windowsMicrosoftEdgeApp](https://learn.microsoft.com/graph/api/resources/intune-apps-windowsmicrosoftedgeapp?view=graph-rest-1.0)
- [windowsMinimumOperatingSystem](https://learn.microsoft.com/graph/api/resources/intune-apps-windowsminimumoperatingsystem?view=graph-rest-1.0)
- [windowsMobileMSI](https://learn.microsoft.com/graph/api/resources/intune-apps-windowsmobilemsi?view=graph-rest-1.0)
- [windowsPackageInformation](https://learn.microsoft.com/graph/api/resources/intune-apps-windowspackageinformation?view=graph-rest-1.0)
- [windowsPhone81AppX](https://learn.microsoft.com/graph/api/resources/intune-apps-windowsphone81appx?view=graph-rest-1.0)
- [windowsPhone81AppXBundle](https://learn.microsoft.com/graph/api/resources/intune-apps-windowsphone81appxbundle?view=graph-rest-1.0)
- [windowsPhone81StoreApp](https://learn.microsoft.com/graph/api/resources/intune-apps-windowsphone81storeapp?view=graph-rest-1.0)
- [windowsPhoneXAP](https://learn.microsoft.com/graph/api/resources/intune-apps-windowsphonexap?view=graph-rest-1.0)
- [windowsStoreApp](https://learn.microsoft.com/graph/api/resources/intune-apps-windowsstoreapp?view=graph-rest-1.0)
- [windowsUniversalAppX](https://learn.microsoft.com/graph/api/resources/intune-apps-windowsuniversalappx?view=graph-rest-1.0)
- [windowsUniversalAppXContainedApp](https://learn.microsoft.com/graph/api/resources/intune-apps-windowsuniversalappxcontainedapp?view=graph-rest-1.0)
- [windowsWebApp](https://learn.microsoft.com/graph/api/resources/intune-apps-windowswebapp?view=graph-rest-1.0)
- [winGetApp](https://learn.microsoft.com/graph/api/resources/intune-apps-wingetapp?view=graph-rest-1.0)
- [winGetAppInstallExperience](https://learn.microsoft.com/graph/api/resources/intune-apps-wingetappinstallexperience?view=graph-rest-1.0)
- [auditActor](https://learn.microsoft.com/graph/api/resources/intune-auditing-auditactor?view=graph-rest-1.0)
- [auditEvent](https://learn.microsoft.com/graph/api/resources/intune-auditing-auditevent?view=graph-rest-1.0)
- [auditResource](https://learn.microsoft.com/graph/api/resources/intune-auditing-auditresource?view=graph-rest-1.0)
- [deviceAppManagement](https://learn.microsoft.com/graph/api/resources/intune-books-deviceappmanagement?view=graph-rest-1.0)
- [deviceInstallState](https://learn.microsoft.com/graph/api/resources/intune-books-deviceinstallstate?view=graph-rest-1.0)
- [eBookInstallSummary](https://learn.microsoft.com/graph/api/resources/intune-books-ebookinstallsummary?view=graph-rest-1.0)
- [intune-books-installstate](https://learn.microsoft.com/graph/api/resources/intune-books-installstate?view=graph-rest-1.0)
- [iosVppEBook](https://learn.microsoft.com/graph/api/resources/intune-books-iosvppebook?view=graph-rest-1.0)
- [iosVppEBookAssignment](https://learn.microsoft.com/graph/api/resources/intune-books-iosvppebookassignment?view=graph-rest-1.0)
- [managedEBook](https://learn.microsoft.com/graph/api/resources/intune-books-managedebook?view=graph-rest-1.0)
- [managedEBookAssignment](https://learn.microsoft.com/graph/api/resources/intune-books-managedebookassignment?view=graph-rest-1.0)
- [managedEBookCategory](https://learn.microsoft.com/graph/api/resources/intune-books-managedebookcategory?view=graph-rest-1.0)
- [userInstallStateSummary](https://learn.microsoft.com/graph/api/resources/intune-books-userinstallstatesummary?view=graph-rest-1.0)
- [windowsManagementApp](https://learn.microsoft.com/graph/api/resources/intune-devices-windowsmanagementapp?view=graph-rest-1.0)
- [windowsManagementAppHealthState](https://learn.microsoft.com/graph/api/resources/intune-devices-windowsmanagementapphealthstate?view=graph-rest-1.0)
- [androidManagedAppProtection](https://learn.microsoft.com/graph/api/resources/intune-mam-androidmanagedappprotection?view=graph-rest-1.0)
- [androidManagedAppRegistration](https://learn.microsoft.com/graph/api/resources/intune-mam-androidmanagedappregistration?view=graph-rest-1.0)
- [intune-mam-androidmanagedappsafetynetappsverificationtype](https://learn.microsoft.com/graph/api/resources/intune-mam-androidmanagedappsafetynetappsverificationtype?view=graph-rest-1.0)
- [intune-mam-androidmanagedappsafetynetdeviceattestationtype](https://learn.microsoft.com/graph/api/resources/intune-mam-androidmanagedappsafetynetdeviceattestationtype?view=graph-rest-1.0)
- [intune-mam-androidmanagedappsafetynetevaluationtype](https://learn.microsoft.com/graph/api/resources/intune-mam-androidmanagedappsafetynetevaluationtype?view=graph-rest-1.0)
- [intune-mam-appmanagementlevel](https://learn.microsoft.com/graph/api/resources/intune-mam-appmanagementlevel?view=graph-rest-1.0)
- [defaultManagedAppProtection](https://learn.microsoft.com/graph/api/resources/intune-mam-defaultmanagedappprotection?view=graph-rest-1.0)
- [deviceManagementConfigurationChoiceSettingCollectionDefinition](https://learn.microsoft.com/graph/api/resources/intune-mam-devicemanagementconfigurationchoicesettingcollectiondefinition?view=graph-rest-1.0)
- [deviceManagementConfigurationSetting](https://learn.microsoft.com/graph/api/resources/intune-mam-devicemanagementconfigurationsetting?view=graph-rest-1.0)
- [deviceManagementConfigurationSettingGroupCollectionDefinition](https://learn.microsoft.com/graph/api/resources/intune-mam-devicemanagementconfigurationsettinggroupcollectiondefinition?view=graph-rest-1.0)
- [deviceManagementConfigurationSimpleSettingCollectionDefinition](https://learn.microsoft.com/graph/api/resources/intune-mam-devicemanagementconfigurationsimplesettingcollectiondefinition?view=graph-rest-1.0)
- [deviceManagementReports](https://learn.microsoft.com/graph/api/resources/intune-mam-devicemanagementreports?view=graph-rest-1.0)
- [intune-mam-genmojiiosmanagedappconfigurationstate](https://learn.microsoft.com/graph/api/resources/intune-mam-genmojiiosmanagedappconfigurationstate?view=graph-rest-1.0)
- [iosManagedAppProtection](https://learn.microsoft.com/graph/api/resources/intune-mam-iosmanagedappprotection?view=graph-rest-1.0)
- [iosManagedAppRegistration](https://learn.microsoft.com/graph/api/resources/intune-mam-iosmanagedappregistration?view=graph-rest-1.0)
- [keyValuePair](https://learn.microsoft.com/graph/api/resources/intune-mam-keyvaluepair?view=graph-rest-1.0)
- [intune-mam-managedappclipboardsharinglevel](https://learn.microsoft.com/graph/api/resources/intune-mam-managedappclipboardsharinglevel?view=graph-rest-1.0)
- [managedAppConfiguration](https://learn.microsoft.com/graph/api/resources/intune-mam-managedappconfiguration?view=graph-rest-1.0)
- [intune-mam-managedappdataencryptiontype](https://learn.microsoft.com/graph/api/resources/intune-mam-managedappdataencryptiontype?view=graph-rest-1.0)
- [intune-mam-managedappdataingestionlocation](https://learn.microsoft.com/graph/api/resources/intune-mam-managedappdataingestionlocation?view=graph-rest-1.0)
- [intune-mam-managedappdatastoragelocation](https://learn.microsoft.com/graph/api/resources/intune-mam-managedappdatastoragelocation?view=graph-rest-1.0)
- [intune-mam-managedappdatatransferlevel](https://learn.microsoft.com/graph/api/resources/intune-mam-managedappdatatransferlevel?view=graph-rest-1.0)
- [intune-mam-managedappdevicethreatlevel](https://learn.microsoft.com/graph/api/resources/intune-mam-managedappdevicethreatlevel?view=graph-rest-1.0)
- [managedAppDiagnosticStatus](https://learn.microsoft.com/graph/api/resources/intune-mam-managedappdiagnosticstatus?view=graph-rest-1.0)
- [intune-mam-managedappflaggedreason](https://learn.microsoft.com/graph/api/resources/intune-mam-managedappflaggedreason?view=graph-rest-1.0)
- [managedAppLogCollectionRequest](https://learn.microsoft.com/graph/api/resources/intune-mam-managedapplogcollectionrequest?view=graph-rest-1.0)
- [managedAppLogUpload](https://learn.microsoft.com/graph/api/resources/intune-mam-managedapplogupload?view=graph-rest-1.0)
- [intune-mam-managedapploguploadconsent](https://learn.microsoft.com/graph/api/resources/intune-mam-managedapploguploadconsent?view=graph-rest-1.0)
- [intune-mam-managedappnotificationrestriction](https://learn.microsoft.com/graph/api/resources/intune-mam-managedappnotificationrestriction?view=graph-rest-1.0)
- [managedAppOperation](https://learn.microsoft.com/graph/api/resources/intune-mam-managedappoperation?view=graph-rest-1.0)
- [intune-mam-managedappphonenumberredirectlevel](https://learn.microsoft.com/graph/api/resources/intune-mam-managedappphonenumberredirectlevel?view=graph-rest-1.0)
- [intune-mam-managedapppincharacterset](https://learn.microsoft.com/graph/api/resources/intune-mam-managedapppincharacterset?view=graph-rest-1.0)
- [managedAppPolicy](https://learn.microsoft.com/graph/api/resources/intune-mam-managedapppolicy?view=graph-rest-1.0)
- [managedAppPolicyDeploymentSummary](https://learn.microsoft.com/graph/api/resources/intune-mam-managedapppolicydeploymentsummary?view=graph-rest-1.0)
- [managedAppPolicyDeploymentSummaryPerApp](https://learn.microsoft.com/graph/api/resources/intune-mam-managedapppolicydeploymentsummaryperapp?view=graph-rest-1.0)
- [managedAppProtection](https://learn.microsoft.com/graph/api/resources/intune-mam-managedappprotection?view=graph-rest-1.0)
- [managedAppRegistration](https://learn.microsoft.com/graph/api/resources/intune-mam-managedappregistration?view=graph-rest-1.0)
- [intune-mam-managedappremediationaction](https://learn.microsoft.com/graph/api/resources/intune-mam-managedappremediationaction?view=graph-rest-1.0)
- [managedAppStatus](https://learn.microsoft.com/graph/api/resources/intune-mam-managedappstatus?view=graph-rest-1.0)
- [managedAppStatusRaw](https://learn.microsoft.com/graph/api/resources/intune-mam-managedappstatusraw?view=graph-rest-1.0)
- [intune-mam-managedbrowsertype](https://learn.microsoft.com/graph/api/resources/intune-mam-managedbrowsertype?view=graph-rest-1.0)
- [managedMobileApp](https://learn.microsoft.com/graph/api/resources/intune-mam-managedmobileapp?view=graph-rest-1.0)
- [mdmWindowsInformationProtectionPolicy](https://learn.microsoft.com/graph/api/resources/intune-mam-mdmwindowsinformationprotectionpolicy?view=graph-rest-1.0)
- [intune-mam-messagingredirectapptype](https://learn.microsoft.com/graph/api/resources/intune-mam-messagingredirectapptype?view=graph-rest-1.0)
- [mobileAppIdentifier](https://learn.microsoft.com/graph/api/resources/intune-mam-mobileappidentifier?view=graph-rest-1.0)
- [intune-mam-mobilethreatdefensepartnerpriority](https://learn.microsoft.com/graph/api/resources/intune-mam-mobilethreatdefensepartnerpriority?view=graph-rest-1.0)
- [intune-mam-screencaptureiosmanagedappconfigurationstate](https://learn.microsoft.com/graph/api/resources/intune-mam-screencaptureiosmanagedappconfigurationstate?view=graph-rest-1.0)
- [targetedManagedAppConfiguration](https://learn.microsoft.com/graph/api/resources/intune-mam-targetedmanagedappconfiguration?view=graph-rest-1.0)
- [intune-mam-targetedmanagedappgrouptype](https://learn.microsoft.com/graph/api/resources/intune-mam-targetedmanagedappgrouptype?view=graph-rest-1.0)
- [targetedManagedAppPolicyAssignment](https://learn.microsoft.com/graph/api/resources/intune-mam-targetedmanagedapppolicyassignment?view=graph-rest-1.0)
- [targetedManagedAppProtection](https://learn.microsoft.com/graph/api/resources/intune-mam-targetedmanagedappprotection?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/intune-mam-user?view=graph-rest-1.0)
- [windowsInformationProtection](https://learn.microsoft.com/graph/api/resources/intune-mam-windowsinformationprotection?view=graph-rest-1.0)
- [windowsInformationProtectionApp](https://learn.microsoft.com/graph/api/resources/intune-mam-windowsinformationprotectionapp?view=graph-rest-1.0)
- [windowsInformationProtectionAppLockerFile](https://learn.microsoft.com/graph/api/resources/intune-mam-windowsinformationprotectionapplockerfile?view=graph-rest-1.0)
- [windowsInformationProtectionDataRecoveryCertificate](https://learn.microsoft.com/graph/api/resources/intune-mam-windowsinformationprotectiondatarecoverycertificate?view=graph-rest-1.0)
- [windowsInformationProtectionDeviceRegistration](https://learn.microsoft.com/graph/api/resources/intune-mam-windowsinformationprotectiondeviceregistration?view=graph-rest-1.0)
- [intune-mam-windowsinformationprotectionenforcementlevel](https://learn.microsoft.com/graph/api/resources/intune-mam-windowsinformationprotectionenforcementlevel?view=graph-rest-1.0)
- [windowsInformationProtectionIPRangeCollection](https://learn.microsoft.com/graph/api/resources/intune-mam-windowsinformationprotectioniprangecollection?view=graph-rest-1.0)
- [intune-mam-windowsinformationprotectionpincharacterrequirements](https://learn.microsoft.com/graph/api/resources/intune-mam-windowsinformationprotectionpincharacterrequirements?view=graph-rest-1.0)
- [windowsInformationProtectionPolicy](https://learn.microsoft.com/graph/api/resources/intune-mam-windowsinformationprotectionpolicy?view=graph-rest-1.0)
- [windowsInformationProtectionProxiedDomainCollection](https://learn.microsoft.com/graph/api/resources/intune-mam-windowsinformationprotectionproxieddomaincollection?view=graph-rest-1.0)
- [windowsInformationProtectionResourceCollection](https://learn.microsoft.com/graph/api/resources/intune-mam-windowsinformationprotectionresourcecollection?view=graph-rest-1.0)
- [windowsInformationProtectionWipeAction](https://learn.microsoft.com/graph/api/resources/intune-mam-windowsinformationprotectionwipeaction?view=graph-rest-1.0)
- [intune-mam-windowsmanagedappclipboardsharinglevel](https://learn.microsoft.com/graph/api/resources/intune-mam-windowsmanagedappclipboardsharinglevel?view=graph-rest-1.0)
- [intune-mam-windowsmanagedappdatatransferlevel](https://learn.microsoft.com/graph/api/resources/intune-mam-windowsmanagedappdatatransferlevel?view=graph-rest-1.0)
- [windowsManagedAppProtection](https://learn.microsoft.com/graph/api/resources/intune-mam-windowsmanagedappprotection?view=graph-rest-1.0)
- [windowsManagedAppRegistration](https://learn.microsoft.com/graph/api/resources/intune-mam-windowsmanagedappregistration?view=graph-rest-1.0)
- [intune-mam-writingtoolsiosmanagedappconfigurationstate](https://learn.microsoft.com/graph/api/resources/intune-mam-writingtoolsiosmanagedappconfigurationstate?view=graph-rest-1.0)
- [deviceAppManagement](https://learn.microsoft.com/graph/api/resources/intune-onboarding-deviceappmanagement?view=graph-rest-1.0)
- [intune-onboarding-microsoftstoreforbusinessportalselectionoptions](https://learn.microsoft.com/graph/api/resources/intune-onboarding-microsoftstoreforbusinessportalselectionoptions?view=graph-rest-1.0)
- [vppToken](https://learn.microsoft.com/graph/api/resources/intune-onboarding-vpptoken?view=graph-rest-1.0)
- [vppTokenActionResult](https://learn.microsoft.com/graph/api/resources/intune-onboarding-vpptokenactionresult?view=graph-rest-1.0)
- [intune-onboarding-vpptokenstate](https://learn.microsoft.com/graph/api/resources/intune-onboarding-vpptokenstate?view=graph-rest-1.0)
- [intune-onboarding-vpptokensyncstatus](https://learn.microsoft.com/graph/api/resources/intune-onboarding-vpptokensyncstatus?view=graph-rest-1.0)
- [appVulnerabilityManagedDevice](https://learn.microsoft.com/graph/api/resources/intune-partnerintegration-appvulnerabilitymanageddevice?view=graph-rest-1.0)
- [appVulnerabilityMobileApp](https://learn.microsoft.com/graph/api/resources/intune-partnerintegration-appvulnerabilitymobileapp?view=graph-rest-1.0)
- [appVulnerabilityTask](https://learn.microsoft.com/graph/api/resources/intune-partnerintegration-appvulnerabilitytask?view=graph-rest-1.0)
- [intune-partnerintegration-appvulnerabilitytaskmitigationtype](https://learn.microsoft.com/graph/api/resources/intune-partnerintegration-appvulnerabilitytaskmitigationtype?view=graph-rest-1.0)
- [configManagerCollection](https://learn.microsoft.com/graph/api/resources/intune-partnerintegration-configmanagercollection?view=graph-rest-1.0)
- [configManagerPolicySummary](https://learn.microsoft.com/graph/api/resources/intune-partnerintegration-configmanagerpolicysummary?view=graph-rest-1.0)
- [deviceAppManagement](https://learn.microsoft.com/graph/api/resources/intune-partnerintegration-deviceappmanagement?view=graph-rest-1.0)
- [deviceAppManagementTask](https://learn.microsoft.com/graph/api/resources/intune-partnerintegration-deviceappmanagementtask?view=graph-rest-1.0)
- [intune-partnerintegration-deviceappmanagementtaskcategory](https://learn.microsoft.com/graph/api/resources/intune-partnerintegration-deviceappmanagementtaskcategory?view=graph-rest-1.0)
- [intune-partnerintegration-deviceappmanagementtaskpriority](https://learn.microsoft.com/graph/api/resources/intune-partnerintegration-deviceappmanagementtaskpriority?view=graph-rest-1.0)
- [intune-partnerintegration-deviceappmanagementtaskstatus](https://learn.microsoft.com/graph/api/resources/intune-partnerintegration-deviceappmanagementtaskstatus?view=graph-rest-1.0)
- [intune-partnerintegration-endpointsecurityconfigurationapplicableplatform](https://learn.microsoft.com/graph/api/resources/intune-partnerintegration-endpointsecurityconfigurationapplicableplatform?view=graph-rest-1.0)
- [intune-partnerintegration-endpointsecurityconfigurationprofiletype](https://learn.microsoft.com/graph/api/resources/intune-partnerintegration-endpointsecurityconfigurationprofiletype?view=graph-rest-1.0)
- [intune-partnerintegration-endpointsecurityconfigurationtype](https://learn.microsoft.com/graph/api/resources/intune-partnerintegration-endpointsecurityconfigurationtype?view=graph-rest-1.0)
- [keyValuePair](https://learn.microsoft.com/graph/api/resources/intune-partnerintegration-keyvaluepair?view=graph-rest-1.0)
- [securityConfigurationTask](https://learn.microsoft.com/graph/api/resources/intune-partnerintegration-securityconfigurationtask?view=graph-rest-1.0)
- [unmanagedDevice](https://learn.microsoft.com/graph/api/resources/intune-partnerintegration-unmanageddevice?view=graph-rest-1.0)
- [unmanagedDeviceDiscoveryTask](https://learn.microsoft.com/graph/api/resources/intune-partnerintegration-unmanageddevicediscoverytask?view=graph-rest-1.0)
- [vulnerableManagedDevice](https://learn.microsoft.com/graph/api/resources/intune-partnerintegration-vulnerablemanageddevice?view=graph-rest-1.0)
- [hasPayloadLinkResultItem](https://learn.microsoft.com/graph/api/resources/intune-policyset-haspayloadlinkresultitem?view=graph-rest-1.0)
- [deviceManagementCachedReportConfiguration](https://learn.microsoft.com/graph/api/resources/intune-reporting-devicemanagementcachedreportconfiguration?view=graph-rest-1.0)
- [deviceManagementExportJob](https://learn.microsoft.com/graph/api/resources/intune-reporting-devicemanagementexportjob?view=graph-rest-1.0)
- [intune-reporting-devicemanagementexportjoblocalizationtype](https://learn.microsoft.com/graph/api/resources/intune-reporting-devicemanagementexportjoblocalizationtype?view=graph-rest-1.0)
- [intune-reporting-devicemanagementreportfileformat](https://learn.microsoft.com/graph/api/resources/intune-reporting-devicemanagementreportfileformat?view=graph-rest-1.0)
- [deviceManagementReports](https://learn.microsoft.com/graph/api/resources/intune-reporting-devicemanagementreports?view=graph-rest-1.0)
- [deviceManagementReportSchedule](https://learn.microsoft.com/graph/api/resources/intune-reporting-devicemanagementreportschedule?view=graph-rest-1.0)
- [intune-reporting-devicemanagementreportstatus](https://learn.microsoft.com/graph/api/resources/intune-reporting-devicemanagementreportstatus?view=graph-rest-1.0)
- [intune-reporting-devicemanagementscheduledreportrecurrence](https://learn.microsoft.com/graph/api/resources/intune-reporting-devicemanagementscheduledreportrecurrence?view=graph-rest-1.0)
- [intune-shared-actionstate](https://learn.microsoft.com/graph/api/resources/intune-shared-actionstate?view=graph-rest-1.0)
- [androidManagedAppProtection](https://learn.microsoft.com/graph/api/resources/intune-shared-androidmanagedappprotection?view=graph-rest-1.0)
- [companyPortalBlockedAction](https://learn.microsoft.com/graph/api/resources/intune-shared-companyportalblockedaction?view=graph-rest-1.0)
- [intune-shared-compliancestatus](https://learn.microsoft.com/graph/api/resources/intune-shared-compliancestatus?view=graph-rest-1.0)
- [deviceAndAppManagementAssignmentDetail](https://learn.microsoft.com/graph/api/resources/intune-shared-deviceandappmanagementassignmentdetail?view=graph-rest-1.0)
- [intune-shared-deviceandappmanagementassignmentsource](https://learn.microsoft.com/graph/api/resources/intune-shared-deviceandappmanagementassignmentsource?view=graph-rest-1.0)
- [deviceAndAppManagementAssignmentTarget](https://learn.microsoft.com/graph/api/resources/intune-shared-deviceandappmanagementassignmenttarget?view=graph-rest-1.0)
- [deviceAppManagement](https://learn.microsoft.com/graph/api/resources/intune-shared-deviceappmanagement?view=graph-rest-1.0)
- [deviceManagementConfigurationChoiceSettingDefinition](https://learn.microsoft.com/graph/api/resources/intune-shared-devicemanagementconfigurationchoicesettingdefinition?view=graph-rest-1.0)
- [intune-shared-devicemanagementconfigurationcontroltype](https://learn.microsoft.com/graph/api/resources/intune-shared-devicemanagementconfigurationcontroltype?view=graph-rest-1.0)
- [deviceManagementConfigurationDependentOn](https://learn.microsoft.com/graph/api/resources/intune-shared-devicemanagementconfigurationdependenton?view=graph-rest-1.0)
- [deviceManagementConfigurationOptionDefinition](https://learn.microsoft.com/graph/api/resources/intune-shared-devicemanagementconfigurationoptiondefinition?view=graph-rest-1.0)
- [deviceManagementConfigurationRedirectSettingDefinition](https://learn.microsoft.com/graph/api/resources/intune-shared-devicemanagementconfigurationredirectsettingdefinition?view=graph-rest-1.0)
- [deviceManagementConfigurationReferredSettingInformation](https://learn.microsoft.com/graph/api/resources/intune-shared-devicemanagementconfigurationreferredsettinginformation?view=graph-rest-1.0)
- [intune-shared-devicemanagementconfigurationsettingaccesstypes](https://learn.microsoft.com/graph/api/resources/intune-shared-devicemanagementconfigurationsettingaccesstypes?view=graph-rest-1.0)
- [deviceManagementConfigurationSettingApplicability](https://learn.microsoft.com/graph/api/resources/intune-shared-devicemanagementconfigurationsettingapplicability?view=graph-rest-1.0)
- [deviceManagementConfigurationSettingDefinition](https://learn.microsoft.com/graph/api/resources/intune-shared-devicemanagementconfigurationsettingdefinition?view=graph-rest-1.0)
- [deviceManagementConfigurationSettingDependedOnBy](https://learn.microsoft.com/graph/api/resources/intune-shared-devicemanagementconfigurationsettingdependedonby?view=graph-rest-1.0)
- [deviceManagementConfigurationSettingGroupDefinition](https://learn.microsoft.com/graph/api/resources/intune-shared-devicemanagementconfigurationsettinggroupdefinition?view=graph-rest-1.0)
- [deviceManagementConfigurationSettingOccurrence](https://learn.microsoft.com/graph/api/resources/intune-shared-devicemanagementconfigurationsettingoccurrence?view=graph-rest-1.0)
- [intune-shared-devicemanagementconfigurationsettingusage](https://learn.microsoft.com/graph/api/resources/intune-shared-devicemanagementconfigurationsettingusage?view=graph-rest-1.0)
- [deviceManagementConfigurationSettingValue](https://learn.microsoft.com/graph/api/resources/intune-shared-devicemanagementconfigurationsettingvalue?view=graph-rest-1.0)
- [deviceManagementConfigurationSettingValueDefinition](https://learn.microsoft.com/graph/api/resources/intune-shared-devicemanagementconfigurationsettingvaluedefinition?view=graph-rest-1.0)
- [intune-shared-devicemanagementconfigurationsettingvisibility](https://learn.microsoft.com/graph/api/resources/intune-shared-devicemanagementconfigurationsettingvisibility?view=graph-rest-1.0)
- [deviceManagementConfigurationSimpleSettingDefinition](https://learn.microsoft.com/graph/api/resources/intune-shared-devicemanagementconfigurationsimplesettingdefinition?view=graph-rest-1.0)
- [intune-shared-enrollmentavailabilityoptions](https://learn.microsoft.com/graph/api/resources/intune-shared-enrollmentavailabilityoptions?view=graph-rest-1.0)
- [intune-shared-installintent](https://learn.microsoft.com/graph/api/resources/intune-shared-installintent?view=graph-rest-1.0)
- [iosLobAppProvisioningConfiguration](https://learn.microsoft.com/graph/api/resources/intune-shared-ioslobappprovisioningconfiguration?view=graph-rest-1.0)
- [iosManagedAppProtection](https://learn.microsoft.com/graph/api/resources/intune-shared-iosmanagedappprotection?view=graph-rest-1.0)
- [keyValuePair](https://learn.microsoft.com/graph/api/resources/intune-shared-keyvaluepair?view=graph-rest-1.0)
- [mdmWindowsInformationProtectionPolicy](https://learn.microsoft.com/graph/api/resources/intune-shared-mdmwindowsinformationprotectionpolicy?view=graph-rest-1.0)
- [mimeContent](https://learn.microsoft.com/graph/api/resources/intune-shared-mimecontent?view=graph-rest-1.0)
- [mobileApp](https://learn.microsoft.com/graph/api/resources/intune-shared-mobileapp?view=graph-rest-1.0)
- [mobileAppAssignmentSettings](https://learn.microsoft.com/graph/api/resources/intune-shared-mobileappassignmentsettings?view=graph-rest-1.0)
- [intune-shared-resultantappstate](https://learn.microsoft.com/graph/api/resources/intune-shared-resultantappstate?view=graph-rest-1.0)
- [rgbColor](https://learn.microsoft.com/graph/api/resources/intune-shared-rgbcolor?view=graph-rest-1.0)
- [targetedManagedAppConfiguration](https://learn.microsoft.com/graph/api/resources/intune-shared-targetedmanagedappconfiguration?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/intune-shared-user?view=graph-rest-1.0)
- [intune-shared-vpptokenaccounttype](https://learn.microsoft.com/graph/api/resources/intune-shared-vpptokenaccounttype?view=graph-rest-1.0)
- [deviceAppManagement](https://learn.microsoft.com/graph/api/resources/intune-unlock-deviceappmanagement?view=graph-rest-1.0)
- [windowsDefenderApplicationControlSupplementalPolicy](https://learn.microsoft.com/graph/api/resources/intune-unlock-windowsdefenderapplicationcontrolsupplementalpolicy?view=graph-rest-1.0)
- [windowsDefenderApplicationControlSupplementalPolicyAssignment](https://learn.microsoft.com/graph/api/resources/intune-unlock-windowsdefenderapplicationcontrolsupplementalpolicyassignment?view=graph-rest-1.0)
- [windowsDefenderApplicationControlSupplementalPolicyDeploymentStatus](https://learn.microsoft.com/graph/api/resources/intune-unlock-windowsdefenderapplicationcontrolsupplementalpolicydeploymentstatus?view=graph-rest-1.0)
- [windowsDefenderApplicationControlSupplementalPolicyDeploymentSummary](https://learn.microsoft.com/graph/api/resources/intune-unlock-windowsdefenderapplicationcontrolsupplementalpolicydeploymentsummary?view=graph-rest-1.0)
- [intune-unlock-windowsdefenderapplicationcontrolsupplementalpolicystatuses](https://learn.microsoft.com/graph/api/resources/intune-unlock-windowsdefenderapplicationcontrolsupplementalpolicystatuses?view=graph-rest-1.0)
- [intune-wip-applicationtype](https://learn.microsoft.com/graph/api/resources/intune-wip-applicationtype?view=graph-rest-1.0)
- [intuneBrandingProfile](https://learn.microsoft.com/graph/api/resources/intune-wip-intunebrandingprofile?view=graph-rest-1.0)
- [intuneBrandingProfileAssignment](https://learn.microsoft.com/graph/api/resources/intune-wip-intunebrandingprofileassignment?view=graph-rest-1.0)
- [windowsInformationProtectionAppLearningSummary](https://learn.microsoft.com/graph/api/resources/intune-wip-windowsinformationprotectionapplearningsummary?view=graph-rest-1.0)
- [windowsInformationProtectionNetworkLearningSummary](https://learn.microsoft.com/graph/api/resources/intune-wip-windowsinformationprotectionnetworklearningsummary?view=graph-rest-1.0)
