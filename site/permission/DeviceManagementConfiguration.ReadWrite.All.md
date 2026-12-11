# DeviceManagementConfiguration.ReadWrite.All

> Allows the app to read and write properties of Microsoft Intune-managed device configuration and device compliance policies and their assignment to groups.

Source: https://graphpermissions.merill.net/permission/DeviceManagementConfiguration.ReadWrite.All.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Read and write Microsoft Intune device configuration and policies
- Description: Allows the app to read and write properties of Microsoft Intune-managed device configuration and device compliance policies and their assignment to groups, without a signed-in user.
- ID: 9241abd9-d0e6-425a-bd4f-47ba86e767a4
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write Microsoft Intune Device Configuration and Policies
- Description: Allows the app to read and write properties of Microsoft Intune-managed device configuration and device compliance policies and their assignment to groups.
- ID: 0883f392-0a7a-443d-8c76-16a6d39c7b63
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## Notes

Using the Microsoft Graph APIs to configure Intune controls and policies still requires that the Intune service is [correctly licensed](https://docs.microsoft.com/mem/intune/fundamentals/licenses) by the customer.

These permissions aren't supported for personal Microsoft accounts.

## APIs (2700)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/createremotehelpsessionresponse` | beta | Application, Delegated |  | DeviceManagementServiceConfig.Read.All (Application) |  |
| POST | `/createremotehelpsessionresponse` | beta | Application, Delegated |  | DeviceManagementServiceConfig.ReadWrite.All (Application) |  |
| GET | `/createremotehelpsessionresponse/{id}` | beta | Application, Delegated |  | DeviceManagementServiceConfig.Read.All (Application) |  |
| PATCH | `/createremotehelpsessionresponse/{id}` | beta | Application, Delegated |  | DeviceManagementServiceConfig.ReadWrite.All (Application) |  |
| DELETE | `/createremotehelpsessionresponse/{id}` | beta | Application, Delegated |  | DeviceManagementServiceConfig.ReadWrite.All (Application) |  |
| GET | `/deviceAppManagement` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagement, Get-MgBetaDeviceAppManagement |
| PATCH | `/deviceAppManagement` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Update-MgDeviceAppManagement, Update-MgBetaDeviceAppManagement |
| GET | `/deviceAppManagement/androidManagedAppProtections/{id}` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementAndroidManagedAppProtection |
| DELETE | `/deviceAppManagement/androidManagedAppProtections/{id}` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Remove-MgBetaDeviceAppManagementAndroidManagedAppProtection |
| GET | `/deviceAppManagement/androidManagedAppProtections/{id}/apps` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementAndroidManagedAppProtectionApp |
| POST | `/deviceAppManagement/androidManagedAppProtections/{id}/apps` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | New-MgBetaDeviceAppManagementAndroidManagedAppProtectionApp |
| GET | `/deviceAppManagement/androidManagedAppProtections/{id}/apps/{id}` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementAndroidManagedAppProtectionApp |
| PATCH | `/deviceAppManagement/androidManagedAppProtections/{id}/apps/{id}` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Update-MgBetaDeviceAppManagementAndroidManagedAppProtectionApp |
| DELETE | `/deviceAppManagement/androidManagedAppProtections/{id}/apps/{id}` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Remove-MgBetaDeviceAppManagementAndroidManagedAppProtectionApp |
| GET | `/deviceAppManagement/androidManagedAppProtections/{id}/assignments` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementAndroidManagedAppProtectionAssignment |
| GET | `/deviceAppManagement/androidManagedAppProtections/{id}/assignments/{id}` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementAndroidManagedAppProtectionAssignment |
| PATCH | `/deviceAppManagement/androidManagedAppProtections/{id}/assignments/{id}` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Update-MgBetaDeviceAppManagementAndroidManagedAppProtectionAssignment |
| DELETE | `/deviceAppManagement/androidManagedAppProtections/{id}/assignments/{id}` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Remove-MgBetaDeviceAppManagementAndroidManagedAppProtectionAssignment |
| GET | `/deviceAppManagement/androidManagedAppProtections/{id}/deploymentSummary` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementAndroidManagedAppProtectionDeploymentSummary |
| PATCH | `/deviceAppManagement/androidManagedAppProtections/{id}/deploymentSummary` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Update-MgBetaDeviceAppManagementAndroidManagedAppProtectionDeploymentSummary |
| GET | `/deviceappmanagement/defaultmanagedappprotections` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementDefaultManagedAppProtection, Get-MgBetaDeviceAppManagementDefaultManagedAppProtection |
| POST | `/deviceappmanagement/defaultmanagedappprotections` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | New-MgDeviceAppManagementDefaultManagedAppProtection, New-MgBetaDeviceAppManagementDefaultManagedAppProtection |
| PATCH | `/deviceappmanagement/defaultmanagedappprotections/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Update-MgDeviceAppManagementDefaultManagedAppProtection, Update-MgBetaDeviceAppManagementDefaultManagedAppProtection |
| GET | `/deviceAppManagement/defaultManagedAppProtections/{id}` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementDefaultManagedAppProtection |
| DELETE | `/deviceAppManagement/defaultManagedAppProtections/{id}` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Remove-MgBetaDeviceAppManagementDefaultManagedAppProtection |
| GET | `/deviceAppManagement/defaultManagedAppProtections/{id}/apps` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementDefaultManagedAppProtectionApp |
| POST | `/deviceAppManagement/defaultManagedAppProtections/{id}/apps` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | New-MgBetaDeviceAppManagementDefaultManagedAppProtectionApp |
| GET | `/deviceAppManagement/defaultManagedAppProtections/{id}/apps/{id}` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementDefaultManagedAppProtectionApp |
| PATCH | `/deviceAppManagement/defaultManagedAppProtections/{id}/apps/{id}` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Update-MgBetaDeviceAppManagementDefaultManagedAppProtectionApp |
| DELETE | `/deviceAppManagement/defaultManagedAppProtections/{id}/apps/{id}` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Remove-MgBetaDeviceAppManagementDefaultManagedAppProtectionApp |
| GET | `/deviceAppManagement/defaultManagedAppProtections/{id}/deploymentSummary` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementDefaultManagedAppProtectionDeploymentSummary |
| PATCH | `/deviceAppManagement/defaultManagedAppProtections/{id}/deploymentSummary` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Update-MgBetaDeviceAppManagementDefaultManagedAppProtectionDeploymentSummary |
| GET | `/deviceappmanagement/deviceappmanagementtasks` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementTask |
| POST | `/deviceappmanagement/deviceappmanagementtasks` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaDeviceAppManagementTask |
| GET | `/deviceappmanagement/deviceappmanagementtasks/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementTask |
| PATCH | `/deviceappmanagement/deviceappmanagementtasks/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaDeviceAppManagementTask |
| DELETE | `/deviceappmanagement/deviceappmanagementtasks/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaDeviceAppManagementTask |
| POST | `/deviceappmanagement/deviceappmanagementtasks/{id}/updatestatus` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaDeviceAppManagementTaskStatus |
| GET | `/deviceAppManagement/enterpriseCodeSigningCertificates` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementEnterpriseCodeSigningCertificate |
| POST | `/deviceAppManagement/enterpriseCodeSigningCertificates` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | New-MgBetaDeviceAppManagementEnterpriseCodeSigningCertificate |
| GET | `/deviceAppManagement/enterpriseCodeSigningCertificates/{id}` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementEnterpriseCodeSigningCertificate |
| PATCH | `/deviceAppManagement/enterpriseCodeSigningCertificates/{id}` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Update-MgBetaDeviceAppManagementEnterpriseCodeSigningCertificate |
| DELETE | `/deviceAppManagement/enterpriseCodeSigningCertificates/{id}` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Remove-MgBetaDeviceAppManagementEnterpriseCodeSigningCertificate |
| PATCH | `/deviceAppManagement/iosLobAppProvisioningConfigurations/{id}/assignments/{id}` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Update-MgBetaDeviceAppManagementiOSLobAppProvisioningConfigurationAssignment |
| POST | `/deviceAppManagement/iosLobAppProvisioningConfigurations/{id}/deviceStatuses` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | New-MgBetaDeviceAppManagementiOSLobAppProvisioningConfigurationDeviceStatus |
| GET | `/deviceAppManagement/iosLobAppProvisioningConfigurations/{id}/deviceStatuses/{id}` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Get-MgBetaDeviceAppManagementiOSLobAppProvisioningConfigurationDeviceStatus |
| PATCH | `/deviceAppManagement/iosLobAppProvisioningConfigurations/{id}/deviceStatuses/{id}` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Update-MgBetaDeviceAppManagementiOSLobAppProvisioningConfigurationDeviceStatus |
| DELETE | `/deviceAppManagement/iosLobAppProvisioningConfigurations/{id}/deviceStatuses/{id}` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Remove-MgBetaDeviceAppManagementiOSLobAppProvisioningConfigurationDeviceStatus |
| PATCH | `/deviceAppManagement/iosLobAppProvisioningConfigurations/{id}/groupAssignments/{id}` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Update-MgBetaDeviceAppManagementiOSLobAppProvisioningConfigurationGroupAssignment |
| POST | `/deviceAppManagement/iosLobAppProvisioningConfigurations/{id}/userStatuses` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | New-MgBetaDeviceAppManagementiOSLobAppProvisioningConfigurationUserStatus |
| GET | `/deviceAppManagement/iosLobAppProvisioningConfigurations/{id}/userStatuses/{id}` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Get-MgBetaDeviceAppManagementiOSLobAppProvisioningConfigurationUserStatus |
| PATCH | `/deviceAppManagement/iosLobAppProvisioningConfigurations/{id}/userStatuses/{id}` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Update-MgBetaDeviceAppManagementiOSLobAppProvisioningConfigurationUserStatus |
| DELETE | `/deviceAppManagement/iosLobAppProvisioningConfigurations/{id}/userStatuses/{id}` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Remove-MgBetaDeviceAppManagementiOSLobAppProvisioningConfigurationUserStatus |
| GET | `/deviceAppManagement/iosManagedAppProtections/{id}` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementiOSManagedAppProtection |
| DELETE | `/deviceAppManagement/iosManagedAppProtections/{id}` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Remove-MgBetaDeviceAppManagementiOSManagedAppProtection |
| GET | `/deviceAppManagement/iosManagedAppProtections/{id}/apps` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementiOSManagedAppProtectionApp |
| POST | `/deviceAppManagement/iosManagedAppProtections/{id}/apps` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | New-MgBetaDeviceAppManagementiOSManagedAppProtectionApp |
| GET | `/deviceAppManagement/iosManagedAppProtections/{id}/apps/{id}` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementiOSManagedAppProtectionApp |
| PATCH | `/deviceAppManagement/iosManagedAppProtections/{id}/apps/{id}` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Update-MgBetaDeviceAppManagementiOSManagedAppProtectionApp |
| DELETE | `/deviceAppManagement/iosManagedAppProtections/{id}/apps/{id}` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Remove-MgBetaDeviceAppManagementiOSManagedAppProtectionApp |
| GET | `/deviceAppManagement/iosManagedAppProtections/{id}/assignments` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementiOSManagedAppProtectionAssignment |
| GET | `/deviceAppManagement/iosManagedAppProtections/{id}/assignments/{id}` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementiOSManagedAppProtectionAssignment |
| PATCH | `/deviceAppManagement/iosManagedAppProtections/{id}/assignments/{id}` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Update-MgBetaDeviceAppManagementiOSManagedAppProtectionAssignment |
| DELETE | `/deviceAppManagement/iosManagedAppProtections/{id}/assignments/{id}` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Remove-MgBetaDeviceAppManagementiOSManagedAppProtectionAssignment |
| GET | `/deviceAppManagement/iosManagedAppProtections/{id}/deploymentSummary` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementiOSManagedAppProtectionDeploymentSummary |
| PATCH | `/deviceAppManagement/iosManagedAppProtections/{id}/deploymentSummary` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Update-MgBetaDeviceAppManagementiOSManagedAppProtectionDeploymentSummary |
| GET | `/deviceappmanagement/managedapppolicies` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementManagedAppPolicy, Get-MgBetaDeviceAppManagementManagedAppPolicy |
| GET | `/deviceappmanagement/managedapppolicies/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementManagedAppPolicy, Get-MgBetaDeviceAppManagementManagedAppPolicy |
| POST | `/deviceAppManagement/managedAppPolicies/{id}/assign` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) |  |
| POST | `/deviceappmanagement/managedapppolicies/{id}/targetapps` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Invoke-MgTargetDeviceAppManagementManagedAppPolicyApp, Invoke-MgBetaTargetDeviceAppManagementManagedAppPolicyApp |
| GET | `/deviceappmanagement/managedappregistrations` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementManagedAppRegistration, Get-MgBetaDeviceAppManagementManagedAppRegistration |
| POST | `/deviceAppManagement/managedAppRegistrations` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | New-MgBetaDeviceAppManagementManagedAppRegistration |
| GET | `/deviceappmanagement/managedappregistrations/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementManagedAppRegistration, Get-MgBetaDeviceAppManagementManagedAppRegistration |
| PATCH | `/deviceAppManagement/managedAppRegistrations/{id}` | beta | Application, Delegated |  |  | Update-MgBetaDeviceAppManagementManagedAppRegistration |
| DELETE | `/deviceAppManagement/managedAppRegistrations/{id}` | beta | Application, Delegated |  |  | Remove-MgBetaDeviceAppManagementManagedAppRegistration |
| GET | `/deviceappmanagement/managedappregistrations/{id}/appliedpolicies` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementManagedAppRegistrationAppliedPolicy, Get-MgBetaDeviceAppManagementManagedAppRegistrationAppliedPolicy |
| GET | `/deviceappmanagement/managedappregistrations/{id}/appliedpolicies/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementManagedAppRegistrationAppliedPolicy, Get-MgBetaDeviceAppManagementManagedAppRegistrationAppliedPolicy |
| POST | `/deviceAppManagement/managedAppRegistrations/{id}/appliedPolicies/{id}/assign` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) |  |
| POST | `/deviceappmanagement/managedappregistrations/{id}/appliedpolicies/{id}/targetapps` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Invoke-MgTargetDeviceAppManagementManagedAppRegistrationAppliedPolicyApp, Invoke-MgBetaTargetDeviceAppManagementManagedAppRegistrationAppliedPolicyApp |
| GET | `/deviceappmanagement/managedappregistrations/{id}/intendedpolicies` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementManagedAppRegistrationIntendedPolicy, Get-MgBetaDeviceAppManagementManagedAppRegistrationIntendedPolicy |
| GET | `/deviceappmanagement/managedappregistrations/{id}/intendedpolicies/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementManagedAppRegistrationIntendedPolicy, Get-MgBetaDeviceAppManagementManagedAppRegistrationIntendedPolicy |
| POST | `/deviceAppManagement/managedAppRegistrations/{id}/intendedPolicies/{id}/assign` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) |  |
| POST | `/deviceappmanagement/managedappregistrations/{id}/intendedpolicies/{id}/targetapps` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Invoke-MgTargetDeviceAppManagementManagedAppRegistrationIntendedPolicyApp, Invoke-MgBetaTargetDeviceAppManagementManagedAppRegistrationIntendedPolicyApp |
| PATCH | `/deviceAppManagement/managedAppRegistrations/{id}/managedAppLogCollectionRequests/{id}` | beta | Application, Delegated |  |  | Update-MgBetaDeviceAppManagementManagedAppRegistrationManagedAppLogCollectionRequest |
| DELETE | `/deviceAppManagement/managedAppRegistrations/{id}/managedAppLogCollectionRequests/{id}` | beta | Application, Delegated |  |  | Remove-MgBetaDeviceAppManagementManagedAppRegistrationManagedAppLogCollectionRequest |
| GET | `/deviceAppManagement/managedAppRegistrations/{id}/operations` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementManagedAppRegistrationOperation |
| POST | `/deviceAppManagement/managedAppRegistrations/{id}/operations` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | New-MgBetaDeviceAppManagementManagedAppRegistrationOperation |
| DELETE | `/deviceappmanagement/managedappregistrations/{id}/operations/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Remove-MgDeviceAppManagementManagedAppRegistrationOperation, Remove-MgBetaDeviceAppManagementManagedAppRegistrationOperation |
| GET | `/deviceAppManagement/managedAppRegistrations/{id}/operations/{id}` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementManagedAppRegistrationOperation |
| PATCH | `/deviceAppManagement/managedAppRegistrations/{id}/operations/{id}` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Update-MgBetaDeviceAppManagementManagedAppRegistrationOperation |
| GET | `/deviceappmanagement/managedappregistrations/getuseridswithflaggedappregistration` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementManagedAppRegistrationUserIdWithFlaggedAppRegistration, Get-MgBetaDeviceAppManagementManagedAppRegistrationUserIdWithFlaggedAppRegistration |
| GET | `/deviceappmanagement/managedappstatuses` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementManagedAppStatus, Get-MgBetaDeviceAppManagementManagedAppStatus |
| GET | `/deviceappmanagement/managedappstatuses/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementManagedAppStatus, Get-MgBetaDeviceAppManagementManagedAppStatus |
| GET | `/deviceAppManagement/mdmWindowsInformationProtectionPolicies/{id}/assignments` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementMdmWindowsInformationProtectionPolicyAssignment |
| GET | `/deviceAppManagement/mdmWindowsInformationProtectionPolicies/{id}/assignments/{id}` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementMdmWindowsInformationProtectionPolicyAssignment |
| PATCH | `/deviceAppManagement/mdmWindowsInformationProtectionPolicies/{id}/assignments/{id}` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Update-MgBetaDeviceAppManagementMdmWindowsInformationProtectionPolicyAssignment |
| DELETE | `/deviceAppManagement/mdmWindowsInformationProtectionPolicies/{id}/assignments/{id}` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Remove-MgBetaDeviceAppManagementMdmWindowsInformationProtectionPolicyAssignment |
| POST | `/deviceappmanagement/mdmwindowsinformationprotectionpolicies/{id}/exemptapplockerfiles` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | New-MgDeviceAppManagementMdmWindowsInformationProtectionPolicyExemptAppLockerFile, New-MgBetaDeviceAppManagementMdmWindowsInformationProtectionPolicyExemptAppLockerFile |
| GET | `/deviceAppManagement/mdmWindowsInformationProtectionPolicies/{id}/exemptAppLockerFiles` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementMdmWindowsInformationProtectionPolicyExemptAppLockerFile |
| DELETE | `/deviceappmanagement/mdmwindowsinformationprotectionpolicies/{id}/exemptapplockerfiles/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Remove-MgDeviceAppManagementMdmWindowsInformationProtectionPolicyExemptAppLockerFile, Remove-MgBetaDeviceAppManagementMdmWindowsInformationProtectionPolicyExemptAppLockerFile |
| GET | `/deviceAppManagement/mdmWindowsInformationProtectionPolicies/{id}/exemptAppLockerFiles/{id}` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementMdmWindowsInformationProtectionPolicyExemptAppLockerFile |
| PATCH | `/deviceAppManagement/mdmWindowsInformationProtectionPolicies/{id}/exemptAppLockerFiles/{id}` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Update-MgBetaDeviceAppManagementMdmWindowsInformationProtectionPolicyExemptAppLockerFile |
| POST | `/deviceappmanagement/mdmwindowsinformationprotectionpolicies/{id}/protectedapplockerfiles` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | New-MgDeviceAppManagementMdmWindowsInformationProtectionPolicyProtectedAppLockerFile, New-MgBetaDeviceAppManagementMdmWindowsInformationProtectionPolicyProtectedAppLockerFile |
| GET | `/deviceAppManagement/mdmWindowsInformationProtectionPolicies/{id}/protectedAppLockerFiles` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementMdmWindowsInformationProtectionPolicyProtectedAppLockerFile |
| DELETE | `/deviceappmanagement/mdmwindowsinformationprotectionpolicies/{id}/protectedapplockerfiles/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Remove-MgDeviceAppManagementMdmWindowsInformationProtectionPolicyProtectedAppLockerFile, Remove-MgBetaDeviceAppManagementMdmWindowsInformationProtectionPolicyProtectedAppLockerFile |
| GET | `/deviceAppManagement/mdmWindowsInformationProtectionPolicies/{id}/protectedAppLockerFiles/{id}` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementMdmWindowsInformationProtectionPolicyProtectedAppLockerFile |
| PATCH | `/deviceAppManagement/mdmWindowsInformationProtectionPolicies/{id}/protectedAppLockerFiles/{id}` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Update-MgBetaDeviceAppManagementMdmWindowsInformationProtectionPolicyProtectedAppLockerFile |
| GET | `/deviceAppManagement/mobileAppCategories` | v1.0 | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementMobileAppCategory |
| POST | `/deviceAppManagement/mobileAppCategories` | v1.0 | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | New-MgDeviceAppManagementMobileAppCategory |
| GET | `/deviceAppManagement/mobileAppCategories/{id}` | v1.0 | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementMobileAppCategory |
| PATCH | `/deviceAppManagement/mobileAppCategories/{id}` | v1.0 | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Update-MgDeviceAppManagementMobileAppCategory |
| DELETE | `/deviceAppManagement/mobileAppCategories/{id}` | v1.0 | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Remove-MgDeviceAppManagementMobileAppCategory |
| GET | `/deviceAppManagement/mobileAppConfigurations` | v1.0 | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementMobileAppConfiguration |
| POST | `/deviceAppManagement/mobileAppConfigurations` | v1.0 | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | New-MgDeviceAppManagementMobileAppConfiguration |
| GET | `/deviceAppManagement/mobileAppConfigurations/{id}` | v1.0 | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementMobileAppConfiguration |
| POST | `/deviceAppManagement/mobileAppConfigurations/{id}/assign` | v1.0 | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Set-MgDeviceAppManagementMobileAppConfiguration |
| GET | `/deviceAppManagement/mobileAppConfigurations/{id}/assignments` | v1.0 | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementMobileAppConfigurationAssignment |
| POST | `/deviceAppManagement/mobileAppConfigurations/{id}/assignments` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | New-MgDeviceAppManagementMobileAppConfigurationAssignment, New-MgBetaDeviceAppManagementMobileAppConfigurationAssignment |
| GET | `/deviceAppManagement/mobileAppConfigurations/{id}/assignments/{id}` | v1.0 | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementMobileAppConfigurationAssignment |
| PATCH | `/deviceAppManagement/mobileAppConfigurations/{id}/assignments/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Update-MgDeviceAppManagementMobileAppConfigurationAssignment, Update-MgBetaDeviceAppManagementMobileAppConfigurationAssignment |
| DELETE | `/deviceAppManagement/mobileAppConfigurations/{id}/assignments/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Remove-MgDeviceAppManagementMobileAppConfigurationAssignment, Remove-MgBetaDeviceAppManagementMobileAppConfigurationAssignment |
| GET | `/deviceAppManagement/mobileAppConfigurations/{id}/deviceStatuses` | v1.0 | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementMobileAppConfigurationDeviceStatus |
| POST | `/deviceAppManagement/mobileAppConfigurations/{id}/deviceStatuses` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | New-MgDeviceAppManagementMobileAppConfigurationDeviceStatus, New-MgBetaDeviceAppManagementMobileAppConfigurationDeviceStatus |
| GET | `/deviceAppManagement/mobileAppConfigurations/{id}/deviceStatuses/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementMobileAppConfigurationDeviceStatus, Get-MgBetaDeviceAppManagementMobileAppConfigurationDeviceStatus |
| PATCH | `/deviceAppManagement/mobileAppConfigurations/{id}/deviceStatuses/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Update-MgDeviceAppManagementMobileAppConfigurationDeviceStatus, Update-MgBetaDeviceAppManagementMobileAppConfigurationDeviceStatus |
| DELETE | `/deviceAppManagement/mobileAppConfigurations/{id}/deviceStatuses/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Remove-MgDeviceAppManagementMobileAppConfigurationDeviceStatus, Remove-MgBetaDeviceAppManagementMobileAppConfigurationDeviceStatus |
| GET | `/deviceAppManagement/mobileAppConfigurations/{id}/deviceStatusSummary` | v1.0 | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementMobileAppConfigurationDeviceStatusSummary |
| PATCH | `/deviceAppManagement/mobileAppConfigurations/{id}/deviceStatusSummary` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Update-MgDeviceAppManagementMobileAppConfigurationDeviceStatusSummary, Update-MgBetaDeviceAppManagementMobileAppConfigurationDeviceStatusSummary |
| GET | `/deviceAppManagement/mobileAppConfigurations/{id}/userStatuses` | v1.0 | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementMobileAppConfigurationUserStatus |
| POST | `/deviceAppManagement/mobileAppConfigurations/{id}/userStatuses` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | New-MgDeviceAppManagementMobileAppConfigurationUserStatus, New-MgBetaDeviceAppManagementMobileAppConfigurationUserStatus |
| GET | `/deviceAppManagement/mobileAppConfigurations/{id}/userStatuses/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementMobileAppConfigurationUserStatus, Get-MgBetaDeviceAppManagementMobileAppConfigurationUserStatus |
| PATCH | `/deviceAppManagement/mobileAppConfigurations/{id}/userStatuses/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Update-MgDeviceAppManagementMobileAppConfigurationUserStatus, Update-MgBetaDeviceAppManagementMobileAppConfigurationUserStatus |
| DELETE | `/deviceAppManagement/mobileAppConfigurations/{id}/userStatuses/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Remove-MgDeviceAppManagementMobileAppConfigurationUserStatus, Remove-MgBetaDeviceAppManagementMobileAppConfigurationUserStatus |
| GET | `/deviceAppManagement/mobileAppConfigurations/{id}/userStatusSummary` | v1.0 | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementMobileAppConfigurationUserStatusSummary |
| PATCH | `/deviceAppManagement/mobileAppConfigurations/{id}/userStatusSummary` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Update-MgDeviceAppManagementMobileAppConfigurationUserStatusSummary, Update-MgBetaDeviceAppManagementMobileAppConfigurationUserStatusSummary |
| GET | `/deviceAppManagement/mobileAppRelationships` | v1.0 | Application, Delegated |  |  | Get-MgDeviceAppManagementMobileAppRelationship |
| POST | `/deviceAppManagement/mobileAppRelationships` | beta | Application, Delegated |  |  | New-MgBetaDeviceAppManagementMobileAppRelationship |
| GET | `/deviceAppManagement/mobileAppRelationships/{id}` | v1.0, beta | Application, Delegated |  |  | Get-MgDeviceAppManagementMobileAppRelationship, Get-MgBetaDeviceAppManagementMobileAppRelationship |
| PATCH | `/deviceAppManagement/mobileAppRelationships/{id}` | beta | Application, Delegated |  |  |  |
| DELETE | `/deviceAppManagement/mobileAppRelationships/{id}` | beta | Application, Delegated |  |  | Remove-MgBetaDeviceAppManagementMobileAppRelationship |
| GET | `/deviceAppManagement/mobileApps` | v1.0 | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementMobileApp |
| POST | `/deviceAppManagement/mobileApps` | v1.0 | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | New-MgDeviceAppManagementMobileApp |
| GET | `/deviceAppManagement/mobileApps/{id}` | v1.0 | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementMobileApp |
| PATCH | `/deviceAppManagement/mobileApps/{id}` | v1.0 | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Update-MgDeviceAppManagementMobileApp |
| DELETE | `/deviceAppManagement/mobileApps/{id}` | v1.0 | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Remove-MgDeviceAppManagementMobileApp |
| POST | `/deviceAppManagement/mobileApps/{id}/assign` | v1.0 | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Set-MgDeviceAppManagementMobileApp |
| GET | `/deviceAppManagement/mobileApps/{id}/assignments` | v1.0 | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementMobileAppAssignment |
| POST | `/deviceAppManagement/mobileApps/{id}/assignments` | v1.0 | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | New-MgDeviceAppManagementMobileAppAssignment |
| GET | `/deviceAppManagement/mobileApps/{id}/assignments/{id}` | v1.0 | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementMobileAppAssignment |
| PATCH | `/deviceAppManagement/mobileApps/{id}/assignments/{id}` | v1.0 | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Update-MgDeviceAppManagementMobileAppAssignment |
| DELETE | `/deviceAppManagement/mobileApps/{id}/assignments/{id}` | v1.0 | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Remove-MgDeviceAppManagementMobileAppAssignment |
| GET | `/deviceAppManagement/mobileApps/{id}/categories` | v1.0 | Application, Delegated |  | DeviceManagementApps.Read.All (Application) |  |
| POST | `/deviceAppManagement/mobileApps/{id}/categories` | v1.0 | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) |  |
| GET | `/deviceAppManagement/mobileApps/{id}/categories/{id}` | v1.0 | Application, Delegated |  | DeviceManagementApps.Read.All (Application) |  |
| PATCH | `/deviceAppManagement/mobileApps/{id}/categories/{id}` | v1.0 | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) |  |
| DELETE | `/deviceAppManagement/mobileApps/{id}/categories/{id}` | v1.0 | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) |  |
| GET | `/deviceAppManagement/mobileApps/{id}/contentVersions` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) |  |
| POST | `/deviceAppManagement/mobileApps/{id}/contentVersions` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) |  |
| GET | `/deviceAppManagement/mobileApps/{id}/contentVersions/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) |  |
| PATCH | `/deviceAppManagement/mobileApps/{id}/contentVersions/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) |  |
| DELETE | `/deviceAppManagement/mobileApps/{id}/contentVersions/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) |  |
| GET | `/deviceAppManagement/mobileApps/{id}/contentVersions/{id}/containedApps` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) |  |
| POST | `/deviceAppManagement/mobileApps/{id}/contentVersions/{id}/containedApps` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) |  |
| GET | `/deviceAppManagement/mobileApps/{id}/contentVersions/{id}/containedApps/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) |  |
| PATCH | `/deviceAppManagement/mobileApps/{id}/contentVersions/{id}/containedApps/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) |  |
| DELETE | `/deviceAppManagement/mobileApps/{id}/contentVersions/{id}/containedApps/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) |  |
| GET | `/deviceAppManagement/mobileApps/{id}/contentVersions/{id}/files` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) |  |
| POST | `/deviceAppManagement/mobileApps/{id}/contentVersions/{id}/files` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) |  |
| GET | `/deviceAppManagement/mobileApps/{id}/contentVersions/{id}/files/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) |  |
| PATCH | `/deviceAppManagement/mobileApps/{id}/contentVersions/{id}/files/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) |  |
| DELETE | `/deviceAppManagement/mobileApps/{id}/contentVersions/{id}/files/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) |  |
| POST | `/deviceAppManagement/mobileApps/{id}/contentVersions/{id}/files/{id}/commit` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) |  |
| POST | `/deviceAppManagement/mobileApps/{id}/contentVersions/{id}/files/{id}/renewUpload` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) |  |
| GET | `/deviceAppManagement/mobileApps/{id}/contentVersions/{id}/scripts` | beta | Application, Delegated |  |  |  |
| POST | `/deviceAppManagement/mobileApps/{id}/contentVersions/{id}/scripts` | beta | Application, Delegated |  |  |  |
| GET | `/deviceAppManagement/mobileApps/{id}/contentVersions/{id}/scripts/{id}` | beta | Application, Delegated |  |  |  |
| PATCH | `/deviceAppManagement/mobileApps/{id}/contentVersions/{id}/scripts/{id}` | beta | Application, Delegated |  |  |  |
| DELETE | `/deviceAppManagement/mobileApps/{id}/contentVersions/{id}/scripts/{id}` | beta | Application, Delegated |  |  |  |
| GET | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.iosVppApp/assignedLicenses` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Get-MgBetaDeviceAppManagementMobileAppAsIoVppAppAssignedLicense |
| POST | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.iosVppApp/assignedLicenses` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | New-MgBetaDeviceAppManagementMobileAppAsIoVppAppAssignedLicense |
| GET | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.iosVppApp/assignedLicenses/{id}` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Get-MgBetaDeviceAppManagementMobileAppAsIoVppAppAssignedLicense |
| PATCH | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.iosVppApp/assignedLicenses/{id}` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Update-MgBetaDeviceAppManagementMobileAppAsIoVppAppAssignedLicense |
| DELETE | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.iosVppApp/assignedLicenses/{id}` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Remove-MgBetaDeviceAppManagementMobileAppAsIoVppAppAssignedLicense |
| GET | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.macOsVppApp/assignedLicenses` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) |  |
| POST | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.macOsVppApp/assignedLicenses` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) |  |
| GET | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.macOsVppApp/assignedLicenses/{id}` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) |  |
| PATCH | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.macOsVppApp/assignedLicenses/{id}` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) |  |
| DELETE | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.macOsVppApp/assignedLicenses/{id}` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) |  |
| GET | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.managedMobileLobApp/contentVersions` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementMobileAppAsManagedMobileLobAppContentVersion, Get-MgBetaDeviceAppManagementMobileAppAsManagedMobileLobAppContentVersion |
| POST | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.managedMobileLobApp/contentVersions` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | New-MgDeviceAppManagementMobileAppAsManagedMobileLobAppContentVersion, New-MgBetaDeviceAppManagementMobileAppAsManagedMobileLobAppContentVersion |
| GET | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.managedMobileLobApp/contentVersions/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementMobileAppAsManagedMobileLobAppContentVersion, Get-MgBetaDeviceAppManagementMobileAppAsManagedMobileLobAppContentVersion |
| PATCH | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.managedMobileLobApp/contentVersions/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Update-MgDeviceAppManagementMobileAppAsManagedMobileLobAppContentVersion, Update-MgBetaDeviceAppManagementMobileAppAsManagedMobileLobAppContentVersion |
| DELETE | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.managedMobileLobApp/contentVersions/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Remove-MgDeviceAppManagementMobileAppAsManagedMobileLobAppContentVersion, Remove-MgBetaDeviceAppManagementMobileAppAsManagedMobileLobAppContentVersion |
| GET | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.microsoftStoreForBusinessApp/containedApps` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Get-MgBetaDeviceAppManagementMobileAppAsMicrosoftStoreForBusinessAppContainedApp |
| POST | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.microsoftStoreForBusinessApp/containedApps` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | New-MgBetaDeviceAppManagementMobileAppAsMicrosoftStoreForBusinessAppContainedApp |
| GET | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.microsoftStoreForBusinessApp/containedApps/{id}` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Get-MgBetaDeviceAppManagementMobileAppAsMicrosoftStoreForBusinessAppContainedApp |
| PATCH | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.microsoftStoreForBusinessApp/containedApps/{id}` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Update-MgBetaDeviceAppManagementMobileAppAsMicrosoftStoreForBusinessAppContainedApp |
| DELETE | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.microsoftStoreForBusinessApp/containedApps/{id}` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Remove-MgBetaDeviceAppManagementMobileAppAsMicrosoftStoreForBusinessAppContainedApp |
| GET | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.mobileLobApp/contentVersions` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) |  |
| POST | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.mobileLobApp/contentVersions` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) |  |
| GET | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.mobileLobApp/contentVersions/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) |  |
| PATCH | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.mobileLobApp/contentVersions/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) |  |
| DELETE | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.mobileLobApp/contentVersions/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) |  |
| GET | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.windowsUniversalAppX/committedContainedApps` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementMobileAppAsWindowsUniversalAppXCommittedContainedApp, Get-MgBetaDeviceAppManagementMobileAppAsWindowsUniversalAppXCommittedContainedApp |
| POST | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.windowsUniversalAppX/committedContainedApps` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | New-MgDeviceAppManagementMobileAppAsWindowsUniversalAppXCommittedContainedApp, New-MgBetaDeviceAppManagementMobileAppAsWindowsUniversalAppXCommittedContainedApp |
| GET | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.windowsUniversalAppX/committedContainedApps/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementMobileAppAsWindowsUniversalAppXCommittedContainedApp, Get-MgBetaDeviceAppManagementMobileAppAsWindowsUniversalAppXCommittedContainedApp |
| PATCH | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.windowsUniversalAppX/committedContainedApps/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Update-MgDeviceAppManagementMobileAppAsWindowsUniversalAppXCommittedContainedApp, Update-MgBetaDeviceAppManagementMobileAppAsWindowsUniversalAppXCommittedContainedApp |
| DELETE | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.windowsUniversalAppX/committedContainedApps/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Remove-MgDeviceAppManagementMobileAppAsWindowsUniversalAppXCommittedContainedApp, Remove-MgBetaDeviceAppManagementMobileAppAsWindowsUniversalAppXCommittedContainedApp |
| POST | `/deviceAppManagement/mobileApps/{id}/relationships` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) |  |
| GET | `/deviceAppManagement/mobileApps/{id}/relationships/{id}` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) |  |
| PATCH | `/deviceAppManagement/mobileApps/{id}/relationships/{id}` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) |  |
| DELETE | `/deviceAppManagement/mobileApps/{id}/relationships/{id}` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) |  |
| POST | `/deviceAppManagement/mobileApps/{id}/revokeAllLicenses` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) |  |
| POST | `/deviceAppManagement/mobileApps/{id}/revokeDeviceLicense` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) |  |
| POST | `/deviceAppManagement/mobileApps/{id}/revokeUserLicense` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) |  |
| POST | `/deviceAppManagement/mobileApps/{id}/targetAssignments` | beta | Application, Delegated |  |  |  |
| GET | `/deviceAppManagement/mobileApps/{id}/targetAssignments/{id}` | beta | Application, Delegated |  |  |  |
| PATCH | `/deviceAppManagement/mobileApps/{id}/targetAssignments/{id}` | beta | Application, Delegated |  |  |  |
| DELETE | `/deviceAppManagement/mobileApps/{id}/targetAssignments/{id}` | beta | Application, Delegated |  |  |  |
| GET | `/deviceAppManagement/policySets` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementPolicySet |
| POST | `/deviceAppManagement/policySets` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaDeviceAppManagementPolicySet |
| GET | `/deviceAppManagement/policySets/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementPolicySet |
| DELETE | `/deviceAppManagement/policySets/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaDeviceAppManagementPolicySet |
| GET | `/deviceAppManagement/policySets/{id}/assignments` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementPolicySetAssignment |
| POST | `/deviceAppManagement/policySets/{id}/assignments` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaDeviceAppManagementPolicySetAssignment |
| GET | `/deviceAppManagement/policySets/{id}/assignments/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementPolicySetAssignment |
| PATCH | `/deviceAppManagement/policySets/{id}/assignments/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaDeviceAppManagementPolicySetAssignment |
| DELETE | `/deviceAppManagement/policySets/{id}/assignments/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaDeviceAppManagementPolicySetAssignment |
| GET | `/deviceAppManagement/policySets/{id}/items` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementPolicySetItem |
| POST | `/deviceAppManagement/policySets/{id}/items` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaDeviceAppManagementPolicySetItem |
| GET | `/deviceAppManagement/policySets/{id}/items/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementPolicySetItem |
| PATCH | `/deviceAppManagement/policySets/{id}/items/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaDeviceAppManagementPolicySetItem |
| DELETE | `/deviceAppManagement/policySets/{id}/items/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaDeviceAppManagementPolicySetItem |
| POST | `/deviceAppManagement/policySets/{id}/update` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaDeviceAppManagementMultiplePolicySet |
| POST | `/deviceAppManagement/policySets/getPolicySets` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceAppManagement/sideLoadingKeys` | beta | Application, Delegated |  | DeviceManagementServiceConfig.Read.All (Application) |  |
| POST | `/deviceAppManagement/sideLoadingKeys` | beta | Application, Delegated |  | DeviceManagementServiceConfig.ReadWrite.All (Application) |  |
| GET | `/deviceAppManagement/sideLoadingKeys/{id}` | beta | Application, Delegated |  | DeviceManagementServiceConfig.Read.All (Application) |  |
| PATCH | `/deviceAppManagement/sideLoadingKeys/{id}` | beta | Application, Delegated |  | DeviceManagementServiceConfig.ReadWrite.All (Application) |  |
| DELETE | `/deviceAppManagement/sideLoadingKeys/{id}` | beta | Application, Delegated |  | DeviceManagementServiceConfig.ReadWrite.All (Application) |  |
| GET | `/deviceAppManagement/symantecCodeSigningCertificate` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Get-MgBetaDeviceAppManagementSymantecCodeSigningCertificate |
| PATCH | `/deviceAppManagement/symantecCodeSigningCertificate` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Update-MgBetaDeviceAppManagementSymantecCodeSigningCertificate |
| POST | `/deviceAppManagement/syncMicrosoftStoreForBusinessApps` | v1.0, beta | Application, Delegated | Application, Delegated |  | Sync-MgDeviceAppManagementMicrosoftStoreForBusinessApp, Sync-MgBetaDeviceAppManagementMicrosoftStoreForBusinessApp |
| GET | `/deviceAppManagement/targetedManagedAppConfigurations/{id}` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementTargetedManagedAppConfiguration |
| DELETE | `/deviceAppManagement/targetedManagedAppConfigurations/{id}` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Remove-MgBetaDeviceAppManagementTargetedManagedAppConfiguration |
| GET | `/deviceAppManagement/targetedManagedAppConfigurations/{id}/apps` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementTargetedManagedAppConfigurationApp |
| POST | `/deviceAppManagement/targetedManagedAppConfigurations/{id}/apps` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | New-MgBetaDeviceAppManagementTargetedManagedAppConfigurationApp |
| GET | `/deviceAppManagement/targetedManagedAppConfigurations/{id}/apps/{id}` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementTargetedManagedAppConfigurationApp |
| PATCH | `/deviceAppManagement/targetedManagedAppConfigurations/{id}/apps/{id}` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Update-MgBetaDeviceAppManagementTargetedManagedAppConfigurationApp |
| DELETE | `/deviceAppManagement/targetedManagedAppConfigurations/{id}/apps/{id}` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Remove-MgBetaDeviceAppManagementTargetedManagedAppConfigurationApp |
| POST | `/deviceAppManagement/targetedManagedAppConfigurations/{id}/assign` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Set-MgBetaDeviceAppManagementTargetedManagedAppConfiguration |
| GET | `/deviceAppManagement/targetedManagedAppConfigurations/{id}/assignments` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementTargetedManagedAppConfigurationAssignment |
| GET | `/deviceAppManagement/targetedManagedAppConfigurations/{id}/assignments/{id}` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementTargetedManagedAppConfigurationAssignment |
| PATCH | `/deviceAppManagement/targetedManagedAppConfigurations/{id}/assignments/{id}` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Update-MgBetaDeviceAppManagementTargetedManagedAppConfigurationAssignment |
| DELETE | `/deviceAppManagement/targetedManagedAppConfigurations/{id}/assignments/{id}` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Remove-MgBetaDeviceAppManagementTargetedManagedAppConfigurationAssignment |
| GET | `/deviceAppManagement/targetedManagedAppConfigurations/{id}/deploymentSummary` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementTargetedManagedAppConfigurationDeploymentSummary |
| PATCH | `/deviceAppManagement/targetedManagedAppConfigurations/{id}/deploymentSummary` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Update-MgBetaDeviceAppManagementTargetedManagedAppConfigurationDeploymentSummary |
| GET | `/deviceAppManagement/targetedManagedAppConfigurations/{id}/settings` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementTargetedManagedAppConfigurationSetting |
| POST | `/deviceAppManagement/targetedManagedAppConfigurations/{id}/settings` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaDeviceAppManagementTargetedManagedAppConfigurationSetting |
| GET | `/deviceAppManagement/targetedManagedAppConfigurations/{id}/settings/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementTargetedManagedAppConfigurationSetting |
| PATCH | `/deviceAppManagement/targetedManagedAppConfigurations/{id}/settings/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaDeviceAppManagementTargetedManagedAppConfigurationSetting |
| DELETE | `/deviceAppManagement/targetedManagedAppConfigurations/{id}/settings/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaDeviceAppManagementTargetedManagedAppConfigurationSetting |
| GET | `/deviceAppManagement/targetedManagedAppConfigurations/{id}/settings/{id}/settingDefinitions` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementTargetedManagedAppConfigurationSettingDefinition |
| POST | `/deviceAppManagement/targetedManagedAppConfigurations/{id}/settings/{id}/settingDefinitions` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceAppManagement/targetedManagedAppConfigurations/{id}/settings/{id}/settingDefinitions/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementTargetedManagedAppConfigurationSettingDefinition |
| PATCH | `/deviceAppManagement/targetedManagedAppConfigurations/{id}/settings/{id}/settingDefinitions/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/deviceAppManagement/targetedManagedAppConfigurations/{id}/settings/{id}/settingDefinitions/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceAppManagement/targetedManagedAppConfigurations/{id}/targetApps` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Invoke-MgBetaTargetDeviceAppManagementTargetedManagedAppConfigurationApp |
| GET | `/deviceappmanagement/vpptokens` | v1.0, beta | Application, Delegated |  | DeviceManagementServiceConfig.Read.All (Application) | Get-MgDeviceAppManagementVppToken, Get-MgBetaDeviceAppManagementVppToken |
| POST | `/deviceappmanagement/vpptokens` | v1.0, beta | Application, Delegated |  | DeviceManagementServiceConfig.ReadWrite.All (Application) | New-MgDeviceAppManagementVppToken, New-MgBetaDeviceAppManagementVppToken |
| GET | `/deviceappmanagement/vpptokens/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementServiceConfig.Read.All (Application) | Get-MgDeviceAppManagementVppToken, Get-MgBetaDeviceAppManagementVppToken |
| PATCH | `/deviceappmanagement/vpptokens/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementServiceConfig.ReadWrite.All (Application) | Update-MgDeviceAppManagementVppToken, Update-MgBetaDeviceAppManagementVppToken |
| DELETE | `/deviceappmanagement/vpptokens/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementServiceConfig.ReadWrite.All (Application) | Remove-MgDeviceAppManagementVppToken, Remove-MgBetaDeviceAppManagementVppToken |
| POST | `/deviceappmanagement/vpptokens/{id}/revokelicenses` | beta | Application, Delegated |  | DeviceManagementServiceConfig.ReadWrite.All (Application) | Revoke-MgBetaDeviceAppManagementVppTokenLicense |
| POST | `/deviceappmanagement/vpptokens/{id}/synclicenses` | v1.0, beta | Application, Delegated |  | DeviceManagementServiceConfig.ReadWrite.All (Application) | Sync-MgDeviceAppManagementVppTokenLicense, Sync-MgBetaDeviceAppManagementVppTokenLicense |
| GET | `/deviceAppManagement/vppTokens/getLicensesForApp` | beta | Application, Delegated |  | DeviceManagementServiceConfig.Read.All (Application) |  |
| POST | `/deviceappmanagement/vpptokens/synclicensecounts` | beta | Application, Delegated |  | DeviceManagementServiceConfig.ReadWrite.All (Application) | Sync-MgBetaDeviceAppManagementVppTokenLicenseCount |
| GET | `/deviceappmanagement/windowsinformationprotectiondeviceregistrations` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementWindowsInformationProtectionDeviceRegistration |
| POST | `/deviceAppManagement/windowsInformationProtectionDeviceRegistrations` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaDeviceAppManagementWindowsInformationProtectionDeviceRegistration |
| GET | `/deviceAppManagement/windowsInformationProtectionDeviceRegistrations/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementWindowsInformationProtectionDeviceRegistration |
| PATCH | `/deviceAppManagement/windowsInformationProtectionDeviceRegistrations/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaDeviceAppManagementWindowsInformationProtectionDeviceRegistration |
| DELETE | `/deviceAppManagement/windowsInformationProtectionDeviceRegistrations/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaDeviceAppManagementWindowsInformationProtectionDeviceRegistration |
| POST | `/deviceappmanagement/windowsinformationprotectiondeviceregistrations/{id}/wipe` | beta | Application, Delegated | Application, Delegated |  | Clear-MgBetaDeviceAppManagementWindowsInformationProtectionDeviceRegistration |
| GET | `/deviceappmanagement/windowsinformationprotectionpolicies` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementWindowsInformationProtectionPolicy, Get-MgBetaDeviceAppManagementWindowsInformationProtectionPolicy |
| POST | `/deviceappmanagement/windowsinformationprotectionpolicies` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | New-MgDeviceAppManagementWindowsInformationProtectionPolicy, New-MgBetaDeviceAppManagementWindowsInformationProtectionPolicy |
| GET | `/deviceappmanagement/windowsinformationprotectionpolicies/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementWindowsInformationProtectionPolicy, Get-MgBetaDeviceAppManagementWindowsInformationProtectionPolicy |
| PATCH | `/deviceappmanagement/windowsinformationprotectionpolicies/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Update-MgDeviceAppManagementWindowsInformationProtectionPolicy, Update-MgBetaDeviceAppManagementWindowsInformationProtectionPolicy |
| DELETE | `/deviceappmanagement/windowsinformationprotectionpolicies/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Remove-MgDeviceAppManagementWindowsInformationProtectionPolicy, Remove-MgBetaDeviceAppManagementWindowsInformationProtectionPolicy |
| GET | `/deviceAppManagement/windowsInformationProtectionPolicies/{id}/assignments` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementWindowsInformationProtectionPolicyAssignment |
| GET | `/deviceAppManagement/windowsInformationProtectionPolicies/{id}/assignments/{id}` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementWindowsInformationProtectionPolicyAssignment |
| PATCH | `/deviceAppManagement/windowsInformationProtectionPolicies/{id}/assignments/{id}` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Update-MgBetaDeviceAppManagementWindowsInformationProtectionPolicyAssignment |
| DELETE | `/deviceAppManagement/windowsInformationProtectionPolicies/{id}/assignments/{id}` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Remove-MgBetaDeviceAppManagementWindowsInformationProtectionPolicyAssignment |
| POST | `/deviceappmanagement/windowsinformationprotectionpolicies/{id}/exemptapplockerfiles` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | New-MgDeviceAppManagementWindowsInformationProtectionPolicyExemptAppLockerFile, New-MgBetaDeviceAppManagementWindowsInformationProtectionPolicyExemptAppLockerFile |
| GET | `/deviceAppManagement/windowsInformationProtectionPolicies/{id}/exemptAppLockerFiles` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementWindowsInformationProtectionPolicyExemptAppLockerFile |
| DELETE | `/deviceappmanagement/windowsinformationprotectionpolicies/{id}/exemptapplockerfiles/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Remove-MgDeviceAppManagementWindowsInformationProtectionPolicyExemptAppLockerFile, Remove-MgBetaDeviceAppManagementWindowsInformationProtectionPolicyExemptAppLockerFile |
| GET | `/deviceAppManagement/windowsInformationProtectionPolicies/{id}/exemptAppLockerFiles/{id}` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementWindowsInformationProtectionPolicyExemptAppLockerFile |
| PATCH | `/deviceAppManagement/windowsInformationProtectionPolicies/{id}/exemptAppLockerFiles/{id}` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Update-MgBetaDeviceAppManagementWindowsInformationProtectionPolicyExemptAppLockerFile |
| POST | `/deviceappmanagement/windowsinformationprotectionpolicies/{id}/protectedapplockerfiles` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | New-MgDeviceAppManagementWindowsInformationProtectionPolicyProtectedAppLockerFile, New-MgBetaDeviceAppManagementWindowsInformationProtectionPolicyProtectedAppLockerFile |
| GET | `/deviceAppManagement/windowsInformationProtectionPolicies/{id}/protectedAppLockerFiles` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementWindowsInformationProtectionPolicyProtectedAppLockerFile |
| DELETE | `/deviceappmanagement/windowsinformationprotectionpolicies/{id}/protectedapplockerfiles/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Remove-MgDeviceAppManagementWindowsInformationProtectionPolicyProtectedAppLockerFile, Remove-MgBetaDeviceAppManagementWindowsInformationProtectionPolicyProtectedAppLockerFile |
| GET | `/deviceAppManagement/windowsInformationProtectionPolicies/{id}/protectedAppLockerFiles/{id}` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementWindowsInformationProtectionPolicyProtectedAppLockerFile |
| PATCH | `/deviceAppManagement/windowsInformationProtectionPolicies/{id}/protectedAppLockerFiles/{id}` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Update-MgBetaDeviceAppManagementWindowsInformationProtectionPolicyProtectedAppLockerFile |
| GET | `/deviceappmanagement/windowsinformationprotectionwipeactions` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementWindowsInformationProtectionWipeAction |
| POST | `/deviceAppManagement/windowsInformationProtectionWipeActions` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaDeviceAppManagementWindowsInformationProtectionWipeAction |
| DELETE | `/deviceappmanagement/windowsinformationprotectionwipeactions/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaDeviceAppManagementWindowsInformationProtectionWipeAction |
| GET | `/deviceAppManagement/windowsInformationProtectionWipeActions/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementWindowsInformationProtectionWipeAction |
| PATCH | `/deviceAppManagement/windowsInformationProtectionWipeActions/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaDeviceAppManagementWindowsInformationProtectionWipeAction |
| GET | `/deviceappmanagement/windowsmanagedappprotections` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementWindowsManagedAppProtection |
| POST | `/deviceappmanagement/windowsmanagedappprotections` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaDeviceAppManagementWindowsManagedAppProtection |
| PATCH | `/deviceappmanagement/windowsmanagedappprotections/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaDeviceAppManagementWindowsManagedAppProtection |
| GET | `/deviceAppManagement/windowsManagedAppProtections/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementWindowsManagedAppProtection |
| DELETE | `/deviceAppManagement/windowsManagedAppProtections/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaDeviceAppManagementWindowsManagedAppProtection |
| GET | `/deviceAppManagement/windowsManagedAppProtections/{id}/apps` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementWindowsManagedAppProtectionApp |
| POST | `/deviceAppManagement/windowsManagedAppProtections/{id}/apps` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaDeviceAppManagementWindowsManagedAppProtectionApp |
| GET | `/deviceAppManagement/windowsManagedAppProtections/{id}/apps/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementWindowsManagedAppProtectionApp |
| PATCH | `/deviceAppManagement/windowsManagedAppProtections/{id}/apps/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaDeviceAppManagementWindowsManagedAppProtectionApp |
| DELETE | `/deviceAppManagement/windowsManagedAppProtections/{id}/apps/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaDeviceAppManagementWindowsManagedAppProtectionApp |
| POST | `/deviceAppManagement/windowsManagedAppProtections/{id}/assign` | beta | Application, Delegated | Application, Delegated |  | Set-MgBetaDeviceAppManagementWindowsManagedAppProtection |
| GET | `/deviceAppManagement/windowsManagedAppProtections/{id}/assignments` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceAppManagementWindowsManagedAppProtectionAssignment |
| GET | `/deviceAppManagement/windowsManagedAppProtections/{id}/assignments/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementWindowsManagedAppProtectionAssignment |
| PATCH | `/deviceAppManagement/windowsManagedAppProtections/{id}/assignments/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaDeviceAppManagementWindowsManagedAppProtectionAssignment |
| DELETE | `/deviceAppManagement/windowsManagedAppProtections/{id}/assignments/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaDeviceAppManagementWindowsManagedAppProtectionAssignment |
| GET | `/deviceAppManagement/windowsManagedAppProtections/{id}/deploymentSummary` | beta | Application, Delegated |  |  | Get-MgBetaDeviceAppManagementWindowsManagedAppProtectionDeploymentSummary |
| PATCH | `/deviceAppManagement/windowsManagedAppProtections/{id}/deploymentSummary` | beta | Application, Delegated |  |  | Update-MgBetaDeviceAppManagementWindowsManagedAppProtectionDeploymentSummary |
| POST | `/deviceAppManagement/windowsManagedAppProtections/{id}/targetApps` | beta | Application, Delegated | Application, Delegated |  | Invoke-MgBetaTargetDeviceAppManagementWindowsManagedAppProtectionApp |
| GET | `/deviceappmanagement/windowsmanagementapp` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementWindowsManagementApp |
| PATCH | `/deviceAppManagement/windowsManagementApp` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceappmanagement/windowsmanagementapp/healthstates` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceAppManagement/windowsManagementApp/healthStates` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceAppManagement/windowsManagementApp/healthStates/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/deviceAppManagement/windowsManagementApp/healthStates/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/deviceAppManagement/windowsManagementApp/healthStates/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devicemanagement` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceManagement, Get-MgBetaDeviceManagement |
| PATCH | `/devicemanagement` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Update-MgDeviceManagement, Update-MgBetaDeviceManagement |
| GET | `/deviceManagement/advancedThreatProtectionOnboardingStateSummary` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementAdvancedThreatProtectionOnboardingStateSummary |
| PATCH | `/deviceManagement/advancedThreatProtectionOnboardingStateSummary` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaDeviceManagementAdvancedThreatProtectionOnboardingStateSummary |
| GET | `/deviceManagement/advancedThreatProtectionOnboardingStateSummary/advancedThreatProtectionOnboardingDeviceSettingStates` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementAdvancedThreatProtectionOnboardingStateSummaryAdvancedThreatProtectionOnboardingDeviceSettingState |
| POST | `/deviceManagement/advancedThreatProtectionOnboardingStateSummary/advancedThreatProtectionOnboardingDeviceSettingStates` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaDeviceManagementAdvancedThreatProtectionOnboardingStateSummaryAdvancedThreatProtectionOnboardingDeviceSettingState |
| GET | `/deviceManagement/advancedThreatProtectionOnboardingStateSummary/advancedThreatProtectionOnboardingDeviceSettingStates/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementAdvancedThreatProtectionOnboardingStateSummaryAdvancedThreatProtectionOnboardingDeviceSettingState |
| PATCH | `/deviceManagement/advancedThreatProtectionOnboardingStateSummary/advancedThreatProtectionOnboardingDeviceSettingStates/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaDeviceManagementAdvancedThreatProtectionOnboardingStateSummaryAdvancedThreatProtectionOnboardingDeviceSettingState |
| DELETE | `/deviceManagement/advancedThreatProtectionOnboardingStateSummary/advancedThreatProtectionOnboardingDeviceSettingStates/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaDeviceManagementAdvancedThreatProtectionOnboardingStateSummaryAdvancedThreatProtectionOnboardingDeviceSettingState |
| GET | `/deviceManagement/androidAppConfigurationSchema` | beta | Application, Delegated |  |  |  |
| PATCH | `/deviceManagement/androidAppConfigurationSchema` | beta | Application, Delegated |  |  |  |
| POST | `/deviceManagement/androidAppConfigurationSchema/retrieveSchema` | beta | Application, Delegated |  |  |  |
| GET | `/deviceManagement/androidDeviceOwnerEnrollmentProfiles` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementAndroidDeviceOwnerEnrollmentProfile |
| POST | `/deviceManagement/androidDeviceOwnerEnrollmentProfiles` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaDeviceManagementAndroidDeviceOwnerEnrollmentProfile |
| GET | `/deviceManagement/androidDeviceOwnerEnrollmentProfiles/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementAndroidDeviceOwnerEnrollmentProfile |
| PATCH | `/deviceManagement/androidDeviceOwnerEnrollmentProfiles/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaDeviceManagementAndroidDeviceOwnerEnrollmentProfile |
| DELETE | `/deviceManagement/androidDeviceOwnerEnrollmentProfiles/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaDeviceManagementAndroidDeviceOwnerEnrollmentProfile |
| POST | `/deviceManagement/androidDeviceOwnerEnrollmentProfiles/{id}/createToken` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaDeviceManagementAndroidDeviceOwnerEnrollmentProfileToken |
| POST | `/deviceManagement/androidDeviceOwnerEnrollmentProfiles/{id}/revokeToken` | beta | Application, Delegated | Application, Delegated |  | Revoke-MgBetaDeviceManagementAndroidDeviceOwnerEnrollmentProfileToken |
| POST | `/deviceManagement/androidDeviceOwnerEnrollmentProfiles/{id}/setEnrollmentTimeDeviceMembershipTarget` | beta | Application, Delegated |  |  | Set-MgBetaDeviceManagementAndroidDeviceOwnerEnrollmentProfileEnrollmentTimeDeviceMembershipTarget |
| GET | `/deviceManagement/androidForWorkAppConfigurationSchemas` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementAndroidForWorkAppConfigurationSchema |
| POST | `/deviceManagement/androidForWorkAppConfigurationSchemas` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaDeviceManagementAndroidForWorkAppConfigurationSchema |
| GET | `/deviceManagement/androidForWorkAppConfigurationSchemas/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementAndroidForWorkAppConfigurationSchema |
| PATCH | `/deviceManagement/androidForWorkAppConfigurationSchemas/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaDeviceManagementAndroidForWorkAppConfigurationSchema |
| DELETE | `/deviceManagement/androidForWorkAppConfigurationSchemas/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaDeviceManagementAndroidForWorkAppConfigurationSchema |
| GET | `/deviceManagement/androidForWorkEnrollmentProfiles` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementAndroidForWorkEnrollmentProfile |
| POST | `/deviceManagement/androidForWorkEnrollmentProfiles` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaDeviceManagementAndroidForWorkEnrollmentProfile |
| GET | `/deviceManagement/androidForWorkEnrollmentProfiles/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementAndroidForWorkEnrollmentProfile |
| PATCH | `/deviceManagement/androidForWorkEnrollmentProfiles/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaDeviceManagementAndroidForWorkEnrollmentProfile |
| DELETE | `/deviceManagement/androidForWorkEnrollmentProfiles/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaDeviceManagementAndroidForWorkEnrollmentProfile |
| POST | `/deviceManagement/androidForWorkEnrollmentProfiles/{id}/createToken` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaDeviceManagementAndroidForWorkEnrollmentProfileToken |
| POST | `/deviceManagement/androidForWorkEnrollmentProfiles/{id}/revokeToken` | beta | Application, Delegated | Application, Delegated |  | Revoke-MgBetaDeviceManagementAndroidForWorkEnrollmentProfileToken |
| GET | `/deviceManagement/androidForWorkSettings` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementAndroidForWorkSetting |
| PATCH | `/deviceManagement/androidForWorkSettings` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaDeviceManagementAndroidForWorkSetting |
| POST | `/deviceManagement/androidForWorkSettings/completeSignup` | beta | Application, Delegated | Application, Delegated |  | Complete-MgBetaDeviceManagementAndroidForWorkSettingSignup |
| POST | `/deviceManagement/androidForWorkSettings/requestSignupUrl` | beta | Application, Delegated | Application, Delegated |  | Request-MgBetaDeviceManagementAndroidForWorkSettingSignupUrl |
| POST | `/deviceManagement/androidForWorkSettings/syncApps` | beta | Application, Delegated | Application, Delegated |  | Sync-MgBetaDeviceManagementAndroidForWorkSettingApp |
| POST | `/deviceManagement/androidForWorkSettings/unbind` | beta | Application, Delegated | Application, Delegated |  | Invoke-MgBetaUnbindDeviceManagementAndroidForWorkSetting |
| GET | `/deviceManagement/androidManagedStoreAccountEnterpriseSettings` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementAndroidManagedStoreAccountEnterpriseSetting |
| PATCH | `/deviceManagement/androidManagedStoreAccountEnterpriseSettings` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaDeviceManagementAndroidManagedStoreAccountEnterpriseSetting |
| POST | `/deviceManagement/androidManagedStoreAccountEnterpriseSettings/addApps` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Add-MgBetaDeviceManagementAndroidManagedStoreAccountEnterpriseSettingApp |
| POST | `/deviceManagement/androidManagedStoreAccountEnterpriseSettings/approveApps` | beta | Application, Delegated | Application, Delegated |  | Approve-MgBetaDeviceManagementAndroidManagedStoreAccountEnterpriseSettingApp |
| POST | `/deviceManagement/androidManagedStoreAccountEnterpriseSettings/completeSignup` | beta | Application, Delegated | Application, Delegated |  | Complete-MgBetaDeviceManagementAndroidManagedStoreAccountEnterpriseSettingSignup |
| POST | `/deviceManagement/androidManagedStoreAccountEnterpriseSettings/createGooglePlayWebToken` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaDeviceManagementAndroidManagedStoreAccountEnterpriseSettingGooglePlayWebToken |
| POST | `/devicemanagement/androidmanagedstoreaccountenterprisesettings/createzerotouchwebtoken` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaDeviceManagementAndroidManagedStoreAccountEnterpriseSettingZeroTouchWebToken |
| POST | `/deviceManagement/androidManagedStoreAccountEnterpriseSettings/requestEnterpriseUpgradeUrl` | beta | Application, Delegated |  |  | Request-MgBetaDeviceManagementAndroidManagedStoreAccountEnterpriseSettingEnterpriseUpgradeUrl |
| POST | `/deviceManagement/androidManagedStoreAccountEnterpriseSettings/requestSignupUrl` | beta | Application, Delegated | Application, Delegated |  | Request-MgBetaDeviceManagementAndroidManagedStoreAccountEnterpriseSettingSignupUrl |
| GET | `/deviceManagement/androidManagedStoreAccountEnterpriseSettings/retrieveStoreLayout` | beta | Application, Delegated |  |  | Get-MgBetaDeviceManagementAndroidManagedStoreAccountEnterpriseSettingStoreLayout |
| POST | `/deviceManagement/androidManagedStoreAccountEnterpriseSettings/setAndroidDeviceOwnerFullyManagedEnrollmentState` | beta | Application, Delegated | Application, Delegated |  | Set-MgBetaDeviceManagementAndroidManagedStoreAccountEnterpriseSettingAndroidDeviceOwnerFullyManagedEnrollmentState |
| POST | `/deviceManagement/androidManagedStoreAccountEnterpriseSettings/setStoreLayout` | beta | Application, Delegated |  |  | Set-MgBetaDeviceManagementAndroidManagedStoreAccountEnterpriseSettingStoreLayout |
| POST | `/deviceManagement/androidManagedStoreAccountEnterpriseSettings/syncApps` | beta | Application, Delegated | Application, Delegated |  | Sync-MgBetaDeviceManagementAndroidManagedStoreAccountEnterpriseSettingApp |
| POST | `/deviceManagement/androidManagedStoreAccountEnterpriseSettings/unbind` | beta | Application, Delegated | Application, Delegated |  | Invoke-MgBetaUnbindDeviceManagementAndroidManagedStoreAccountEnterpriseSetting |
| GET | `/deviceManagement/androidManagedStoreAppConfigurationSchemas` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementAndroidManagedStoreAppConfigurationSchema |
| POST | `/deviceManagement/androidManagedStoreAppConfigurationSchemas` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaDeviceManagementAndroidManagedStoreAppConfigurationSchema |
| GET | `/deviceManagement/androidManagedStoreAppConfigurationSchemas/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementAndroidManagedStoreAppConfigurationSchema |
| PATCH | `/deviceManagement/androidManagedStoreAppConfigurationSchemas/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaDeviceManagementAndroidManagedStoreAppConfigurationSchema |
| DELETE | `/deviceManagement/androidManagedStoreAppConfigurationSchemas/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaDeviceManagementAndroidManagedStoreAppConfigurationSchema |
| GET | `/devicemanagement/applepushnotificationcertificate` | v1.0, beta | Application, Delegated |  | DeviceManagementServiceConfig.ReadWrite.All (Application) | Get-MgDeviceManagementApplePushNotificationCertificate, Get-MgBetaDeviceManagementApplePushNotificationCertificate |
| PATCH | `/devicemanagement/applepushnotificationcertificate` | v1.0, beta | Application, Delegated |  | DeviceManagementServiceConfig.ReadWrite.All (Application) | Update-MgDeviceManagementApplePushNotificationCertificate, Update-MgBetaDeviceManagementApplePushNotificationCertificate |
| GET | `/devicemanagement/applepushnotificationcertificate/downloadapplepushnotificationcertificatesigningrequest` | v1.0, beta | Application, Delegated |  | DeviceManagementServiceConfig.ReadWrite.All (Application) | Invoke-MgDownloadDeviceManagementApplePushNotificationCertificateApplePushNotificationCertificateSigningRequest |
| POST | `/devicemanagement/applepushnotificationcertificate/generateapplepushnotificationcertificatesigningrequest` | beta | Application, Delegated |  | DeviceManagementServiceConfig.ReadWrite.All (Application) |  |
| GET | `/deviceManagement/appleUserInitiatedEnrollmentProfiles/{id}/assignments/{id}` | beta | Application, Delegated |  | DeviceManagementServiceConfig.Read.All (Application) | Get-MgBetaDeviceManagementAppleUserInitiatedEnrollmentProfileAssignment |
| PATCH | `/deviceManagement/appleUserInitiatedEnrollmentProfiles/{id}/assignments/{id}` | beta | Application, Delegated |  | DeviceManagementServiceConfig.ReadWrite.All (Application) | Update-MgBetaDeviceManagementAppleUserInitiatedEnrollmentProfileAssignment |
| GET | `/deviceManagement/assignmentFilters` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementAssignmentFilter |
| POST | `/deviceManagement/assignmentFilters` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaDeviceManagementAssignmentFilter |
| GET | `/deviceManagement/assignmentFilters/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementAssignmentFilter |
| PATCH | `/deviceManagement/assignmentFilters/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaDeviceManagementAssignmentFilter |
| DELETE | `/deviceManagement/assignmentFilters/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaDeviceManagementAssignmentFilter |

2300 more APIs are listed in https://graphpermissions.merill.net/data/graph-permissions.json

## Data it exposes

- [agentUser](https://learn.microsoft.com/graph/api/resources/agentuser?view=graph-rest-1.0)
- [androidAppConfigurationSchema](https://learn.microsoft.com/graph/api/resources/intune-androidforwork-androidappconfigurationschema?view=graph-rest-1.0)
- [intune-androidforwork-androiddeviceownerenrollmentmode](https://learn.microsoft.com/graph/api/resources/intune-androidforwork-androiddeviceownerenrollmentmode?view=graph-rest-1.0)
- [androidDeviceOwnerEnrollmentProfile](https://learn.microsoft.com/graph/api/resources/intune-androidforwork-androiddeviceownerenrollmentprofile?view=graph-rest-1.0)
- [intune-androidforwork-androiddeviceownerenrollmenttokentype](https://learn.microsoft.com/graph/api/resources/intune-androidforwork-androiddeviceownerenrollmenttokentype?view=graph-rest-1.0)
- [androidEnrollmentCompanyCode](https://learn.microsoft.com/graph/api/resources/intune-androidforwork-androidenrollmentcompanycode?view=graph-rest-1.0)
- [androidForWorkAppConfigurationSchema](https://learn.microsoft.com/graph/api/resources/intune-androidforwork-androidforworkappconfigurationschema?view=graph-rest-1.0)
- [androidForWorkAppConfigurationSchemaItem](https://learn.microsoft.com/graph/api/resources/intune-androidforwork-androidforworkappconfigurationschemaitem?view=graph-rest-1.0)
- [intune-androidforwork-androidforworkbindstatus](https://learn.microsoft.com/graph/api/resources/intune-androidforwork-androidforworkbindstatus?view=graph-rest-1.0)
- [androidForWorkEnrollmentProfile](https://learn.microsoft.com/graph/api/resources/intune-androidforwork-androidforworkenrollmentprofile?view=graph-rest-1.0)
- [intune-androidforwork-androidforworkenrollmenttarget](https://learn.microsoft.com/graph/api/resources/intune-androidforwork-androidforworkenrollmenttarget?view=graph-rest-1.0)
- [androidForWorkSettings](https://learn.microsoft.com/graph/api/resources/intune-androidforwork-androidforworksettings?view=graph-rest-1.0)
- [intune-androidforwork-androidforworksyncstatus](https://learn.microsoft.com/graph/api/resources/intune-androidforwork-androidforworksyncstatus?view=graph-rest-1.0)
- [intune-androidforwork-androidmanagedstoreaccountappsyncstatus](https://learn.microsoft.com/graph/api/resources/intune-androidforwork-androidmanagedstoreaccountappsyncstatus?view=graph-rest-1.0)
- [intune-androidforwork-androidmanagedstoreaccountbindstatus](https://learn.microsoft.com/graph/api/resources/intune-androidforwork-androidmanagedstoreaccountbindstatus?view=graph-rest-1.0)
- [intune-androidforwork-androidmanagedstoreaccountenrollmenttarget](https://learn.microsoft.com/graph/api/resources/intune-androidforwork-androidmanagedstoreaccountenrollmenttarget?view=graph-rest-1.0)
- [androidManagedStoreAccountEnterpriseSettings](https://learn.microsoft.com/graph/api/resources/intune-androidforwork-androidmanagedstoreaccountenterprisesettings?view=graph-rest-1.0)
- [androidManagedStoreAppConfigurationSchema](https://learn.microsoft.com/graph/api/resources/intune-androidforwork-androidmanagedstoreappconfigurationschema?view=graph-rest-1.0)
- [androidManagedStoreAppConfigurationSchemaItem](https://learn.microsoft.com/graph/api/resources/intune-androidforwork-androidmanagedstoreappconfigurationschemaitem?view=graph-rest-1.0)
- [intune-androidforwork-androidmanagedstorelayouttype](https://learn.microsoft.com/graph/api/resources/intune-androidforwork-androidmanagedstorelayouttype?view=graph-rest-1.0)
- [intune-androidforwork-aospwifisecuritytype](https://learn.microsoft.com/graph/api/resources/intune-androidforwork-aospwifisecuritytype?view=graph-rest-1.0)
- [appConfigurationSchemaItemType](https://learn.microsoft.com/graph/api/resources/intune-androidforwork-appconfigurationschemaitemtype?view=graph-rest-1.0)
- [appConfigurationSchemaRequestDetail](https://learn.microsoft.com/graph/api/resources/intune-androidforwork-appconfigurationschemarequestdetail?view=graph-rest-1.0)
- [intune-androidforwork-managedgoogleplayenterprisetype](https://learn.microsoft.com/graph/api/resources/intune-androidforwork-managedgoogleplayenterprisetype?view=graph-rest-1.0)
- [deviceManagementReports](https://learn.microsoft.com/graph/api/resources/intune-androidfotaservice-devicemanagementreports?view=graph-rest-1.0)
- [zebraFotaArtifact](https://learn.microsoft.com/graph/api/resources/intune-androidfotaservice-zebrafotaartifact?view=graph-rest-1.0)
- [androidLobApp](https://learn.microsoft.com/graph/api/resources/intune-apps-androidlobapp?view=graph-rest-1.0)
- [androidMinimumOperatingSystem](https://learn.microsoft.com/graph/api/resources/intune-apps-androidminimumoperatingsystem?view=graph-rest-1.0)
- [androidStoreApp](https://learn.microsoft.com/graph/api/resources/intune-apps-androidstoreapp?view=graph-rest-1.0)
- [appConfigurationSettingItem](https://learn.microsoft.com/graph/api/resources/intune-apps-appconfigurationsettingitem?view=graph-rest-1.0)
- [intune-apps-certificatestatus](https://learn.microsoft.com/graph/api/resources/intune-apps-certificatestatus?view=graph-rest-1.0)
- [deviceAndAppManagementDeploymentAssignment](https://learn.microsoft.com/graph/api/resources/intune-apps-deviceandappmanagementdeploymentassignment?view=graph-rest-1.0)
- [deviceAndAppManagementPayloadAssignment](https://learn.microsoft.com/graph/api/resources/intune-apps-deviceandappmanagementpayloadassignment?view=graph-rest-1.0)
- [enterpriseCodeSigningCertificate](https://learn.microsoft.com/graph/api/resources/intune-apps-enterprisecodesigningcertificate?view=graph-rest-1.0)
- [fileEncryptionInfo](https://learn.microsoft.com/graph/api/resources/intune-apps-fileencryptioninfo?view=graph-rest-1.0)
- [iosDeviceType](https://learn.microsoft.com/graph/api/resources/intune-apps-iosdevicetype?view=graph-rest-1.0)
- [iosiPadOSWebClip](https://learn.microsoft.com/graph/api/resources/intune-apps-iosipadoswebclip?view=graph-rest-1.0)
- [iosLobAppProvisioningConfigurationAssignment](https://learn.microsoft.com/graph/api/resources/intune-apps-ioslobappprovisioningconfigurationassignment?view=graph-rest-1.0)
- [iosMinimumOperatingSystem](https://learn.microsoft.com/graph/api/resources/intune-apps-iosminimumoperatingsystem?view=graph-rest-1.0)
- [iosMobileAppConfiguration](https://learn.microsoft.com/graph/api/resources/intune-apps-iosmobileappconfiguration?view=graph-rest-1.0)
- [iosStoreApp](https://learn.microsoft.com/graph/api/resources/intune-apps-iosstoreapp?view=graph-rest-1.0)
- [iosVppApp](https://learn.microsoft.com/graph/api/resources/intune-apps-iosvppapp?view=graph-rest-1.0)
- [iosVppAppAssignedDeviceLicense](https://learn.microsoft.com/graph/api/resources/intune-apps-iosvppappassigneddevicelicense?view=graph-rest-1.0)
- [iosVppAppAssignedLicense](https://learn.microsoft.com/graph/api/resources/intune-apps-iosvppappassignedlicense?view=graph-rest-1.0)
- [iosVppAppAssignedUserLicense](https://learn.microsoft.com/graph/api/resources/intune-apps-iosvppappassigneduserlicense?view=graph-rest-1.0)
- [macOSDmgApp](https://learn.microsoft.com/graph/api/resources/intune-apps-macosdmgapp?view=graph-rest-1.0)
- [macOSIncludedApp](https://learn.microsoft.com/graph/api/resources/intune-apps-macosincludedapp?view=graph-rest-1.0)
- [macOSLobApp](https://learn.microsoft.com/graph/api/resources/intune-apps-macoslobapp?view=graph-rest-1.0)
- [macOSLobChildApp](https://learn.microsoft.com/graph/api/resources/intune-apps-macoslobchildapp?view=graph-rest-1.0)
- [macOSMicrosoftDefenderApp](https://learn.microsoft.com/graph/api/resources/intune-apps-macosmicrosoftdefenderapp?view=graph-rest-1.0)
- [macOSMicrosoftEdgeApp](https://learn.microsoft.com/graph/api/resources/intune-apps-macosmicrosoftedgeapp?view=graph-rest-1.0)
- [macOSMinimumOperatingSystem](https://learn.microsoft.com/graph/api/resources/intune-apps-macosminimumoperatingsystem?view=graph-rest-1.0)
- [macOSOfficeSuiteApp](https://learn.microsoft.com/graph/api/resources/intune-apps-macosofficesuiteapp?view=graph-rest-1.0)
- [macOsVppAppAssignedLicense](https://learn.microsoft.com/graph/api/resources/intune-apps-macosvppappassignedlicense?view=graph-rest-1.0)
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
- [mobileAppProvisioningConfigGroupAssignment](https://learn.microsoft.com/graph/api/resources/intune-apps-mobileappprovisioningconfiggroupassignment?view=graph-rest-1.0)
- [intune-apps-mobileapppublishingstate](https://learn.microsoft.com/graph/api/resources/intune-apps-mobileapppublishingstate?view=graph-rest-1.0)
- [mobileAppRelationship](https://learn.microsoft.com/graph/api/resources/intune-apps-mobileapprelationship?view=graph-rest-1.0)
- [intune-apps-mobileapprelationshiptype](https://learn.microsoft.com/graph/api/resources/intune-apps-mobileapprelationshiptype?view=graph-rest-1.0)
- [mobileAppSupersedence](https://learn.microsoft.com/graph/api/resources/intune-apps-mobileappsupersedence?view=graph-rest-1.0)
- [intune-apps-mobileappsupersedencetype](https://learn.microsoft.com/graph/api/resources/intune-apps-mobileappsupersedencetype?view=graph-rest-1.0)
- [mobileContainedApp](https://learn.microsoft.com/graph/api/resources/intune-apps-mobilecontainedapp?view=graph-rest-1.0)
- [mobileLobApp](https://learn.microsoft.com/graph/api/resources/intune-apps-mobilelobapp?view=graph-rest-1.0)
- [symantecCodeSigningCertificate](https://learn.microsoft.com/graph/api/resources/intune-apps-symanteccodesigningcertificate?view=graph-rest-1.0)
- [vppLicensingType](https://learn.microsoft.com/graph/api/resources/intune-apps-vpplicensingtype?view=graph-rest-1.0)
- [webApp](https://learn.microsoft.com/graph/api/resources/intune-apps-webapp?view=graph-rest-1.0)
- [win32LobApp](https://learn.microsoft.com/graph/api/resources/intune-apps-win32lobapp?view=graph-rest-1.0)
- [win32LobAppInstallExperience](https://learn.microsoft.com/graph/api/resources/intune-apps-win32lobappinstallexperience?view=graph-rest-1.0)
- [win32LobAppInstallPowerShellScript](https://learn.microsoft.com/graph/api/resources/intune-apps-win32lobappinstallpowershellscript?view=graph-rest-1.0)
- [win32LobAppMsiInformation](https://learn.microsoft.com/graph/api/resources/intune-apps-win32lobappmsiinformation?view=graph-rest-1.0)
- [win32LobAppReturnCode](https://learn.microsoft.com/graph/api/resources/intune-apps-win32lobappreturncode?view=graph-rest-1.0)
- [win32LobAppRule](https://learn.microsoft.com/graph/api/resources/intune-apps-win32lobapprule?view=graph-rest-1.0)
- [win32LobAppScript](https://learn.microsoft.com/graph/api/resources/intune-apps-win32lobappscript?view=graph-rest-1.0)
- [win32LobAppUninstallPowerShellScript](https://learn.microsoft.com/graph/api/resources/intune-apps-win32lobappuninstallpowershellscript?view=graph-rest-1.0)
- [windowsAppX](https://learn.microsoft.com/graph/api/resources/intune-apps-windowsappx?view=graph-rest-1.0)
- [intune-apps-windowsarchitecture](https://learn.microsoft.com/graph/api/resources/intune-apps-windowsarchitecture?view=graph-rest-1.0)
- [intune-apps-windowsdevicetype](https://learn.microsoft.com/graph/api/resources/intune-apps-windowsdevicetype?view=graph-rest-1.0)
- [windowsMicrosoftEdgeApp](https://learn.microsoft.com/graph/api/resources/intune-apps-windowsmicrosoftedgeapp?view=graph-rest-1.0)
- [windowsMinimumOperatingSystem](https://learn.microsoft.com/graph/api/resources/intune-apps-windowsminimumoperatingsystem?view=graph-rest-1.0)
- [windowsMobileMSI](https://learn.microsoft.com/graph/api/resources/intune-apps-windowsmobilemsi?view=graph-rest-1.0)
- [windowsUniversalAppX](https://learn.microsoft.com/graph/api/resources/intune-apps-windowsuniversalappx?view=graph-rest-1.0)
- [windowsUniversalAppXContainedApp](https://learn.microsoft.com/graph/api/resources/intune-apps-windowsuniversalappxcontainedapp?view=graph-rest-1.0)
- [windowsWebApp](https://learn.microsoft.com/graph/api/resources/intune-apps-windowswebapp?view=graph-rest-1.0)
- [chromeOSOnboardingSettings](https://learn.microsoft.com/graph/api/resources/intune-chromebooksync-chromeosonboardingsettings?view=graph-rest-1.0)
- [intune-chromebooksync-chromeosonboardingstatus](https://learn.microsoft.com/graph/api/resources/intune-chromebooksync-chromeosonboardingstatus?view=graph-rest-1.0)
- [intune-chromebooksync-onboardingstatus](https://learn.microsoft.com/graph/api/resources/intune-chromebooksync-onboardingstatus?view=graph-rest-1.0)
- [cloudCertificationAuthority](https://learn.microsoft.com/graph/api/resources/intune-cloudpkigraphservice-cloudcertificationauthority?view=graph-rest-1.0)
- [intune-cloudpkigraphservice-cloudcertificationauthoritycertificatekeysize](https://learn.microsoft.com/graph/api/resources/intune-cloudpkigraphservice-cloudcertificationauthoritycertificatekeysize?view=graph-rest-1.0)
- [intune-cloudpkigraphservice-cloudcertificationauthorityhashingalgorithm](https://learn.microsoft.com/graph/api/resources/intune-cloudpkigraphservice-cloudcertificationauthorityhashingalgorithm?view=graph-rest-1.0)
- [intune-cloudpkigraphservice-cloudcertificationauthoritykeyplatformtype](https://learn.microsoft.com/graph/api/resources/intune-cloudpkigraphservice-cloudcertificationauthoritykeyplatformtype?view=graph-rest-1.0)
- [cloudCertificationAuthorityLeafCertificate](https://learn.microsoft.com/graph/api/resources/intune-cloudpkigraphservice-cloudcertificationauthorityleafcertificate?view=graph-rest-1.0)
- [intune-cloudpkigraphservice-cloudcertificationauthorityleafcertificatestatus](https://learn.microsoft.com/graph/api/resources/intune-cloudpkigraphservice-cloudcertificationauthorityleafcertificatestatus?view=graph-rest-1.0)
- [intune-cloudpkigraphservice-cloudcertificationauthoritystatus](https://learn.microsoft.com/graph/api/resources/intune-cloudpkigraphservice-cloudcertificationauthoritystatus?view=graph-rest-1.0)
- [intune-cloudpkigraphservice-cloudcertificationauthoritytype](https://learn.microsoft.com/graph/api/resources/intune-cloudpkigraphservice-cloudcertificationauthoritytype?view=graph-rest-1.0)
- [deviceManagementReports](https://learn.microsoft.com/graph/api/resources/intune-cloudpkigraphservice-devicemanagementreports?view=graph-rest-1.0)
- [extendedKeyUsage](https://learn.microsoft.com/graph/api/resources/intune-cloudpkigraphservice-extendedkeyusage?view=graph-rest-1.0)
- [intune-deviceconfig-advancedbitlockerstate](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-advancedbitlockerstate?view=graph-rest-1.0)
- [advancedThreatProtectionOnboardingDeviceSettingState](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-advancedthreatprotectiononboardingdevicesettingstate?view=graph-rest-1.0)
- [advancedThreatProtectionOnboardingStateSummary](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-advancedthreatprotectiononboardingstatesummary?view=graph-rest-1.0)
- [airPrintDestination](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-airprintdestination?view=graph-rest-1.0)
- [androidCertificateProfileBase](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidcertificateprofilebase?view=graph-rest-1.0)
- [androidCompliancePolicy](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidcompliancepolicy?view=graph-rest-1.0)
- [androidCustomConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidcustomconfiguration?view=graph-rest-1.0)
- [intune-deviceconfig-androiddeviceownerappautoupdatepolicytype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androiddeviceownerappautoupdatepolicytype?view=graph-rest-1.0)
- [intune-deviceconfig-androiddeviceownerbatterypluggedmode](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androiddeviceownerbatterypluggedmode?view=graph-rest-1.0)
- [intune-deviceconfig-androiddeviceownercertificateaccesstype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androiddeviceownercertificateaccesstype?view=graph-rest-1.0)
- [androidDeviceOwnerCertificateProfileBase](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androiddeviceownercertificateprofilebase?view=graph-rest-1.0)
- [androidDeviceOwnerCompliancePolicy](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androiddeviceownercompliancepolicy?view=graph-rest-1.0)
- [intune-deviceconfig-androiddeviceownercrossprofiledatasharing](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androiddeviceownercrossprofiledatasharing?view=graph-rest-1.0)
- [intune-deviceconfig-androiddeviceownerdefaultapppermissionpolicytype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androiddeviceownerdefaultapppermissionpolicytype?view=graph-rest-1.0)
- [androidDeviceOwnerDelegatedScopeAppSetting](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androiddeviceownerdelegatedscopeappsetting?view=graph-rest-1.0)
- [androidDeviceOwnerDerivedCredentialAuthenticationConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androiddeviceownerderivedcredentialauthenticationconfiguration?view=graph-rest-1.0)
- [intune-deviceconfig-androiddeviceownerenrollmentprofiletype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androiddeviceownerenrollmentprofiletype?view=graph-rest-1.0)
- [androidDeviceOwnerEnterpriseWiFiConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androiddeviceownerenterprisewificonfiguration?view=graph-rest-1.0)
- [androidDeviceOwnerGeneralDeviceConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androiddeviceownergeneraldeviceconfiguration?view=graph-rest-1.0)
- [androidDeviceOwnerGlobalProxy](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androiddeviceownerglobalproxy?view=graph-rest-1.0)
- [androidDeviceOwnerImportedPFXCertificateProfile](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androiddeviceownerimportedpfxcertificateprofile?view=graph-rest-1.0)
- [intune-deviceconfig-androiddeviceownerkioskcustomizationstatusbar](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androiddeviceownerkioskcustomizationstatusbar?view=graph-rest-1.0)
- [intune-deviceconfig-androiddeviceownerkioskcustomizationsystemnavigation](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androiddeviceownerkioskcustomizationsystemnavigation?view=graph-rest-1.0)
- [androidDeviceOwnerKioskModeApp](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androiddeviceownerkioskmodeapp?view=graph-rest-1.0)
- [androidDeviceOwnerKioskModeAppPositionItem](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androiddeviceownerkioskmodeapppositionitem?view=graph-rest-1.0)
- [intune-deviceconfig-androiddeviceownerkioskmodefoldericon](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androiddeviceownerkioskmodefoldericon?view=graph-rest-1.0)
- [intune-deviceconfig-androiddeviceownerkioskmodeiconsize](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androiddeviceownerkioskmodeiconsize?view=graph-rest-1.0)
- [androidDeviceOwnerKioskModeManagedFolder](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androiddeviceownerkioskmodemanagedfolder?view=graph-rest-1.0)
- [intune-deviceconfig-androiddeviceownerkioskmodescreenorientation](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androiddeviceownerkioskmodescreenorientation?view=graph-rest-1.0)
- [intune-deviceconfig-androiddeviceownerlocationmode](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androiddeviceownerlocationmode?view=graph-rest-1.0)
- [androidDeviceOwnerPkcsCertificateProfile](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androiddeviceownerpkcscertificateprofile?view=graph-rest-1.0)
- [intune-deviceconfig-androiddeviceownerplaystoremode](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androiddeviceownerplaystoremode?view=graph-rest-1.0)
- [intune-deviceconfig-androiddeviceownerrequiredpasswordtype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androiddeviceownerrequiredpasswordtype?view=graph-rest-1.0)
- [intune-deviceconfig-androiddeviceownerrequiredpasswordunlock](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androiddeviceownerrequiredpasswordunlock?view=graph-rest-1.0)
- [androidDeviceOwnerScepCertificateProfile](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androiddeviceownerscepcertificateprofile?view=graph-rest-1.0)
- [androidDeviceOwnerSilentCertificateAccess](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androiddeviceownersilentcertificateaccess?view=graph-rest-1.0)
- [androidDeviceOwnerSystemUpdateFreezePeriod](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androiddeviceownersystemupdatefreezeperiod?view=graph-rest-1.0)
- [intune-deviceconfig-androiddeviceownersystemupdateinstalltype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androiddeviceownersystemupdateinstalltype?view=graph-rest-1.0)
- [androidDeviceOwnerTrustedRootCertificate](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androiddeviceownertrustedrootcertificate?view=graph-rest-1.0)
- [androidDeviceOwnerUserFacingMessage](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androiddeviceowneruserfacingmessage?view=graph-rest-1.0)
- [intune-deviceconfig-androiddeviceownervirtualhomebuttontype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androiddeviceownervirtualhomebuttontype?view=graph-rest-1.0)
- [androidDeviceOwnerVpnConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androiddeviceownervpnconfiguration?view=graph-rest-1.0)
- [androidDeviceOwnerWiFiConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androiddeviceownerwificonfiguration?view=graph-rest-1.0)
- [intune-deviceconfig-androiddeviceownerwifisecuritytype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androiddeviceownerwifisecuritytype?view=graph-rest-1.0)
- [intune-deviceconfig-androideaptype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androideaptype?view=graph-rest-1.0)
- [androidEasEmailProfileConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androideasemailprofileconfiguration?view=graph-rest-1.0)
- [androidEnterpriseWiFiConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidenterprisewificonfiguration?view=graph-rest-1.0)
- [androidForWorkCertificateProfileBase](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidforworkcertificateprofilebase?view=graph-rest-1.0)
- [androidForWorkCompliancePolicy](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidforworkcompliancepolicy?view=graph-rest-1.0)
- [intune-deviceconfig-androidforworkcrossprofiledatasharingtype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidforworkcrossprofiledatasharingtype?view=graph-rest-1.0)
- [androidForWorkCustomConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidforworkcustomconfiguration?view=graph-rest-1.0)
- [intune-deviceconfig-androidforworkdefaultapppermissionpolicytype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidforworkdefaultapppermissionpolicytype?view=graph-rest-1.0)
- [androidForWorkEasEmailProfileBase](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidforworkeasemailprofilebase?view=graph-rest-1.0)
- [androidForWorkEnterpriseWiFiConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidforworkenterprisewificonfiguration?view=graph-rest-1.0)
- [androidForWorkGeneralDeviceConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidforworkgeneraldeviceconfiguration?view=graph-rest-1.0)
- [androidForWorkGmailEasConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidforworkgmaileasconfiguration?view=graph-rest-1.0)
- [androidForWorkImportedPFXCertificateProfile](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidforworkimportedpfxcertificateprofile?view=graph-rest-1.0)
- [androidForWorkNineWorkEasConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidforworknineworkeasconfiguration?view=graph-rest-1.0)
- [androidForWorkPkcsCertificateProfile](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidforworkpkcscertificateprofile?view=graph-rest-1.0)
- [intune-deviceconfig-androidforworkrequiredpasswordtype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidforworkrequiredpasswordtype?view=graph-rest-1.0)
- [androidForWorkScepCertificateProfile](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidforworkscepcertificateprofile?view=graph-rest-1.0)
- [androidForWorkTrustedRootCertificate](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidforworktrustedrootcertificate?view=graph-rest-1.0)
- [androidForWorkVpnConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidforworkvpnconfiguration?view=graph-rest-1.0)
- [intune-deviceconfig-androidforworkvpnconnectiontype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidforworkvpnconnectiontype?view=graph-rest-1.0)
- [androidForWorkWiFiConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidforworkwificonfiguration?view=graph-rest-1.0)
- [androidGeneralDeviceConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidgeneraldeviceconfiguration?view=graph-rest-1.0)
- [androidImportedPFXCertificateProfile](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidimportedpfxcertificateprofile?view=graph-rest-1.0)
- [intune-deviceconfig-androidkeyguardfeature](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidkeyguardfeature?view=graph-rest-1.0)
- [androidOmaCpConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidomacpconfiguration?view=graph-rest-1.0)
- [androidPkcsCertificateProfile](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidpkcscertificateprofile?view=graph-rest-1.0)
- [intune-deviceconfig-androidrequiredpasswordcomplexity](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidrequiredpasswordcomplexity?view=graph-rest-1.0)
- [intune-deviceconfig-androidrequiredpasswordtype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidrequiredpasswordtype?view=graph-rest-1.0)
- [intune-deviceconfig-androidsafetynetevaluationtype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidsafetynetevaluationtype?view=graph-rest-1.0)
- [androidScepCertificateProfile](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidscepcertificateprofile?view=graph-rest-1.0)
- [androidTrustedRootCertificate](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidtrustedrootcertificate?view=graph-rest-1.0)
- [intune-deviceconfig-androidusernamesource](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidusernamesource?view=graph-rest-1.0)
- [androidVpnConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidvpnconfiguration?view=graph-rest-1.0)
- [intune-deviceconfig-androidvpnconnectiontype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidvpnconnectiontype?view=graph-rest-1.0)
- [androidWiFiConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidwificonfiguration?view=graph-rest-1.0)
- [intune-deviceconfig-androidwifisecuritytype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidwifisecuritytype?view=graph-rest-1.0)
- [intune-deviceconfig-androidworkprofileaccountuse](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidworkprofileaccountuse?view=graph-rest-1.0)
- [androidWorkProfileCertificateProfileBase](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidworkprofilecertificateprofilebase?view=graph-rest-1.0)
- [androidWorkProfileCompliancePolicy](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidworkprofilecompliancepolicy?view=graph-rest-1.0)
- [intune-deviceconfig-androidworkprofilecrossprofiledatasharingtype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidworkprofilecrossprofiledatasharingtype?view=graph-rest-1.0)
- [androidWorkProfileCustomConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidworkprofilecustomconfiguration?view=graph-rest-1.0)
- [intune-deviceconfig-androidworkprofiledefaultapppermissionpolicytype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidworkprofiledefaultapppermissionpolicytype?view=graph-rest-1.0)
- [androidWorkProfileEasEmailProfileBase](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidworkprofileeasemailprofilebase?view=graph-rest-1.0)
- [androidWorkProfileEnterpriseWiFiConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidworkprofileenterprisewificonfiguration?view=graph-rest-1.0)
- [androidWorkProfileGeneralDeviceConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidworkprofilegeneraldeviceconfiguration?view=graph-rest-1.0)
- [androidWorkProfileGmailEasConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidworkprofilegmaileasconfiguration?view=graph-rest-1.0)
- [androidWorkProfileNineWorkEasConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidworkprofilenineworkeasconfiguration?view=graph-rest-1.0)
- [androidWorkProfilePkcsCertificateProfile](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidworkprofilepkcscertificateprofile?view=graph-rest-1.0)
- [intune-deviceconfig-androidworkprofilerequiredpasswordtype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidworkprofilerequiredpasswordtype?view=graph-rest-1.0)
- [androidWorkProfileScepCertificateProfile](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidworkprofilescepcertificateprofile?view=graph-rest-1.0)
- [androidWorkProfileTrustedRootCertificate](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidworkprofiletrustedrootcertificate?view=graph-rest-1.0)
- [androidWorkProfileVpnConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidworkprofilevpnconfiguration?view=graph-rest-1.0)
- [intune-deviceconfig-androidworkprofilevpnconnectiontype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidworkprofilevpnconnectiontype?view=graph-rest-1.0)
- [androidWorkProfileWiFiConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidworkprofilewificonfiguration?view=graph-rest-1.0)
- [aospDeviceOwnerCertificateProfileBase](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-aospdeviceownercertificateprofilebase?view=graph-rest-1.0)
- [aospDeviceOwnerCompliancePolicy](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-aospdeviceownercompliancepolicy?view=graph-rest-1.0)
- [aospDeviceOwnerDeviceConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-aospdeviceownerdeviceconfiguration?view=graph-rest-1.0)
- [aospDeviceOwnerEnterpriseWiFiConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-aospdeviceownerenterprisewificonfiguration?view=graph-rest-1.0)
- [aospDeviceOwnerPkcsCertificateProfile](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-aospdeviceownerpkcscertificateprofile?view=graph-rest-1.0)
- [aospDeviceOwnerScepCertificateProfile](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-aospdeviceownerscepcertificateprofile?view=graph-rest-1.0)
- [aospDeviceOwnerTrustedRootCertificate](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-aospdeviceownertrustedrootcertificate?view=graph-rest-1.0)
- [aospDeviceOwnerWiFiConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-aospdeviceownerwificonfiguration?view=graph-rest-1.0)
- [intune-deviceconfig-aospdeviceownerwifisecuritytype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-aospdeviceownerwifisecuritytype?view=graph-rest-1.0)
- [intune-deviceconfig-appinstallcontroltype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-appinstallcontroltype?view=graph-rest-1.0)
- [intune-deviceconfig-appledeploymentchannel](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-appledeploymentchannel?view=graph-rest-1.0)
- [appleDeviceFeaturesConfigurationBase](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-appledevicefeaturesconfigurationbase?view=graph-rest-1.0)
- [appleExpeditedCheckinConfigurationBase](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-appleexpeditedcheckinconfigurationbase?view=graph-rest-1.0)
- [intune-deviceconfig-applesubjectnameformat](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-applesubjectnameformat?view=graph-rest-1.0)
- [appleVpnAlwaysOnConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-applevpnalwaysonconfiguration?view=graph-rest-1.0)
- [appleVpnConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-applevpnconfiguration?view=graph-rest-1.0)
- [intune-deviceconfig-applevpnconnectiontype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-applevpnconnectiontype?view=graph-rest-1.0)
- [intune-deviceconfig-applicationguardblockclipboardsharingtype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-applicationguardblockclipboardsharingtype?view=graph-rest-1.0)
- [intune-deviceconfig-applicationguardblockfiletransfertype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-applicationguardblockfiletransfertype?view=graph-rest-1.0)
- [intune-deviceconfig-applicationguardenabledoptions](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-applicationguardenabledoptions?view=graph-rest-1.0)
- [appListItem](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-applistitem?view=graph-rest-1.0)
- [intune-deviceconfig-applisttype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-applisttype?view=graph-rest-1.0)
- [intune-deviceconfig-applockerapplicationcontroltype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-applockerapplicationcontroltype?view=graph-rest-1.0)
- [intune-deviceconfig-automaticupdatemode](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-automaticupdatemode?view=graph-rest-1.0)
- [intune-deviceconfig-autorestartnotificationdismissalmethod](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-autorestartnotificationdismissalmethod?view=graph-rest-1.0)
- [bitLockerFixedDrivePolicy](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-bitlockerfixeddrivepolicy?view=graph-rest-1.0)
- [intune-deviceconfig-bitlockerrecoverypasswordrotationtype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-bitlockerrecoverypasswordrotationtype?view=graph-rest-1.0)
- [bitLockerRemovableDrivePolicy](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-bitlockerremovabledrivepolicy?view=graph-rest-1.0)
- [bitLockerSystemDrivePolicy](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-bitlockersystemdrivepolicy?view=graph-rest-1.0)
- [intune-deviceconfig-browsersyncsetting](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-browsersyncsetting?view=graph-rest-1.0)
- [cartToClassAssociation](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-carttoclassassociation?view=graph-rest-1.0)
- [intune-deviceconfig-certificateissuancestates](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-certificateissuancestates?view=graph-rest-1.0)
- [intune-deviceconfig-certificaterevocationstatus](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-certificaterevocationstatus?view=graph-rest-1.0)
- [intune-deviceconfig-changeuefisettingspermission](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-changeuefisettingspermission?view=graph-rest-1.0)
- [intune-deviceconfig-configurationusage](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-configurationusage?view=graph-rest-1.0)
- [cryptographySuite](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-cryptographysuite?view=graph-rest-1.0)
- [customSubjectAlternativeName](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-customsubjectalternativename?view=graph-rest-1.0)
- [customUpdateTimeWindow](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-customupdatetimewindow?view=graph-rest-1.0)
- [intune-deviceconfig-dayofweek](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-dayofweek?view=graph-rest-1.0)
- [defaultDeviceCompliancePolicy](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-defaultdevicecompliancepolicy?view=graph-rest-1.0)
- [intune-deviceconfig-defenderattacksurfacetype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-defenderattacksurfacetype?view=graph-rest-1.0)
- [intune-deviceconfig-defendercloudblockleveltype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-defendercloudblockleveltype?view=graph-rest-1.0)
- [defenderDetectedMalwareActions](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-defenderdetectedmalwareactions?view=graph-rest-1.0)
- [intune-deviceconfig-defendermonitorfileactivity](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-defendermonitorfileactivity?view=graph-rest-1.0)
- [intune-deviceconfig-defenderpotentiallyunwantedappaction](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-defenderpotentiallyunwantedappaction?view=graph-rest-1.0)
- [intune-deviceconfig-defenderpromptforsamplesubmission](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-defenderpromptforsamplesubmission?view=graph-rest-1.0)
- [intune-deviceconfig-defenderprotectiontype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-defenderprotectiontype?view=graph-rest-1.0)
- [intune-deviceconfig-defenderrealtimescandirection](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-defenderrealtimescandirection?view=graph-rest-1.0)
- [intune-deviceconfig-defenderscantype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-defenderscantype?view=graph-rest-1.0)
- [intune-deviceconfig-defendersecuritycenteritcontactdisplaytype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-defendersecuritycenteritcontactdisplaytype?view=graph-rest-1.0)
- [intune-deviceconfig-defendersecuritycenternotificationsfromapptype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-defendersecuritycenternotificationsfromapptype?view=graph-rest-1.0)
- [intune-deviceconfig-defendersubmitsamplesconsenttype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-defendersubmitsamplesconsenttype?view=graph-rest-1.0)
- [deliveryOptimizationBandwidth](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-deliveryoptimizationbandwidth?view=graph-rest-1.0)
- [deliveryOptimizationGroupIdSource](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-deliveryoptimizationgroupidsource?view=graph-rest-1.0)
- [deliveryOptimizationMaxCacheSize](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-deliveryoptimizationmaxcachesize?view=graph-rest-1.0)
- [intune-deviceconfig-deliveryoptimizationrestrictpeerselectionbyoptions](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-deliveryoptimizationrestrictpeerselectionbyoptions?view=graph-rest-1.0)
- [deviceComplianceActionItem](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-devicecomplianceactionitem?view=graph-rest-1.0)
- [intune-deviceconfig-devicecomplianceactiontype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-devicecomplianceactiontype?view=graph-rest-1.0)
- [deviceComplianceDeviceOverview](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-devicecompliancedeviceoverview?view=graph-rest-1.0)
- [deviceComplianceDeviceStatus](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-devicecompliancedevicestatus?view=graph-rest-1.0)
- [deviceCompliancePolicy](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-devicecompliancepolicy?view=graph-rest-1.0)
- [deviceCompliancePolicyAssignment](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-devicecompliancepolicyassignment?view=graph-rest-1.0)
- [deviceCompliancePolicyDeviceStateSummary](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-devicecompliancepolicydevicestatesummary?view=graph-rest-1.0)
- [deviceCompliancePolicyScript](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-devicecompliancepolicyscript?view=graph-rest-1.0)
- [deviceCompliancePolicySettingStateSummary](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-devicecompliancepolicysettingstatesummary?view=graph-rest-1.0)
- [deviceComplianceScheduledActionForRule](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-devicecompliancescheduledactionforrule?view=graph-rest-1.0)
- [deviceComplianceScriptValidationResult](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-devicecompliancescriptvalidationresult?view=graph-rest-1.0)
- [deviceComplianceSettingState](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-devicecompliancesettingstate?view=graph-rest-1.0)
- [deviceComplianceUserOverview](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-devicecomplianceuseroverview?view=graph-rest-1.0)
- [deviceComplianceUserStatus](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-devicecomplianceuserstatus?view=graph-rest-1.0)
- [intune-deviceconfig-deviceconfigassignmentintent](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-deviceconfigassignmentintent?view=graph-rest-1.0)
- [deviceConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-deviceconfiguration?view=graph-rest-1.0)
- [deviceConfigurationAssignment](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-deviceconfigurationassignment?view=graph-rest-1.0)
- [deviceConfigurationConflictSummary](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-deviceconfigurationconflictsummary?view=graph-rest-1.0)
- [deviceConfigurationDeviceOverview](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-deviceconfigurationdeviceoverview?view=graph-rest-1.0)
- [deviceConfigurationDeviceStateSummary](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-deviceconfigurationdevicestatesummary?view=graph-rest-1.0)
- [deviceConfigurationDeviceStatus](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-deviceconfigurationdevicestatus?view=graph-rest-1.0)
- [deviceConfigurationGroupAssignment](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-deviceconfigurationgroupassignment?view=graph-rest-1.0)
- [deviceConfigurationTargetedUserAndDevice](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-deviceconfigurationtargeteduseranddevice?view=graph-rest-1.0)
- [deviceConfigurationUserOverview](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-deviceconfigurationuseroverview?view=graph-rest-1.0)
- [deviceConfigurationUserStateSummary](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-deviceconfigurationuserstatesummary?view=graph-rest-1.0)
- [deviceConfigurationUserStatus](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-deviceconfigurationuserstatus?view=graph-rest-1.0)
- [intune-deviceconfig-deviceguardlocalsystemauthoritycredentialguardtype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-deviceguardlocalsystemauthoritycredentialguardtype?view=graph-rest-1.0)
- [deviceManagementApplicabilityRuleDeviceMode](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-devicemanagementapplicabilityruledevicemode?view=graph-rest-1.0)
- [deviceManagementApplicabilityRuleOsEdition](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-devicemanagementapplicabilityruleosedition?view=graph-rest-1.0)
- [deviceManagementApplicabilityRuleOsVersion](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-devicemanagementapplicabilityruleosversion?view=graph-rest-1.0)
- [intune-deviceconfig-devicemanagementcertificationauthority](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-devicemanagementcertificationauthority?view=graph-rest-1.0)
- [deviceManagementUserRightsSetting](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-devicemanagementuserrightssetting?view=graph-rest-1.0)
- [intune-deviceconfig-deviceplatformtype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-deviceplatformtype?view=graph-rest-1.0)
- [intune-deviceconfig-devicethreatprotectionlevel](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-devicethreatprotectionlevel?view=graph-rest-1.0)
- [intune-deviceconfig-devicetype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-devicetype?view=graph-rest-1.0)
- [intune-deviceconfig-devicetypes](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-devicetypes?view=graph-rest-1.0)
- [intune-deviceconfig-diagnosticdatasubmissionmode](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-diagnosticdatasubmissionmode?view=graph-rest-1.0)
- [intune-deviceconfig-dmaguarddeviceenumerationpolicytype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-dmaguarddeviceenumerationpolicytype?view=graph-rest-1.0)
- [intune-deviceconfig-domainnamesource](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-domainnamesource?view=graph-rest-1.0)
- [intune-deviceconfig-eapfastconfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-eapfastconfiguration?view=graph-rest-1.0)
- [intune-deviceconfig-eaptype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-eaptype?view=graph-rest-1.0)
- [intune-deviceconfig-easauthenticationmethod](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-easauthenticationmethod?view=graph-rest-1.0)
- [easEmailProfileConfigurationBase](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-easemailprofileconfigurationbase?view=graph-rest-1.0)
- [intune-deviceconfig-easservices](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-easservices?view=graph-rest-1.0)
- [intune-deviceconfig-edgecookiepolicy](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-edgecookiepolicy?view=graph-rest-1.0)
- [edgeHomeButtonConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-edgehomebuttonconfiguration?view=graph-rest-1.0)
- [intune-deviceconfig-edgekioskmoderestrictiontype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-edgekioskmoderestrictiontype?view=graph-rest-1.0)
- [intune-deviceconfig-edgeopenoptions](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-edgeopenoptions?view=graph-rest-1.0)
- [edgeSearchEngineBase](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-edgesearchenginebase?view=graph-rest-1.0)
- [intune-deviceconfig-edgetelemetrymode](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-edgetelemetrymode?view=graph-rest-1.0)
- [editionUpgradeConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-editionupgradeconfiguration?view=graph-rest-1.0)
- [intune-deviceconfig-editionupgradelicensetype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-editionupgradelicensetype?view=graph-rest-1.0)
- [intune-deviceconfig-emailcertificatetype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-emailcertificatetype?view=graph-rest-1.0)
- [intune-deviceconfig-emailsyncduration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-emailsyncduration?view=graph-rest-1.0)
- [intune-deviceconfig-emailsyncschedule](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-emailsyncschedule?view=graph-rest-1.0)
- [intune-deviceconfig-enablement](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-enablement?view=graph-rest-1.0)
- [intune-deviceconfig-encryptionreadinessstate](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-encryptionreadinessstate?view=graph-rest-1.0)
- [encryptionReportPolicyDetails](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-encryptionreportpolicydetails?view=graph-rest-1.0)
- [intune-deviceconfig-encryptionstate](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-encryptionstate?view=graph-rest-1.0)
- [endpointPrivilegeManagementProvisioningStatus](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-endpointprivilegemanagementprovisioningstatus?view=graph-rest-1.0)
- [extendedKeyUsage](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-extendedkeyusage?view=graph-rest-1.0)
- [intune-deviceconfig-filevaultstate](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-filevaultstate?view=graph-rest-1.0)
- [intune-deviceconfig-firewallcertificaterevocationlistcheckmethodtype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-firewallcertificaterevocationlistcheckmethodtype?view=graph-rest-1.0)
- [intune-deviceconfig-firewallpacketqueueingmethodtype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-firewallpacketqueueingmethodtype?view=graph-rest-1.0)
- [intune-deviceconfig-firewallpresharedkeyencodingmethodtype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-firewallpresharedkeyencodingmethodtype?view=graph-rest-1.0)
- [intune-deviceconfig-folderprotectiontype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-folderprotectiontype?view=graph-rest-1.0)
- [hardwareConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-hardwareconfiguration?view=graph-rest-1.0)
- [hardwareConfigurationAssignment](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-hardwareconfigurationassignment?view=graph-rest-1.0)
- [hardwareConfigurationDeviceState](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-hardwareconfigurationdevicestate?view=graph-rest-1.0)
- [intune-deviceconfig-hardwareconfigurationformat](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-hardwareconfigurationformat?view=graph-rest-1.0)
- [hardwareConfigurationRunSummary](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-hardwareconfigurationrunsummary?view=graph-rest-1.0)
- [hardwareConfigurationUserState](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-hardwareconfigurationuserstate?view=graph-rest-1.0)
- [hardwarePasswordDetail](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-hardwarepassworddetail?view=graph-rest-1.0)
- [hardwarePasswordInfo](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-hardwarepasswordinfo?view=graph-rest-1.0)
- [intune-deviceconfig-inkaccesssetting](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-inkaccesssetting?view=graph-rest-1.0)
- [intune-deviceconfig-intendedpurpose](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-intendedpurpose?view=graph-rest-1.0)
- [intune-deviceconfig-internetexplorermessagesetting](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-internetexplorermessagesetting?view=graph-rest-1.0)
- [intune-deviceconfig-internetsitesecuritylevel](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-internetsitesecuritylevel?view=graph-rest-1.0)
- [iosCertificateProfile](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-ioscertificateprofile?view=graph-rest-1.0)
- [iosCertificateProfileBase](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-ioscertificateprofilebase?view=graph-rest-1.0)
- [iosCompliancePolicy](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-ioscompliancepolicy?view=graph-rest-1.0)
- [iosCustomConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-ioscustomconfiguration?view=graph-rest-1.0)
- [iosDerivedCredentialAuthenticationConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-iosderivedcredentialauthenticationconfiguration?view=graph-rest-1.0)
- [iosDeviceFeaturesConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-iosdevicefeaturesconfiguration?view=graph-rest-1.0)
- [iosEasEmailProfileConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-ioseasemailprofileconfiguration?view=graph-rest-1.0)
- [iosEducationDeviceConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-ioseducationdeviceconfiguration?view=graph-rest-1.0)
- [iosEduCertificateSettings](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-ioseducertificatesettings?view=graph-rest-1.0)
- [iosEduDeviceConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-iosedudeviceconfiguration?view=graph-rest-1.0)
- [iosEnterpriseWiFiConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-iosenterprisewificonfiguration?view=graph-rest-1.0)
- [iosExpeditedCheckinConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-iosexpeditedcheckinconfiguration?view=graph-rest-1.0)
- [iosGeneralDeviceConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-iosgeneraldeviceconfiguration?view=graph-rest-1.0)
- [iosHomeScreenItem](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-ioshomescreenitem?view=graph-rest-1.0)
- [iosHomeScreenPage](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-ioshomescreenpage?view=graph-rest-1.0)
- [iosikEv2VpnConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-iosikev2vpnconfiguration?view=graph-rest-1.0)
- [iosImportedPFXCertificateProfile](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-iosimportedpfxcertificateprofile?view=graph-rest-1.0)
- [intune-deviceconfig-ioskioskmodeapptype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-ioskioskmodeapptype?view=graph-rest-1.0)
- [iosNetworkUsageRule](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-iosnetworkusagerule?view=graph-rest-1.0)
- [iosNotificationSettings](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-iosnotificationsettings?view=graph-rest-1.0)
- [iosPkcsCertificateProfile](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-iospkcscertificateprofile?view=graph-rest-1.0)
- [iosScepCertificateProfile](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-iosscepcertificateprofile?view=graph-rest-1.0)
- [iosSingleSignOnExtension](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-iossinglesignonextension?view=graph-rest-1.0)
- [iosSingleSignOnSettings](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-iossinglesignonsettings?view=graph-rest-1.0)
- [intune-deviceconfig-iossoftwareupdatescheduletype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-iossoftwareupdatescheduletype?view=graph-rest-1.0)
- [iosTrustedRootCertificate](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-iostrustedrootcertificate?view=graph-rest-1.0)
- [iosUpdateConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-iosupdateconfiguration?view=graph-rest-1.0)
- [iosUpdateDeviceStatus](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-iosupdatedevicestatus?view=graph-rest-1.0)
- [intune-deviceconfig-iosupdatesinstallstatus](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-iosupdatesinstallstatus?view=graph-rest-1.0)
- [iosVpnConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-iosvpnconfiguration?view=graph-rest-1.0)
- [iosVpnSecurityAssociationParameters](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-iosvpnsecurityassociationparameters?view=graph-rest-1.0)
- [intune-deviceconfig-ioswallpaperdisplaylocation](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-ioswallpaperdisplaylocation?view=graph-rest-1.0)
- [iosWebContentFilterBase](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-ioswebcontentfilterbase?view=graph-rest-1.0)
- [iosWiFiConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-ioswificonfiguration?view=graph-rest-1.0)
- [iosWiredNetworkConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-ioswirednetworkconfiguration?view=graph-rest-1.0)
- [intune-deviceconfig-ioswirednetworkeaptype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-ioswirednetworkeaptype?view=graph-rest-1.0)
- [keyValue](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-keyvalue?view=graph-rest-1.0)
- [keyValuePair](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-keyvaluepair?view=graph-rest-1.0)
- [intune-deviceconfig-kioskmodemanagedhomescreenpincomplexity](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-kioskmodemanagedhomescreenpincomplexity?view=graph-rest-1.0)
- [intune-deviceconfig-kioskmodetype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-kioskmodetype?view=graph-rest-1.0)
- [intune-deviceconfig-lanmanagerauthenticationlevel](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-lanmanagerauthenticationlevel?view=graph-rest-1.0)
- [intune-deviceconfig-licensetype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-licensetype?view=graph-rest-1.0)
- [intune-deviceconfig-localsecurityoptionsadministratorelevationpromptbehaviortype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-localsecurityoptionsadministratorelevationpromptbehaviortype?view=graph-rest-1.0)
- [intune-deviceconfig-localsecurityoptionsformatandejectofremovablemediaallowedusertype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-localsecurityoptionsformatandejectofremovablemediaallowedusertype?view=graph-rest-1.0)
- [intune-deviceconfig-localsecurityoptionsinformationdisplayedonlockscreentype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-localsecurityoptionsinformationdisplayedonlockscreentype?view=graph-rest-1.0)
- [intune-deviceconfig-localsecurityoptionsinformationshownonlockscreentype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-localsecurityoptionsinformationshownonlockscreentype?view=graph-rest-1.0)
- [intune-deviceconfig-localsecurityoptionsminimumsessionsecurity](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-localsecurityoptionsminimumsessionsecurity?view=graph-rest-1.0)
- [intune-deviceconfig-localsecurityoptionssmartcardremovalbehaviortype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-localsecurityoptionssmartcardremovalbehaviortype?view=graph-rest-1.0)
- [intune-deviceconfig-localsecurityoptionsstandarduserelevationpromptbehaviortype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-localsecurityoptionsstandarduserelevationpromptbehaviortype?view=graph-rest-1.0)
- [intune-deviceconfig-macaddressrandomizationmode](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-macaddressrandomizationmode?view=graph-rest-1.0)
- [macOSAssociatedDomainsItem](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-macosassociateddomainsitem?view=graph-rest-1.0)
- [macOSCertificateProfileBase](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-macoscertificateprofilebase?view=graph-rest-1.0)
- [macOSCompliancePolicy](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-macoscompliancepolicy?view=graph-rest-1.0)
- [intune-deviceconfig-macoscontentcachingclientpolicy](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-macoscontentcachingclientpolicy?view=graph-rest-1.0)
- [intune-deviceconfig-macoscontentcachingparentselectionpolicy](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-macoscontentcachingparentselectionpolicy?view=graph-rest-1.0)
- [intune-deviceconfig-macoscontentcachingpeerpolicy](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-macoscontentcachingpeerpolicy?view=graph-rest-1.0)
- [intune-deviceconfig-macoscontentcachingtype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-macoscontentcachingtype?view=graph-rest-1.0)
- [macOSCustomAppConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-macoscustomappconfiguration?view=graph-rest-1.0)
- [macOSCustomConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-macoscustomconfiguration?view=graph-rest-1.0)
- [macOSDeviceFeaturesConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-macosdevicefeaturesconfiguration?view=graph-rest-1.0)
- [macOSEndpointProtectionConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-macosendpointprotectionconfiguration?view=graph-rest-1.0)
- [macOSEnterpriseWiFiConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-macosenterprisewificonfiguration?view=graph-rest-1.0)
- [macOSExtensionsConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-macosextensionsconfiguration?view=graph-rest-1.0)
- [intune-deviceconfig-macosfilevaultrecoverykeytypes](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-macosfilevaultrecoverykeytypes?view=graph-rest-1.0)
- [macOSFirewallApplication](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-macosfirewallapplication?view=graph-rest-1.0)
- [intune-deviceconfig-macosgatekeeperappsources](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-macosgatekeeperappsources?view=graph-rest-1.0)
- [macOSGeneralDeviceConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-macosgeneraldeviceconfiguration?view=graph-rest-1.0)
- [macOSImportedPFXCertificateProfile](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-macosimportedpfxcertificateprofile?view=graph-rest-1.0)
- [macOSKernelExtension](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-macoskernelextension?view=graph-rest-1.0)
- [macOSLaunchItem](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-macoslaunchitem?view=graph-rest-1.0)
- [macOSPkcsCertificateProfile](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-macospkcscertificateprofile?view=graph-rest-1.0)
- [intune-deviceconfig-macospriority](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-macospriority?view=graph-rest-1.0)
- [macOSPrivacyAccessControlItem](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-macosprivacyaccesscontrolitem?view=graph-rest-1.0)
- [macOSScepCertificateProfile](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-macosscepcertificateprofile?view=graph-rest-1.0)
- [macOSSingleSignOnExtension](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-macossinglesignonextension?view=graph-rest-1.0)
- [macOSSoftwareUpdateAccountSummary](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-macossoftwareupdateaccountsummary?view=graph-rest-1.0)
- [intune-deviceconfig-macossoftwareupdatebehavior](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-macossoftwareupdatebehavior?view=graph-rest-1.0)
- [intune-deviceconfig-macossoftwareupdatecategory](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-macossoftwareupdatecategory?view=graph-rest-1.0)
- [macOSSoftwareUpdateCategorySummary](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-macossoftwareupdatecategorysummary?view=graph-rest-1.0)
- [macOSSoftwareUpdateConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-macossoftwareupdateconfiguration?view=graph-rest-1.0)
- [intune-deviceconfig-macossoftwareupdatedelaypolicy](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-macossoftwareupdatedelaypolicy?view=graph-rest-1.0)
- [intune-deviceconfig-macossoftwareupdatescheduletype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-macossoftwareupdatescheduletype?view=graph-rest-1.0)
- [intune-deviceconfig-macossoftwareupdatestate](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-macossoftwareupdatestate?view=graph-rest-1.0)
- [macOSSoftwareUpdateStateSummary](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-macossoftwareupdatestatesummary?view=graph-rest-1.0)
- [macOSSystemExtension](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-macossystemextension?view=graph-rest-1.0)
- [macOSSystemExtensionTypeMapping](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-macossystemextensiontypemapping?view=graph-rest-1.0)
- [macOSTrustedRootCertificate](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-macostrustedrootcertificate?view=graph-rest-1.0)
- [macOSVpnConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-macosvpnconfiguration?view=graph-rest-1.0)
- [macOSWiFiConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-macoswificonfiguration?view=graph-rest-1.0)
- [macOSWiredNetworkConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-macoswirednetworkconfiguration?view=graph-rest-1.0)
- [managedAllDeviceCertificateState](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-managedalldevicecertificatestate?view=graph-rest-1.0)
- [managedDeviceCertificateState](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-manageddevicecertificatestate?view=graph-rest-1.0)
- [managedDeviceEncryptionState](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-manageddeviceencryptionstate?view=graph-rest-1.0)
- [managedDeviceReportedApp](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-manageddevicereportedapp?view=graph-rest-1.0)
- [mediaContentRatingAustralia](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-mediacontentratingaustralia?view=graph-rest-1.0)
- [mediaContentRatingCanada](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-mediacontentratingcanada?view=graph-rest-1.0)
- [mediaContentRatingFrance](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-mediacontentratingfrance?view=graph-rest-1.0)
- [mediaContentRatingGermany](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-mediacontentratinggermany?view=graph-rest-1.0)
- [mediaContentRatingIreland](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-mediacontentratingireland?view=graph-rest-1.0)
- [mediaContentRatingJapan](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-mediacontentratingjapan?view=graph-rest-1.0)
- [mediaContentRatingNewZealand](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-mediacontentratingnewzealand?view=graph-rest-1.0)
- [mediaContentRatingUnitedKingdom](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-mediacontentratingunitedkingdom?view=graph-rest-1.0)
- [mediaContentRatingUnitedStates](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-mediacontentratingunitedstates?view=graph-rest-1.0)
- [intune-deviceconfig-meteredconnectionlimittype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-meteredconnectionlimittype?view=graph-rest-1.0)
- [intune-deviceconfig-microsoftlauncherdockpresence](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-microsoftlauncherdockpresence?view=graph-rest-1.0)
- [intune-deviceconfig-microsoftlaunchersearchbarplacement](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-microsoftlaunchersearchbarplacement?view=graph-rest-1.0)
- [intune-deviceconfig-miracastchannel](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-miracastchannel?view=graph-rest-1.0)
- [ndesConnector](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-ndesconnector?view=graph-rest-1.0)
- [intune-deviceconfig-ndesconnectorstate](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-ndesconnectorstate?view=graph-rest-1.0)
- [intune-deviceconfig-networksinglesignontype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-networksinglesignontype?view=graph-rest-1.0)
- [intune-deviceconfig-noneapauthenticationmethodforeapttlstype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-noneapauthenticationmethodforeapttlstype?view=graph-rest-1.0)
- [intune-deviceconfig-noneapauthenticationmethodforpeap](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-noneapauthenticationmethodforpeap?view=graph-rest-1.0)
- [omaSetting](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-omasetting?view=graph-rest-1.0)
- [operatingSystemVersionRange](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-operatingsystemversionrange?view=graph-rest-1.0)
- [intune-deviceconfig-personalprofilepersonalplaystoremode](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-personalprofilepersonalplaystoremode?view=graph-rest-1.0)
- [intune-deviceconfig-policyplatformtype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-policyplatformtype?view=graph-rest-1.0)
- [intune-deviceconfig-poweractiontype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-poweractiontype?view=graph-rest-1.0)
- [intune-deviceconfig-prereleasefeatures](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-prereleasefeatures?view=graph-rest-1.0)
- [intune-deviceconfig-ratingappstype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-ratingappstype?view=graph-rest-1.0)
- [report](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-report?view=graph-rest-1.0)
- [reportRoot](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-reportroot?view=graph-rest-1.0)
- [intune-deviceconfig-requiredpasswordtype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-requiredpasswordtype?view=graph-rest-1.0)
- [intune-deviceconfig-restrictedappsstate](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-restrictedappsstate?view=graph-rest-1.0)
- [restrictedAppsViolation](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-restrictedappsviolation?view=graph-rest-1.0)
- [retireScheduledManagedDevice](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-retirescheduledmanageddevice?view=graph-rest-1.0)
- [intune-deviceconfig-safesearchfiltertype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-safesearchfiltertype?view=graph-rest-1.0)
- [intune-deviceconfig-scheduledretirestate](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-scheduledretirestate?view=graph-rest-1.0)
- [intune-deviceconfig-secureassessmentaccounttype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-secureassessmentaccounttype?view=graph-rest-1.0)
- [intune-deviceconfig-securebootwithdmatype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-securebootwithdmatype?view=graph-rest-1.0)
- [intune-deviceconfig-servicestarttype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-servicestarttype?view=graph-rest-1.0)
- [settingSource](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-settingsource?view=graph-rest-1.0)
- [settingStateDeviceSummary](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-settingstatedevicesummary?view=graph-rest-1.0)
- [sharedPCAccountManagerPolicy](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-sharedpcaccountmanagerpolicy?view=graph-rest-1.0)
- [intune-deviceconfig-sharedpcallowedaccounttype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-sharedpcallowedaccounttype?view=graph-rest-1.0)
- [sharedPCConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-sharedpcconfiguration?view=graph-rest-1.0)
- [intune-deviceconfig-signinassistantoptions](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-signinassistantoptions?view=graph-rest-1.0)
- [singleSignOnExtension](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-singlesignonextension?view=graph-rest-1.0)
- [intune-deviceconfig-sitesecuritylevel](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-sitesecuritylevel?view=graph-rest-1.0)
- [softwareUpdateStatusSummary](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-softwareupdatestatussummary?view=graph-rest-1.0)
- [intune-deviceconfig-statemanagementsetting](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-statemanagementsetting?view=graph-rest-1.0)
- [intune-deviceconfig-subjectnameformat](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-subjectnameformat?view=graph-rest-1.0)
- [unsupportedDeviceConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-unsupporteddeviceconfiguration?view=graph-rest-1.0)
- [unsupportedDeviceConfigurationDetail](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-unsupporteddeviceconfigurationdetail?view=graph-rest-1.0)
- [intune-deviceconfig-updateclassification](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-updateclassification?view=graph-rest-1.0)
- [intune-deviceconfig-useremailsource](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-useremailsource?view=graph-rest-1.0)
- [intune-deviceconfig-usernamesource](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-usernamesource?view=graph-rest-1.0)
- [intune-deviceconfig-visibilitysetting](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-visibilitysetting?view=graph-rest-1.0)
- [intune-deviceconfig-vpnauthenticationmethod](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-vpnauthenticationmethod?view=graph-rest-1.0)
- [intune-deviceconfig-vpnclientauthenticationtype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-vpnclientauthenticationtype?view=graph-rest-1.0)
- [vpnConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-vpnconfiguration?view=graph-rest-1.0)
- [intune-deviceconfig-vpndeadpeerdetectionrate](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-vpndeadpeerdetectionrate?view=graph-rest-1.0)
- [vpnDnsRule](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-vpndnsrule?view=graph-rest-1.0)
- [intune-deviceconfig-vpnlocalidentifier](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-vpnlocalidentifier?view=graph-rest-1.0)
- [vpnOnDemandRule](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-vpnondemandrule?view=graph-rest-1.0)
- [intune-deviceconfig-vpnprovidertype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-vpnprovidertype?view=graph-rest-1.0)
- [vpnProxyServer](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-vpnproxyserver?view=graph-rest-1.0)
- [vpnRoute](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-vpnroute?view=graph-rest-1.0)
- [vpnServer](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-vpnserver?view=graph-rest-1.0)
- [intune-deviceconfig-vpnservercertificatetype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-vpnservercertificatetype?view=graph-rest-1.0)
- [vpnTrafficRule](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-vpntrafficrule?view=graph-rest-1.0)
- [intune-deviceconfig-webbrowsercookiesettings](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-webbrowsercookiesettings?view=graph-rest-1.0)
- [intune-deviceconfig-weeklyschedule](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-weeklyschedule?view=graph-rest-1.0)
- [intune-deviceconfig-welcomescreenmeetinginformation](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-welcomescreenmeetinginformation?view=graph-rest-1.0)
- [intune-deviceconfig-wifiauthenticationmethod](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-wifiauthenticationmethod?view=graph-rest-1.0)
- [intune-deviceconfig-wifiauthenticationtype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-wifiauthenticationtype?view=graph-rest-1.0)
- [intune-deviceconfig-wifiproxysetting](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-wifiproxysetting?view=graph-rest-1.0)
- [intune-deviceconfig-wifisecuritytype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-wifisecuritytype?view=graph-rest-1.0)
- [windows10AppsForceUpdateSchedule](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windows10appsforceupdateschedule?view=graph-rest-1.0)
- [windows10AssociatedApps](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windows10associatedapps?view=graph-rest-1.0)
- [windows10CertificateProfileBase](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windows10certificateprofilebase?view=graph-rest-1.0)
- [windows10CompliancePolicy](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windows10compliancepolicy?view=graph-rest-1.0)
- [windows10CustomConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windows10customconfiguration?view=graph-rest-1.0)
- [windows10DeviceFirmwareConfigurationInterface](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windows10devicefirmwareconfigurationinterface?view=graph-rest-1.0)
- [windows10EasEmailProfileConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windows10easemailprofileconfiguration?view=graph-rest-1.0)
- [intune-deviceconfig-windows10editiontype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windows10editiontype?view=graph-rest-1.0)
- [windows10EndpointProtectionConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windows10endpointprotectionconfiguration?view=graph-rest-1.0)
- [windows10EnterpriseModernAppManagementConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windows10enterprisemodernappmanagementconfiguration?view=graph-rest-1.0)
- [windows10GeneralConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windows10generalconfiguration?view=graph-rest-1.0)
- [windows10ImportedPFXCertificateProfile](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windows10importedpfxcertificateprofile?view=graph-rest-1.0)
- [windows10MobileCompliancePolicy](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windows10mobilecompliancepolicy?view=graph-rest-1.0)
- [windows10NetworkBoundaryConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windows10networkboundaryconfiguration?view=graph-rest-1.0)
- [windows10NetworkProxyServer](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windows10networkproxyserver?view=graph-rest-1.0)
- [windows10PFXImportCertificateProfile](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windows10pfximportcertificateprofile?view=graph-rest-1.0)
- [windows10PkcsCertificateProfile](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windows10pkcscertificateprofile?view=graph-rest-1.0)
- [windows10SecureAssessmentConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windows10secureassessmentconfiguration?view=graph-rest-1.0)
- [windows10TeamGeneralConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windows10teamgeneralconfiguration?view=graph-rest-1.0)
- [intune-deviceconfig-windows10vpnauthenticationmethod](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windows10vpnauthenticationmethod?view=graph-rest-1.0)
- [windows10VpnConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windows10vpnconfiguration?view=graph-rest-1.0)
- [intune-deviceconfig-windows10vpnconnectiontype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windows10vpnconnectiontype?view=graph-rest-1.0)
- [intune-deviceconfig-windows10vpnprofiletarget](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windows10vpnprofiletarget?view=graph-rest-1.0)
- [windows10VpnProxyServer](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windows10vpnproxyserver?view=graph-rest-1.0)
- [windows81CertificateProfileBase](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windows81certificateprofilebase?view=graph-rest-1.0)
- [windows81CompliancePolicy](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windows81compliancepolicy?view=graph-rest-1.0)
- [windows81GeneralConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windows81generalconfiguration?view=graph-rest-1.0)
- [windows81SCEPCertificateProfile](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windows81scepcertificateprofile?view=graph-rest-1.0)
- [windows81TrustedRootCertificate](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windows81trustedrootcertificate?view=graph-rest-1.0)
- [windows81VpnConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windows81vpnconfiguration?view=graph-rest-1.0)
- [windows81VpnProxyServer](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windows81vpnproxyserver?view=graph-rest-1.0)
- [windows81WifiImportConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windows81wifiimportconfiguration?view=graph-rest-1.0)
- [windowsCertificateProfileBase](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windowscertificateprofilebase?view=graph-rest-1.0)
- [windowsDefenderAdvancedThreatProtectionConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windowsdefenderadvancedthreatprotectionconfiguration?view=graph-rest-1.0)
- [intune-deviceconfig-windowsdefendertamperprotectionoptions](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windowsdefendertamperprotectionoptions?view=graph-rest-1.0)
- [windowsDeliveryOptimizationConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windowsdeliveryoptimizationconfiguration?view=graph-rest-1.0)
- [intune-deviceconfig-windowsdeliveryoptimizationmode](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windowsdeliveryoptimizationmode?view=graph-rest-1.0)
- [windowsFirewallNetworkProfile](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windowsfirewallnetworkprofile?view=graph-rest-1.0)
- [windowsFirewallRule](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windowsfirewallrule?view=graph-rest-1.0)
- [windowsHealthMonitoringConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windowshealthmonitoringconfiguration?view=graph-rest-1.0)
- [intune-deviceconfig-windowshealthmonitoringscope](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windowshealthmonitoringscope?view=graph-rest-1.0)
- [windowsIdentityProtectionConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windowsidentityprotectionconfiguration?view=graph-rest-1.0)
- [windowsKioskConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windowskioskconfiguration?view=graph-rest-1.0)
- [windowsKioskForceUpdateSchedule](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windowskioskforceupdateschedule?view=graph-rest-1.0)
- [windowsKioskProfile](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windowskioskprofile?view=graph-rest-1.0)
- [windowsNetworkIsolationPolicy](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windowsnetworkisolationpolicy?view=graph-rest-1.0)
- [windowsPhone81CertificateProfileBase](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windowsphone81certificateprofilebase?view=graph-rest-1.0)
- [windowsPhone81CompliancePolicy](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windowsphone81compliancepolicy?view=graph-rest-1.0)
- [windowsPhone81CustomConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windowsphone81customconfiguration?view=graph-rest-1.0)
- [windowsPhone81GeneralConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windowsphone81generalconfiguration?view=graph-rest-1.0)
- [windowsPhone81ImportedPFXCertificateProfile](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windowsphone81importedpfxcertificateprofile?view=graph-rest-1.0)
- [windowsPhone81SCEPCertificateProfile](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windowsphone81scepcertificateprofile?view=graph-rest-1.0)
- [windowsPhone81TrustedRootCertificate](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windowsphone81trustedrootcertificate?view=graph-rest-1.0)
- [windowsPhone81VpnConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windowsphone81vpnconfiguration?view=graph-rest-1.0)
- [windowsPhoneEASEmailProfileConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windowsphoneeasemailprofileconfiguration?view=graph-rest-1.0)
- [windowsPrivacyDataAccessControlItem](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windowsprivacydataaccesscontrolitem?view=graph-rest-1.0)
- [intune-deviceconfig-windowsprivacydataaccesslevel](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windowsprivacydataaccesslevel?view=graph-rest-1.0)
- [intune-deviceconfig-windowsprivacydatacategory](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windowsprivacydatacategory?view=graph-rest-1.0)
- [intune-deviceconfig-windowssmodeconfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windowssmodeconfiguration?view=graph-rest-1.0)
- [intune-deviceconfig-windowsspotlightenablementsettings](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windowsspotlightenablementsettings?view=graph-rest-1.0)
- [intune-deviceconfig-windowsstartmenuapplistvisibilitytype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windowsstartmenuapplistvisibilitytype?view=graph-rest-1.0)
- [intune-deviceconfig-windowsstartmenumodetype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windowsstartmenumodetype?view=graph-rest-1.0)
- [windowsUpdateForBusinessConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windowsupdateforbusinessconfiguration?view=graph-rest-1.0)
- [intune-deviceconfig-windowsupdateforbusinessupdateweeks](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windowsupdateforbusinessupdateweeks?view=graph-rest-1.0)
- [windowsUpdateInstallScheduleType](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windowsupdateinstallscheduletype?view=graph-rest-1.0)
- [intune-deviceconfig-windowsupdatenotificationdisplayoption](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windowsupdatenotificationdisplayoption?view=graph-rest-1.0)
- [intune-deviceconfig-windowsupdatetype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windowsupdatetype?view=graph-rest-1.0)
- [intune-deviceconfig-windowsuseraccountcontrolsettings](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windowsuseraccountcontrolsettings?view=graph-rest-1.0)
- [windowsVpnConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windowsvpnconfiguration?view=graph-rest-1.0)
- [intune-deviceconfig-windowsvpnconnectiontype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windowsvpnconnectiontype?view=graph-rest-1.0)
- [windowsWifiConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windowswificonfiguration?view=graph-rest-1.0)
- [windowsWifiEnterpriseEAPConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windowswifienterpriseeapconfiguration?view=graph-rest-1.0)
- [windowsWiredNetworkConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windowswirednetworkconfiguration?view=graph-rest-1.0)
- [windowsZtdnsConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windowsztdnsconfiguration?view=graph-rest-1.0)
- [windowsZtdnsExemptionRule](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windowsztdnsexemptionrule?view=graph-rest-1.0)
- [windowsZtdnsSecureDnsServer](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windowsztdnssecurednsserver?view=graph-rest-1.0)
- [intune-deviceconfig-wirednetworkauthenticationmethod](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-wirednetworkauthenticationmethod?view=graph-rest-1.0)
- [intune-deviceconfig-wirednetworkauthenticationtype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-wirednetworkauthenticationtype?view=graph-rest-1.0)
- [intune-deviceconfig-wirednetworkinterface](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-wirednetworkinterface?view=graph-rest-1.0)
- [wslDistributionConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-wsldistributionconfiguration?view=graph-rest-1.0)
- [deviceManagementComplianceActionItem](https://learn.microsoft.com/graph/api/resources/intune-deviceconfigv2-devicemanagementcomplianceactionitem?view=graph-rest-1.0)
- [intune-deviceconfigv2-devicemanagementcomplianceactiontype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfigv2-devicemanagementcomplianceactiontype?view=graph-rest-1.0)
- [deviceManagementCompliancePolicy](https://learn.microsoft.com/graph/api/resources/intune-deviceconfigv2-devicemanagementcompliancepolicy?view=graph-rest-1.0)
- [deviceManagementComplianceScheduledActionForRule](https://learn.microsoft.com/graph/api/resources/intune-deviceconfigv2-devicemanagementcompliancescheduledactionforrule?view=graph-rest-1.0)
- [deviceManagementConfigurationCategory](https://learn.microsoft.com/graph/api/resources/intune-deviceconfigv2-devicemanagementconfigurationcategory?view=graph-rest-1.0)
- [deviceManagementConfigurationChoiceSettingCollectionDefinition](https://learn.microsoft.com/graph/api/resources/intune-deviceconfigv2-devicemanagementconfigurationchoicesettingcollectiondefinition?view=graph-rest-1.0)
- [deviceManagementConfigurationChoiceSettingDefinition](https://learn.microsoft.com/graph/api/resources/intune-deviceconfigv2-devicemanagementconfigurationchoicesettingdefinition?view=graph-rest-1.0)
- [intune-deviceconfigv2-devicemanagementconfigurationcontroltype](https://learn.microsoft.com/graph/api/resources/intune-deviceconfigv2-devicemanagementconfigurationcontroltype?view=graph-rest-1.0)
- [deviceManagementConfigurationDependentOn](https://learn.microsoft.com/graph/api/resources/intune-deviceconfigv2-devicemanagementconfigurationdependenton?view=graph-rest-1.0)
- [deviceManagementConfigurationOptionDefinition](https://learn.microsoft.com/graph/api/resources/intune-deviceconfigv2-devicemanagementconfigurationoptiondefinition?view=graph-rest-1.0)
- [intune-deviceconfigv2-devicemanagementconfigurationplatforms](https://learn.microsoft.com/graph/api/resources/intune-deviceconfigv2-devicemanagementconfigurationplatforms?view=graph-rest-1.0)
- [deviceManagementConfigurationPolicy](https://learn.microsoft.com/graph/api/resources/intune-deviceconfigv2-devicemanagementconfigurationpolicy?view=graph-rest-1.0)
- [deviceManagementConfigurationPolicyTemplate](https://learn.microsoft.com/graph/api/resources/intune-deviceconfigv2-devicemanagementconfigurationpolicytemplate?view=graph-rest-1.0)
- [deviceManagementConfigurationPolicyTemplateReference](https://learn.microsoft.com/graph/api/resources/intune-deviceconfigv2-devicemanagementconfigurationpolicytemplatereference?view=graph-rest-1.0)
- [deviceManagementConfigurationRedirectSettingDefinition](https://learn.microsoft.com/graph/api/resources/intune-deviceconfigv2-devicemanagementconfigurationredirectsettingdefinition?view=graph-rest-1.0)
- [deviceManagementConfigurationReferredSettingInformation](https://learn.microsoft.com/graph/api/resources/intune-deviceconfigv2-devicemanagementconfigurationreferredsettinginformation?view=graph-rest-1.0)
- [deviceManagementConfigurationSetting](https://learn.microsoft.com/graph/api/resources/intune-deviceconfigv2-devicemanagementconfigurationsetting?view=graph-rest-1.0)
- [intune-deviceconfigv2-devicemanagementconfigurationsettingaccesstypes](https://learn.microsoft.com/graph/api/resources/intune-deviceconfigv2-devicemanagementconfigurationsettingaccesstypes?view=graph-rest-1.0)
- [deviceManagementConfigurationSettingApplicability](https://learn.microsoft.com/graph/api/resources/intune-deviceconfigv2-devicemanagementconfigurationsettingapplicability?view=graph-rest-1.0)
- [deviceManagementConfigurationSettingDefinition](https://learn.microsoft.com/graph/api/resources/intune-deviceconfigv2-devicemanagementconfigurationsettingdefinition?view=graph-rest-1.0)
- [deviceManagementConfigurationSettingDependedOnBy](https://learn.microsoft.com/graph/api/resources/intune-deviceconfigv2-devicemanagementconfigurationsettingdependedonby?view=graph-rest-1.0)
- [deviceManagementConfigurationSettingGroupCollectionDefinition](https://learn.microsoft.com/graph/api/resources/intune-deviceconfigv2-devicemanagementconfigurationsettinggroupcollectiondefinition?view=graph-rest-1.0)
- [deviceManagementConfigurationSettingGroupDefinition](https://learn.microsoft.com/graph/api/resources/intune-deviceconfigv2-devicemanagementconfigurationsettinggroupdefinition?view=graph-rest-1.0)
- [deviceManagementConfigurationSettingInstance](https://learn.microsoft.com/graph/api/resources/intune-deviceconfigv2-devicemanagementconfigurationsettinginstance?view=graph-rest-1.0)
- [deviceManagementConfigurationSettingInstanceTemplate](https://learn.microsoft.com/graph/api/resources/intune-deviceconfigv2-devicemanagementconfigurationsettinginstancetemplate?view=graph-rest-1.0)
- [deviceManagementConfigurationSettingOccurrence](https://learn.microsoft.com/graph/api/resources/intune-deviceconfigv2-devicemanagementconfigurationsettingoccurrence?view=graph-rest-1.0)
- [intune-deviceconfigv2-devicemanagementconfigurationsettingrisklevel](https://learn.microsoft.com/graph/api/resources/intune-deviceconfigv2-devicemanagementconfigurationsettingrisklevel?view=graph-rest-1.0)
- [deviceManagementConfigurationSettingTemplate](https://learn.microsoft.com/graph/api/resources/intune-deviceconfigv2-devicemanagementconfigurationsettingtemplate?view=graph-rest-1.0)
- [intune-deviceconfigv2-devicemanagementconfigurationsettingusage](https://learn.microsoft.com/graph/api/resources/intune-deviceconfigv2-devicemanagementconfigurationsettingusage?view=graph-rest-1.0)
- [deviceManagementConfigurationSettingValue](https://learn.microsoft.com/graph/api/resources/intune-deviceconfigv2-devicemanagementconfigurationsettingvalue?view=graph-rest-1.0)
- [deviceManagementConfigurationSettingValueDefinition](https://learn.microsoft.com/graph/api/resources/intune-deviceconfigv2-devicemanagementconfigurationsettingvaluedefinition?view=graph-rest-1.0)
- [intune-deviceconfigv2-devicemanagementconfigurationsettingvisibility](https://learn.microsoft.com/graph/api/resources/intune-deviceconfigv2-devicemanagementconfigurationsettingvisibility?view=graph-rest-1.0)
- [deviceManagementConfigurationSimpleSettingCollectionDefinition](https://learn.microsoft.com/graph/api/resources/intune-deviceconfigv2-devicemanagementconfigurationsimplesettingcollectiondefinition?view=graph-rest-1.0)
- [deviceManagementConfigurationSimpleSettingDefinition](https://learn.microsoft.com/graph/api/resources/intune-deviceconfigv2-devicemanagementconfigurationsimplesettingdefinition?view=graph-rest-1.0)
- [intune-deviceconfigv2-devicemanagementconfigurationtechnologies](https://learn.microsoft.com/graph/api/resources/intune-deviceconfigv2-devicemanagementconfigurationtechnologies?view=graph-rest-1.0)
- [intune-deviceconfigv2-devicemanagementconfigurationtemplatefamily](https://learn.microsoft.com/graph/api/resources/intune-deviceconfigv2-devicemanagementconfigurationtemplatefamily?view=graph-rest-1.0)
- [deviceManagementPriorityMetaData](https://learn.microsoft.com/graph/api/resources/intune-deviceconfigv2-devicemanagementprioritymetadata?view=graph-rest-1.0)
- [deviceManagementReusablePolicySetting](https://learn.microsoft.com/graph/api/resources/intune-deviceconfigv2-devicemanagementreusablepolicysetting?view=graph-rest-1.0)
- [deviceManagementSettingInsightsDefinition](https://learn.microsoft.com/graph/api/resources/intune-deviceconfigv2-devicemanagementsettinginsightsdefinition?view=graph-rest-1.0)
- [deviceManagementTemplateInsightsDefinition](https://learn.microsoft.com/graph/api/resources/intune-deviceconfigv2-devicemanagementtemplateinsightsdefinition?view=graph-rest-1.0)
- [intune-deviceconfigv2-devicemanagementtemplatelifecyclestate](https://learn.microsoft.com/graph/api/resources/intune-deviceconfigv2-devicemanagementtemplatelifecyclestate?view=graph-rest-1.0)
- [deviceManagementAbstractComplexSettingDefinition](https://learn.microsoft.com/graph/api/resources/intune-deviceintent-devicemanagementabstractcomplexsettingdefinition?view=graph-rest-1.0)
- [deviceManagementAbstractComplexSettingInstance](https://learn.microsoft.com/graph/api/resources/intune-deviceintent-devicemanagementabstractcomplexsettinginstance?view=graph-rest-1.0)
- [deviceManagementBooleanSettingInstance](https://learn.microsoft.com/graph/api/resources/intune-deviceintent-devicemanagementbooleansettinginstance?view=graph-rest-1.0)
- [deviceManagementCollectionSettingDefinition](https://learn.microsoft.com/graph/api/resources/intune-deviceintent-devicemanagementcollectionsettingdefinition?view=graph-rest-1.0)
- [deviceManagementCollectionSettingInstance](https://learn.microsoft.com/graph/api/resources/intune-deviceintent-devicemanagementcollectionsettinginstance?view=graph-rest-1.0)
- [deviceManagementComplexSettingDefinition](https://learn.microsoft.com/graph/api/resources/intune-deviceintent-devicemanagementcomplexsettingdefinition?view=graph-rest-1.0)
- [deviceManagementComplexSettingInstance](https://learn.microsoft.com/graph/api/resources/intune-deviceintent-devicemanagementcomplexsettinginstance?view=graph-rest-1.0)
- [deviceManagementConstraint](https://learn.microsoft.com/graph/api/resources/intune-deviceintent-devicemanagementconstraint?view=graph-rest-1.0)
- [deviceManagementIntegerSettingInstance](https://learn.microsoft.com/graph/api/resources/intune-deviceintent-devicemanagementintegersettinginstance?view=graph-rest-1.0)
- [deviceManagementIntent](https://learn.microsoft.com/graph/api/resources/intune-deviceintent-devicemanagementintent?view=graph-rest-1.0)
- [deviceManagementIntentAssignment](https://learn.microsoft.com/graph/api/resources/intune-deviceintent-devicemanagementintentassignment?view=graph-rest-1.0)
- [deviceManagementIntentCustomizedSetting](https://learn.microsoft.com/graph/api/resources/intune-deviceintent-devicemanagementintentcustomizedsetting?view=graph-rest-1.0)
- [deviceManagementIntentDeviceSettingStateSummary](https://learn.microsoft.com/graph/api/resources/intune-deviceintent-devicemanagementintentdevicesettingstatesummary?view=graph-rest-1.0)
- [deviceManagementIntentDeviceState](https://learn.microsoft.com/graph/api/resources/intune-deviceintent-devicemanagementintentdevicestate?view=graph-rest-1.0)
- [deviceManagementIntentDeviceStateSummary](https://learn.microsoft.com/graph/api/resources/intune-deviceintent-devicemanagementintentdevicestatesummary?view=graph-rest-1.0)
- [deviceManagementIntentSettingCategory](https://learn.microsoft.com/graph/api/resources/intune-deviceintent-devicemanagementintentsettingcategory?view=graph-rest-1.0)
- [deviceManagementIntentUserState](https://learn.microsoft.com/graph/api/resources/intune-deviceintent-devicemanagementintentuserstate?view=graph-rest-1.0)
- [deviceManagementIntentUserStateSummary](https://learn.microsoft.com/graph/api/resources/intune-deviceintent-devicemanagementintentuserstatesummary?view=graph-rest-1.0)
- [deviceManagementSettingCategory](https://learn.microsoft.com/graph/api/resources/intune-deviceintent-devicemanagementsettingcategory?view=graph-rest-1.0)
- [deviceManagementSettingComparison](https://learn.microsoft.com/graph/api/resources/intune-deviceintent-devicemanagementsettingcomparison?view=graph-rest-1.0)
- [deviceManagementSettingDefinition](https://learn.microsoft.com/graph/api/resources/intune-deviceintent-devicemanagementsettingdefinition?view=graph-rest-1.0)
- [deviceManagementSettingDependency](https://learn.microsoft.com/graph/api/resources/intune-deviceintent-devicemanagementsettingdependency?view=graph-rest-1.0)
- [deviceManagementSettingInstance](https://learn.microsoft.com/graph/api/resources/intune-deviceintent-devicemanagementsettinginstance?view=graph-rest-1.0)
- [deviceManagementStringSettingInstance](https://learn.microsoft.com/graph/api/resources/intune-deviceintent-devicemanagementstringsettinginstance?view=graph-rest-1.0)
- [deviceManagementTemplate](https://learn.microsoft.com/graph/api/resources/intune-deviceintent-devicemanagementtemplate?view=graph-rest-1.0)
- [deviceManagementTemplateSettingCategory](https://learn.microsoft.com/graph/api/resources/intune-deviceintent-devicemanagementtemplatesettingcategory?view=graph-rest-1.0)
- [intune-deviceintent-devicemanagementtemplatesubtype](https://learn.microsoft.com/graph/api/resources/intune-deviceintent-devicemanagementtemplatesubtype?view=graph-rest-1.0)
- [intune-deviceintent-devicemanagementtemplatetype](https://learn.microsoft.com/graph/api/resources/intune-deviceintent-devicemanagementtemplatetype?view=graph-rest-1.0)
- [intune-deviceintent-devicemanangementintentvaluetype](https://learn.microsoft.com/graph/api/resources/intune-deviceintent-devicemanangementintentvaluetype?view=graph-rest-1.0)
- [intune-deviceintent-policyplatformtype](https://learn.microsoft.com/graph/api/resources/intune-deviceintent-policyplatformtype?view=graph-rest-1.0)
- [securityBaselineCategoryStateSummary](https://learn.microsoft.com/graph/api/resources/intune-deviceintent-securitybaselinecategorystatesummary?view=graph-rest-1.0)
- [intune-deviceintent-securitybaselinecompliancestate](https://learn.microsoft.com/graph/api/resources/intune-deviceintent-securitybaselinecompliancestate?view=graph-rest-1.0)
- [securityBaselineDeviceState](https://learn.microsoft.com/graph/api/resources/intune-deviceintent-securitybaselinedevicestate?view=graph-rest-1.0)
- [securityBaselineStateSummary](https://learn.microsoft.com/graph/api/resources/intune-deviceintent-securitybaselinestatesummary?view=graph-rest-1.0)
- [securityBaselineTemplate](https://learn.microsoft.com/graph/api/resources/intune-deviceintent-securitybaselinetemplate?view=graph-rest-1.0)
- [appLogCollectionDownloadDetails](https://learn.microsoft.com/graph/api/resources/intune-devices-applogcollectiondownloaddetails?view=graph-rest-1.0)
- [appLogCollectionRequest](https://learn.microsoft.com/graph/api/resources/intune-devices-applogcollectionrequest?view=graph-rest-1.0)
- [intune-devices-apploguploadstate](https://learn.microsoft.com/graph/api/resources/intune-devices-apploguploadstate?view=graph-rest-1.0)
- [intune-devices-chassistype](https://learn.microsoft.com/graph/api/resources/intune-devices-chassistype?view=graph-rest-1.0)
- [chromeOSDeviceProperty](https://learn.microsoft.com/graph/api/resources/intune-devices-chromeosdeviceproperty?view=graph-rest-1.0)
- [cloudPCConnectivityIssue](https://learn.microsoft.com/graph/api/resources/intune-devices-cloudpcconnectivityissue?view=graph-rest-1.0)
- [comanagementEligibleDevice](https://learn.microsoft.com/graph/api/resources/intune-devices-comanagementeligibledevice?view=graph-rest-1.0)
- [intune-devices-comanagementeligibletype](https://learn.microsoft.com/graph/api/resources/intune-devices-comanagementeligibletype?view=graph-rest-1.0)
- [intune-devices-compliancestate](https://learn.microsoft.com/graph/api/resources/intune-devices-compliancestate?view=graph-rest-1.0)
- [configurationManagerClientEnabledFeatures](https://learn.microsoft.com/graph/api/resources/intune-devices-configurationmanagerclientenabledfeatures?view=graph-rest-1.0)
- [configurationManagerClientHealthState](https://learn.microsoft.com/graph/api/resources/intune-devices-configurationmanagerclienthealthstate?view=graph-rest-1.0)
- [configurationManagerClientInformation](https://learn.microsoft.com/graph/api/resources/intune-devices-configurationmanagerclientinformation?view=graph-rest-1.0)
- [dataSharingConsent](https://learn.microsoft.com/graph/api/resources/intune-devices-datasharingconsent?view=graph-rest-1.0)
- [detectedApp](https://learn.microsoft.com/graph/api/resources/intune-devices-detectedapp?view=graph-rest-1.0)
- [intune-devices-detectedappplatformtype](https://learn.microsoft.com/graph/api/resources/intune-devices-detectedappplatformtype?view=graph-rest-1.0)
- [intune-devices-deviceactioncategory](https://learn.microsoft.com/graph/api/resources/intune-devices-deviceactioncategory?view=graph-rest-1.0)
- [deviceActionResult](https://learn.microsoft.com/graph/api/resources/intune-devices-deviceactionresult?view=graph-rest-1.0)
- [deviceComplianceScriptDeviceState](https://learn.microsoft.com/graph/api/resources/intune-devices-devicecompliancescriptdevicestate?view=graph-rest-1.0)
- [deviceComplianceScriptRunSummary](https://learn.microsoft.com/graph/api/resources/intune-devices-devicecompliancescriptrunsummary?view=graph-rest-1.0)
- [deviceExchangeAccessStateSummary](https://learn.microsoft.com/graph/api/resources/intune-devices-deviceexchangeaccessstatesummary?view=graph-rest-1.0)
- [deviceHealthAttestationState](https://learn.microsoft.com/graph/api/resources/intune-devices-devicehealthattestationstate?view=graph-rest-1.0)
- [deviceHealthScriptAssignment](https://learn.microsoft.com/graph/api/resources/intune-devices-devicehealthscriptassignment?view=graph-rest-1.0)
- [deviceHealthScriptDeviceState](https://learn.microsoft.com/graph/api/resources/intune-devices-devicehealthscriptdevicestate?view=graph-rest-1.0)
- [deviceHealthScriptPolicyState](https://learn.microsoft.com/graph/api/resources/intune-devices-devicehealthscriptpolicystate?view=graph-rest-1.0)
- [deviceHealthScriptRunSchedule](https://learn.microsoft.com/graph/api/resources/intune-devices-devicehealthscriptrunschedule?view=graph-rest-1.0)
- [deviceHealthScriptRunSummary](https://learn.microsoft.com/graph/api/resources/intune-devices-devicehealthscriptrunsummary?view=graph-rest-1.0)
- [deviceIdentityAttestationDetail](https://learn.microsoft.com/graph/api/resources/intune-devices-deviceidentityattestationdetail?view=graph-rest-1.0)
- [deviceLogCollectionResponse](https://learn.microsoft.com/graph/api/resources/intune-devices-devicelogcollectionresponse?view=graph-rest-1.0)
- [intune-devices-devicemanagementexchangeaccessstate](https://learn.microsoft.com/graph/api/resources/intune-devices-devicemanagementexchangeaccessstate?view=graph-rest-1.0)
- [intune-devices-devicemanagementexchangeaccessstatereason](https://learn.microsoft.com/graph/api/resources/intune-devices-devicemanagementexchangeaccessstatereason?view=graph-rest-1.0)
- [deviceManagementScriptAssignment](https://learn.microsoft.com/graph/api/resources/intune-devices-devicemanagementscriptassignment?view=graph-rest-1.0)
- [deviceManagementScriptDeviceState](https://learn.microsoft.com/graph/api/resources/intune-devices-devicemanagementscriptdevicestate?view=graph-rest-1.0)
- [deviceManagementScriptGroupAssignment](https://learn.microsoft.com/graph/api/resources/intune-devices-devicemanagementscriptgroupassignment?view=graph-rest-1.0)
- [deviceManagementScriptRunSummary](https://learn.microsoft.com/graph/api/resources/intune-devices-devicemanagementscriptrunsummary?view=graph-rest-1.0)
- [deviceManagementScriptUserState](https://learn.microsoft.com/graph/api/resources/intune-devices-devicemanagementscriptuserstate?view=graph-rest-1.0)
- [deviceOperatingSystemSummary](https://learn.microsoft.com/graph/api/resources/intune-devices-deviceoperatingsystemsummary?view=graph-rest-1.0)
- [intune-devices-deviceregistrationstate](https://learn.microsoft.com/graph/api/resources/intune-devices-deviceregistrationstate?view=graph-rest-1.0)
- [intune-devices-devicetype](https://learn.microsoft.com/graph/api/resources/intune-devices-devicetype?view=graph-rest-1.0)
- [hardwareInformation](https://learn.microsoft.com/graph/api/resources/intune-devices-hardwareinformation?view=graph-rest-1.0)
- [intune-devices-healthstate](https://learn.microsoft.com/graph/api/resources/intune-devices-healthstate?view=graph-rest-1.0)
- [intune-devices-jointype](https://learn.microsoft.com/graph/api/resources/intune-devices-jointype?view=graph-rest-1.0)
- [keyValuePair_2OfString_String](https://learn.microsoft.com/graph/api/resources/intune-devices-keyvaluepair_2ofstring_string?view=graph-rest-1.0)
- [loggedOnUser](https://learn.microsoft.com/graph/api/resources/intune-devices-loggedonuser?view=graph-rest-1.0)
- [intune-devices-lostmodestate](https://learn.microsoft.com/graph/api/resources/intune-devices-lostmodestate?view=graph-rest-1.0)
- [malwareStateForWindowsDevice](https://learn.microsoft.com/graph/api/resources/intune-devices-malwarestateforwindowsdevice?view=graph-rest-1.0)
- [managedDevice](https://learn.microsoft.com/graph/api/resources/intune-devices-manageddevice?view=graph-rest-1.0)
- [intune-devices-manageddevicearchitecture](https://learn.microsoft.com/graph/api/resources/intune-devices-manageddevicearchitecture?view=graph-rest-1.0)
- [intune-devices-manageddevicemanagementfeatures](https://learn.microsoft.com/graph/api/resources/intune-devices-manageddevicemanagementfeatures?view=graph-rest-1.0)
- [managedDeviceModelsAndManufacturers](https://learn.microsoft.com/graph/api/resources/intune-devices-manageddevicemodelsandmanufacturers?view=graph-rest-1.0)
- [managedDeviceOverview](https://learn.microsoft.com/graph/api/resources/intune-devices-manageddeviceoverview?view=graph-rest-1.0)
- [intune-devices-manageddevicepartnerreportedhealthstate](https://learn.microsoft.com/graph/api/resources/intune-devices-manageddevicepartnerreportedhealthstate?view=graph-rest-1.0)
- [intune-devices-managedinstallerstatus](https://learn.microsoft.com/graph/api/resources/intune-devices-managedinstallerstatus?view=graph-rest-1.0)
- [intune-devices-managementstate](https://learn.microsoft.com/graph/api/resources/intune-devices-managementstate?view=graph-rest-1.0)
- [privilegeManagementElevation](https://learn.microsoft.com/graph/api/resources/intune-devices-privilegemanagementelevation?view=graph-rest-1.0)
- [intune-devices-privilegemanagementelevationtype](https://learn.microsoft.com/graph/api/resources/intune-devices-privilegemanagementelevationtype?view=graph-rest-1.0)
- [intune-devices-privilegemanagementendusertype](https://learn.microsoft.com/graph/api/resources/intune-devices-privilegemanagementendusertype?view=graph-rest-1.0)
- [intune-devices-privilegemanagementprocesstype](https://learn.microsoft.com/graph/api/resources/intune-devices-privilegemanagementprocesstype?view=graph-rest-1.0)
- [intune-devices-remediationstate](https://learn.microsoft.com/graph/api/resources/intune-devices-remediationstate?view=graph-rest-1.0)
- [intune-devices-remoteaction](https://learn.microsoft.com/graph/api/resources/intune-devices-remoteaction?view=graph-rest-1.0)
- [remoteActionAudit](https://learn.microsoft.com/graph/api/resources/intune-devices-remoteactionaudit?view=graph-rest-1.0)
- [tenantAttachRBAC](https://learn.microsoft.com/graph/api/resources/intune-devices-tenantattachrbac?view=graph-rest-1.0)
- [userExperienceAnalyticsAnomaly](https://learn.microsoft.com/graph/api/resources/intune-devices-userexperienceanalyticsanomaly?view=graph-rest-1.0)
- [userExperienceAnalyticsAnomalyCorrelationGroupOverview](https://learn.microsoft.com/graph/api/resources/intune-devices-userexperienceanalyticsanomalycorrelationgroupoverview?view=graph-rest-1.0)
- [userExperienceAnalyticsAnomalyDevice](https://learn.microsoft.com/graph/api/resources/intune-devices-userexperienceanalyticsanomalydevice?view=graph-rest-1.0)
- [userExperienceAnalyticsAppHealthApplicationPerformance](https://learn.microsoft.com/graph/api/resources/intune-devices-userexperienceanalyticsapphealthapplicationperformance?view=graph-rest-1.0)
- [userExperienceAnalyticsAppHealthAppPerformanceByAppVersion](https://learn.microsoft.com/graph/api/resources/intune-devices-userexperienceanalyticsapphealthappperformancebyappversion?view=graph-rest-1.0)
- [userExperienceAnalyticsAppHealthAppPerformanceByAppVersionDetails](https://learn.microsoft.com/graph/api/resources/intune-devices-userexperienceanalyticsapphealthappperformancebyappversiondetails?view=graph-rest-1.0)
- [userExperienceAnalyticsAppHealthAppPerformanceByAppVersionDeviceId](https://learn.microsoft.com/graph/api/resources/intune-devices-userexperienceanalyticsapphealthappperformancebyappversiondeviceid?view=graph-rest-1.0)
- [userExperienceAnalyticsAppHealthAppPerformanceByOSVersion](https://learn.microsoft.com/graph/api/resources/intune-devices-userexperienceanalyticsapphealthappperformancebyosversion?view=graph-rest-1.0)
- [userExperienceAnalyticsAppHealthDeviceModelPerformance](https://learn.microsoft.com/graph/api/resources/intune-devices-userexperienceanalyticsapphealthdevicemodelperformance?view=graph-rest-1.0)
- [userExperienceAnalyticsAppHealthDevicePerformance](https://learn.microsoft.com/graph/api/resources/intune-devices-userexperienceanalyticsapphealthdeviceperformance?view=graph-rest-1.0)
- [userExperienceAnalyticsAppHealthDevicePerformanceDetails](https://learn.microsoft.com/graph/api/resources/intune-devices-userexperienceanalyticsapphealthdeviceperformancedetails?view=graph-rest-1.0)
- [userExperienceAnalyticsAppHealthOSVersionPerformance](https://learn.microsoft.com/graph/api/resources/intune-devices-userexperienceanalyticsapphealthosversionperformance?view=graph-rest-1.0)
- [userExperienceAnalyticsBatteryHealthAppImpact](https://learn.microsoft.com/graph/api/resources/intune-devices-userexperienceanalyticsbatteryhealthappimpact?view=graph-rest-1.0)
- [userExperienceAnalyticsBatteryHealthDeviceAppImpact](https://learn.microsoft.com/graph/api/resources/intune-devices-userexperienceanalyticsbatteryhealthdeviceappimpact?view=graph-rest-1.0)
- [userExperienceAnalyticsBatteryHealthDeviceRuntimeHistory](https://learn.microsoft.com/graph/api/resources/intune-devices-userexperienceanalyticsbatteryhealthdeviceruntimehistory?view=graph-rest-1.0)
- [userExperienceAnalyticsBatteryHealthModelPerformance](https://learn.microsoft.com/graph/api/resources/intune-devices-userexperienceanalyticsbatteryhealthmodelperformance?view=graph-rest-1.0)
- [userExperienceAnalyticsBatteryHealthOsPerformance](https://learn.microsoft.com/graph/api/resources/intune-devices-userexperienceanalyticsbatteryhealthosperformance?view=graph-rest-1.0)
- [userExperienceAnalyticsDevicePerformance](https://learn.microsoft.com/graph/api/resources/intune-devices-userexperienceanalyticsdeviceperformance?view=graph-rest-1.0)
- [userExperienceAnalyticsDeviceScope](https://learn.microsoft.com/graph/api/resources/intune-devices-userexperienceanalyticsdevicescope?view=graph-rest-1.0)
- [userExperienceAnalyticsDeviceStartupHistory](https://learn.microsoft.com/graph/api/resources/intune-devices-userexperienceanalyticsdevicestartuphistory?view=graph-rest-1.0)
- [userExperienceAnalyticsDeviceStartupProcess](https://learn.microsoft.com/graph/api/resources/intune-devices-userexperienceanalyticsdevicestartupprocess?view=graph-rest-1.0)
- [userExperienceAnalyticsDeviceStartupProcessPerformance](https://learn.microsoft.com/graph/api/resources/intune-devices-userexperienceanalyticsdevicestartupprocessperformance?view=graph-rest-1.0)
- [userExperienceAnalyticsDeviceTimelineEvents](https://learn.microsoft.com/graph/api/resources/intune-devices-userexperienceanalyticsdevicetimelineevents?view=graph-rest-1.0)
- [userExperienceAnalyticsDeviceWithoutCloudIdentity](https://learn.microsoft.com/graph/api/resources/intune-devices-userexperienceanalyticsdevicewithoutcloudidentity?view=graph-rest-1.0)
- [userExperienceAnalyticsImpactingProcess](https://learn.microsoft.com/graph/api/resources/intune-devices-userexperienceanalyticsimpactingprocess?view=graph-rest-1.0)
- [userExperienceAnalyticsMetric](https://learn.microsoft.com/graph/api/resources/intune-devices-userexperienceanalyticsmetric?view=graph-rest-1.0)
- [userExperienceAnalyticsMetricHistory](https://learn.microsoft.com/graph/api/resources/intune-devices-userexperienceanalyticsmetrichistory?view=graph-rest-1.0)
- [userExperienceAnalyticsModelScores](https://learn.microsoft.com/graph/api/resources/intune-devices-userexperienceanalyticsmodelscores?view=graph-rest-1.0)
- [userExperienceAnalyticsNotAutopilotReadyDevice](https://learn.microsoft.com/graph/api/resources/intune-devices-userexperienceanalyticsnotautopilotreadydevice?view=graph-rest-1.0)
- [userExperienceAnalyticsRegressionSummary](https://learn.microsoft.com/graph/api/resources/intune-devices-userexperienceanalyticsregressionsummary?view=graph-rest-1.0)
- [userExperienceAnalyticsRemoteConnection](https://learn.microsoft.com/graph/api/resources/intune-devices-userexperienceanalyticsremoteconnection?view=graph-rest-1.0)
- [userExperienceAnalyticsResourcePerformance](https://learn.microsoft.com/graph/api/resources/intune-devices-userexperienceanalyticsresourceperformance?view=graph-rest-1.0)
- [userExperienceAnalyticsScoreHistory](https://learn.microsoft.com/graph/api/resources/intune-devices-userexperienceanalyticsscorehistory?view=graph-rest-1.0)
- [intune-devices-userexperienceanalyticssummarizedby](https://learn.microsoft.com/graph/api/resources/intune-devices-userexperienceanalyticssummarizedby?view=graph-rest-1.0)
- [userExperienceAnalyticsWorkFromAnywhereDevice](https://learn.microsoft.com/graph/api/resources/intune-devices-userexperienceanalyticsworkfromanywheredevice?view=graph-rest-1.0)
- [userExperienceAnalyticsWorkFromAnywhereMetric](https://learn.microsoft.com/graph/api/resources/intune-devices-userexperienceanalyticsworkfromanywheremetric?view=graph-rest-1.0)
- [userExperienceAnalyticsWorkFromAnywhereModelPerformance](https://learn.microsoft.com/graph/api/resources/intune-devices-userexperienceanalyticsworkfromanywheremodelperformance?view=graph-rest-1.0)
- [intune-devices-windowsdefenderproductstatus](https://learn.microsoft.com/graph/api/resources/intune-devices-windowsdefenderproductstatus?view=graph-rest-1.0)
- [intune-devices-windowsdevicehealthstate](https://learn.microsoft.com/graph/api/resources/intune-devices-windowsdevicehealthstate?view=graph-rest-1.0)
- [windowsDeviceMalwareState](https://learn.microsoft.com/graph/api/resources/intune-devices-windowsdevicemalwarestate?view=graph-rest-1.0)
- [intune-devices-windowsmalwarecategory](https://learn.microsoft.com/graph/api/resources/intune-devices-windowsmalwarecategory?view=graph-rest-1.0)
- [intune-devices-windowsmalwareexecutionstate](https://learn.microsoft.com/graph/api/resources/intune-devices-windowsmalwareexecutionstate?view=graph-rest-1.0)
- [windowsMalwareInformation](https://learn.microsoft.com/graph/api/resources/intune-devices-windowsmalwareinformation?view=graph-rest-1.0)
- [intune-devices-windowsmalwareseverity](https://learn.microsoft.com/graph/api/resources/intune-devices-windowsmalwareseverity?view=graph-rest-1.0)
- [intune-devices-windowsmalwarestate](https://learn.microsoft.com/graph/api/resources/intune-devices-windowsmalwarestate?view=graph-rest-1.0)
- [intune-devices-windowsmalwarethreatstate](https://learn.microsoft.com/graph/api/resources/intune-devices-windowsmalwarethreatstate?view=graph-rest-1.0)
- [windowsManagedDevice](https://learn.microsoft.com/graph/api/resources/intune-devices-windowsmanageddevice?view=graph-rest-1.0)
- [windowsManagementApp](https://learn.microsoft.com/graph/api/resources/intune-devices-windowsmanagementapp?view=graph-rest-1.0)
- [windowsManagementAppHealthState](https://learn.microsoft.com/graph/api/resources/intune-devices-windowsmanagementapphealthstate?view=graph-rest-1.0)
- [windowsProtectionState](https://learn.microsoft.com/graph/api/resources/intune-devices-windowsprotectionstate?view=graph-rest-1.0)
- [appleEnrollmentProfileAssignment](https://learn.microsoft.com/graph/api/resources/intune-enrollment-appleenrollmentprofileassignment?view=graph-rest-1.0)
- [depEnrollmentBaseProfile](https://learn.microsoft.com/graph/api/resources/intune-enrollment-depenrollmentbaseprofile?view=graph-rest-1.0)
- [depIOSEnrollmentProfile](https://learn.microsoft.com/graph/api/resources/intune-enrollment-depiosenrollmentprofile?view=graph-rest-1.0)
- [depMacOSEnrollmentProfile](https://learn.microsoft.com/graph/api/resources/intune-enrollment-depmacosenrollmentprofile?view=graph-rest-1.0)
- [depProfileAdminAccountPasswordRotationSetting](https://learn.microsoft.com/graph/api/resources/intune-enrollment-depprofileadminaccountpasswordrotationsetting?view=graph-rest-1.0)
- [depTvOSEnrollmentProfile](https://learn.microsoft.com/graph/api/resources/intune-enrollment-deptvosenrollmentprofile?view=graph-rest-1.0)
- [depVisionOSEnrollmentProfile](https://learn.microsoft.com/graph/api/resources/intune-enrollment-depvisionosenrollmentprofile?view=graph-rest-1.0)
- [intune-enrollment-discoverysource](https://learn.microsoft.com/graph/api/resources/intune-enrollment-discoverysource?view=graph-rest-1.0)
- [enrollmentProfile](https://learn.microsoft.com/graph/api/resources/intune-enrollment-enrollmentprofile?view=graph-rest-1.0)
- [intune-enrollment-enrollmentstate](https://learn.microsoft.com/graph/api/resources/intune-enrollment-enrollmentstate?view=graph-rest-1.0)
- [importedAppleDeviceIdentity](https://learn.microsoft.com/graph/api/resources/intune-enrollment-importedappledeviceidentity?view=graph-rest-1.0)
- [importedAppleDeviceIdentityResult](https://learn.microsoft.com/graph/api/resources/intune-enrollment-importedappledeviceidentityresult?view=graph-rest-1.0)
- [importedDeviceIdentity](https://learn.microsoft.com/graph/api/resources/intune-enrollment-importeddeviceidentity?view=graph-rest-1.0)
- [importedDeviceIdentityResult](https://learn.microsoft.com/graph/api/resources/intune-enrollment-importeddeviceidentityresult?view=graph-rest-1.0)
- [intune-enrollment-importeddeviceidentitytype](https://learn.microsoft.com/graph/api/resources/intune-enrollment-importeddeviceidentitytype?view=graph-rest-1.0)
- [intune-enrollment-itunespairingmode](https://learn.microsoft.com/graph/api/resources/intune-enrollment-itunespairingmode?view=graph-rest-1.0)
- [managementCertificateWithThumbprint](https://learn.microsoft.com/graph/api/resources/intune-enrollment-managementcertificatewiththumbprint?view=graph-rest-1.0)
- [intune-enrollment-platform](https://learn.microsoft.com/graph/api/resources/intune-enrollment-platform?view=graph-rest-1.0)
- [suggestedEnrollmentLimit](https://learn.microsoft.com/graph/api/resources/intune-enrollment-suggestedenrollmentlimit?view=graph-rest-1.0)
- [windowsAutopilotDeploymentProfileAssignment](https://learn.microsoft.com/graph/api/resources/intune-enrollment-windowsautopilotdeploymentprofileassignment?view=graph-rest-1.0)
- [windowsAutopilotDeviceIdentity](https://learn.microsoft.com/graph/api/resources/intune-enrollment-windowsautopilotdeviceidentity?view=graph-rest-1.0)
- [intune-enrollment-windowsautopilotdeviceremediationstate](https://learn.microsoft.com/graph/api/resources/intune-enrollment-windowsautopilotdeviceremediationstate?view=graph-rest-1.0)
- [intune-enrollment-windowsautopilotprofileassignmentdetailedstatus](https://learn.microsoft.com/graph/api/resources/intune-enrollment-windowsautopilotprofileassignmentdetailedstatus?view=graph-rest-1.0)
- [intune-enrollment-windowsautopilotprofileassignmentstatus](https://learn.microsoft.com/graph/api/resources/intune-enrollment-windowsautopilotprofileassignmentstatus?view=graph-rest-1.0)
- [windowsAutopilotSettings](https://learn.microsoft.com/graph/api/resources/intune-enrollment-windowsautopilotsettings?view=graph-rest-1.0)
- [intune-enrollment-windowsautopilotsyncstatus](https://learn.microsoft.com/graph/api/resources/intune-enrollment-windowsautopilotsyncstatus?view=graph-rest-1.0)
- [intune-enrollment-windowsautopilotuserlessenrollmentstatus](https://learn.microsoft.com/graph/api/resources/intune-enrollment-windowsautopilotuserlessenrollmentstatus?view=graph-rest-1.0)
- [elevationRequestApplicationDetail](https://learn.microsoft.com/graph/api/resources/intune-epmgraphapiservice-elevationrequestapplicationdetail?view=graph-rest-1.0)
- [intune-epmgraphapiservice-elevationrequeststate](https://learn.microsoft.com/graph/api/resources/intune-epmgraphapiservice-elevationrequeststate?view=graph-rest-1.0)
- [privilegeManagementElevationRequest](https://learn.microsoft.com/graph/api/resources/intune-epmgraphapiservice-privilegemanagementelevationrequest?view=graph-rest-1.0)
- [embeddedSIMActivationCode](https://learn.microsoft.com/graph/api/resources/intune-esim-embeddedsimactivationcode?view=graph-rest-1.0)
- [embeddedSIMActivationCodePool](https://learn.microsoft.com/graph/api/resources/intune-esim-embeddedsimactivationcodepool?view=graph-rest-1.0)
- [embeddedSIMActivationCodePoolAssignment](https://learn.microsoft.com/graph/api/resources/intune-esim-embeddedsimactivationcodepoolassignment?view=graph-rest-1.0)
- [embeddedSIMDeviceState](https://learn.microsoft.com/graph/api/resources/intune-esim-embeddedsimdevicestate?view=graph-rest-1.0)
- [intune-esim-embeddedsimdevicestatevalue](https://learn.microsoft.com/graph/api/resources/intune-esim-embeddedsimdevicestatevalue?view=graph-rest-1.0)
- [intune-gntgraphservice-deviceandappmanagementarea](https://learn.microsoft.com/graph/api/resources/intune-gntgraphservice-deviceandappmanagementarea?view=graph-rest-1.0)
- [deviceAndAppManagementAssignment](https://learn.microsoft.com/graph/api/resources/intune-gntgraphservice-deviceandappmanagementassignment?view=graph-rest-1.0)
- [intune-gntgraphservice-deviceandappmanagementassignmentlinktype](https://learn.microsoft.com/graph/api/resources/intune-gntgraphservice-deviceandappmanagementassignmentlinktype?view=graph-rest-1.0)
- [intune-gntgraphservice-deviceandappmanagementassignmentoperationtype](https://learn.microsoft.com/graph/api/resources/intune-gntgraphservice-deviceandappmanagementassignmentoperationtype?view=graph-rest-1.0)
- [deviceAndAppManagementDeployment](https://learn.microsoft.com/graph/api/resources/intune-gntgraphservice-deviceandappmanagementdeployment?view=graph-rest-1.0)
- [intune-gntgraphservice-deviceandappmanagementdeploymentmode](https://learn.microsoft.com/graph/api/resources/intune-gntgraphservice-deviceandappmanagementdeploymentmode?view=graph-rest-1.0)
- [deviceAndAppManagementDeploymentPayload](https://learn.microsoft.com/graph/api/resources/intune-gntgraphservice-deviceandappmanagementdeploymentpayload?view=graph-rest-1.0)
- [deviceAndAppManagementDeploymentPlan](https://learn.microsoft.com/graph/api/resources/intune-gntgraphservice-deviceandappmanagementdeploymentplan?view=graph-rest-1.0)
- [deviceAndAppManagementDeploymentRing](https://learn.microsoft.com/graph/api/resources/intune-gntgraphservice-deviceandappmanagementdeploymentring?view=graph-rest-1.0)
- [intune-gntgraphservice-deviceandappmanagementdeploymentringstate](https://learn.microsoft.com/graph/api/resources/intune-gntgraphservice-deviceandappmanagementdeploymentringstate?view=graph-rest-1.0)
- [intune-gntgraphservice-deviceandappmanagementdeploymentstate](https://learn.microsoft.com/graph/api/resources/intune-gntgraphservice-deviceandappmanagementdeploymentstate?view=graph-rest-1.0)
- [deviceAndAppManagementDeploymentTopologyDefinition](https://learn.microsoft.com/graph/api/resources/intune-gntgraphservice-deviceandappmanagementdeploymenttopologydefinition?view=graph-rest-1.0)
- [intune-gntgraphservice-deviceandappmanagementpayloadtype](https://learn.microsoft.com/graph/api/resources/intune-gntgraphservice-deviceandappmanagementpayloadtype?view=graph-rest-1.0)
- [deviceAndAppManagementRingActivationCriteria](https://learn.microsoft.com/graph/api/resources/intune-gntgraphservice-deviceandappmanagementringactivationcriteria?view=graph-rest-1.0)
- [deviceAndAppManagementRingAssignmentConfiguration](https://learn.microsoft.com/graph/api/resources/intune-gntgraphservice-deviceandappmanagementringassignmentconfiguration?view=graph-rest-1.0)
- [deviceAndAppManagementRingAssignmentResult](https://learn.microsoft.com/graph/api/resources/intune-gntgraphservice-deviceandappmanagementringassignmentresult?view=graph-rest-1.0)
- [intune-gntgraphservice-deviceplatformtype](https://learn.microsoft.com/graph/api/resources/intune-gntgraphservice-deviceplatformtype?view=graph-rest-1.0)
- [intune-gpanalyticsservice-grouppolicymigrationreadiness](https://learn.microsoft.com/graph/api/resources/intune-gpanalyticsservice-grouppolicymigrationreadiness?view=graph-rest-1.0)
- [groupPolicyMigrationReport](https://learn.microsoft.com/graph/api/resources/intune-gpanalyticsservice-grouppolicymigrationreport?view=graph-rest-1.0)
- [groupPolicyObjectFile](https://learn.microsoft.com/graph/api/resources/intune-gpanalyticsservice-grouppolicyobjectfile?view=graph-rest-1.0)
- [groupPolicySettingMapping](https://learn.microsoft.com/graph/api/resources/intune-gpanalyticsservice-grouppolicysettingmapping?view=graph-rest-1.0)
- [intune-gpanalyticsservice-grouppolicysettingscope](https://learn.microsoft.com/graph/api/resources/intune-gpanalyticsservice-grouppolicysettingscope?view=graph-rest-1.0)
- [intune-gpanalyticsservice-grouppolicysettingtype](https://learn.microsoft.com/graph/api/resources/intune-gpanalyticsservice-grouppolicysettingtype?view=graph-rest-1.0)
- [intune-gpanalyticsservice-mdmsupportedstate](https://learn.microsoft.com/graph/api/resources/intune-gpanalyticsservice-mdmsupportedstate?view=graph-rest-1.0)
- [unsupportedGroupPolicyExtension](https://learn.microsoft.com/graph/api/resources/intune-gpanalyticsservice-unsupportedgrouppolicyextension?view=graph-rest-1.0)
- [deviceManagementReports](https://learn.microsoft.com/graph/api/resources/intune-grouppolicy-devicemanagementreports?view=graph-rest-1.0)
- [groupPolicyCategory](https://learn.microsoft.com/graph/api/resources/intune-grouppolicy-grouppolicycategory?view=graph-rest-1.0)
- [groupPolicyConfiguration](https://learn.microsoft.com/graph/api/resources/intune-grouppolicy-grouppolicyconfiguration?view=graph-rest-1.0)
- [groupPolicyConfigurationAssignment](https://learn.microsoft.com/graph/api/resources/intune-grouppolicy-grouppolicyconfigurationassignment?view=graph-rest-1.0)
- [intune-grouppolicy-grouppolicyconfigurationingestiontype](https://learn.microsoft.com/graph/api/resources/intune-grouppolicy-grouppolicyconfigurationingestiontype?view=graph-rest-1.0)
- [intune-grouppolicy-grouppolicyconfigurationtype](https://learn.microsoft.com/graph/api/resources/intune-grouppolicy-grouppolicyconfigurationtype?view=graph-rest-1.0)
- [groupPolicyDefinition](https://learn.microsoft.com/graph/api/resources/intune-grouppolicy-grouppolicydefinition?view=graph-rest-1.0)
- [intune-grouppolicy-grouppolicydefinitionclasstype](https://learn.microsoft.com/graph/api/resources/intune-grouppolicy-grouppolicydefinitionclasstype?view=graph-rest-1.0)
- [groupPolicyDefinitionFile](https://learn.microsoft.com/graph/api/resources/intune-grouppolicy-grouppolicydefinitionfile?view=graph-rest-1.0)
- [groupPolicyDefinitionValue](https://learn.microsoft.com/graph/api/resources/intune-grouppolicy-grouppolicydefinitionvalue?view=graph-rest-1.0)
- [groupPolicyOperation](https://learn.microsoft.com/graph/api/resources/intune-grouppolicy-grouppolicyoperation?view=graph-rest-1.0)
- [intune-grouppolicy-grouppolicyoperationstatus](https://learn.microsoft.com/graph/api/resources/intune-grouppolicy-grouppolicyoperationstatus?view=graph-rest-1.0)
- [intune-grouppolicy-grouppolicyoperationtype](https://learn.microsoft.com/graph/api/resources/intune-grouppolicy-grouppolicyoperationtype?view=graph-rest-1.0)
- [groupPolicyPresentation](https://learn.microsoft.com/graph/api/resources/intune-grouppolicy-grouppolicypresentation?view=graph-rest-1.0)
- [groupPolicyPresentationCheckBox](https://learn.microsoft.com/graph/api/resources/intune-grouppolicy-grouppolicypresentationcheckbox?view=graph-rest-1.0)
- [groupPolicyPresentationComboBox](https://learn.microsoft.com/graph/api/resources/intune-grouppolicy-grouppolicypresentationcombobox?view=graph-rest-1.0)
- [groupPolicyPresentationDecimalTextBox](https://learn.microsoft.com/graph/api/resources/intune-grouppolicy-grouppolicypresentationdecimaltextbox?view=graph-rest-1.0)
- [groupPolicyPresentationDropdownList](https://learn.microsoft.com/graph/api/resources/intune-grouppolicy-grouppolicypresentationdropdownlist?view=graph-rest-1.0)
- [groupPolicyPresentationDropdownListItem](https://learn.microsoft.com/graph/api/resources/intune-grouppolicy-grouppolicypresentationdropdownlistitem?view=graph-rest-1.0)
- [groupPolicyPresentationListBox](https://learn.microsoft.com/graph/api/resources/intune-grouppolicy-grouppolicypresentationlistbox?view=graph-rest-1.0)
- [groupPolicyPresentationLongDecimalTextBox](https://learn.microsoft.com/graph/api/resources/intune-grouppolicy-grouppolicypresentationlongdecimaltextbox?view=graph-rest-1.0)
- [groupPolicyPresentationMultiTextBox](https://learn.microsoft.com/graph/api/resources/intune-grouppolicy-grouppolicypresentationmultitextbox?view=graph-rest-1.0)
- [groupPolicyPresentationText](https://learn.microsoft.com/graph/api/resources/intune-grouppolicy-grouppolicypresentationtext?view=graph-rest-1.0)
- [groupPolicyPresentationTextBox](https://learn.microsoft.com/graph/api/resources/intune-grouppolicy-grouppolicypresentationtextbox?view=graph-rest-1.0)
- [groupPolicyPresentationValue](https://learn.microsoft.com/graph/api/resources/intune-grouppolicy-grouppolicypresentationvalue?view=graph-rest-1.0)
- [groupPolicyPresentationValueBoolean](https://learn.microsoft.com/graph/api/resources/intune-grouppolicy-grouppolicypresentationvalueboolean?view=graph-rest-1.0)
- [groupPolicyPresentationValueDecimal](https://learn.microsoft.com/graph/api/resources/intune-grouppolicy-grouppolicypresentationvaluedecimal?view=graph-rest-1.0)
- [groupPolicyPresentationValueList](https://learn.microsoft.com/graph/api/resources/intune-grouppolicy-grouppolicypresentationvaluelist?view=graph-rest-1.0)
- [groupPolicyPresentationValueLongDecimal](https://learn.microsoft.com/graph/api/resources/intune-grouppolicy-grouppolicypresentationvaluelongdecimal?view=graph-rest-1.0)
- [groupPolicyPresentationValueMultiText](https://learn.microsoft.com/graph/api/resources/intune-grouppolicy-grouppolicypresentationvaluemultitext?view=graph-rest-1.0)
- [groupPolicyPresentationValueText](https://learn.microsoft.com/graph/api/resources/intune-grouppolicy-grouppolicypresentationvaluetext?view=graph-rest-1.0)
- [intune-grouppolicy-grouppolicytype](https://learn.microsoft.com/graph/api/resources/intune-grouppolicy-grouppolicytype?view=graph-rest-1.0)
- [groupPolicyUploadedCategory](https://learn.microsoft.com/graph/api/resources/intune-grouppolicy-grouppolicyuploadedcategory?view=graph-rest-1.0)
- [groupPolicyUploadedDefinition](https://learn.microsoft.com/graph/api/resources/intune-grouppolicy-grouppolicyuploadeddefinition?view=graph-rest-1.0)
- [groupPolicyUploadedDefinitionFile](https://learn.microsoft.com/graph/api/resources/intune-grouppolicy-grouppolicyuploadeddefinitionfile?view=graph-rest-1.0)
- [intune-grouppolicy-grouppolicyuploadeddefinitionfilestatus](https://learn.microsoft.com/graph/api/resources/intune-grouppolicy-grouppolicyuploadeddefinitionfilestatus?view=graph-rest-1.0)
- [groupPolicyUploadedLanguageFile](https://learn.microsoft.com/graph/api/resources/intune-grouppolicy-grouppolicyuploadedlanguagefile?view=graph-rest-1.0)
- [groupPolicyUploadedPresentation](https://learn.microsoft.com/graph/api/resources/intune-grouppolicy-grouppolicyuploadedpresentation?view=graph-rest-1.0)
- [intune-grouppolicy-ingestionsource](https://learn.microsoft.com/graph/api/resources/intune-grouppolicy-ingestionsource?view=graph-rest-1.0)
- [keyValuePair](https://learn.microsoft.com/graph/api/resources/intune-grouppolicy-keyvaluepair?view=graph-rest-1.0)
- [androidManagedAppRegistration](https://learn.microsoft.com/graph/api/resources/intune-mam-androidmanagedappregistration?view=graph-rest-1.0)
- [defaultManagedAppProtection](https://learn.microsoft.com/graph/api/resources/intune-mam-defaultmanagedappprotection?view=graph-rest-1.0)
- [deviceManagementConfigurationChoiceSettingCollectionDefinition](https://learn.microsoft.com/graph/api/resources/intune-mam-devicemanagementconfigurationchoicesettingcollectiondefinition?view=graph-rest-1.0)
- [deviceManagementConfigurationSetting](https://learn.microsoft.com/graph/api/resources/intune-mam-devicemanagementconfigurationsetting?view=graph-rest-1.0)
- [deviceManagementConfigurationSettingGroupCollectionDefinition](https://learn.microsoft.com/graph/api/resources/intune-mam-devicemanagementconfigurationsettinggroupcollectiondefinition?view=graph-rest-1.0)
- [deviceManagementConfigurationSimpleSettingCollectionDefinition](https://learn.microsoft.com/graph/api/resources/intune-mam-devicemanagementconfigurationsimplesettingcollectiondefinition?view=graph-rest-1.0)
- [deviceManagementReports](https://learn.microsoft.com/graph/api/resources/intune-mam-devicemanagementreports?view=graph-rest-1.0)
- [managedAppDiagnosticStatus](https://learn.microsoft.com/graph/api/resources/intune-mam-managedappdiagnosticstatus?view=graph-rest-1.0)
- [intune-mam-managedappflaggedreason](https://learn.microsoft.com/graph/api/resources/intune-mam-managedappflaggedreason?view=graph-rest-1.0)
- [managedAppLogCollectionRequest](https://learn.microsoft.com/graph/api/resources/intune-mam-managedapplogcollectionrequest?view=graph-rest-1.0)
- [managedAppLogUpload](https://learn.microsoft.com/graph/api/resources/intune-mam-managedapplogupload?view=graph-rest-1.0)
- [intune-mam-managedapploguploadconsent](https://learn.microsoft.com/graph/api/resources/intune-mam-managedapploguploadconsent?view=graph-rest-1.0)
- [managedAppOperation](https://learn.microsoft.com/graph/api/resources/intune-mam-managedappoperation?view=graph-rest-1.0)
- [managedAppPolicy](https://learn.microsoft.com/graph/api/resources/intune-mam-managedapppolicy?view=graph-rest-1.0)
- [managedAppPolicyDeploymentSummary](https://learn.microsoft.com/graph/api/resources/intune-mam-managedapppolicydeploymentsummary?view=graph-rest-1.0)
- [managedAppPolicyDeploymentSummaryPerApp](https://learn.microsoft.com/graph/api/resources/intune-mam-managedapppolicydeploymentsummaryperapp?view=graph-rest-1.0)
- [managedAppRegistration](https://learn.microsoft.com/graph/api/resources/intune-mam-managedappregistration?view=graph-rest-1.0)
- [managedMobileApp](https://learn.microsoft.com/graph/api/resources/intune-mam-managedmobileapp?view=graph-rest-1.0)
- [mobileAppIdentifier](https://learn.microsoft.com/graph/api/resources/intune-mam-mobileappidentifier?view=graph-rest-1.0)
- [intune-mam-targetedmanagedappgrouptype](https://learn.microsoft.com/graph/api/resources/intune-mam-targetedmanagedappgrouptype?view=graph-rest-1.0)
- [targetedManagedAppPolicyAssignment](https://learn.microsoft.com/graph/api/resources/intune-mam-targetedmanagedapppolicyassignment?view=graph-rest-1.0)
- [windowsInformationProtectionAppLockerFile](https://learn.microsoft.com/graph/api/resources/intune-mam-windowsinformationprotectionapplockerfile?view=graph-rest-1.0)
- [windowsInformationProtectionDeviceRegistration](https://learn.microsoft.com/graph/api/resources/intune-mam-windowsinformationprotectiondeviceregistration?view=graph-rest-1.0)
- [windowsInformationProtectionWipeAction](https://learn.microsoft.com/graph/api/resources/intune-mam-windowsinformationprotectionwipeaction?view=graph-rest-1.0)
- [windowsManagedAppProtection](https://learn.microsoft.com/graph/api/resources/intune-mam-windowsmanagedappprotection?view=graph-rest-1.0)
- [windowsManagedAppRegistration](https://learn.microsoft.com/graph/api/resources/intune-mam-windowsmanagedappregistration?view=graph-rest-1.0)
- [keyValuePair](https://learn.microsoft.com/graph/api/resources/intune-mstunnel-keyvaluepair?view=graph-rest-1.0)
- [metricTimeSeriesDataPoint](https://learn.microsoft.com/graph/api/resources/intune-mstunnel-metrictimeseriesdatapoint?view=graph-rest-1.0)
- [microsoftTunnelConfiguration](https://learn.microsoft.com/graph/api/resources/intune-mstunnel-microsofttunnelconfiguration?view=graph-rest-1.0)
- [intune-mstunnel-microsofttunneldeploymentmode](https://learn.microsoft.com/graph/api/resources/intune-mstunnel-microsofttunneldeploymentmode?view=graph-rest-1.0)
- [microsoftTunnelHealthThreshold](https://learn.microsoft.com/graph/api/resources/intune-mstunnel-microsofttunnelhealththreshold?view=graph-rest-1.0)
- [intune-mstunnel-microsofttunnellogcollectionstatus](https://learn.microsoft.com/graph/api/resources/intune-mstunnel-microsofttunnellogcollectionstatus?view=graph-rest-1.0)
- [microsoftTunnelServer](https://learn.microsoft.com/graph/api/resources/intune-mstunnel-microsofttunnelserver?view=graph-rest-1.0)
- [intune-mstunnel-microsofttunnelserverhealthstatus](https://learn.microsoft.com/graph/api/resources/intune-mstunnel-microsofttunnelserverhealthstatus?view=graph-rest-1.0)
- [microsoftTunnelServerLogCollectionResponse](https://learn.microsoft.com/graph/api/resources/intune-mstunnel-microsofttunnelserverlogcollectionresponse?view=graph-rest-1.0)
- [microsoftTunnelSite](https://learn.microsoft.com/graph/api/resources/intune-mstunnel-microsofttunnelsite?view=graph-rest-1.0)
- [localizedNotificationMessage](https://learn.microsoft.com/graph/api/resources/intune-notification-localizednotificationmessage?view=graph-rest-1.0)
- [notificationMessageTemplate](https://learn.microsoft.com/graph/api/resources/intune-notification-notificationmessagetemplate?view=graph-rest-1.0)
- [intune-notification-notificationtemplatebrandingoptions](https://learn.microsoft.com/graph/api/resources/intune-notification-notificationtemplatebrandingoptions?view=graph-rest-1.0)
- [deviceManagementDomainJoinConnector](https://learn.microsoft.com/graph/api/resources/intune-odj-devicemanagementdomainjoinconnector?view=graph-rest-1.0)
- [intune-odj-devicemanagementdomainjoinconnectorstate](https://learn.microsoft.com/graph/api/resources/intune-odj-devicemanagementdomainjoinconnectorstate?view=graph-rest-1.0)
- [certificateConnectorSetting](https://learn.microsoft.com/graph/api/resources/intune-onboarding-certificateconnectorsetting?view=graph-rest-1.0)
- [complianceManagementPartner](https://learn.microsoft.com/graph/api/resources/intune-onboarding-compliancemanagementpartner?view=graph-rest-1.0)
- [complianceManagementPartnerAssignment](https://learn.microsoft.com/graph/api/resources/intune-onboarding-compliancemanagementpartnerassignment?view=graph-rest-1.0)
- [deviceAndAppManagementData](https://learn.microsoft.com/graph/api/resources/intune-onboarding-deviceandappmanagementdata?view=graph-rest-1.0)
- [deviceAppManagement](https://learn.microsoft.com/graph/api/resources/intune-onboarding-deviceappmanagement?view=graph-rest-1.0)
- [deviceCategory](https://learn.microsoft.com/graph/api/resources/intune-onboarding-devicecategory?view=graph-rest-1.0)
- [deviceComanagementAuthorityConfiguration](https://learn.microsoft.com/graph/api/resources/intune-onboarding-devicecomanagementauthorityconfiguration?view=graph-rest-1.0)
- [deviceEnrollmentConfiguration](https://learn.microsoft.com/graph/api/resources/intune-onboarding-deviceenrollmentconfiguration?view=graph-rest-1.0)
- [intune-onboarding-deviceenrollmentconfigurationtype](https://learn.microsoft.com/graph/api/resources/intune-onboarding-deviceenrollmentconfigurationtype?view=graph-rest-1.0)
- [deviceEnrollmentLimitConfiguration](https://learn.microsoft.com/graph/api/resources/intune-onboarding-deviceenrollmentlimitconfiguration?view=graph-rest-1.0)
- [deviceEnrollmentNotificationConfiguration](https://learn.microsoft.com/graph/api/resources/intune-onboarding-deviceenrollmentnotificationconfiguration?view=graph-rest-1.0)
- [deviceEnrollmentPlatformRestriction](https://learn.microsoft.com/graph/api/resources/intune-onboarding-deviceenrollmentplatformrestriction?view=graph-rest-1.0)
- [deviceEnrollmentPlatformRestrictionConfiguration](https://learn.microsoft.com/graph/api/resources/intune-onboarding-deviceenrollmentplatformrestrictionconfiguration?view=graph-rest-1.0)
- [deviceEnrollmentPlatformRestrictionsConfiguration](https://learn.microsoft.com/graph/api/resources/intune-onboarding-deviceenrollmentplatformrestrictionsconfiguration?view=graph-rest-1.0)
- [deviceEnrollmentWindowsHelloForBusinessConfiguration](https://learn.microsoft.com/graph/api/resources/intune-onboarding-deviceenrollmentwindowshelloforbusinessconfiguration?view=graph-rest-1.0)
- [intune-onboarding-devicemanagementexchangeaccesslevel](https://learn.microsoft.com/graph/api/resources/intune-onboarding-devicemanagementexchangeaccesslevel?view=graph-rest-1.0)
- [deviceManagementExchangeAccessRule](https://learn.microsoft.com/graph/api/resources/intune-onboarding-devicemanagementexchangeaccessrule?view=graph-rest-1.0)
- [deviceManagementExchangeConnector](https://learn.microsoft.com/graph/api/resources/intune-onboarding-devicemanagementexchangeconnector?view=graph-rest-1.0)
- [intune-onboarding-devicemanagementexchangeconnectorstatus](https://learn.microsoft.com/graph/api/resources/intune-onboarding-devicemanagementexchangeconnectorstatus?view=graph-rest-1.0)
- [intune-onboarding-devicemanagementexchangeconnectortype](https://learn.microsoft.com/graph/api/resources/intune-onboarding-devicemanagementexchangeconnectortype?view=graph-rest-1.0)
- [deviceManagementExchangeDeviceClass](https://learn.microsoft.com/graph/api/resources/intune-onboarding-devicemanagementexchangedeviceclass?view=graph-rest-1.0)
- [deviceManagementExchangeOnPremisesPolicy](https://learn.microsoft.com/graph/api/resources/intune-onboarding-devicemanagementexchangeonpremisespolicy?view=graph-rest-1.0)
- [deviceManagementPartner](https://learn.microsoft.com/graph/api/resources/intune-onboarding-devicemanagementpartner?view=graph-rest-1.0)
- [intune-onboarding-devicemanagementpartnerapptype](https://learn.microsoft.com/graph/api/resources/intune-onboarding-devicemanagementpartnerapptype?view=graph-rest-1.0)
- [deviceManagementPartnerAssignment](https://learn.microsoft.com/graph/api/resources/intune-onboarding-devicemanagementpartnerassignment?view=graph-rest-1.0)
- [intune-onboarding-devicemanagementpartnertenantstate](https://learn.microsoft.com/graph/api/resources/intune-onboarding-devicemanagementpartnertenantstate?view=graph-rest-1.0)
- [intune-onboarding-enablement](https://learn.microsoft.com/graph/api/resources/intune-onboarding-enablement?view=graph-rest-1.0)
- [enrollmentConfigurationAssignment](https://learn.microsoft.com/graph/api/resources/intune-onboarding-enrollmentconfigurationassignment?view=graph-rest-1.0)
- [intune-onboarding-enrollmentnotificationbrandingoptions](https://learn.microsoft.com/graph/api/resources/intune-onboarding-enrollmentnotificationbrandingoptions?view=graph-rest-1.0)
- [intune-onboarding-enrollmentnotificationtemplatetype](https://learn.microsoft.com/graph/api/resources/intune-onboarding-enrollmentnotificationtemplatetype?view=graph-rest-1.0)
- [intune-onboarding-enrollmentrestrictionplatformtype](https://learn.microsoft.com/graph/api/resources/intune-onboarding-enrollmentrestrictionplatformtype?view=graph-rest-1.0)
- [intune-onboarding-mdmauthority](https://learn.microsoft.com/graph/api/resources/intune-onboarding-mdmauthority?view=graph-rest-1.0)
- [intune-onboarding-microsoftstoreforbusinessportalselectionoptions](https://learn.microsoft.com/graph/api/resources/intune-onboarding-microsoftstoreforbusinessportalselectionoptions?view=graph-rest-1.0)
- [onPremisesConditionalAccessSettings](https://learn.microsoft.com/graph/api/resources/intune-onboarding-onpremisesconditionalaccesssettings?view=graph-rest-1.0)
- [organization](https://learn.microsoft.com/graph/api/resources/intune-onboarding-organization?view=graph-rest-1.0)
- [sideLoadingKey](https://learn.microsoft.com/graph/api/resources/intune-onboarding-sideloadingkey?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/intune-onboarding-user?view=graph-rest-1.0)
- [windows10EnrollmentCompletionPageConfiguration](https://learn.microsoft.com/graph/api/resources/intune-onboarding-windows10enrollmentcompletionpageconfiguration?view=graph-rest-1.0)
- [intune-onboarding-windowshelloforbusinesspinusage](https://learn.microsoft.com/graph/api/resources/intune-onboarding-windowshelloforbusinesspinusage?view=graph-rest-1.0)
- [windowsRestoreDeviceEnrollmentConfiguration](https://learn.microsoft.com/graph/api/resources/intune-onboarding-windowsrestoredeviceenrollmentconfiguration?view=graph-rest-1.0)
- [assignmentFilterEvaluateRequest](https://learn.microsoft.com/graph/api/resources/intune-policyset-assignmentfilterevaluaterequest?view=graph-rest-1.0)
- [intune-policyset-assignmentfiltermanagementtype](https://learn.microsoft.com/graph/api/resources/intune-policyset-assignmentfiltermanagementtype?view=graph-rest-1.0)
- [intune-policyset-assignmentfilterpayloadtype](https://learn.microsoft.com/graph/api/resources/intune-policyset-assignmentfilterpayloadtype?view=graph-rest-1.0)
- [assignmentFilterState](https://learn.microsoft.com/graph/api/resources/intune-policyset-assignmentfilterstate?view=graph-rest-1.0)
- [assignmentFilterStatusDetails](https://learn.microsoft.com/graph/api/resources/intune-policyset-assignmentfilterstatusdetails?view=graph-rest-1.0)
- [assignmentFilterSupportedProperty](https://learn.microsoft.com/graph/api/resources/intune-policyset-assignmentfiltersupportedproperty?view=graph-rest-1.0)
- [assignmentFilterValidationResult](https://learn.microsoft.com/graph/api/resources/intune-policyset-assignmentfiltervalidationresult?view=graph-rest-1.0)
- [deviceAndAppManagementAssignmentFilter](https://learn.microsoft.com/graph/api/resources/intune-policyset-deviceandappmanagementassignmentfilter?view=graph-rest-1.0)
- [deviceAppManagement](https://learn.microsoft.com/graph/api/resources/intune-policyset-deviceappmanagement?view=graph-rest-1.0)
- [deviceCompliancePolicyPolicySetItem](https://learn.microsoft.com/graph/api/resources/intune-policyset-devicecompliancepolicypolicysetitem?view=graph-rest-1.0)
- [deviceConfigurationPolicySetItem](https://learn.microsoft.com/graph/api/resources/intune-policyset-deviceconfigurationpolicysetitem?view=graph-rest-1.0)
- [deviceManagementConfigurationPolicyPolicySetItem](https://learn.microsoft.com/graph/api/resources/intune-policyset-devicemanagementconfigurationpolicypolicysetitem?view=graph-rest-1.0)
- [deviceManagementScriptPolicySetItem](https://learn.microsoft.com/graph/api/resources/intune-policyset-devicemanagementscriptpolicysetitem?view=graph-rest-1.0)
- [intune-policyset-deviceplatformtype](https://learn.microsoft.com/graph/api/resources/intune-policyset-deviceplatformtype?view=graph-rest-1.0)
- [enrollmentRestrictionsConfigurationPolicySetItem](https://learn.microsoft.com/graph/api/resources/intune-policyset-enrollmentrestrictionsconfigurationpolicysetitem?view=graph-rest-1.0)
- [intune-policyset-errorcode](https://learn.microsoft.com/graph/api/resources/intune-policyset-errorcode?view=graph-rest-1.0)
- [hasPayloadLinkResultItem](https://learn.microsoft.com/graph/api/resources/intune-policyset-haspayloadlinkresultitem?view=graph-rest-1.0)
- [iosLobAppProvisioningConfigurationPolicySetItem](https://learn.microsoft.com/graph/api/resources/intune-policyset-ioslobappprovisioningconfigurationpolicysetitem?view=graph-rest-1.0)
- [managedAppProtectionPolicySetItem](https://learn.microsoft.com/graph/api/resources/intune-policyset-managedappprotectionpolicysetitem?view=graph-rest-1.0)
- [managedDeviceMobileAppConfigurationPolicySetItem](https://learn.microsoft.com/graph/api/resources/intune-policyset-manageddevicemobileappconfigurationpolicysetitem?view=graph-rest-1.0)
- [mdmWindowsInformationProtectionPolicyPolicySetItem](https://learn.microsoft.com/graph/api/resources/intune-policyset-mdmwindowsinformationprotectionpolicypolicysetitem?view=graph-rest-1.0)
- [mobileAppPolicySetItem](https://learn.microsoft.com/graph/api/resources/intune-policyset-mobileapppolicysetitem?view=graph-rest-1.0)
- [payloadByFilter](https://learn.microsoft.com/graph/api/resources/intune-policyset-payloadbyfilter?view=graph-rest-1.0)
- [payloadCompatibleAssignmentFilter](https://learn.microsoft.com/graph/api/resources/intune-policyset-payloadcompatibleassignmentfilter?view=graph-rest-1.0)
- [policySet](https://learn.microsoft.com/graph/api/resources/intune-policyset-policyset?view=graph-rest-1.0)
- [policySetAssignment](https://learn.microsoft.com/graph/api/resources/intune-policyset-policysetassignment?view=graph-rest-1.0)
- [policySetItem](https://learn.microsoft.com/graph/api/resources/intune-policyset-policysetitem?view=graph-rest-1.0)
- [intune-policyset-policysetstatus](https://learn.microsoft.com/graph/api/resources/intune-policyset-policysetstatus?view=graph-rest-1.0)
- [targetedManagedAppConfigurationPolicySetItem](https://learn.microsoft.com/graph/api/resources/intune-policyset-targetedmanagedappconfigurationpolicysetitem?view=graph-rest-1.0)
- [windows10EnrollmentCompletionPageConfigurationPolicySetItem](https://learn.microsoft.com/graph/api/resources/intune-policyset-windows10enrollmentcompletionpageconfigurationpolicysetitem?view=graph-rest-1.0)
- [windowsAutopilotDeploymentProfilePolicySetItem](https://learn.microsoft.com/graph/api/resources/intune-policyset-windowsautopilotdeploymentprofilepolicysetitem?view=graph-rest-1.0)
- [certificateConnectorDetails](https://learn.microsoft.com/graph/api/resources/intune-raimportcerts-certificateconnectordetails?view=graph-rest-1.0)
- [certificateConnectorHealthMetricValue](https://learn.microsoft.com/graph/api/resources/intune-raimportcerts-certificateconnectorhealthmetricvalue?view=graph-rest-1.0)
- [onPremEncryptedPayload](https://learn.microsoft.com/graph/api/resources/intune-raimportcerts-onpremencryptedpayload?view=graph-rest-1.0)
- [pfxRecryptionRequest](https://learn.microsoft.com/graph/api/resources/intune-raimportcerts-pfxrecryptionrequest?view=graph-rest-1.0)
- [pfxUserCertificate](https://learn.microsoft.com/graph/api/resources/intune-raimportcerts-pfxusercertificate?view=graph-rest-1.0)
- [timeSeriesParameter](https://learn.microsoft.com/graph/api/resources/intune-raimportcerts-timeseriesparameter?view=graph-rest-1.0)
- [userPFXCertificate](https://learn.microsoft.com/graph/api/resources/intune-raimportcerts-userpfxcertificate?view=graph-rest-1.0)
- [intune-raimportcerts-userpfxintendedpurpose](https://learn.microsoft.com/graph/api/resources/intune-raimportcerts-userpfxintendedpurpose?view=graph-rest-1.0)
- [intune-raimportcerts-userpfxpaddingscheme](https://learn.microsoft.com/graph/api/resources/intune-raimportcerts-userpfxpaddingscheme?view=graph-rest-1.0)
- [identitySet](https://learn.microsoft.com/graph/api/resources/intune-rbac-identityset?view=graph-rest-1.0)
- [operationApprovalPolicySet](https://learn.microsoft.com/graph/api/resources/intune-rbac-operationapprovalpolicyset?view=graph-rest-1.0)
- [intune-rbac-operationapprovalpolicytype](https://learn.microsoft.com/graph/api/resources/intune-rbac-operationapprovalpolicytype?view=graph-rest-1.0)
- [operationApprovalRequest](https://learn.microsoft.com/graph/api/resources/intune-rbac-operationapprovalrequest?view=graph-rest-1.0)
- [intune-rbac-operationapprovalrequeststatus](https://learn.microsoft.com/graph/api/resources/intune-rbac-operationapprovalrequeststatus?view=graph-rest-1.0)
- [rbacApplicationMultiple](https://learn.microsoft.com/graph/api/resources/intune-rbac-rbacapplicationmultiple?view=graph-rest-1.0)
- [resourceOperation](https://learn.microsoft.com/graph/api/resources/intune-rbac-resourceoperation?view=graph-rest-1.0)
- [roleManagement](https://learn.microsoft.com/graph/api/resources/intune-rbac-rolemanagement?view=graph-rest-1.0)
- [roleScopeTag](https://learn.microsoft.com/graph/api/resources/intune-rbac-rolescopetag?view=graph-rest-1.0)
- [roleScopeTagAutoAssignment](https://learn.microsoft.com/graph/api/resources/intune-rbac-rolescopetagautoassignment?view=graph-rest-1.0)
- [deviceManagementReports](https://learn.microsoft.com/graph/api/resources/intune-remoteassistance-devicemanagementreports?view=graph-rest-1.0)
- [intune-remoteassistance-remoteassistanceonboardingstatus](https://learn.microsoft.com/graph/api/resources/intune-remoteassistance-remoteassistanceonboardingstatus?view=graph-rest-1.0)
- [remoteAssistancePartner](https://learn.microsoft.com/graph/api/resources/intune-remoteassistance-remoteassistancepartner?view=graph-rest-1.0)
- [remoteAssistanceSettings](https://learn.microsoft.com/graph/api/resources/intune-remoteassistance-remoteassistancesettings?view=graph-rest-1.0)
- [intune-remoteassistance-remoteassistancestate](https://learn.microsoft.com/graph/api/resources/intune-remoteassistance-remoteassistancestate?view=graph-rest-1.0)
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
- [intune-shared-certificatedestinationstore](https://learn.microsoft.com/graph/api/resources/intune-shared-certificatedestinationstore?view=graph-rest-1.0)
- [intune-shared-certificatestore](https://learn.microsoft.com/graph/api/resources/intune-shared-certificatestore?view=graph-rest-1.0)
- [intune-shared-certificatevalidityperiodscale](https://learn.microsoft.com/graph/api/resources/intune-shared-certificatevalidityperiodscale?view=graph-rest-1.0)
- [intune-shared-compliancestatus](https://learn.microsoft.com/graph/api/resources/intune-shared-compliancestatus?view=graph-rest-1.0)
- [deviceAndAppManagementAssignmentDetail](https://learn.microsoft.com/graph/api/resources/intune-shared-deviceandappmanagementassignmentdetail?view=graph-rest-1.0)
- [intune-shared-deviceandappmanagementassignmentsource](https://learn.microsoft.com/graph/api/resources/intune-shared-deviceandappmanagementassignmentsource?view=graph-rest-1.0)
- [deviceAndAppManagementAssignmentTarget](https://learn.microsoft.com/graph/api/resources/intune-shared-deviceandappmanagementassignmenttarget?view=graph-rest-1.0)
- [deviceAppManagement](https://learn.microsoft.com/graph/api/resources/intune-shared-deviceappmanagement?view=graph-rest-1.0)
- [deviceCategory](https://learn.microsoft.com/graph/api/resources/intune-shared-devicecategory?view=graph-rest-1.0)
- [deviceCompliancePolicy](https://learn.microsoft.com/graph/api/resources/intune-shared-devicecompliancepolicy?view=graph-rest-1.0)
- [deviceConfiguration](https://learn.microsoft.com/graph/api/resources/intune-shared-deviceconfiguration?view=graph-rest-1.0)
- [deviceEnrollmentConfiguration](https://learn.microsoft.com/graph/api/resources/intune-shared-deviceenrollmentconfiguration?view=graph-rest-1.0)
- [intune-shared-deviceenrollmenttype](https://learn.microsoft.com/graph/api/resources/intune-shared-deviceenrollmenttype?view=graph-rest-1.0)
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
- [deviceManagementDerivedCredentialSettings](https://learn.microsoft.com/graph/api/resources/intune-shared-devicemanagementderivedcredentialsettings?view=graph-rest-1.0)
- [deviceManagementScript](https://learn.microsoft.com/graph/api/resources/intune-shared-devicemanagementscript?view=graph-rest-1.0)
- [intune-shared-enablement](https://learn.microsoft.com/graph/api/resources/intune-shared-enablement?view=graph-rest-1.0)
- [intune-shared-enrollmentstate](https://learn.microsoft.com/graph/api/resources/intune-shared-enrollmentstate?view=graph-rest-1.0)
- [enrollmentTimeDeviceMembershipTarget](https://learn.microsoft.com/graph/api/resources/intune-shared-enrollmenttimedevicemembershiptarget?view=graph-rest-1.0)
- [enrollmentTimeDeviceMembershipTargetResult](https://learn.microsoft.com/graph/api/resources/intune-shared-enrollmenttimedevicemembershiptargetresult?view=graph-rest-1.0)
- [intune-shared-hashalgorithms](https://learn.microsoft.com/graph/api/resources/intune-shared-hashalgorithms?view=graph-rest-1.0)
- [intune-shared-installintent](https://learn.microsoft.com/graph/api/resources/intune-shared-installintent?view=graph-rest-1.0)
- [iosManagedAppProtection](https://learn.microsoft.com/graph/api/resources/intune-shared-iosmanagedappprotection?view=graph-rest-1.0)
- [ipRange](https://learn.microsoft.com/graph/api/resources/intune-shared-iprange?view=graph-rest-1.0)
- [keyLongValuePair](https://learn.microsoft.com/graph/api/resources/intune-shared-keylongvaluepair?view=graph-rest-1.0)
- [intune-shared-keysize](https://learn.microsoft.com/graph/api/resources/intune-shared-keysize?view=graph-rest-1.0)
- [intune-shared-keystorageprovideroption](https://learn.microsoft.com/graph/api/resources/intune-shared-keystorageprovideroption?view=graph-rest-1.0)
- [intune-shared-keyusages](https://learn.microsoft.com/graph/api/resources/intune-shared-keyusages?view=graph-rest-1.0)
- [intune-shared-manageddeviceownertype](https://learn.microsoft.com/graph/api/resources/intune-shared-manageddeviceownertype?view=graph-rest-1.0)
- [intune-shared-managementagenttype](https://learn.microsoft.com/graph/api/resources/intune-shared-managementagenttype?view=graph-rest-1.0)
- [mimeContent](https://learn.microsoft.com/graph/api/resources/intune-shared-mimecontent?view=graph-rest-1.0)
- [mobileAppAssignmentSettings](https://learn.microsoft.com/graph/api/resources/intune-shared-mobileappassignmentsettings?view=graph-rest-1.0)
- [mobileAppTroubleshootingEvent](https://learn.microsoft.com/graph/api/resources/intune-shared-mobileapptroubleshootingevent?view=graph-rest-1.0)
- [intune-shared-ownertype](https://learn.microsoft.com/graph/api/resources/intune-shared-ownertype?view=graph-rest-1.0)
- [report](https://learn.microsoft.com/graph/api/resources/intune-shared-report?view=graph-rest-1.0)
- [reportRoot](https://learn.microsoft.com/graph/api/resources/intune-shared-reportroot?view=graph-rest-1.0)
- [intune-shared-runasaccounttype](https://learn.microsoft.com/graph/api/resources/intune-shared-runasaccounttype?view=graph-rest-1.0)
- [intune-shared-runstate](https://learn.microsoft.com/graph/api/resources/intune-shared-runstate?view=graph-rest-1.0)
- [intune-shared-subjectalternativenametype](https://learn.microsoft.com/graph/api/resources/intune-shared-subjectalternativenametype?view=graph-rest-1.0)
- [targetedManagedAppConfiguration](https://learn.microsoft.com/graph/api/resources/intune-shared-targetedmanagedappconfiguration?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/intune-shared-user?view=graph-rest-1.0)
- [intune-shared-vpptokenaccounttype](https://learn.microsoft.com/graph/api/resources/intune-shared-vpptokenaccounttype?view=graph-rest-1.0)
- [windowsDomainJoinConfiguration](https://learn.microsoft.com/graph/api/resources/intune-shared-windowsdomainjoinconfiguration?view=graph-rest-1.0)
- [windowsUpdateState](https://learn.microsoft.com/graph/api/resources/intune-shared-windowsupdatestate?view=graph-rest-1.0)
- [bulkCatalogItemActionResult](https://learn.microsoft.com/graph/api/resources/intune-softwareupdate-bulkcatalogitemactionresult?view=graph-rest-1.0)
- [bulkDriverActionResult](https://learn.microsoft.com/graph/api/resources/intune-softwareupdate-bulkdriveractionresult?view=graph-rest-1.0)
- [intune-softwareupdate-driverapprovalaction](https://learn.microsoft.com/graph/api/resources/intune-softwareupdate-driverapprovalaction?view=graph-rest-1.0)
- [intune-softwareupdate-driverapprovalstatus](https://learn.microsoft.com/graph/api/resources/intune-softwareupdate-driverapprovalstatus?view=graph-rest-1.0)
- [intune-softwareupdate-drivercategory](https://learn.microsoft.com/graph/api/resources/intune-softwareupdate-drivercategory?view=graph-rest-1.0)
- [intune-softwareupdate-driverupdateprofileapprovaltype](https://learn.microsoft.com/graph/api/resources/intune-softwareupdate-driverupdateprofileapprovaltype?view=graph-rest-1.0)
- [expeditedWindowsQualityUpdateSettings](https://learn.microsoft.com/graph/api/resources/intune-softwareupdate-expeditedwindowsqualityupdatesettings?view=graph-rest-1.0)
- [windowsDriverUpdateInventory](https://learn.microsoft.com/graph/api/resources/intune-softwareupdate-windowsdriverupdateinventory?view=graph-rest-1.0)
- [windowsDriverUpdateProfile](https://learn.microsoft.com/graph/api/resources/intune-softwareupdate-windowsdriverupdateprofile?view=graph-rest-1.0)
- [windowsDriverUpdateProfileAssignment](https://learn.microsoft.com/graph/api/resources/intune-softwareupdate-windowsdriverupdateprofileassignment?view=graph-rest-1.0)
- [windowsDriverUpdateProfileInventorySyncStatus](https://learn.microsoft.com/graph/api/resources/intune-softwareupdate-windowsdriverupdateprofileinventorysyncstatus?view=graph-rest-1.0)
- [windowsFeatureUpdateCatalogItem](https://learn.microsoft.com/graph/api/resources/intune-softwareupdate-windowsfeatureupdatecatalogitem?view=graph-rest-1.0)
- [windowsFeatureUpdateProfile](https://learn.microsoft.com/graph/api/resources/intune-softwareupdate-windowsfeatureupdateprofile?view=graph-rest-1.0)
- [windowsFeatureUpdateProfileAssignment](https://learn.microsoft.com/graph/api/resources/intune-softwareupdate-windowsfeatureupdateprofileassignment?view=graph-rest-1.0)
- [windowsQualityUpdateApprovalSetting](https://learn.microsoft.com/graph/api/resources/intune-softwareupdate-windowsqualityupdateapprovalsetting?view=graph-rest-1.0)
- [intune-softwareupdate-windowsqualityupdatecadence](https://learn.microsoft.com/graph/api/resources/intune-softwareupdate-windowsqualityupdatecadence?view=graph-rest-1.0)
- [windowsQualityUpdateCatalogItem](https://learn.microsoft.com/graph/api/resources/intune-softwareupdate-windowsqualityupdatecatalogitem?view=graph-rest-1.0)
- [windowsQualityUpdateCatalogProductRevision](https://learn.microsoft.com/graph/api/resources/intune-softwareupdate-windowsqualityupdatecatalogproductrevision?view=graph-rest-1.0)
- [intune-softwareupdate-windowsqualityupdatecategory](https://learn.microsoft.com/graph/api/resources/intune-softwareupdate-windowsqualityupdatecategory?view=graph-rest-1.0)
- [windowsQualityUpdateCveSeverityInformation](https://learn.microsoft.com/graph/api/resources/intune-softwareupdate-windowsqualityupdatecveseverityinformation?view=graph-rest-1.0)
- [windowsQualityUpdatePolicy](https://learn.microsoft.com/graph/api/resources/intune-softwareupdate-windowsqualityupdatepolicy?view=graph-rest-1.0)
- [intune-softwareupdate-windowsqualityupdatepolicyactiontype](https://learn.microsoft.com/graph/api/resources/intune-softwareupdate-windowsqualityupdatepolicyactiontype?view=graph-rest-1.0)
- [windowsQualityUpdatePolicyAssignment](https://learn.microsoft.com/graph/api/resources/intune-softwareupdate-windowsqualityupdatepolicyassignment?view=graph-rest-1.0)
- [windowsQualityUpdateProfile](https://learn.microsoft.com/graph/api/resources/intune-softwareupdate-windowsqualityupdateprofile?view=graph-rest-1.0)
- [windowsQualityUpdateProfileAssignment](https://learn.microsoft.com/graph/api/resources/intune-softwareupdate-windowsqualityupdateprofileassignment?view=graph-rest-1.0)
- [windowsUpdateCatalogItem](https://learn.microsoft.com/graph/api/resources/intune-softwareupdate-windowsupdatecatalogitem?view=graph-rest-1.0)
- [windowsUpdateRolloutSettings](https://learn.microsoft.com/graph/api/resources/intune-softwareupdate-windowsupdaterolloutsettings?view=graph-rest-1.0)
- [appleVppTokenTroubleshootingEvent](https://learn.microsoft.com/graph/api/resources/intune-troubleshooting-applevpptokentroubleshootingevent?view=graph-rest-1.0)
- [intune-troubleshooting-deviceenrollmentfailurereason](https://learn.microsoft.com/graph/api/resources/intune-troubleshooting-deviceenrollmentfailurereason?view=graph-rest-1.0)
- [deviceManagementAutopilotEvent](https://learn.microsoft.com/graph/api/resources/intune-troubleshooting-devicemanagementautopilotevent?view=graph-rest-1.0)
- [deviceManagementTroubleshootingErrorDetails](https://learn.microsoft.com/graph/api/resources/intune-troubleshooting-devicemanagementtroubleshootingerrordetails?view=graph-rest-1.0)
- [deviceManagementTroubleshootingEvent](https://learn.microsoft.com/graph/api/resources/intune-troubleshooting-devicemanagementtroubleshootingevent?view=graph-rest-1.0)
- [enrollmentTroubleshootingEvent](https://learn.microsoft.com/graph/api/resources/intune-troubleshooting-enrollmenttroubleshootingevent?view=graph-rest-1.0)
- [keyValuePair](https://learn.microsoft.com/graph/api/resources/intune-troubleshooting-keyvaluepair?view=graph-rest-1.0)
- [managedDeviceSummarizedAppState](https://learn.microsoft.com/graph/api/resources/intune-troubleshooting-manageddevicesummarizedappstate?view=graph-rest-1.0)
- [mobileAppIntentAndState](https://learn.microsoft.com/graph/api/resources/intune-troubleshooting-mobileappintentandstate?view=graph-rest-1.0)
- [mobileAppIntentAndStateDetail](https://learn.microsoft.com/graph/api/resources/intune-troubleshooting-mobileappintentandstatedetail?view=graph-rest-1.0)
- [mobileAppTroubleshootingHistoryItem](https://learn.microsoft.com/graph/api/resources/intune-troubleshooting-mobileapptroubleshootinghistoryitem?view=graph-rest-1.0)
- [intune-troubleshooting-windowsautopilotdeploymentstate](https://learn.microsoft.com/graph/api/resources/intune-troubleshooting-windowsautopilotdeploymentstate?view=graph-rest-1.0)
- [intune-troubleshooting-windowsautopilotenrollmenttype](https://learn.microsoft.com/graph/api/resources/intune-troubleshooting-windowsautopilotenrollmenttype?view=graph-rest-1.0)
- [aggregatedPolicyCompliance](https://learn.microsoft.com/graph/api/resources/managedtenants-aggregatedpolicycompliance?view=graph-rest-1.0)
- [deviceCompliancePolicySettingStateSummary](https://learn.microsoft.com/graph/api/resources/managedtenants-devicecompliancepolicysettingstatesummary?view=graph-rest-1.0)
