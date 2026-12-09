# DeviceManagementConfiguration.Read.All

> Allows the app to read properties of Microsoft Intune-managed device configuration and device compliance policies and their assignment to groups.

Source: https://graphpermissions.merill.net/permission/DeviceManagementConfiguration.Read.All.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Read Microsoft Intune device configuration and policies
- Description: Allows the app to read properties of Microsoft Intune-managed device configuration and device compliance policies and their assignment to groups, without a signed-in user.
- ID: dc377aa6-52d8-4e23-b271-2a7ae04cedf3
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

### Delegated

- Display name: Read Microsoft Intune Device Configuration and Policies
- Description: Allows the app to read properties of Microsoft Intune-managed device configuration and device compliance policies and their assignment to groups.
- ID: f1493658-876a-4c87-8fa7-edb559b3476a
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## Notes

Using the Microsoft Graph APIs to configure Intune controls and policies still requires that the Intune service is [correctly licensed](https://docs.microsoft.com/mem/intune/fundamentals/licenses) by the customer.

These permissions aren't supported for personal Microsoft accounts.

## APIs (1297)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/createremotehelpsessionresponse` | beta | Application, Delegated |  | DeviceManagementServiceConfig.Read.All (Application) |  |
| GET | `/createremotehelpsessionresponse/{id}` | beta | Application, Delegated |  | DeviceManagementServiceConfig.Read.All (Application) |  |
| GET | `/deviceAppManagement` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagement, Get-MgBetaDeviceAppManagement |
| GET | `/deviceAppManagement/androidManagedAppProtections/{id}` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementAndroidManagedAppProtection |
| GET | `/deviceAppManagement/androidManagedAppProtections/{id}/apps` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementAndroidManagedAppProtectionApp |
| GET | `/deviceAppManagement/androidManagedAppProtections/{id}/apps/{id}` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementAndroidManagedAppProtectionApp |
| GET | `/deviceAppManagement/androidManagedAppProtections/{id}/assignments` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementAndroidManagedAppProtectionAssignment |
| GET | `/deviceAppManagement/androidManagedAppProtections/{id}/assignments/{id}` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementAndroidManagedAppProtectionAssignment |
| GET | `/deviceAppManagement/androidManagedAppProtections/{id}/deploymentSummary` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementAndroidManagedAppProtectionDeploymentSummary |
| GET | `/deviceappmanagement/defaultmanagedappprotections` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementDefaultManagedAppProtection, Get-MgBetaDeviceAppManagementDefaultManagedAppProtection |
| GET | `/deviceAppManagement/defaultManagedAppProtections/{id}` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementDefaultManagedAppProtection |
| GET | `/deviceAppManagement/defaultManagedAppProtections/{id}/apps` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementDefaultManagedAppProtectionApp |
| GET | `/deviceAppManagement/defaultManagedAppProtections/{id}/apps/{id}` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementDefaultManagedAppProtectionApp |
| GET | `/deviceAppManagement/defaultManagedAppProtections/{id}/deploymentSummary` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementDefaultManagedAppProtectionDeploymentSummary |
| GET | `/deviceappmanagement/deviceappmanagementtasks` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementTask |
| GET | `/deviceappmanagement/deviceappmanagementtasks/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementTask |
| GET | `/deviceAppManagement/enterpriseCodeSigningCertificates` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementEnterpriseCodeSigningCertificate |
| GET | `/deviceAppManagement/enterpriseCodeSigningCertificates/{id}` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementEnterpriseCodeSigningCertificate |
| GET | `/deviceAppManagement/iosLobAppProvisioningConfigurations/{id}/deviceStatuses/{id}` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Get-MgBetaDeviceAppManagementiOSLobAppProvisioningConfigurationDeviceStatus |
| GET | `/deviceAppManagement/iosLobAppProvisioningConfigurations/{id}/userStatuses/{id}` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Get-MgBetaDeviceAppManagementiOSLobAppProvisioningConfigurationUserStatus |
| GET | `/deviceAppManagement/iosManagedAppProtections/{id}` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementiOSManagedAppProtection |
| GET | `/deviceAppManagement/iosManagedAppProtections/{id}/apps` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementiOSManagedAppProtectionApp |
| GET | `/deviceAppManagement/iosManagedAppProtections/{id}/apps/{id}` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementiOSManagedAppProtectionApp |
| GET | `/deviceAppManagement/iosManagedAppProtections/{id}/assignments` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementiOSManagedAppProtectionAssignment |
| GET | `/deviceAppManagement/iosManagedAppProtections/{id}/assignments/{id}` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementiOSManagedAppProtectionAssignment |
| GET | `/deviceAppManagement/iosManagedAppProtections/{id}/deploymentSummary` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementiOSManagedAppProtectionDeploymentSummary |
| GET | `/deviceappmanagement/managedapppolicies` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementManagedAppPolicy, Get-MgBetaDeviceAppManagementManagedAppPolicy |
| GET | `/deviceappmanagement/managedapppolicies/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementManagedAppPolicy, Get-MgBetaDeviceAppManagementManagedAppPolicy |
| GET | `/deviceappmanagement/managedappregistrations` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementManagedAppRegistration, Get-MgBetaDeviceAppManagementManagedAppRegistration |
| GET | `/deviceappmanagement/managedappregistrations/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementManagedAppRegistration, Get-MgBetaDeviceAppManagementManagedAppRegistration |
| GET | `/deviceappmanagement/managedappregistrations/{id}/appliedpolicies` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementManagedAppRegistrationAppliedPolicy, Get-MgBetaDeviceAppManagementManagedAppRegistrationAppliedPolicy |
| GET | `/deviceappmanagement/managedappregistrations/{id}/appliedpolicies/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementManagedAppRegistrationAppliedPolicy, Get-MgBetaDeviceAppManagementManagedAppRegistrationAppliedPolicy |
| GET | `/deviceappmanagement/managedappregistrations/{id}/intendedpolicies` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementManagedAppRegistrationIntendedPolicy, Get-MgBetaDeviceAppManagementManagedAppRegistrationIntendedPolicy |
| GET | `/deviceappmanagement/managedappregistrations/{id}/intendedpolicies/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementManagedAppRegistrationIntendedPolicy, Get-MgBetaDeviceAppManagementManagedAppRegistrationIntendedPolicy |
| GET | `/deviceAppManagement/managedAppRegistrations/{id}/operations` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementManagedAppRegistrationOperation |
| GET | `/deviceAppManagement/managedAppRegistrations/{id}/operations/{id}` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementManagedAppRegistrationOperation |
| GET | `/deviceappmanagement/managedappregistrations/getuseridswithflaggedappregistration` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementManagedAppRegistrationUserIdWithFlaggedAppRegistration, Get-MgBetaDeviceAppManagementManagedAppRegistrationUserIdWithFlaggedAppRegistration |
| GET | `/deviceappmanagement/managedappstatuses` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementManagedAppStatus, Get-MgBetaDeviceAppManagementManagedAppStatus |
| GET | `/deviceappmanagement/managedappstatuses/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementManagedAppStatus, Get-MgBetaDeviceAppManagementManagedAppStatus |
| GET | `/deviceAppManagement/mdmWindowsInformationProtectionPolicies/{id}/assignments` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementMdmWindowsInformationProtectionPolicyAssignment |
| GET | `/deviceAppManagement/mdmWindowsInformationProtectionPolicies/{id}/assignments/{id}` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementMdmWindowsInformationProtectionPolicyAssignment |
| GET | `/deviceAppManagement/mdmWindowsInformationProtectionPolicies/{id}/exemptAppLockerFiles` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementMdmWindowsInformationProtectionPolicyExemptAppLockerFile |
| GET | `/deviceAppManagement/mdmWindowsInformationProtectionPolicies/{id}/exemptAppLockerFiles/{id}` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementMdmWindowsInformationProtectionPolicyExemptAppLockerFile |
| GET | `/deviceAppManagement/mdmWindowsInformationProtectionPolicies/{id}/protectedAppLockerFiles` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementMdmWindowsInformationProtectionPolicyProtectedAppLockerFile |
| GET | `/deviceAppManagement/mdmWindowsInformationProtectionPolicies/{id}/protectedAppLockerFiles/{id}` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementMdmWindowsInformationProtectionPolicyProtectedAppLockerFile |
| GET | `/deviceAppManagement/mobileAppCategories` | v1.0 | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementMobileAppCategory |
| GET | `/deviceAppManagement/mobileAppCategories/{id}` | v1.0 | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementMobileAppCategory |
| GET | `/deviceAppManagement/mobileAppConfigurations` | v1.0 | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementMobileAppConfiguration |
| GET | `/deviceAppManagement/mobileAppConfigurations/{id}` | v1.0 | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementMobileAppConfiguration |
| GET | `/deviceAppManagement/mobileAppConfigurations/{id}/assignments` | v1.0 | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementMobileAppConfigurationAssignment |
| GET | `/deviceAppManagement/mobileAppConfigurations/{id}/assignments/{id}` | v1.0 | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementMobileAppConfigurationAssignment |
| GET | `/deviceAppManagement/mobileAppConfigurations/{id}/deviceStatuses` | v1.0 | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementMobileAppConfigurationDeviceStatus |
| GET | `/deviceAppManagement/mobileAppConfigurations/{id}/deviceStatuses/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementMobileAppConfigurationDeviceStatus, Get-MgBetaDeviceAppManagementMobileAppConfigurationDeviceStatus |
| GET | `/deviceAppManagement/mobileAppConfigurations/{id}/deviceStatusSummary` | v1.0 | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementMobileAppConfigurationDeviceStatusSummary |
| GET | `/deviceAppManagement/mobileAppConfigurations/{id}/userStatuses` | v1.0 | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementMobileAppConfigurationUserStatus |
| GET | `/deviceAppManagement/mobileAppConfigurations/{id}/userStatuses/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementMobileAppConfigurationUserStatus, Get-MgBetaDeviceAppManagementMobileAppConfigurationUserStatus |
| GET | `/deviceAppManagement/mobileAppConfigurations/{id}/userStatusSummary` | v1.0 | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementMobileAppConfigurationUserStatusSummary |
| GET | `/deviceAppManagement/mobileAppRelationships` | v1.0 | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementMobileAppRelationship |
| GET | `/deviceAppManagement/mobileAppRelationships/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementMobileAppRelationship, Get-MgBetaDeviceAppManagementMobileAppRelationship |
| GET | `/deviceAppManagement/mobileApps` | v1.0 | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementMobileApp |
| GET | `/deviceAppManagement/mobileApps/{id}` | v1.0 | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementMobileApp |
| GET | `/deviceAppManagement/mobileApps/{id}/assignments` | v1.0 | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementMobileAppAssignment |
| GET | `/deviceAppManagement/mobileApps/{id}/assignments/{id}` | v1.0 | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementMobileAppAssignment |
| GET | `/deviceAppManagement/mobileApps/{id}/categories` | v1.0 | Application, Delegated |  | DeviceManagementApps.Read.All (Application) |  |
| GET | `/deviceAppManagement/mobileApps/{id}/categories/{id}` | v1.0 | Application, Delegated |  | DeviceManagementApps.Read.All (Application) |  |
| GET | `/deviceAppManagement/mobileApps/{id}/contentVersions` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) |  |
| GET | `/deviceAppManagement/mobileApps/{id}/contentVersions/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) |  |
| GET | `/deviceAppManagement/mobileApps/{id}/contentVersions/{id}/containedApps` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) |  |
| GET | `/deviceAppManagement/mobileApps/{id}/contentVersions/{id}/containedApps/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) |  |
| GET | `/deviceAppManagement/mobileApps/{id}/contentVersions/{id}/files` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) |  |
| GET | `/deviceAppManagement/mobileApps/{id}/contentVersions/{id}/files/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) |  |
| GET | `/deviceAppManagement/mobileApps/{id}/contentVersions/{id}/scripts` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) |  |
| GET | `/deviceAppManagement/mobileApps/{id}/contentVersions/{id}/scripts/{id}` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) |  |
| POST | `/deviceAppManagement/mobileApps/{id}/enableApplicableArchitectures` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) |  |
| GET | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.iosVppApp/assignedLicenses` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Get-MgBetaDeviceAppManagementMobileAppAsIoVppAppAssignedLicense |
| GET | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.iosVppApp/assignedLicenses/{id}` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Get-MgBetaDeviceAppManagementMobileAppAsIoVppAppAssignedLicense |
| GET | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.macOsVppApp/assignedLicenses` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) |  |
| GET | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.macOsVppApp/assignedLicenses/{id}` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) |  |
| GET | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.managedMobileLobApp/contentVersions` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementMobileAppAsManagedMobileLobAppContentVersion, Get-MgBetaDeviceAppManagementMobileAppAsManagedMobileLobAppContentVersion |
| GET | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.managedMobileLobApp/contentVersions/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementMobileAppAsManagedMobileLobAppContentVersion, Get-MgBetaDeviceAppManagementMobileAppAsManagedMobileLobAppContentVersion |
| GET | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.microsoftStoreForBusinessApp/containedApps` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Get-MgBetaDeviceAppManagementMobileAppAsMicrosoftStoreForBusinessAppContainedApp |
| GET | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.microsoftStoreForBusinessApp/containedApps/{id}` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Get-MgBetaDeviceAppManagementMobileAppAsMicrosoftStoreForBusinessAppContainedApp |
| GET | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.mobileLobApp/contentVersions` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) |  |
| GET | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.mobileLobApp/contentVersions/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) |  |
| GET | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.windowsUniversalAppX/committedContainedApps` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementMobileAppAsWindowsUniversalAppXCommittedContainedApp, Get-MgBetaDeviceAppManagementMobileAppAsWindowsUniversalAppXCommittedContainedApp |
| GET | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.windowsUniversalAppX/committedContainedApps/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementMobileAppAsWindowsUniversalAppXCommittedContainedApp, Get-MgBetaDeviceAppManagementMobileAppAsWindowsUniversalAppXCommittedContainedApp |
| GET | `/deviceAppManagement/mobileApps/{id}/relationships/{id}` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) |  |
| GET | `/deviceAppManagement/mobileApps/{id}/targetAssignments/{id}` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) |  |
| GET | `/deviceAppManagement/policySets` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementPolicySet |
| GET | `/deviceAppManagement/policySets/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementPolicySet |
| GET | `/deviceAppManagement/policySets/{id}/assignments` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementPolicySetAssignment |
| GET | `/deviceAppManagement/policySets/{id}/assignments/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementPolicySetAssignment |
| GET | `/deviceAppManagement/policySets/{id}/items` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementPolicySetItem |
| GET | `/deviceAppManagement/policySets/{id}/items/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementPolicySetItem |
| POST | `/deviceAppManagement/policySets/getPolicySets` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceAppManagement/sideLoadingKeys` | beta | Application, Delegated |  | DeviceManagementServiceConfig.Read.All (Application) |  |
| GET | `/deviceAppManagement/sideLoadingKeys/{id}` | beta | Application, Delegated |  | DeviceManagementServiceConfig.Read.All (Application) |  |
| GET | `/deviceAppManagement/symantecCodeSigningCertificate` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Get-MgBetaDeviceAppManagementSymantecCodeSigningCertificate |
| GET | `/deviceAppManagement/targetedManagedAppConfigurations/{id}` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementTargetedManagedAppConfiguration |
| GET | `/deviceAppManagement/targetedManagedAppConfigurations/{id}/apps` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementTargetedManagedAppConfigurationApp |
| GET | `/deviceAppManagement/targetedManagedAppConfigurations/{id}/apps/{id}` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementTargetedManagedAppConfigurationApp |
| GET | `/deviceAppManagement/targetedManagedAppConfigurations/{id}/assignments` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementTargetedManagedAppConfigurationAssignment |
| GET | `/deviceAppManagement/targetedManagedAppConfigurations/{id}/assignments/{id}` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementTargetedManagedAppConfigurationAssignment |
| POST | `/deviceAppManagement/targetedManagedAppConfigurations/{id}/changeSettings` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Rename-MgBetaDeviceAppManagementTargetedManagedAppConfigurationSetting |
| GET | `/deviceAppManagement/targetedManagedAppConfigurations/{id}/deploymentSummary` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementTargetedManagedAppConfigurationDeploymentSummary |
| GET | `/deviceAppManagement/targetedManagedAppConfigurations/{id}/settings` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementTargetedManagedAppConfigurationSetting |
| GET | `/deviceAppManagement/targetedManagedAppConfigurations/{id}/settings/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementTargetedManagedAppConfigurationSetting |
| GET | `/deviceAppManagement/targetedManagedAppConfigurations/{id}/settings/{id}/settingDefinitions` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementTargetedManagedAppConfigurationSettingDefinition |
| GET | `/deviceAppManagement/targetedManagedAppConfigurations/{id}/settings/{id}/settingDefinitions/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementTargetedManagedAppConfigurationSettingDefinition |
| GET | `/deviceappmanagement/vpptokens` | v1.0, beta | Application, Delegated |  | DeviceManagementServiceConfig.Read.All (Application) | Get-MgDeviceAppManagementVppToken, Get-MgBetaDeviceAppManagementVppToken |
| GET | `/deviceappmanagement/vpptokens/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementServiceConfig.Read.All (Application) | Get-MgDeviceAppManagementVppToken, Get-MgBetaDeviceAppManagementVppToken |
| GET | `/deviceAppManagement/vppTokens/getLicensesForApp` | beta | Application, Delegated |  | DeviceManagementServiceConfig.Read.All (Application) |  |
| GET | `/deviceappmanagement/windowsinformationprotectiondeviceregistrations` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementWindowsInformationProtectionDeviceRegistration |
| GET | `/deviceAppManagement/windowsInformationProtectionDeviceRegistrations/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementWindowsInformationProtectionDeviceRegistration |
| GET | `/deviceappmanagement/windowsinformationprotectionpolicies` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementWindowsInformationProtectionPolicy, Get-MgBetaDeviceAppManagementWindowsInformationProtectionPolicy |
| GET | `/deviceappmanagement/windowsinformationprotectionpolicies/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceAppManagementWindowsInformationProtectionPolicy, Get-MgBetaDeviceAppManagementWindowsInformationProtectionPolicy |
| GET | `/deviceAppManagement/windowsInformationProtectionPolicies/{id}/assignments` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementWindowsInformationProtectionPolicyAssignment |
| GET | `/deviceAppManagement/windowsInformationProtectionPolicies/{id}/assignments/{id}` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementWindowsInformationProtectionPolicyAssignment |
| GET | `/deviceAppManagement/windowsInformationProtectionPolicies/{id}/exemptAppLockerFiles` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementWindowsInformationProtectionPolicyExemptAppLockerFile |
| GET | `/deviceAppManagement/windowsInformationProtectionPolicies/{id}/exemptAppLockerFiles/{id}` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementWindowsInformationProtectionPolicyExemptAppLockerFile |
| GET | `/deviceAppManagement/windowsInformationProtectionPolicies/{id}/protectedAppLockerFiles` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementWindowsInformationProtectionPolicyProtectedAppLockerFile |
| GET | `/deviceAppManagement/windowsInformationProtectionPolicies/{id}/protectedAppLockerFiles/{id}` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementWindowsInformationProtectionPolicyProtectedAppLockerFile |
| GET | `/deviceappmanagement/windowsinformationprotectionwipeactions` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementWindowsInformationProtectionWipeAction |
| GET | `/deviceAppManagement/windowsInformationProtectionWipeActions/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementWindowsInformationProtectionWipeAction |
| GET | `/deviceappmanagement/windowsmanagedappprotections` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementWindowsManagedAppProtection |
| GET | `/deviceAppManagement/windowsManagedAppProtections/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementWindowsManagedAppProtection |
| GET | `/deviceAppManagement/windowsManagedAppProtections/{id}/apps` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementWindowsManagedAppProtectionApp |
| GET | `/deviceAppManagement/windowsManagedAppProtections/{id}/apps/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementWindowsManagedAppProtectionApp |
| GET | `/deviceAppManagement/windowsManagedAppProtections/{id}/assignments` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementWindowsManagedAppProtectionAssignment |
| GET | `/deviceAppManagement/windowsManagedAppProtections/{id}/assignments/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementWindowsManagedAppProtectionAssignment |
| GET | `/deviceAppManagement/windowsManagedAppProtections/{id}/deploymentSummary` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagementWindowsManagedAppProtectionDeploymentSummary |
| GET | `/deviceappmanagement/windowsmanagementapp` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementWindowsManagementApp |
| GET | `/deviceappmanagement/windowsmanagementapp/healthstates` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceAppManagement/windowsManagementApp/healthStates/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceappmanagement/windowsmanagementapp/setasmanagedinstaller` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devicemanagement` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceManagement, Get-MgBetaDeviceManagement |
| GET | `/deviceManagement/advancedThreatProtectionOnboardingStateSummary` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementAdvancedThreatProtectionOnboardingStateSummary |
| GET | `/deviceManagement/advancedThreatProtectionOnboardingStateSummary/advancedThreatProtectionOnboardingDeviceSettingStates` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementAdvancedThreatProtectionOnboardingStateSummaryAdvancedThreatProtectionOnboardingDeviceSettingState |
| GET | `/deviceManagement/advancedThreatProtectionOnboardingStateSummary/advancedThreatProtectionOnboardingDeviceSettingStates/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementAdvancedThreatProtectionOnboardingStateSummaryAdvancedThreatProtectionOnboardingDeviceSettingState |
| GET | `/deviceManagement/androidAppConfigurationSchema` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| POST | `/deviceManagement/androidAppConfigurationSchema/retrieveSchema` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/deviceManagement/androidDeviceOwnerEnrollmentProfiles` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementAndroidDeviceOwnerEnrollmentProfile |
| GET | `/deviceManagement/androidDeviceOwnerEnrollmentProfiles/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementAndroidDeviceOwnerEnrollmentProfile |
| POST | `/deviceManagement/androidDeviceOwnerEnrollmentProfiles/{id}/clearEnrollmentTimeDeviceMembershipTarget` | beta | Application, Delegated |  |  | Clear-MgBetaDeviceManagementAndroidDeviceOwnerEnrollmentProfileEnrollmentTimeDeviceMembershipTarget |
| POST | `/deviceManagement/androidDeviceOwnerEnrollmentProfiles/{id}/retrieveEnrollmentTimeDeviceMembershipTarget` | beta | Application, Delegated |  |  | Get-MgBetaDeviceManagementAndroidDeviceOwnerEnrollmentProfileEnrollmentTimeDeviceMembershipTarget |
| GET | `/deviceManagement/androidForWorkAppConfigurationSchemas` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementAndroidForWorkAppConfigurationSchema |
| GET | `/deviceManagement/androidForWorkAppConfigurationSchemas/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementAndroidForWorkAppConfigurationSchema |
| GET | `/deviceManagement/androidForWorkEnrollmentProfiles` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementAndroidForWorkEnrollmentProfile |
| GET | `/deviceManagement/androidForWorkEnrollmentProfiles/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementAndroidForWorkEnrollmentProfile |
| GET | `/deviceManagement/androidForWorkSettings` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementAndroidForWorkSetting |
| GET | `/deviceManagement/androidManagedStoreAccountEnterpriseSettings` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementAndroidManagedStoreAccountEnterpriseSetting |
| POST | `/devicemanagement/androidmanagedstoreaccountenterprisesettings/addapps` | beta | Application, Delegated | Application, Delegated |  | Add-MgBetaDeviceManagementAndroidManagedStoreAccountEnterpriseSettingApp |
| GET | `/deviceManagement/androidManagedStoreAccountEnterpriseSettings/retrieveStoreLayout` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | Get-MgBetaDeviceManagementAndroidManagedStoreAccountEnterpriseSettingStoreLayout |
| GET | `/deviceManagement/androidManagedStoreAppConfigurationSchemas` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementAndroidManagedStoreAppConfigurationSchema |
| GET | `/deviceManagement/androidManagedStoreAppConfigurationSchemas/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementAndroidManagedStoreAppConfigurationSchema |
| GET | `/devicemanagement/applepushnotificationcertificate` | v1.0, beta | Application, Delegated |  | DeviceManagementServiceConfig.ReadWrite.All (Application) | Get-MgDeviceManagementApplePushNotificationCertificate, Get-MgBetaDeviceManagementApplePushNotificationCertificate |
| GET | `/deviceManagement/appleUserInitiatedEnrollmentProfiles/{id}/assignments/{id}` | beta | Application, Delegated |  | DeviceManagementServiceConfig.Read.All (Application) | Get-MgBetaDeviceManagementAppleUserInitiatedEnrollmentProfileAssignment |
| GET | `/deviceManagement/assignmentFilters` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementAssignmentFilter |
| GET | `/deviceManagement/assignmentFilters/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementAssignmentFilter |
| GET | `/devicemanagement/assignmentfilters/{id}/getsupportedproperties` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementAssignmentFilterSupportedProperty |
| POST | `/devicemanagement/assignmentfilters/enable` | beta | Application, Delegated | Application, Delegated |  | Enable-MgBetaDeviceManagementAssignmentFilter |
| GET | `/deviceManagement/assignmentFilters/getPlatformSupportedProperties` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devicemanagement/assignmentfilters/getstate` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementAssignmentFilterState |
| GET | `/deviceManagement/auditPolicies/{id}/settings` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/deviceManagement/auditPolicies/{id}/settings/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/deviceManagement/cartToClassAssociations` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementCartToClassAssociation |
| GET | `/deviceManagement/cartToClassAssociations/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementCartToClassAssociation |
| GET | `/deviceManagement/categories` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementCategory |
| GET | `/deviceManagement/categories/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementCategory |
| GET | `/deviceManagement/categories/{id}/settingDefinitions` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementCategorySettingDefinition |
| GET | `/deviceManagement/categories/{id}/settingDefinitions/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementCategorySettingDefinition |
| GET | `/deviceManagement/certificateConnectorDetails` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/certificateConnectorDetails/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/certificateConnectorDetails/{id}/getHealthMetrics` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/certificateConnectorDetails/{id}/getHealthMetricTimeSeries` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/chromeOSOnboardingSettings` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/chromeOSOnboardingSettings/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/devicemanagement/chromeosonboardingsettings/connect` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/cloudCertificationAuthority/{id}/changeCloudCertificationAuthorityStatus` | beta | Application, Delegated |  |  |  |
| GET | `/deviceManagement/cloudCertificationAuthority/{id}/cloudCertificationAuthorityLeafCertificate` | beta | Application, Delegated |  | DeviceManagementCloudCA.Read.All (Application) |  |
| GET | `/deviceManagement/cloudCertificationAuthority/{id}/cloudCertificationAuthorityLeafCertificate/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| POST | `/deviceManagement/cloudCertificationAuthority/{id}/getAllCloudCertificationAuthority` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| POST | `/deviceManagement/cloudCertificationAuthority/{id}/getAllCloudCertificationAuthorityLeafCertificates` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| POST | `/deviceManagement/cloudCertificationAuthority/{id}/getCloudCertificationAuthority` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| POST | `/deviceManagement/cloudCertificationAuthority/{id}/patchCloudCertificationAuthority` | beta | Application, Delegated |  |  |  |
| POST | `/deviceManagement/cloudCertificationAuthority/{id}/postCloudCertificationAuthority` | beta | Application, Delegated |  |  |  |
| POST | `/deviceManagement/cloudCertificationAuthority/{id}/revokeCloudCertificationAuthorityCertificate` | beta | Application, Delegated |  |  |  |
| POST | `/deviceManagement/cloudCertificationAuthority/{id}/revokeLeafCertificate` | beta | Application, Delegated |  |  |  |
| POST | `/deviceManagement/cloudCertificationAuthority/{id}/revokeLeafCertificateBySerialNumber` | beta | Application, Delegated |  |  |  |
| POST | `/deviceManagement/cloudCertificationAuthority/{id}/searchCloudCertificationAuthorityLeafCertificateBySerialNumber` | beta | Application, Delegated |  |  |  |
| POST | `/deviceManagement/cloudCertificationAuthority/{id}/uploadExternallySignedCertificationAuthorityCertificate` | beta | Application, Delegated |  |  |  |
| GET | `/deviceManagement/cloudCertificationAuthorityLeafCertificate` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/deviceManagement/cloudCertificationAuthorityLeafCertificate/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/devicemanagement/cloudpcconnectivityissues` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/cloudPCConnectivityIssues/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devicemanagement/comanageddevices` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementComanagedDevice |
| GET | `/devicemanagement/comanageddevices/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementComanagedDevice |
| POST | `/devicemanagement/comanageddevices/{id}/activatedeviceesim` | beta | Application, Delegated | Application, Delegated |  | Initialize-MgBetaDeviceManagementComanagedDeviceEsim |
| POST | `/devicemanagement/comanageddevices/{id}/deprovision` | beta | Application, Delegated | Application, Delegated |  | Invoke-MgBetaDeprovisionDeviceManagementComanagedDevice |
| POST | `/devicemanagement/comanageddevices/{id}/disable` | beta | Application, Delegated | Application, Delegated |  | Disable-MgBetaDeviceManagementComanagedDevice |
| POST | `/devicemanagement/comanageddevices/{id}/enrollnowaction` | beta | Application, Delegated | Application, Delegated |  | Invoke-MgBetaEnrollDeviceManagementComanagedDeviceNowAction |
| GET | `/devicemanagement/comanageddevices/{id}/getfilevaultkey` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementComanagedDeviceFileVaultKey |
| GET | `/devicemanagement/comanageddevices/{id}/getoemwarranty` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/devicemanagement/comanageddevices/{id}/initiatemobiledevicemanagementkeyrecovery` | beta | Application, Delegated | Application, Delegated |  | Invoke-MgBetaInitiateDeviceManagementComanagedDeviceMobileDeviceManagementKeyRecovery |
| POST | `/devicemanagement/comanageddevices/{id}/initiateondemandproactiveremediation` | beta | Application, Delegated | Application, Delegated |  | Invoke-MgBetaInitiateDeviceManagementComanagedDeviceOnDemandProactiveRemediation |
| POST | `/devicemanagement/comanageddevices/{id}/reenable` | beta | Application, Delegated | Application, Delegated |  | Invoke-MgBetaReenableDeviceManagementComanagedDevice |
| POST | `/devicemanagement/comanageddevices/{id}/removedevicefirmwareconfigurationinterfacemanagement` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaDeviceManagementComanagedDeviceFirmwareConfigurationInterfaceManagement |
| POST | `/devicemanagement/comanageddevices/{id}/rotatelocaladminpassword` | beta | Application, Delegated | Application, Delegated |  | Invoke-MgBetaRotateDeviceManagementComanagedDeviceLocalAdminPassword |
| GET | `/deviceManagement/comanagedDevices/appDiagnostics` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/devicemanagement/comanageddevices/downloadappdiagnostics` | beta | Application, Delegated | Application, Delegated |  | Invoke-MgBetaDownloadDeviceManagementComanagedDeviceAppDiagnostic |
| POST | `/devicemanagement/comanageddevices/executeaction` | beta | Application, Delegated | Application, Delegated |  | Invoke-MgBetaExecuteDeviceManagementComanagedDeviceAction |
| POST | `/devicemanagement/comanageddevices/movedevicestoou` | beta | Application, Delegated | Application, Delegated |  | Move-MgBetaDeviceManagementComanagedDeviceToOu |
| GET | `/deviceManagement/comanagedDevices/retrievePowerliftAppDiagnosticsDetails` | beta | Application, Delegated |  | DeviceManagementManagedDevices.Read.All (Application) |  |
| GET | `/devicemanagement/comanagementeligibledevices` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementComanagementEligibleDevice |
| GET | `/deviceManagement/comanagementEligibleDevices/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementComanagementEligibleDevice |
| GET | `/deviceManagement/complianceCategories` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/complianceCategories/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devicemanagement/compliancemanagementpartners` | v1.0, beta | Application, Delegated |  | DeviceManagementServiceConfig.Read.All (Application) | Get-MgDeviceManagementComplianceManagementPartner, Get-MgBetaDeviceManagementComplianceManagementPartner |
| GET | `/devicemanagement/compliancemanagementpartners/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementServiceConfig.Read.All (Application) | Get-MgDeviceManagementComplianceManagementPartner, Get-MgBetaDeviceManagementComplianceManagementPartner |
| GET | `/deviceManagement/compliancePolicies` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementCompliancePolicy |
| GET | `/deviceManagement/compliancePolicies/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementCompliancePolicy |
| GET | `/devicemanagement/compliancepolicies/{id}/assignments` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementCompliancePolicyAssignment |
| GET | `/devicemanagement/compliancepolicies/{id}/assignments/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementCompliancePolicyAssignment |
| GET | `/deviceManagement/compliancePolicies/{id}/scheduledActionsForRule` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementCompliancePolicyScheduledActionForRule |
| GET | `/deviceManagement/compliancePolicies/{id}/scheduledActionsForRule/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementCompliancePolicyScheduledActionForRule |
| GET | `/deviceManagement/compliancePolicies/{id}/scheduledActionsForRule/{id}/scheduledActionConfigurations` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementCompliancePolicyScheduledActionForRuleScheduledActionConfiguration |
| GET | `/deviceManagement/compliancePolicies/{id}/scheduledActionsForRule/{id}/scheduledActionConfigurations/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementCompliancePolicyScheduledActionForRuleScheduledActionConfiguration |
| POST | `/devicemanagement/compliancepolicies/{id}/setscheduledactions` | beta | Application, Delegated | Application, Delegated |  | Set-MgBetaDeviceManagementCompliancePolicyScheduledAction |
| GET | `/deviceManagement/compliancePolicies/{id}/settings` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementCompliancePolicySetting |
| GET | `/deviceManagement/compliancePolicies/{id}/settings/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementCompliancePolicySetting |
| GET | `/deviceManagement/complianceSettings` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementComplianceSetting |
| GET | `/deviceManagement/complianceSettings/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementComplianceSetting |
| GET | `/devicemanagement/conditionalaccesssettings` | v1.0, beta | Application, Delegated |  | DeviceManagementServiceConfig.Read.All (Application) | Get-MgDeviceManagementConditionalAccessSetting, Get-MgBetaDeviceManagementConditionalAccessSetting |
| GET | `/devicemanagement/configmanagercollections` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devicemanagement/configmanagercollections/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devicemanagement/configmanagercollections/getpolicysummary` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/configurationCategories` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/configurationCategories/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/configurationPolicies` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementConfigurationPolicy |
| GET | `/deviceManagement/configurationPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementConfigurationPolicy |
| GET | `/devicemanagement/configurationpolicies/{id}/assignments` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementConfigurationPolicyAssignment |
| GET | `/devicemanagement/configurationpolicies/{id}/assignments/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementConfigurationPolicyAssignment |
| POST | `/deviceManagement/configurationPolicies/{id}/clearEnrollmentTimeDeviceMembershipTarget` | beta | Application, Delegated |  |  | Clear-MgBetaDeviceManagementConfigurationPolicyEnrollmentTimeDeviceMembershipTarget |
| POST | `/devicemanagement/configurationpolicies/{id}/reorder` | beta | Application, Delegated | Application, Delegated |  | Invoke-MgBetaReorderDeviceManagementConfigurationPolicy |
| POST | `/deviceManagement/configurationPolicies/{id}/retrieveEnrollmentTimeDeviceMembershipTarget` | beta | Application, Delegated |  |  | Get-MgBetaDeviceManagementConfigurationPolicyEnrollmentTimeDeviceMembershipTarget |
| GET | `/deviceManagement/configurationPolicies/{id}/retrieveLatestUpgradeDefaultBaselinePolicy` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | Get-MgBetaDeviceManagementConfigurationPolicyLatestUpgradeDefaultBaselinePolicy |
| GET | `/deviceManagement/configurationPolicies/{id}/settings` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementConfigurationPolicySetting |
| GET | `/deviceManagement/configurationPolicies/{id}/settings/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementConfigurationPolicySetting |
| GET | `/deviceManagement/configurationPolicies/{id}/settings/{id}/settingDefinitions` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementConfigurationPolicySettingDefinition |
| GET | `/deviceManagement/configurationPolicies/{id}/settings/{id}/settingDefinitions/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementConfigurationPolicySettingDefinition |
| GET | `/deviceManagement/configurationPolicyTemplates` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementConfigurationPolicyTemplate |
| GET | `/deviceManagement/configurationPolicyTemplates/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementConfigurationPolicyTemplate |
| GET | `/deviceManagement/configurationPolicyTemplates/{id}/settingTemplates` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementConfigurationPolicyTemplateSettingTemplate |
| GET | `/deviceManagement/configurationPolicyTemplates/{id}/settingTemplates/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementConfigurationPolicyTemplateSettingTemplate |
| GET | `/deviceManagement/configurationPolicyTemplates/{id}/settingTemplates/{id}/settingDefinitions` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementConfigurationPolicyTemplateSettingDefinition |
| GET | `/deviceManagement/configurationPolicyTemplates/{id}/settingTemplates/{id}/settingDefinitions/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementConfigurationPolicyTemplateSettingDefinition |
| GET | `/deviceManagement/configurationSettings` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementConfigurationSetting |
| GET | `/deviceManagement/configurationSettings/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementConfigurationSetting |
| GET | `/deviceManagement/dataSharingConsents` | beta | Application, Delegated |  | DeviceManagementServiceConfig.ReadWrite.All (Application) | Get-MgBetaDeviceManagementDataSharingConsent |
| GET | `/devicemanagement/datasharingconsents/{id}` | beta | Application, Delegated | Delegated | DeviceManagementServiceConfig.ReadWrite.All (Application) | Get-MgBetaDeviceManagementDataSharingConsent |
| GET | `/deviceManagement/deploymentPlans` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/deviceManagement/deploymentPlans/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/deviceManagement/deployments` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/deviceManagement/deployments/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| POST | `/deviceManagement/deployments/{id}/deployAction` | beta | Application, Delegated |  |  |  |
| GET | `/deviceManagement/deployments/{id}/rings` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/deviceManagement/deployments/{id}/rings/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/deviceManagement/deployments/{id}/rings/{id}/assignmentConfigurations` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/deviceManagement/deployments/{id}/rings/{id}/assignmentConfigurations/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/deviceManagement/depOnboardingSettings/{id}/defaultIosEnrollmentProfile` | beta | Application, Delegated |  | DeviceManagementServiceConfig.Read.All (Application) | Get-MgBetaDeviceManagementDepOnboardingSettingDefaultIoEnrollmentProfile |
| GET | `/deviceManagement/depOnboardingSettings/{id}/defaultMacOsEnrollmentProfile` | beta | Application, Delegated |  | DeviceManagementServiceConfig.Read.All (Application) | Get-MgBetaDeviceManagementDepOnboardingSettingDefaultMacOSEnrollmentProfile |
| GET | `/deviceManagement/depOnboardingSettings/{id}/defaultTvOSEnrollmentProfile` | beta | Application, Delegated |  | DeviceManagementServiceConfig.Read.All (Application) | Get-MgBetaDeviceManagementDepOnboardingSettingDefaultTvOSEnrollmentProfile |
| GET | `/deviceManagement/depOnboardingSettings/{id}/defaultVisionOSEnrollmentProfile` | beta | Application, Delegated |  | DeviceManagementServiceConfig.Read.All (Application) | Get-MgBetaDeviceManagementDepOnboardingSettingDefaultVisionOSEnrollmentProfile |
| POST | `/deviceManagement/depOnboardingSettings/{id}/generateEncryptionPublicKey` | beta | Application, Delegated |  | DeviceManagementServiceConfig.Read.All (Application) | New-MgBetaDeviceManagementDepOnboardingSettingEncryptionPublicKey |
| GET | `/deviceManagement/depOnboardingSettings/{id}/getEncryptionPublicKey` | beta | Application, Delegated |  | DeviceManagementServiceConfig.Read.All (Application) | Get-MgBetaDeviceManagementDepOnboardingSettingEncryptionPublicKey |
| POST | `/deviceManagement/depOnboardingSettings/{id}/releaseAppleDevices` | beta | Application, Delegated |  | DeviceManagementServiceConfig.Read.All (Application) | Publish-MgBetaDeviceManagementDepOnboardingSettingAppleDevice |
| GET | `/deviceManagement/depOnboardingSettings/getExpiringVppTokenCount` | beta | Application, Delegated |  | DeviceManagementServiceConfig.Read.All (Application) |  |
| GET | `/deviceManagement/derivedCredentials/{id}` | beta |  |  |  | Get-MgBetaDeviceManagementDerivedCredential |
| GET | `/devicemanagement/detectedapps` | v1.0, beta | Application, Delegated |  | DeviceManagementManagedDevices.Read.All (Application) | Get-MgDeviceManagementDetectedApp, Get-MgBetaDeviceManagementDetectedApp |
| GET | `/devicemanagement/detectedapps/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementManagedDevices.Read.All (Application) | Get-MgDeviceManagementDetectedApp, Get-MgBetaDeviceManagementDetectedApp |
| GET | `/devicemanagement/devicecategories` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementDeviceCategory, Get-MgBetaDeviceManagementDeviceCategory |
| GET | `/devicemanagement/devicecategories/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementDeviceCategory, Get-MgBetaDeviceManagementDeviceCategory |
| GET | `/deviceManagement/deviceCompliancePolicies` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementDeviceCompliancePolicy, Get-MgBetaDeviceManagementDeviceCompliancePolicy |
| GET | `/deviceManagement/deviceCompliancePolicies/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementDeviceCompliancePolicy, Get-MgBetaDeviceManagementDeviceCompliancePolicy |
| GET | `/deviceManagement/deviceCompliancePolicies/{id}/assignments` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementDeviceCompliancePolicyAssignment, Get-MgBetaDeviceManagementDeviceCompliancePolicyAssignment |
| GET | `/deviceManagement/deviceCompliancePolicies/{id}/assignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementDeviceCompliancePolicyAssignment, Get-MgBetaDeviceManagementDeviceCompliancePolicyAssignment |
| GET | `/deviceManagement/deviceCompliancePolicies/{id}/deviceSettingStateSummaries` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementDeviceCompliancePolicyDeviceSettingStateSummary, Get-MgBetaDeviceManagementDeviceCompliancePolicyDeviceSettingStateSummary |
| GET | `/deviceManagement/deviceCompliancePolicies/{id}/deviceSettingStateSummaries/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementDeviceCompliancePolicyDeviceSettingStateSummary, Get-MgBetaDeviceManagementDeviceCompliancePolicyDeviceSettingStateSummary |
| GET | `/deviceManagement/deviceCompliancePolicies/{id}/deviceStatuses` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementDeviceCompliancePolicyDeviceStatus, Get-MgBetaDeviceManagementDeviceCompliancePolicyDeviceStatus |
| GET | `/deviceManagement/deviceCompliancePolicies/{id}/deviceStatuses/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementDeviceCompliancePolicyDeviceStatus, Get-MgBetaDeviceManagementDeviceCompliancePolicyDeviceStatus |
| GET | `/deviceManagement/deviceCompliancePolicies/{id}/deviceStatusOverview` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementDeviceCompliancePolicyDeviceStatusOverview, Get-MgBetaDeviceManagementDeviceCompliancePolicyDeviceStatusOverview |
| GET | `/deviceManagement/deviceCompliancePolicies/{id}/scheduledActionsForRule` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementDeviceCompliancePolicyScheduledActionForRule, Get-MgBetaDeviceManagementDeviceCompliancePolicyScheduledActionForRule |
| GET | `/deviceManagement/deviceCompliancePolicies/{id}/scheduledActionsForRule/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementDeviceCompliancePolicyScheduledActionForRule, Get-MgBetaDeviceManagementDeviceCompliancePolicyScheduledActionForRule |
| GET | `/deviceManagement/deviceCompliancePolicies/{id}/scheduledActionsForRule/{id}/scheduledActionConfigurations` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementDeviceCompliancePolicyScheduledActionForRuleScheduledActionConfiguration, Get-MgBetaDeviceManagementDeviceCompliancePolicyScheduledActionForRuleScheduledActionConfiguration |
| GET | `/deviceManagement/deviceCompliancePolicies/{id}/scheduledActionsForRule/{id}/scheduledActionConfigurations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementDeviceCompliancePolicyScheduledActionForRuleScheduledActionConfiguration, Get-MgBetaDeviceManagementDeviceCompliancePolicyScheduledActionForRuleScheduledActionConfiguration |
| GET | `/deviceManagement/deviceCompliancePolicies/{id}/userStatuses` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementDeviceCompliancePolicyUserStatus, Get-MgBetaDeviceManagementDeviceCompliancePolicyUserStatus |
| GET | `/deviceManagement/deviceCompliancePolicies/{id}/userStatuses/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementDeviceCompliancePolicyUserStatus, Get-MgBetaDeviceManagementDeviceCompliancePolicyUserStatus |
| GET | `/deviceManagement/deviceCompliancePolicies/{id}/userStatusOverview` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementDeviceCompliancePolicyUserStatusOverview, Get-MgBetaDeviceManagementDeviceCompliancePolicyUserStatusOverview |
| GET | `/devicemanagement/devicecompliancepolicies/getdevicesscheduledtoretire` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementDeviceCompliancePolicyDeviceScheduledToRetire |
| POST | `/devicemanagement/devicecompliancepolicies/getnoncompliantdevicestoretire` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementDeviceCompliancePolicyNoncompliantDeviceToRetire |
| POST | `/deviceManagement/deviceCompliancePolicies/hasPayloadLinks` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | Invoke-MgBetaHasDeviceManagementDeviceCompliancePolicyPayloadLink |
| POST | `/deviceManagement/deviceCompliancePolicies/refreshDeviceComplianceReportSummarization` | beta |  |  |  | Update-MgBetaDeviceManagementDeviceCompliancePolicyDeviceComplianceReportSummarization |
| GET | `/deviceManagement/deviceCompliancePolicyDeviceStateSummary` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementDeviceCompliancePolicyDeviceStateSummary, Get-MgBetaDeviceManagementDeviceCompliancePolicyDeviceStateSummary |
| GET | `/deviceManagement/deviceCompliancePolicySettingStateSummaries` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementDeviceCompliancePolicySettingStateSummary, Get-MgBetaDeviceManagementDeviceCompliancePolicySettingStateSummary |
| GET | `/deviceManagement/deviceCompliancePolicySettingStateSummaries/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementDeviceCompliancePolicySettingStateSummary, Get-MgBetaDeviceManagementDeviceCompliancePolicySettingStateSummary |
| GET | `/deviceManagement/deviceCompliancePolicySettingStateSummaries/{id}/deviceComplianceSettingStates` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementDeviceCompliancePolicySettingStateSummaryDeviceComplianceSettingState, Get-MgBetaDeviceManagementDeviceCompliancePolicySettingStateSummaryDeviceComplianceSettingState |
| GET | `/deviceManagement/deviceCompliancePolicySettingStateSummaries/{id}/deviceComplianceSettingStates/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementDeviceCompliancePolicySettingStateSummaryDeviceComplianceSettingState, Get-MgBetaDeviceManagementDeviceCompliancePolicySettingStateSummaryDeviceComplianceSettingState |
| GET | `/devicemanagement/devicecompliancescripts` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devicemanagement/devicecompliancescripts/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devicemanagement/devicecompliancescripts/{id}/assignments` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceComplianceScripts/{id}/assignments` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/deviceComplianceScripts/{id}/assignments/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/deviceManagement/deviceComplianceScripts/{id}/assignments/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/deviceManagement/deviceComplianceScripts/{id}/assignments/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/deviceComplianceScripts/{id}/deviceRunStates` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/deviceComplianceScripts/{id}/deviceRunStates/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devicemanagement/devicecompliancescripts/{id}/devicerunstates/{id}/manageddevice` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/devicemanagement/devicecompliancescripts/{id}/devicerunstates/{id}/manageddevice/activatedeviceesim` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/devicemanagement/devicecompliancescripts/{id}/devicerunstates/{id}/manageddevice/deprovision` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/devicemanagement/devicecompliancescripts/{id}/devicerunstates/{id}/manageddevice/disable` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/devicemanagement/devicecompliancescripts/{id}/devicerunstates/{id}/manageddevice/enrollnowaction` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devicemanagement/devicecompliancescripts/{id}/devicerunstates/{id}/manageddevice/getfilevaultkey` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devicemanagement/devicecompliancescripts/{id}/devicerunstates/{id}/manageddevice/getoemwarranty` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/devicemanagement/devicecompliancescripts/{id}/devicerunstates/{id}/manageddevice/initiatemobiledevicemanagementkeyrecovery` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/devicemanagement/devicecompliancescripts/{id}/devicerunstates/{id}/manageddevice/initiateondemandproactiveremediation` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/devicemanagement/devicecompliancescripts/{id}/devicerunstates/{id}/manageddevice/reenable` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/devicemanagement/devicecompliancescripts/{id}/devicerunstates/{id}/manageddevice/removedevicefirmwareconfigurationinterfacemanagement` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/devicemanagement/devicecompliancescripts/{id}/devicerunstates/{id}/manageddevice/rotatelocaladminpassword` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/deviceComplianceScripts/{id}/runSummary` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/deviceConfigurationConflictSummary` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementDeviceConfigurationConflictSummary |
| GET | `/deviceManagement/deviceConfigurationConflictSummary/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementDeviceConfigurationConflictSummary |
| GET | `/deviceManagement/deviceConfigurationDeviceStateSummaries` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementDeviceConfigurationDeviceStateSummary, Get-MgBetaDeviceManagementDeviceConfigurationDeviceStateSummary |
| GET | `/deviceManagement/deviceConfigurationRestrictedAppsViolations` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementDeviceConfigurationRestrictedAppViolation |
| GET | `/deviceManagement/deviceConfigurationRestrictedAppsViolations/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementDeviceConfigurationRestrictedAppViolation |
| GET | `/deviceManagement/deviceConfigurations` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementDeviceConfiguration, Get-MgBetaDeviceManagementDeviceConfiguration |
| GET | `/deviceManagement/deviceConfigurations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementDeviceConfiguration, Get-MgBetaDeviceManagementDeviceConfiguration |
| POST | `/deviceManagement/deviceConfigurations/{id}/assignedAccessMultiModeProfiles` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/deviceManagement/deviceConfigurations/{id}/assignments` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementDeviceConfigurationAssignment, Get-MgBetaDeviceManagementDeviceConfigurationAssignment |
| GET | `/deviceManagement/deviceConfigurations/{id}/assignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementDeviceConfigurationAssignment, Get-MgBetaDeviceManagementDeviceConfigurationAssignment |
| GET | `/deviceManagement/deviceConfigurations/{id}/derivedCredentialSettings` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/deviceManagement/deviceConfigurations/{id}/deviceSettingStateSummaries` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementDeviceConfigurationDeviceSettingStateSummary, Get-MgBetaDeviceManagementDeviceConfigurationDeviceSettingStateSummary |
| GET | `/deviceManagement/deviceConfigurations/{id}/deviceSettingStateSummaries/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementDeviceConfigurationDeviceSettingStateSummary, Get-MgBetaDeviceManagementDeviceConfigurationDeviceSettingStateSummary |
| GET | `/deviceManagement/deviceConfigurations/{id}/deviceStatuses` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementDeviceConfigurationDeviceStatus, Get-MgBetaDeviceManagementDeviceConfigurationDeviceStatus |
| GET | `/deviceManagement/deviceConfigurations/{id}/deviceStatuses/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementDeviceConfigurationDeviceStatus, Get-MgBetaDeviceManagementDeviceConfigurationDeviceStatus |
| GET | `/deviceManagement/deviceConfigurations/{id}/deviceStatusOverview` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementDeviceConfigurationDeviceStatusOverview, Get-MgBetaDeviceManagementDeviceConfigurationDeviceStatusOverview |
| GET | `/deviceManagement/deviceConfigurations/{id}/getOmaSettingPlainTextValue` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/deviceConfigurations/{id}/groupAssignments` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementDeviceConfigurationGroupAssignment |
| GET | `/deviceManagement/deviceConfigurations/{id}/groupAssignments/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementDeviceConfigurationGroupAssignment |
| GET | `/deviceManagement/deviceConfigurations/{id}/groupAssignments/{id}/deviceConfiguration` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementDeviceConfigurationGroupAssignmentDeviceConfiguration |
| POST | `/deviceManagement/deviceConfigurations/{id}/groupAssignments/{id}/deviceConfiguration/assignedAccessMultiModeProfiles` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/deviceManagement/deviceConfigurations/{id}/groupAssignments/{id}/deviceConfiguration/getOmaSettingPlainTextValue` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/deviceConfigurations/{id}/identityCertificate` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devicemanagement/deviceconfigurations/{id}/identitycertificate/assignments` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devicemanagement/deviceconfigurations/{id}/identitycertificate/assignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devicemanagement/deviceconfigurations/{id}/identitycertificate/devicesettingstatesummaries` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devicemanagement/deviceconfigurations/{id}/identitycertificate/devicesettingstatesummaries/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devicemanagement/deviceconfigurations/{id}/identitycertificate/devicestatuses` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devicemanagement/deviceconfigurations/{id}/identitycertificate/devicestatuses/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devicemanagement/deviceconfigurations/{id}/identitycertificate/devicestatusoverview` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devicemanagement/deviceconfigurations/{id}/identitycertificate/groupassignments` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devicemanagement/deviceconfigurations/{id}/identitycertificate/groupassignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devicemanagement/deviceconfigurations/{id}/identitycertificate/microsoft.graph.androidforworkpkcscertificateprofile/manageddevicecertificatestates` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devicemanagement/deviceconfigurations/{id}/identitycertificate/microsoft.graph.androidforworkpkcscertificateprofile/manageddevicecertificatestates/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devicemanagement/deviceconfigurations/{id}/identitycertificate/microsoft.graph.androidforworkscepcertificateprofile/manageddevicecertificatestates` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devicemanagement/deviceconfigurations/{id}/identitycertificate/microsoft.graph.androidforworkscepcertificateprofile/manageddevicecertificatestates/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devicemanagement/deviceconfigurations/{id}/identitycertificate/rootcertificate` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devicemanagement/deviceconfigurations/{id}/identitycertificate/rootcertificate/assignments` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devicemanagement/deviceconfigurations/{id}/identitycertificate/rootcertificate/assignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devicemanagement/deviceconfigurations/{id}/identitycertificate/rootcertificate/devicesettingstatesummaries` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devicemanagement/deviceconfigurations/{id}/identitycertificate/rootcertificate/devicesettingstatesummaries/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devicemanagement/deviceconfigurations/{id}/identitycertificate/rootcertificate/devicestatuses` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devicemanagement/deviceconfigurations/{id}/identitycertificate/rootcertificate/devicestatuses/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devicemanagement/deviceconfigurations/{id}/identitycertificate/rootcertificate/devicestatusoverview` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devicemanagement/deviceconfigurations/{id}/identitycertificate/rootcertificate/groupassignments` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devicemanagement/deviceconfigurations/{id}/identitycertificate/rootcertificate/groupassignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devicemanagement/deviceconfigurations/{id}/identitycertificate/rootcertificate/userstatuses` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devicemanagement/deviceconfigurations/{id}/identitycertificate/rootcertificate/userstatuses/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devicemanagement/deviceconfigurations/{id}/identitycertificate/rootcertificate/userstatusoverview` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devicemanagement/deviceconfigurations/{id}/identitycertificate/userstatuses` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devicemanagement/deviceconfigurations/{id}/identitycertificate/userstatuses/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devicemanagement/deviceconfigurations/{id}/identitycertificate/userstatusoverview` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/deviceConfigurations/{id}/microsoft.graph.androidCertificateProfileBase/rootCertificate` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/deviceConfigurations/{id}/microsoft.graph.androidDeviceOwnerCertificateProfileBase/rootCertificate` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/deviceConfigurations/{id}/microsoft.graph.androidDeviceOwnerDerivedCredentialAuthenticationConfiguration/derivedCredentialSettings` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/deviceManagement/deviceConfigurations/{id}/microsoft.graph.androidDeviceOwnerEnterpriseWiFiConfiguration/derivedCredentialSettings` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/deviceManagement/deviceConfigurations/{id}/microsoft.graph.androidDeviceOwnerEnterpriseWiFiConfiguration/identityCertificateForClientAuthentication` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/deviceConfigurations/{id}/microsoft.graph.androidDeviceOwnerEnterpriseWiFiConfiguration/rootCertificateForServerValidation` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/deviceConfigurations/{id}/microsoft.graph.androidDeviceOwnerEnterpriseWiFiConfiguration/rootCertificatesForServerValidation` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/deviceManagement/deviceConfigurations/{id}/microsoft.graph.androidDeviceOwnerEnterpriseWiFiConfiguration/rootCertificatesForServerValidation/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/deviceManagement/deviceConfigurations/{id}/microsoft.graph.androidDeviceOwnerImportedPFXCertificateProfile/managedDeviceCertificateStates` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/deviceConfigurations/{id}/microsoft.graph.androidDeviceOwnerImportedPFXCertificateProfile/managedDeviceCertificateStates/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/deviceConfigurations/{id}/microsoft.graph.androidDeviceOwnerPkcsCertificateProfile/managedDeviceCertificateStates` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/deviceConfigurations/{id}/microsoft.graph.androidDeviceOwnerPkcsCertificateProfile/managedDeviceCertificateStates/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/deviceConfigurations/{id}/microsoft.graph.androidDeviceOwnerScepCertificateProfile/managedDeviceCertificateStates` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/deviceConfigurations/{id}/microsoft.graph.androidDeviceOwnerScepCertificateProfile/managedDeviceCertificateStates/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/deviceConfigurations/{id}/microsoft.graph.androidDeviceOwnerVpnConfiguration/derivedCredentialSettings` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/deviceManagement/deviceConfigurations/{id}/microsoft.graph.androidDeviceOwnerVpnConfiguration/identityCertificate` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/deviceConfigurations/{id}/microsoft.graph.androidEasEmailProfileConfiguration/identityCertificate` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/deviceConfigurations/{id}/microsoft.graph.androidEasEmailProfileConfiguration/smimeSigningCertificate` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/deviceConfigurations/{id}/microsoft.graph.androidEnterpriseWiFiConfiguration/identityCertificateForClientAuthentication` | beta | Application, Delegated | Application, Delegated |  |  |

897 more APIs are listed in https://graphpermissions.merill.net/data/graph-permissions.json

## Data it exposes

- [agentUser](https://learn.microsoft.com/graph/api/resources/agentuser?view=graph-rest-1.0)
- [androidAppConfigurationSchema](https://learn.microsoft.com/graph/api/resources/intune-androidforwork-androidappconfigurationschema?view=graph-rest-1.0)
- [androidDeviceOwnerEnrollmentProfile](https://learn.microsoft.com/graph/api/resources/intune-androidforwork-androiddeviceownerenrollmentprofile?view=graph-rest-1.0)
- [androidForWorkAppConfigurationSchema](https://learn.microsoft.com/graph/api/resources/intune-androidforwork-androidforworkappconfigurationschema?view=graph-rest-1.0)
- [androidForWorkEnrollmentProfile](https://learn.microsoft.com/graph/api/resources/intune-androidforwork-androidforworkenrollmentprofile?view=graph-rest-1.0)
- [androidForWorkSettings](https://learn.microsoft.com/graph/api/resources/intune-androidforwork-androidforworksettings?view=graph-rest-1.0)
- [androidManagedStoreAccountEnterpriseSettings](https://learn.microsoft.com/graph/api/resources/intune-androidforwork-androidmanagedstoreaccountenterprisesettings?view=graph-rest-1.0)
- [androidManagedStoreAppConfigurationSchema](https://learn.microsoft.com/graph/api/resources/intune-androidforwork-androidmanagedstoreappconfigurationschema?view=graph-rest-1.0)
- [intune-androidforwork-androidmanagedstorelayouttype](https://learn.microsoft.com/graph/api/resources/intune-androidforwork-androidmanagedstorelayouttype?view=graph-rest-1.0)
- [appConfigurationSchemaRequestDetail](https://learn.microsoft.com/graph/api/resources/intune-androidforwork-appconfigurationschemarequestdetail?view=graph-rest-1.0)
- [deviceManagementReports](https://learn.microsoft.com/graph/api/resources/intune-androidfotaservice-devicemanagementreports?view=graph-rest-1.0)
- [zebraFotaArtifact](https://learn.microsoft.com/graph/api/resources/intune-androidfotaservice-zebrafotaartifact?view=graph-rest-1.0)
- [androidLobApp](https://learn.microsoft.com/graph/api/resources/intune-apps-androidlobapp?view=graph-rest-1.0)
- [deviceAndAppManagementDeploymentAssignment](https://learn.microsoft.com/graph/api/resources/intune-apps-deviceandappmanagementdeploymentassignment?view=graph-rest-1.0)
- [deviceAndAppManagementPayloadAssignment](https://learn.microsoft.com/graph/api/resources/intune-apps-deviceandappmanagementpayloadassignment?view=graph-rest-1.0)
- [enterpriseCodeSigningCertificate](https://learn.microsoft.com/graph/api/resources/intune-apps-enterprisecodesigningcertificate?view=graph-rest-1.0)
- [iosMobileAppConfiguration](https://learn.microsoft.com/graph/api/resources/intune-apps-iosmobileappconfiguration?view=graph-rest-1.0)
- [iosStoreApp](https://learn.microsoft.com/graph/api/resources/intune-apps-iosstoreapp?view=graph-rest-1.0)
- [iosVppAppAssignedDeviceLicense](https://learn.microsoft.com/graph/api/resources/intune-apps-iosvppappassigneddevicelicense?view=graph-rest-1.0)
- [iosVppAppAssignedLicense](https://learn.microsoft.com/graph/api/resources/intune-apps-iosvppappassignedlicense?view=graph-rest-1.0)
- [iosVppAppAssignedUserLicense](https://learn.microsoft.com/graph/api/resources/intune-apps-iosvppappassigneduserlicense?view=graph-rest-1.0)
- [macOSDmgApp](https://learn.microsoft.com/graph/api/resources/intune-apps-macosdmgapp?view=graph-rest-1.0)
- [macOSLobApp](https://learn.microsoft.com/graph/api/resources/intune-apps-macoslobapp?view=graph-rest-1.0)
- [macOSMicrosoftDefenderApp](https://learn.microsoft.com/graph/api/resources/intune-apps-macosmicrosoftdefenderapp?view=graph-rest-1.0)
- [macOSMicrosoftEdgeApp](https://learn.microsoft.com/graph/api/resources/intune-apps-macosmicrosoftedgeapp?view=graph-rest-1.0)
- [macOSOfficeSuiteApp](https://learn.microsoft.com/graph/api/resources/intune-apps-macosofficesuiteapp?view=graph-rest-1.0)
- [macOsVppAppAssignedLicense](https://learn.microsoft.com/graph/api/resources/intune-apps-macosvppappassignedlicense?view=graph-rest-1.0)
- [managedAndroidLobApp](https://learn.microsoft.com/graph/api/resources/intune-apps-managedandroidlobapp?view=graph-rest-1.0)
- [managedAndroidStoreApp](https://learn.microsoft.com/graph/api/resources/intune-apps-managedandroidstoreapp?view=graph-rest-1.0)
- [managedApp](https://learn.microsoft.com/graph/api/resources/intune-apps-managedapp?view=graph-rest-1.0)
- [managedDeviceMobileAppConfiguration](https://learn.microsoft.com/graph/api/resources/intune-apps-manageddevicemobileappconfiguration?view=graph-rest-1.0)
- [managedDeviceMobileAppConfigurationAssignment](https://learn.microsoft.com/graph/api/resources/intune-apps-manageddevicemobileappconfigurationassignment?view=graph-rest-1.0)
- [managedDeviceMobileAppConfigurationDeviceStatus](https://learn.microsoft.com/graph/api/resources/intune-apps-manageddevicemobileappconfigurationdevicestatus?view=graph-rest-1.0)
- [managedDeviceMobileAppConfigurationDeviceSummary](https://learn.microsoft.com/graph/api/resources/intune-apps-manageddevicemobileappconfigurationdevicesummary?view=graph-rest-1.0)
- [managedDeviceMobileAppConfigurationUserStatus](https://learn.microsoft.com/graph/api/resources/intune-apps-manageddevicemobileappconfigurationuserstatus?view=graph-rest-1.0)
- [managedDeviceMobileAppConfigurationUserSummary](https://learn.microsoft.com/graph/api/resources/intune-apps-manageddevicemobileappconfigurationusersummary?view=graph-rest-1.0)
- [managedIOSLobApp](https://learn.microsoft.com/graph/api/resources/intune-apps-managedioslobapp?view=graph-rest-1.0)
- [managedIOSStoreApp](https://learn.microsoft.com/graph/api/resources/intune-apps-managediosstoreapp?view=graph-rest-1.0)
- [managedMobileLobApp](https://learn.microsoft.com/graph/api/resources/intune-apps-managedmobilelobapp?view=graph-rest-1.0)
- [microsoftStoreForBusinessApp](https://learn.microsoft.com/graph/api/resources/intune-apps-microsoftstoreforbusinessapp?view=graph-rest-1.0)
- [microsoftStoreForBusinessContainedApp](https://learn.microsoft.com/graph/api/resources/intune-apps-microsoftstoreforbusinesscontainedapp?view=graph-rest-1.0)
- [mobileApp](https://learn.microsoft.com/graph/api/resources/intune-apps-mobileapp?view=graph-rest-1.0)
- [mobileAppAssignment](https://learn.microsoft.com/graph/api/resources/intune-apps-mobileappassignment?view=graph-rest-1.0)
- [mobileAppCategory](https://learn.microsoft.com/graph/api/resources/intune-apps-mobileappcategory?view=graph-rest-1.0)
- [mobileAppContent](https://learn.microsoft.com/graph/api/resources/intune-apps-mobileappcontent?view=graph-rest-1.0)
- [mobileAppContentFile](https://learn.microsoft.com/graph/api/resources/intune-apps-mobileappcontentfile?view=graph-rest-1.0)
- [mobileAppContentScript](https://learn.microsoft.com/graph/api/resources/intune-apps-mobileappcontentscript?view=graph-rest-1.0)
- [mobileAppDependency](https://learn.microsoft.com/graph/api/resources/intune-apps-mobileappdependency?view=graph-rest-1.0)
- [mobileAppRelationship](https://learn.microsoft.com/graph/api/resources/intune-apps-mobileapprelationship?view=graph-rest-1.0)
- [mobileAppSupersedence](https://learn.microsoft.com/graph/api/resources/intune-apps-mobileappsupersedence?view=graph-rest-1.0)
- [mobileContainedApp](https://learn.microsoft.com/graph/api/resources/intune-apps-mobilecontainedapp?view=graph-rest-1.0)
- [mobileLobApp](https://learn.microsoft.com/graph/api/resources/intune-apps-mobilelobapp?view=graph-rest-1.0)
- [symantecCodeSigningCertificate](https://learn.microsoft.com/graph/api/resources/intune-apps-symanteccodesigningcertificate?view=graph-rest-1.0)
- [webApp](https://learn.microsoft.com/graph/api/resources/intune-apps-webapp?view=graph-rest-1.0)
- [win32LobApp](https://learn.microsoft.com/graph/api/resources/intune-apps-win32lobapp?view=graph-rest-1.0)
- [win32LobAppInstallPowerShellScript](https://learn.microsoft.com/graph/api/resources/intune-apps-win32lobappinstallpowershellscript?view=graph-rest-1.0)
- [win32LobAppScript](https://learn.microsoft.com/graph/api/resources/intune-apps-win32lobappscript?view=graph-rest-1.0)
- [win32LobAppUninstallPowerShellScript](https://learn.microsoft.com/graph/api/resources/intune-apps-win32lobappuninstallpowershellscript?view=graph-rest-1.0)
- [windowsAppX](https://learn.microsoft.com/graph/api/resources/intune-apps-windowsappx?view=graph-rest-1.0)
- [intune-apps-windowsarchitecture](https://learn.microsoft.com/graph/api/resources/intune-apps-windowsarchitecture?view=graph-rest-1.0)
- [windowsMicrosoftEdgeApp](https://learn.microsoft.com/graph/api/resources/intune-apps-windowsmicrosoftedgeapp?view=graph-rest-1.0)
- [windowsMobileMSI](https://learn.microsoft.com/graph/api/resources/intune-apps-windowsmobilemsi?view=graph-rest-1.0)
- [windowsUniversalAppX](https://learn.microsoft.com/graph/api/resources/intune-apps-windowsuniversalappx?view=graph-rest-1.0)
- [windowsUniversalAppXContainedApp](https://learn.microsoft.com/graph/api/resources/intune-apps-windowsuniversalappxcontainedapp?view=graph-rest-1.0)
- [windowsWebApp](https://learn.microsoft.com/graph/api/resources/intune-apps-windowswebapp?view=graph-rest-1.0)
- [chromeOSOnboardingSettings](https://learn.microsoft.com/graph/api/resources/intune-chromebooksync-chromeosonboardingsettings?view=graph-rest-1.0)
- [cloudCertificationAuthority](https://learn.microsoft.com/graph/api/resources/intune-cloudpkigraphservice-cloudcertificationauthority?view=graph-rest-1.0)
- [cloudCertificationAuthorityLeafCertificate](https://learn.microsoft.com/graph/api/resources/intune-cloudpkigraphservice-cloudcertificationauthorityleafcertificate?view=graph-rest-1.0)
- [intune-cloudpkigraphservice-cloudcertificationauthoritystatus](https://learn.microsoft.com/graph/api/resources/intune-cloudpkigraphservice-cloudcertificationauthoritystatus?view=graph-rest-1.0)
- [deviceManagementReports](https://learn.microsoft.com/graph/api/resources/intune-cloudpkigraphservice-devicemanagementreports?view=graph-rest-1.0)
- [trustChainCertificate](https://learn.microsoft.com/graph/api/resources/intune-cloudpkigraphservice-trustchaincertificate?view=graph-rest-1.0)
- [advancedThreatProtectionOnboardingDeviceSettingState](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-advancedthreatprotectiononboardingdevicesettingstate?view=graph-rest-1.0)
- [advancedThreatProtectionOnboardingStateSummary](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-advancedthreatprotectiononboardingstatesummary?view=graph-rest-1.0)
- [androidCertificateProfileBase](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidcertificateprofilebase?view=graph-rest-1.0)
- [androidCompliancePolicy](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidcompliancepolicy?view=graph-rest-1.0)
- [androidCustomConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidcustomconfiguration?view=graph-rest-1.0)
- [androidDeviceOwnerCertificateProfileBase](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androiddeviceownercertificateprofilebase?view=graph-rest-1.0)
- [androidDeviceOwnerCompliancePolicy](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androiddeviceownercompliancepolicy?view=graph-rest-1.0)
- [androidDeviceOwnerDerivedCredentialAuthenticationConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androiddeviceownerderivedcredentialauthenticationconfiguration?view=graph-rest-1.0)
- [androidDeviceOwnerEnterpriseWiFiConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androiddeviceownerenterprisewificonfiguration?view=graph-rest-1.0)
- [androidDeviceOwnerGeneralDeviceConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androiddeviceownergeneraldeviceconfiguration?view=graph-rest-1.0)
- [androidDeviceOwnerImportedPFXCertificateProfile](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androiddeviceownerimportedpfxcertificateprofile?view=graph-rest-1.0)
- [androidDeviceOwnerPkcsCertificateProfile](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androiddeviceownerpkcscertificateprofile?view=graph-rest-1.0)
- [androidDeviceOwnerScepCertificateProfile](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androiddeviceownerscepcertificateprofile?view=graph-rest-1.0)
- [androidDeviceOwnerTrustedRootCertificate](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androiddeviceownertrustedrootcertificate?view=graph-rest-1.0)
- [androidDeviceOwnerVpnConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androiddeviceownervpnconfiguration?view=graph-rest-1.0)
- [androidDeviceOwnerWiFiConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androiddeviceownerwificonfiguration?view=graph-rest-1.0)
- [androidEasEmailProfileConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androideasemailprofileconfiguration?view=graph-rest-1.0)
- [androidEnterpriseWiFiConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidenterprisewificonfiguration?view=graph-rest-1.0)
- [androidForWorkCertificateProfileBase](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidforworkcertificateprofilebase?view=graph-rest-1.0)
- [androidForWorkCompliancePolicy](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidforworkcompliancepolicy?view=graph-rest-1.0)
- [androidForWorkCustomConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidforworkcustomconfiguration?view=graph-rest-1.0)
- [androidForWorkEasEmailProfileBase](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidforworkeasemailprofilebase?view=graph-rest-1.0)
- [androidForWorkEnterpriseWiFiConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidforworkenterprisewificonfiguration?view=graph-rest-1.0)
- [androidForWorkGeneralDeviceConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidforworkgeneraldeviceconfiguration?view=graph-rest-1.0)
- [androidForWorkGmailEasConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidforworkgmaileasconfiguration?view=graph-rest-1.0)
- [androidForWorkImportedPFXCertificateProfile](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidforworkimportedpfxcertificateprofile?view=graph-rest-1.0)
- [androidForWorkNineWorkEasConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidforworknineworkeasconfiguration?view=graph-rest-1.0)
- [androidForWorkPkcsCertificateProfile](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidforworkpkcscertificateprofile?view=graph-rest-1.0)
- [androidForWorkScepCertificateProfile](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidforworkscepcertificateprofile?view=graph-rest-1.0)
- [androidForWorkTrustedRootCertificate](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidforworktrustedrootcertificate?view=graph-rest-1.0)
- [androidForWorkVpnConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidforworkvpnconfiguration?view=graph-rest-1.0)
- [androidForWorkWiFiConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidforworkwificonfiguration?view=graph-rest-1.0)
- [androidGeneralDeviceConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidgeneraldeviceconfiguration?view=graph-rest-1.0)
- [androidImportedPFXCertificateProfile](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidimportedpfxcertificateprofile?view=graph-rest-1.0)
- [androidOmaCpConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidomacpconfiguration?view=graph-rest-1.0)
- [androidPkcsCertificateProfile](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidpkcscertificateprofile?view=graph-rest-1.0)
- [androidScepCertificateProfile](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidscepcertificateprofile?view=graph-rest-1.0)
- [androidTrustedRootCertificate](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidtrustedrootcertificate?view=graph-rest-1.0)
- [androidVpnConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidvpnconfiguration?view=graph-rest-1.0)
- [androidWiFiConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidwificonfiguration?view=graph-rest-1.0)
- [androidWorkProfileCertificateProfileBase](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidworkprofilecertificateprofilebase?view=graph-rest-1.0)
- [androidWorkProfileCompliancePolicy](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidworkprofilecompliancepolicy?view=graph-rest-1.0)
- [androidWorkProfileCustomConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidworkprofilecustomconfiguration?view=graph-rest-1.0)
- [androidWorkProfileEasEmailProfileBase](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidworkprofileeasemailprofilebase?view=graph-rest-1.0)
- [androidWorkProfileEnterpriseWiFiConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidworkprofileenterprisewificonfiguration?view=graph-rest-1.0)
- [androidWorkProfileGeneralDeviceConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidworkprofilegeneraldeviceconfiguration?view=graph-rest-1.0)
- [androidWorkProfileGmailEasConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidworkprofilegmaileasconfiguration?view=graph-rest-1.0)
- [androidWorkProfileNineWorkEasConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidworkprofilenineworkeasconfiguration?view=graph-rest-1.0)
- [androidWorkProfilePkcsCertificateProfile](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidworkprofilepkcscertificateprofile?view=graph-rest-1.0)
- [androidWorkProfileScepCertificateProfile](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidworkprofilescepcertificateprofile?view=graph-rest-1.0)
- [androidWorkProfileTrustedRootCertificate](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidworkprofiletrustedrootcertificate?view=graph-rest-1.0)
- [androidWorkProfileVpnConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidworkprofilevpnconfiguration?view=graph-rest-1.0)
- [androidWorkProfileWiFiConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-androidworkprofilewificonfiguration?view=graph-rest-1.0)
- [aospDeviceOwnerCertificateProfileBase](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-aospdeviceownercertificateprofilebase?view=graph-rest-1.0)
- [aospDeviceOwnerCompliancePolicy](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-aospdeviceownercompliancepolicy?view=graph-rest-1.0)
- [aospDeviceOwnerDeviceConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-aospdeviceownerdeviceconfiguration?view=graph-rest-1.0)
- [aospDeviceOwnerEnterpriseWiFiConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-aospdeviceownerenterprisewificonfiguration?view=graph-rest-1.0)
- [aospDeviceOwnerPkcsCertificateProfile](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-aospdeviceownerpkcscertificateprofile?view=graph-rest-1.0)
- [aospDeviceOwnerScepCertificateProfile](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-aospdeviceownerscepcertificateprofile?view=graph-rest-1.0)
- [aospDeviceOwnerTrustedRootCertificate](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-aospdeviceownertrustedrootcertificate?view=graph-rest-1.0)
- [aospDeviceOwnerWiFiConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-aospdeviceownerwificonfiguration?view=graph-rest-1.0)
- [appleDeviceFeaturesConfigurationBase](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-appledevicefeaturesconfigurationbase?view=graph-rest-1.0)
- [appleExpeditedCheckinConfigurationBase](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-appleexpeditedcheckinconfigurationbase?view=graph-rest-1.0)
- [appleVpnConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-applevpnconfiguration?view=graph-rest-1.0)
- [cartToClassAssociation](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-carttoclassassociation?view=graph-rest-1.0)
- [defaultDeviceCompliancePolicy](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-defaultdevicecompliancepolicy?view=graph-rest-1.0)
- [deviceComplianceActionItem](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-devicecomplianceactionitem?view=graph-rest-1.0)
- [deviceComplianceDeviceOverview](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-devicecompliancedeviceoverview?view=graph-rest-1.0)
- [deviceComplianceDeviceStatus](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-devicecompliancedevicestatus?view=graph-rest-1.0)
- [deviceCompliancePolicy](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-devicecompliancepolicy?view=graph-rest-1.0)
- [deviceCompliancePolicyAssignment](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-devicecompliancepolicyassignment?view=graph-rest-1.0)
- [deviceCompliancePolicyDeviceStateSummary](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-devicecompliancepolicydevicestatesummary?view=graph-rest-1.0)
- [deviceCompliancePolicySettingStateSummary](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-devicecompliancepolicysettingstatesummary?view=graph-rest-1.0)
- [deviceComplianceScheduledActionForRule](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-devicecompliancescheduledactionforrule?view=graph-rest-1.0)
- [deviceComplianceSettingState](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-devicecompliancesettingstate?view=graph-rest-1.0)
- [deviceComplianceUserOverview](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-devicecomplianceuseroverview?view=graph-rest-1.0)
- [deviceComplianceUserStatus](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-devicecomplianceuserstatus?view=graph-rest-1.0)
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
- [easEmailProfileConfigurationBase](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-easemailprofileconfigurationbase?view=graph-rest-1.0)
- [editionUpgradeConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-editionupgradeconfiguration?view=graph-rest-1.0)
- [endpointPrivilegeManagementProvisioningStatus](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-endpointprivilegemanagementprovisioningstatus?view=graph-rest-1.0)
- [hardwareConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-hardwareconfiguration?view=graph-rest-1.0)
- [hardwareConfigurationAssignment](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-hardwareconfigurationassignment?view=graph-rest-1.0)
- [hardwareConfigurationDeviceState](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-hardwareconfigurationdevicestate?view=graph-rest-1.0)
- [hardwareConfigurationRunSummary](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-hardwareconfigurationrunsummary?view=graph-rest-1.0)
- [hardwareConfigurationUserState](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-hardwareconfigurationuserstate?view=graph-rest-1.0)
- [hardwarePasswordInfo](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-hardwarepasswordinfo?view=graph-rest-1.0)
- [iosCertificateProfile](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-ioscertificateprofile?view=graph-rest-1.0)
- [iosCertificateProfileBase](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-ioscertificateprofilebase?view=graph-rest-1.0)
- [iosCompliancePolicy](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-ioscompliancepolicy?view=graph-rest-1.0)
- [iosCustomConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-ioscustomconfiguration?view=graph-rest-1.0)
- [iosDerivedCredentialAuthenticationConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-iosderivedcredentialauthenticationconfiguration?view=graph-rest-1.0)
- [iosDeviceFeaturesConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-iosdevicefeaturesconfiguration?view=graph-rest-1.0)
- [iosEasEmailProfileConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-ioseasemailprofileconfiguration?view=graph-rest-1.0)
- [iosEducationDeviceConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-ioseducationdeviceconfiguration?view=graph-rest-1.0)
- [iosEduDeviceConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-iosedudeviceconfiguration?view=graph-rest-1.0)
- [iosEnterpriseWiFiConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-iosenterprisewificonfiguration?view=graph-rest-1.0)
- [iosExpeditedCheckinConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-iosexpeditedcheckinconfiguration?view=graph-rest-1.0)
- [iosGeneralDeviceConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-iosgeneraldeviceconfiguration?view=graph-rest-1.0)
- [iosikEv2VpnConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-iosikev2vpnconfiguration?view=graph-rest-1.0)
- [iosImportedPFXCertificateProfile](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-iosimportedpfxcertificateprofile?view=graph-rest-1.0)
- [iosPkcsCertificateProfile](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-iospkcscertificateprofile?view=graph-rest-1.0)
- [iosScepCertificateProfile](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-iosscepcertificateprofile?view=graph-rest-1.0)
- [iosTrustedRootCertificate](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-iostrustedrootcertificate?view=graph-rest-1.0)
- [iosUpdateConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-iosupdateconfiguration?view=graph-rest-1.0)
- [iosUpdateDeviceStatus](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-iosupdatedevicestatus?view=graph-rest-1.0)
- [iosVpnConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-iosvpnconfiguration?view=graph-rest-1.0)
- [iosWiFiConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-ioswificonfiguration?view=graph-rest-1.0)
- [iosWiredNetworkConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-ioswirednetworkconfiguration?view=graph-rest-1.0)
- [macOSCertificateProfileBase](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-macoscertificateprofilebase?view=graph-rest-1.0)
- [macOSCompliancePolicy](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-macoscompliancepolicy?view=graph-rest-1.0)
- [macOSCustomAppConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-macoscustomappconfiguration?view=graph-rest-1.0)
- [macOSCustomConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-macoscustomconfiguration?view=graph-rest-1.0)
- [macOSDeviceFeaturesConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-macosdevicefeaturesconfiguration?view=graph-rest-1.0)
- [macOSEndpointProtectionConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-macosendpointprotectionconfiguration?view=graph-rest-1.0)
- [macOSEnterpriseWiFiConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-macosenterprisewificonfiguration?view=graph-rest-1.0)
- [macOSExtensionsConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-macosextensionsconfiguration?view=graph-rest-1.0)
- [macOSGeneralDeviceConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-macosgeneraldeviceconfiguration?view=graph-rest-1.0)
- [macOSImportedPFXCertificateProfile](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-macosimportedpfxcertificateprofile?view=graph-rest-1.0)
- [macOSPkcsCertificateProfile](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-macospkcscertificateprofile?view=graph-rest-1.0)
- [macOSScepCertificateProfile](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-macosscepcertificateprofile?view=graph-rest-1.0)
- [macOSSoftwareUpdateAccountSummary](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-macossoftwareupdateaccountsummary?view=graph-rest-1.0)
- [macOSSoftwareUpdateCategorySummary](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-macossoftwareupdatecategorysummary?view=graph-rest-1.0)
- [macOSSoftwareUpdateConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-macossoftwareupdateconfiguration?view=graph-rest-1.0)
- [macOSSoftwareUpdateStateSummary](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-macossoftwareupdatestatesummary?view=graph-rest-1.0)
- [macOSTrustedRootCertificate](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-macostrustedrootcertificate?view=graph-rest-1.0)
- [macOSVpnConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-macosvpnconfiguration?view=graph-rest-1.0)
- [macOSWiFiConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-macoswificonfiguration?view=graph-rest-1.0)
- [macOSWiredNetworkConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-macoswirednetworkconfiguration?view=graph-rest-1.0)
- [managedAllDeviceCertificateState](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-managedalldevicecertificatestate?view=graph-rest-1.0)
- [managedDeviceCertificateState](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-manageddevicecertificatestate?view=graph-rest-1.0)
- [managedDeviceEncryptionState](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-manageddeviceencryptionstate?view=graph-rest-1.0)
- [managementFeatureProjectDetail](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-managementfeatureprojectdetail?view=graph-rest-1.0)
- [ndesConnector](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-ndesconnector?view=graph-rest-1.0)
- [report](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-report?view=graph-rest-1.0)
- [reportRoot](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-reportroot?view=graph-rest-1.0)
- [restrictedAppsViolation](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-restrictedappsviolation?view=graph-rest-1.0)
- [settingStateDeviceSummary](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-settingstatedevicesummary?view=graph-rest-1.0)
- [sharedPCConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-sharedpcconfiguration?view=graph-rest-1.0)
- [softwareUpdateStatusSummary](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-softwareupdatestatussummary?view=graph-rest-1.0)
- [unsupportedDeviceConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-unsupporteddeviceconfiguration?view=graph-rest-1.0)
- [vpnConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-vpnconfiguration?view=graph-rest-1.0)
- [windows10CertificateProfileBase](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windows10certificateprofilebase?view=graph-rest-1.0)
- [windows10CompliancePolicy](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windows10compliancepolicy?view=graph-rest-1.0)
- [windows10CustomConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windows10customconfiguration?view=graph-rest-1.0)
- [windows10DeviceFirmwareConfigurationInterface](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windows10devicefirmwareconfigurationinterface?view=graph-rest-1.0)
- [windows10EasEmailProfileConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windows10easemailprofileconfiguration?view=graph-rest-1.0)
- [windows10EndpointProtectionConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windows10endpointprotectionconfiguration?view=graph-rest-1.0)
- [windows10EnterpriseModernAppManagementConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windows10enterprisemodernappmanagementconfiguration?view=graph-rest-1.0)
- [windows10GeneralConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windows10generalconfiguration?view=graph-rest-1.0)
- [windows10ImportedPFXCertificateProfile](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windows10importedpfxcertificateprofile?view=graph-rest-1.0)
- [windows10MobileCompliancePolicy](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windows10mobilecompliancepolicy?view=graph-rest-1.0)
- [windows10NetworkBoundaryConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windows10networkboundaryconfiguration?view=graph-rest-1.0)
- [windows10PFXImportCertificateProfile](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windows10pfximportcertificateprofile?view=graph-rest-1.0)
- [windows10PkcsCertificateProfile](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windows10pkcscertificateprofile?view=graph-rest-1.0)
- [windows10SecureAssessmentConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windows10secureassessmentconfiguration?view=graph-rest-1.0)
- [windows10TeamGeneralConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windows10teamgeneralconfiguration?view=graph-rest-1.0)
- [windows10VpnConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windows10vpnconfiguration?view=graph-rest-1.0)
- [windows81CertificateProfileBase](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windows81certificateprofilebase?view=graph-rest-1.0)
- [windows81CompliancePolicy](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windows81compliancepolicy?view=graph-rest-1.0)
- [windows81GeneralConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windows81generalconfiguration?view=graph-rest-1.0)
- [windows81SCEPCertificateProfile](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windows81scepcertificateprofile?view=graph-rest-1.0)
- [windows81TrustedRootCertificate](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windows81trustedrootcertificate?view=graph-rest-1.0)
- [windows81VpnConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windows81vpnconfiguration?view=graph-rest-1.0)
- [windows81WifiImportConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windows81wifiimportconfiguration?view=graph-rest-1.0)
- [windowsCertificateProfileBase](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windowscertificateprofilebase?view=graph-rest-1.0)
- [windowsDefenderAdvancedThreatProtectionConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windowsdefenderadvancedthreatprotectionconfiguration?view=graph-rest-1.0)
- [windowsDeliveryOptimizationConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windowsdeliveryoptimizationconfiguration?view=graph-rest-1.0)
- [windowsHealthMonitoringConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windowshealthmonitoringconfiguration?view=graph-rest-1.0)
- [windowsIdentityProtectionConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windowsidentityprotectionconfiguration?view=graph-rest-1.0)
- [windowsKioskConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windowskioskconfiguration?view=graph-rest-1.0)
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
- [windowsUpdateForBusinessConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windowsupdateforbusinessconfiguration?view=graph-rest-1.0)
- [windowsVpnConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windowsvpnconfiguration?view=graph-rest-1.0)
- [windowsWifiConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windowswificonfiguration?view=graph-rest-1.0)
- [windowsWifiEnterpriseEAPConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windowswifienterpriseeapconfiguration?view=graph-rest-1.0)
- [windowsWiredNetworkConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windowswirednetworkconfiguration?view=graph-rest-1.0)
- [windowsZtdnsConfiguration](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-windowsztdnsconfiguration?view=graph-rest-1.0)
- [deviceManagementComplianceActionItem](https://learn.microsoft.com/graph/api/resources/intune-deviceconfigv2-devicemanagementcomplianceactionitem?view=graph-rest-1.0)
- [deviceManagementCompliancePolicy](https://learn.microsoft.com/graph/api/resources/intune-deviceconfigv2-devicemanagementcompliancepolicy?view=graph-rest-1.0)
- [deviceManagementComplianceScheduledActionForRule](https://learn.microsoft.com/graph/api/resources/intune-deviceconfigv2-devicemanagementcompliancescheduledactionforrule?view=graph-rest-1.0)
- [deviceManagementConfigurationCategory](https://learn.microsoft.com/graph/api/resources/intune-deviceconfigv2-devicemanagementconfigurationcategory?view=graph-rest-1.0)
- [deviceManagementConfigurationChoiceSettingCollectionDefinition](https://learn.microsoft.com/graph/api/resources/intune-deviceconfigv2-devicemanagementconfigurationchoicesettingcollectiondefinition?view=graph-rest-1.0)
- [deviceManagementConfigurationChoiceSettingDefinition](https://learn.microsoft.com/graph/api/resources/intune-deviceconfigv2-devicemanagementconfigurationchoicesettingdefinition?view=graph-rest-1.0)
- [deviceManagementConfigurationPolicy](https://learn.microsoft.com/graph/api/resources/intune-deviceconfigv2-devicemanagementconfigurationpolicy?view=graph-rest-1.0)
- [deviceManagementConfigurationPolicyTemplate](https://learn.microsoft.com/graph/api/resources/intune-deviceconfigv2-devicemanagementconfigurationpolicytemplate?view=graph-rest-1.0)
- [deviceManagementConfigurationRedirectSettingDefinition](https://learn.microsoft.com/graph/api/resources/intune-deviceconfigv2-devicemanagementconfigurationredirectsettingdefinition?view=graph-rest-1.0)
- [deviceManagementConfigurationSetting](https://learn.microsoft.com/graph/api/resources/intune-deviceconfigv2-devicemanagementconfigurationsetting?view=graph-rest-1.0)
- [deviceManagementConfigurationSettingDefinition](https://learn.microsoft.com/graph/api/resources/intune-deviceconfigv2-devicemanagementconfigurationsettingdefinition?view=graph-rest-1.0)
- [deviceManagementConfigurationSettingGroupCollectionDefinition](https://learn.microsoft.com/graph/api/resources/intune-deviceconfigv2-devicemanagementconfigurationsettinggroupcollectiondefinition?view=graph-rest-1.0)
- [deviceManagementConfigurationSettingGroupDefinition](https://learn.microsoft.com/graph/api/resources/intune-deviceconfigv2-devicemanagementconfigurationsettinggroupdefinition?view=graph-rest-1.0)
- [deviceManagementConfigurationSettingTemplate](https://learn.microsoft.com/graph/api/resources/intune-deviceconfigv2-devicemanagementconfigurationsettingtemplate?view=graph-rest-1.0)
- [deviceManagementConfigurationSimpleSettingCollectionDefinition](https://learn.microsoft.com/graph/api/resources/intune-deviceconfigv2-devicemanagementconfigurationsimplesettingcollectiondefinition?view=graph-rest-1.0)
- [deviceManagementConfigurationSimpleSettingDefinition](https://learn.microsoft.com/graph/api/resources/intune-deviceconfigv2-devicemanagementconfigurationsimplesettingdefinition?view=graph-rest-1.0)
- [deviceManagementReusablePolicySetting](https://learn.microsoft.com/graph/api/resources/intune-deviceconfigv2-devicemanagementreusablepolicysetting?view=graph-rest-1.0)
- [deviceManagementTemplateInsightsDefinition](https://learn.microsoft.com/graph/api/resources/intune-deviceconfigv2-devicemanagementtemplateinsightsdefinition?view=graph-rest-1.0)
- [deviceManagementAbstractComplexSettingDefinition](https://learn.microsoft.com/graph/api/resources/intune-deviceintent-devicemanagementabstractcomplexsettingdefinition?view=graph-rest-1.0)
- [deviceManagementAbstractComplexSettingInstance](https://learn.microsoft.com/graph/api/resources/intune-deviceintent-devicemanagementabstractcomplexsettinginstance?view=graph-rest-1.0)
- [deviceManagementBooleanSettingInstance](https://learn.microsoft.com/graph/api/resources/intune-deviceintent-devicemanagementbooleansettinginstance?view=graph-rest-1.0)
- [deviceManagementCollectionSettingDefinition](https://learn.microsoft.com/graph/api/resources/intune-deviceintent-devicemanagementcollectionsettingdefinition?view=graph-rest-1.0)
- [deviceManagementCollectionSettingInstance](https://learn.microsoft.com/graph/api/resources/intune-deviceintent-devicemanagementcollectionsettinginstance?view=graph-rest-1.0)
- [deviceManagementComplexSettingDefinition](https://learn.microsoft.com/graph/api/resources/intune-deviceintent-devicemanagementcomplexsettingdefinition?view=graph-rest-1.0)
- [deviceManagementComplexSettingInstance](https://learn.microsoft.com/graph/api/resources/intune-deviceintent-devicemanagementcomplexsettinginstance?view=graph-rest-1.0)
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
- [deviceManagementSettingInstance](https://learn.microsoft.com/graph/api/resources/intune-deviceintent-devicemanagementsettinginstance?view=graph-rest-1.0)
- [deviceManagementStringSettingInstance](https://learn.microsoft.com/graph/api/resources/intune-deviceintent-devicemanagementstringsettinginstance?view=graph-rest-1.0)
- [deviceManagementTemplate](https://learn.microsoft.com/graph/api/resources/intune-deviceintent-devicemanagementtemplate?view=graph-rest-1.0)
- [deviceManagementTemplateSettingCategory](https://learn.microsoft.com/graph/api/resources/intune-deviceintent-devicemanagementtemplatesettingcategory?view=graph-rest-1.0)
- [securityBaselineCategoryStateSummary](https://learn.microsoft.com/graph/api/resources/intune-deviceintent-securitybaselinecategorystatesummary?view=graph-rest-1.0)
- [securityBaselineDeviceState](https://learn.microsoft.com/graph/api/resources/intune-deviceintent-securitybaselinedevicestate?view=graph-rest-1.0)
- [securityBaselineStateSummary](https://learn.microsoft.com/graph/api/resources/intune-deviceintent-securitybaselinestatesummary?view=graph-rest-1.0)
- [securityBaselineTemplate](https://learn.microsoft.com/graph/api/resources/intune-deviceintent-securitybaselinetemplate?view=graph-rest-1.0)
- [appLogCollectionDownloadDetails](https://learn.microsoft.com/graph/api/resources/intune-devices-applogcollectiondownloaddetails?view=graph-rest-1.0)
- [appLogCollectionRequest](https://learn.microsoft.com/graph/api/resources/intune-devices-applogcollectionrequest?view=graph-rest-1.0)
- [cloudPCConnectivityIssue](https://learn.microsoft.com/graph/api/resources/intune-devices-cloudpcconnectivityissue?view=graph-rest-1.0)
- [comanagementEligibleDevice](https://learn.microsoft.com/graph/api/resources/intune-devices-comanagementeligibledevice?view=graph-rest-1.0)
- [dataSharingConsent](https://learn.microsoft.com/graph/api/resources/intune-devices-datasharingconsent?view=graph-rest-1.0)
- [deviceComplianceScriptDeviceState](https://learn.microsoft.com/graph/api/resources/intune-devices-devicecompliancescriptdevicestate?view=graph-rest-1.0)
- [deviceComplianceScriptRunSummary](https://learn.microsoft.com/graph/api/resources/intune-devices-devicecompliancescriptrunsummary?view=graph-rest-1.0)
- [deviceHealthScriptAssignment](https://learn.microsoft.com/graph/api/resources/intune-devices-devicehealthscriptassignment?view=graph-rest-1.0)
- [deviceHealthScriptDeviceState](https://learn.microsoft.com/graph/api/resources/intune-devices-devicehealthscriptdevicestate?view=graph-rest-1.0)
- [deviceHealthScriptPolicyState](https://learn.microsoft.com/graph/api/resources/intune-devices-devicehealthscriptpolicystate?view=graph-rest-1.0)
- [deviceHealthScriptRunSchedule](https://learn.microsoft.com/graph/api/resources/intune-devices-devicehealthscriptrunschedule?view=graph-rest-1.0)
- [deviceHealthScriptRunSummary](https://learn.microsoft.com/graph/api/resources/intune-devices-devicehealthscriptrunsummary?view=graph-rest-1.0)
- [deviceLogCollectionResponse](https://learn.microsoft.com/graph/api/resources/intune-devices-devicelogcollectionresponse?view=graph-rest-1.0)
- [deviceManagementScriptAssignment](https://learn.microsoft.com/graph/api/resources/intune-devices-devicemanagementscriptassignment?view=graph-rest-1.0)
- [deviceManagementScriptDeviceState](https://learn.microsoft.com/graph/api/resources/intune-devices-devicemanagementscriptdevicestate?view=graph-rest-1.0)
- [deviceManagementScriptGroupAssignment](https://learn.microsoft.com/graph/api/resources/intune-devices-devicemanagementscriptgroupassignment?view=graph-rest-1.0)
- [deviceManagementScriptUserState](https://learn.microsoft.com/graph/api/resources/intune-devices-devicemanagementscriptuserstate?view=graph-rest-1.0)
- [malwareStateForWindowsDevice](https://learn.microsoft.com/graph/api/resources/intune-devices-malwarestateforwindowsdevice?view=graph-rest-1.0)
- [managedDevice](https://learn.microsoft.com/graph/api/resources/intune-devices-manageddevice?view=graph-rest-1.0)
- [powerliftIncidentDetail](https://learn.microsoft.com/graph/api/resources/intune-devices-powerliftincidentdetail?view=graph-rest-1.0)
- [powerliftIncidentMetadata](https://learn.microsoft.com/graph/api/resources/intune-devices-powerliftincidentmetadata?view=graph-rest-1.0)
- [privilegeManagementElevation](https://learn.microsoft.com/graph/api/resources/intune-devices-privilegemanagementelevation?view=graph-rest-1.0)
- [intune-devices-remediationstate](https://learn.microsoft.com/graph/api/resources/intune-devices-remediationstate?view=graph-rest-1.0)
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
- [userExperienceAnalyticsScoreHistory](https://learn.microsoft.com/graph/api/resources/intune-devices-userexperienceanalyticsscorehistory?view=graph-rest-1.0)
- [intune-devices-userexperienceanalyticssummarizedby](https://learn.microsoft.com/graph/api/resources/intune-devices-userexperienceanalyticssummarizedby?view=graph-rest-1.0)
- [userExperienceAnalyticsWorkFromAnywhereDevice](https://learn.microsoft.com/graph/api/resources/intune-devices-userexperienceanalyticsworkfromanywheredevice?view=graph-rest-1.0)
- [userExperienceAnalyticsWorkFromAnywhereMetric](https://learn.microsoft.com/graph/api/resources/intune-devices-userexperienceanalyticsworkfromanywheremetric?view=graph-rest-1.0)
- [userExperienceAnalyticsWorkFromAnywhereModelPerformance](https://learn.microsoft.com/graph/api/resources/intune-devices-userexperienceanalyticsworkfromanywheremodelperformance?view=graph-rest-1.0)
- [windowsDeviceMalwareState](https://learn.microsoft.com/graph/api/resources/intune-devices-windowsdevicemalwarestate?view=graph-rest-1.0)
- [windowsManagementAppHealthState](https://learn.microsoft.com/graph/api/resources/intune-devices-windowsmanagementapphealthstate?view=graph-rest-1.0)
- [windowsProtectionState](https://learn.microsoft.com/graph/api/resources/intune-devices-windowsprotectionstate?view=graph-rest-1.0)
- [appleEnrollmentProfileAssignment](https://learn.microsoft.com/graph/api/resources/intune-enrollment-appleenrollmentprofileassignment?view=graph-rest-1.0)
- [deletedWindowsAutopilotDeviceState](https://learn.microsoft.com/graph/api/resources/intune-enrollment-deletedwindowsautopilotdevicestate?view=graph-rest-1.0)
- [depIOSEnrollmentProfile](https://learn.microsoft.com/graph/api/resources/intune-enrollment-depiosenrollmentprofile?view=graph-rest-1.0)
- [depMacOSEnrollmentProfile](https://learn.microsoft.com/graph/api/resources/intune-enrollment-depmacosenrollmentprofile?view=graph-rest-1.0)
- [depTvOSEnrollmentProfile](https://learn.microsoft.com/graph/api/resources/intune-enrollment-deptvosenrollmentprofile?view=graph-rest-1.0)
- [depVisionOSEnrollmentProfile](https://learn.microsoft.com/graph/api/resources/intune-enrollment-depvisionosenrollmentprofile?view=graph-rest-1.0)
- [suggestedEnrollmentLimit](https://learn.microsoft.com/graph/api/resources/intune-enrollment-suggestedenrollmentlimit?view=graph-rest-1.0)
- [windowsAutopilotDeploymentProfileAssignment](https://learn.microsoft.com/graph/api/resources/intune-enrollment-windowsautopilotdeploymentprofileassignment?view=graph-rest-1.0)
- [privilegeManagementElevationRequest](https://learn.microsoft.com/graph/api/resources/intune-epmgraphapiservice-privilegemanagementelevationrequest?view=graph-rest-1.0)
- [embeddedSIMActivationCodePool](https://learn.microsoft.com/graph/api/resources/intune-esim-embeddedsimactivationcodepool?view=graph-rest-1.0)
- [embeddedSIMActivationCodePoolAssignment](https://learn.microsoft.com/graph/api/resources/intune-esim-embeddedsimactivationcodepoolassignment?view=graph-rest-1.0)
- [embeddedSIMDeviceState](https://learn.microsoft.com/graph/api/resources/intune-esim-embeddedsimdevicestate?view=graph-rest-1.0)
- [deviceAndAppManagementAssignment](https://learn.microsoft.com/graph/api/resources/intune-gntgraphservice-deviceandappmanagementassignment?view=graph-rest-1.0)
- [deviceAndAppManagementDeployment](https://learn.microsoft.com/graph/api/resources/intune-gntgraphservice-deviceandappmanagementdeployment?view=graph-rest-1.0)
- [intune-gntgraphservice-deviceandappmanagementdeploymentaction](https://learn.microsoft.com/graph/api/resources/intune-gntgraphservice-deviceandappmanagementdeploymentaction?view=graph-rest-1.0)
- [deviceAndAppManagementDeploymentPlan](https://learn.microsoft.com/graph/api/resources/intune-gntgraphservice-deviceandappmanagementdeploymentplan?view=graph-rest-1.0)
- [deviceAndAppManagementDeploymentRing](https://learn.microsoft.com/graph/api/resources/intune-gntgraphservice-deviceandappmanagementdeploymentring?view=graph-rest-1.0)
- [deviceAndAppManagementRingAssignmentConfiguration](https://learn.microsoft.com/graph/api/resources/intune-gntgraphservice-deviceandappmanagementringassignmentconfiguration?view=graph-rest-1.0)
- [deviceManagementPayloadConflictSetting](https://learn.microsoft.com/graph/api/resources/intune-gntgraphservice-devicemanagementpayloadconflictsetting?view=graph-rest-1.0)
- [groupPolicyMigrationReport](https://learn.microsoft.com/graph/api/resources/intune-gpanalyticsservice-grouppolicymigrationreport?view=graph-rest-1.0)
- [groupPolicyObjectFile](https://learn.microsoft.com/graph/api/resources/intune-gpanalyticsservice-grouppolicyobjectfile?view=graph-rest-1.0)
- [groupPolicySettingMapping](https://learn.microsoft.com/graph/api/resources/intune-gpanalyticsservice-grouppolicysettingmapping?view=graph-rest-1.0)
- [unsupportedGroupPolicyExtension](https://learn.microsoft.com/graph/api/resources/intune-gpanalyticsservice-unsupportedgrouppolicyextension?view=graph-rest-1.0)
- [deviceManagementReports](https://learn.microsoft.com/graph/api/resources/intune-grouppolicy-devicemanagementreports?view=graph-rest-1.0)
- [groupPolicyCategory](https://learn.microsoft.com/graph/api/resources/intune-grouppolicy-grouppolicycategory?view=graph-rest-1.0)
- [groupPolicyConfiguration](https://learn.microsoft.com/graph/api/resources/intune-grouppolicy-grouppolicyconfiguration?view=graph-rest-1.0)
- [groupPolicyConfigurationAssignment](https://learn.microsoft.com/graph/api/resources/intune-grouppolicy-grouppolicyconfigurationassignment?view=graph-rest-1.0)
- [groupPolicyDefinition](https://learn.microsoft.com/graph/api/resources/intune-grouppolicy-grouppolicydefinition?view=graph-rest-1.0)
- [groupPolicyDefinitionFile](https://learn.microsoft.com/graph/api/resources/intune-grouppolicy-grouppolicydefinitionfile?view=graph-rest-1.0)
- [groupPolicyDefinitionValue](https://learn.microsoft.com/graph/api/resources/intune-grouppolicy-grouppolicydefinitionvalue?view=graph-rest-1.0)
- [groupPolicyOperation](https://learn.microsoft.com/graph/api/resources/intune-grouppolicy-grouppolicyoperation?view=graph-rest-1.0)
- [groupPolicyPresentation](https://learn.microsoft.com/graph/api/resources/intune-grouppolicy-grouppolicypresentation?view=graph-rest-1.0)
- [groupPolicyPresentationCheckBox](https://learn.microsoft.com/graph/api/resources/intune-grouppolicy-grouppolicypresentationcheckbox?view=graph-rest-1.0)
- [groupPolicyPresentationComboBox](https://learn.microsoft.com/graph/api/resources/intune-grouppolicy-grouppolicypresentationcombobox?view=graph-rest-1.0)
- [groupPolicyPresentationDecimalTextBox](https://learn.microsoft.com/graph/api/resources/intune-grouppolicy-grouppolicypresentationdecimaltextbox?view=graph-rest-1.0)
- [groupPolicyPresentationDropdownList](https://learn.microsoft.com/graph/api/resources/intune-grouppolicy-grouppolicypresentationdropdownlist?view=graph-rest-1.0)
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
- [groupPolicyUploadedCategory](https://learn.microsoft.com/graph/api/resources/intune-grouppolicy-grouppolicyuploadedcategory?view=graph-rest-1.0)
- [groupPolicyUploadedDefinition](https://learn.microsoft.com/graph/api/resources/intune-grouppolicy-grouppolicyuploadeddefinition?view=graph-rest-1.0)
- [groupPolicyUploadedDefinitionFile](https://learn.microsoft.com/graph/api/resources/intune-grouppolicy-grouppolicyuploadeddefinitionfile?view=graph-rest-1.0)
- [groupPolicyUploadedPresentation](https://learn.microsoft.com/graph/api/resources/intune-grouppolicy-grouppolicyuploadedpresentation?view=graph-rest-1.0)
- [defaultManagedAppProtection](https://learn.microsoft.com/graph/api/resources/intune-mam-defaultmanagedappprotection?view=graph-rest-1.0)
- [deviceManagementConfigurationChoiceSettingCollectionDefinition](https://learn.microsoft.com/graph/api/resources/intune-mam-devicemanagementconfigurationchoicesettingcollectiondefinition?view=graph-rest-1.0)
- [deviceManagementConfigurationSetting](https://learn.microsoft.com/graph/api/resources/intune-mam-devicemanagementconfigurationsetting?view=graph-rest-1.0)
- [deviceManagementConfigurationSettingGroupCollectionDefinition](https://learn.microsoft.com/graph/api/resources/intune-mam-devicemanagementconfigurationsettinggroupcollectiondefinition?view=graph-rest-1.0)
- [deviceManagementConfigurationSimpleSettingCollectionDefinition](https://learn.microsoft.com/graph/api/resources/intune-mam-devicemanagementconfigurationsimplesettingcollectiondefinition?view=graph-rest-1.0)
- [deviceManagementReports](https://learn.microsoft.com/graph/api/resources/intune-mam-devicemanagementreports?view=graph-rest-1.0)
- [managedAppDiagnosticStatus](https://learn.microsoft.com/graph/api/resources/intune-mam-managedappdiagnosticstatus?view=graph-rest-1.0)
- [managedAppOperation](https://learn.microsoft.com/graph/api/resources/intune-mam-managedappoperation?view=graph-rest-1.0)
- [managedAppPolicy](https://learn.microsoft.com/graph/api/resources/intune-mam-managedapppolicy?view=graph-rest-1.0)
- [managedAppPolicyDeploymentSummary](https://learn.microsoft.com/graph/api/resources/intune-mam-managedapppolicydeploymentsummary?view=graph-rest-1.0)
- [managedMobileApp](https://learn.microsoft.com/graph/api/resources/intune-mam-managedmobileapp?view=graph-rest-1.0)
- [targetedManagedAppPolicyAssignment](https://learn.microsoft.com/graph/api/resources/intune-mam-targetedmanagedapppolicyassignment?view=graph-rest-1.0)
- [windowsInformationProtectionAppLockerFile](https://learn.microsoft.com/graph/api/resources/intune-mam-windowsinformationprotectionapplockerfile?view=graph-rest-1.0)
- [windowsInformationProtectionDeviceRegistration](https://learn.microsoft.com/graph/api/resources/intune-mam-windowsinformationprotectiondeviceregistration?view=graph-rest-1.0)
- [windowsInformationProtectionWipeAction](https://learn.microsoft.com/graph/api/resources/intune-mam-windowsinformationprotectionwipeaction?view=graph-rest-1.0)
- [windowsManagedAppProtection](https://learn.microsoft.com/graph/api/resources/intune-mam-windowsmanagedappprotection?view=graph-rest-1.0)
- [metricTimeSeriesDataPoint](https://learn.microsoft.com/graph/api/resources/intune-mstunnel-metrictimeseriesdatapoint?view=graph-rest-1.0)
- [microsoftTunnelConfiguration](https://learn.microsoft.com/graph/api/resources/intune-mstunnel-microsofttunnelconfiguration?view=graph-rest-1.0)
- [microsoftTunnelHealthThreshold](https://learn.microsoft.com/graph/api/resources/intune-mstunnel-microsofttunnelhealththreshold?view=graph-rest-1.0)
- [microsoftTunnelServer](https://learn.microsoft.com/graph/api/resources/intune-mstunnel-microsofttunnelserver?view=graph-rest-1.0)
- [microsoftTunnelServerLogCollectionResponse](https://learn.microsoft.com/graph/api/resources/intune-mstunnel-microsofttunnelserverlogcollectionresponse?view=graph-rest-1.0)
- [microsoftTunnelSite](https://learn.microsoft.com/graph/api/resources/intune-mstunnel-microsofttunnelsite?view=graph-rest-1.0)
- [localizedNotificationMessage](https://learn.microsoft.com/graph/api/resources/intune-notification-localizednotificationmessage?view=graph-rest-1.0)
- [notificationMessageTemplate](https://learn.microsoft.com/graph/api/resources/intune-notification-notificationmessagetemplate?view=graph-rest-1.0)
- [deviceManagementDomainJoinConnector](https://learn.microsoft.com/graph/api/resources/intune-odj-devicemanagementdomainjoinconnector?view=graph-rest-1.0)
- [deviceAndAppManagementData](https://learn.microsoft.com/graph/api/resources/intune-onboarding-deviceandappmanagementdata?view=graph-rest-1.0)
- [deviceAppManagement](https://learn.microsoft.com/graph/api/resources/intune-onboarding-deviceappmanagement?view=graph-rest-1.0)
- [enrollmentConfigurationAssignment](https://learn.microsoft.com/graph/api/resources/intune-onboarding-enrollmentconfigurationassignment?view=graph-rest-1.0)
- [organization](https://learn.microsoft.com/graph/api/resources/intune-onboarding-organization?view=graph-rest-1.0)
- [sideLoadingKey](https://learn.microsoft.com/graph/api/resources/intune-onboarding-sideloadingkey?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/intune-onboarding-user?view=graph-rest-1.0)
- [assignmentFilterEvaluateRequest](https://learn.microsoft.com/graph/api/resources/intune-policyset-assignmentfilterevaluaterequest?view=graph-rest-1.0)
- [assignmentFilterStatusDetails](https://learn.microsoft.com/graph/api/resources/intune-policyset-assignmentfilterstatusdetails?view=graph-rest-1.0)
- [assignmentFilterSupportedProperty](https://learn.microsoft.com/graph/api/resources/intune-policyset-assignmentfiltersupportedproperty?view=graph-rest-1.0)
- [deviceAndAppManagementAssignmentFilter](https://learn.microsoft.com/graph/api/resources/intune-policyset-deviceandappmanagementassignmentfilter?view=graph-rest-1.0)
- [deviceAppManagement](https://learn.microsoft.com/graph/api/resources/intune-policyset-deviceappmanagement?view=graph-rest-1.0)
- [deviceCompliancePolicyPolicySetItem](https://learn.microsoft.com/graph/api/resources/intune-policyset-devicecompliancepolicypolicysetitem?view=graph-rest-1.0)
- [deviceConfigurationPolicySetItem](https://learn.microsoft.com/graph/api/resources/intune-policyset-deviceconfigurationpolicysetitem?view=graph-rest-1.0)
- [deviceManagementConfigurationPolicyPolicySetItem](https://learn.microsoft.com/graph/api/resources/intune-policyset-devicemanagementconfigurationpolicypolicysetitem?view=graph-rest-1.0)
- [deviceManagementScriptPolicySetItem](https://learn.microsoft.com/graph/api/resources/intune-policyset-devicemanagementscriptpolicysetitem?view=graph-rest-1.0)
- [intune-policyset-deviceplatformtype](https://learn.microsoft.com/graph/api/resources/intune-policyset-deviceplatformtype?view=graph-rest-1.0)
- [enrollmentRestrictionsConfigurationPolicySetItem](https://learn.microsoft.com/graph/api/resources/intune-policyset-enrollmentrestrictionsconfigurationpolicysetitem?view=graph-rest-1.0)
- [hasPayloadLinkResultItem](https://learn.microsoft.com/graph/api/resources/intune-policyset-haspayloadlinkresultitem?view=graph-rest-1.0)
- [iosLobAppProvisioningConfigurationPolicySetItem](https://learn.microsoft.com/graph/api/resources/intune-policyset-ioslobappprovisioningconfigurationpolicysetitem?view=graph-rest-1.0)
- [managedAppProtectionPolicySetItem](https://learn.microsoft.com/graph/api/resources/intune-policyset-managedappprotectionpolicysetitem?view=graph-rest-1.0)
- [managedDeviceMobileAppConfigurationPolicySetItem](https://learn.microsoft.com/graph/api/resources/intune-policyset-manageddevicemobileappconfigurationpolicysetitem?view=graph-rest-1.0)
- [mdmWindowsInformationProtectionPolicyPolicySetItem](https://learn.microsoft.com/graph/api/resources/intune-policyset-mdmwindowsinformationprotectionpolicypolicysetitem?view=graph-rest-1.0)
- [mobileAppPolicySetItem](https://learn.microsoft.com/graph/api/resources/intune-policyset-mobileapppolicysetitem?view=graph-rest-1.0)
- [payloadCompatibleAssignmentFilter](https://learn.microsoft.com/graph/api/resources/intune-policyset-payloadcompatibleassignmentfilter?view=graph-rest-1.0)
- [policySet](https://learn.microsoft.com/graph/api/resources/intune-policyset-policyset?view=graph-rest-1.0)
- [policySetAssignment](https://learn.microsoft.com/graph/api/resources/intune-policyset-policysetassignment?view=graph-rest-1.0)
- [policySetItem](https://learn.microsoft.com/graph/api/resources/intune-policyset-policysetitem?view=graph-rest-1.0)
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
- [deviceAndAppManagementAssignedRoleDetail](https://learn.microsoft.com/graph/api/resources/intune-rbac-deviceandappmanagementassignedroledetail?view=graph-rest-1.0)
- [operationApprovalPolicySet](https://learn.microsoft.com/graph/api/resources/intune-rbac-operationapprovalpolicyset?view=graph-rest-1.0)
- [operationApprovalRequest](https://learn.microsoft.com/graph/api/resources/intune-rbac-operationapprovalrequest?view=graph-rest-1.0)
- [operationApprovalRequestEntityStatus](https://learn.microsoft.com/graph/api/resources/intune-rbac-operationapprovalrequestentitystatus?view=graph-rest-1.0)
- [intune-rbac-operationapprovalsource](https://learn.microsoft.com/graph/api/resources/intune-rbac-operationapprovalsource?view=graph-rest-1.0)
- [rbacApplicationMultiple](https://learn.microsoft.com/graph/api/resources/intune-rbac-rbacapplicationmultiple?view=graph-rest-1.0)
- [roleManagement](https://learn.microsoft.com/graph/api/resources/intune-rbac-rolemanagement?view=graph-rest-1.0)
- [roleScopeTag](https://learn.microsoft.com/graph/api/resources/intune-rbac-rolescopetag?view=graph-rest-1.0)
- [deviceManagementReports](https://learn.microsoft.com/graph/api/resources/intune-remoteassistance-devicemanagementreports?view=graph-rest-1.0)
- [remoteAssistanceSettings](https://learn.microsoft.com/graph/api/resources/intune-remoteassistance-remoteassistancesettings?view=graph-rest-1.0)
- [deviceManagementCachedReportConfiguration](https://learn.microsoft.com/graph/api/resources/intune-reporting-devicemanagementcachedreportconfiguration?view=graph-rest-1.0)
- [deviceManagementExportJob](https://learn.microsoft.com/graph/api/resources/intune-reporting-devicemanagementexportjob?view=graph-rest-1.0)
- [deviceManagementReports](https://learn.microsoft.com/graph/api/resources/intune-reporting-devicemanagementreports?view=graph-rest-1.0)
- [deviceManagementReportSchedule](https://learn.microsoft.com/graph/api/resources/intune-reporting-devicemanagementreportschedule?view=graph-rest-1.0)
- [androidManagedAppProtection](https://learn.microsoft.com/graph/api/resources/intune-shared-androidmanagedappprotection?view=graph-rest-1.0)
- [deviceAndAppManagementAssignmentTarget](https://learn.microsoft.com/graph/api/resources/intune-shared-deviceandappmanagementassignmenttarget?view=graph-rest-1.0)
- [deviceAppManagement](https://learn.microsoft.com/graph/api/resources/intune-shared-deviceappmanagement?view=graph-rest-1.0)
- [deviceCategory](https://learn.microsoft.com/graph/api/resources/intune-shared-devicecategory?view=graph-rest-1.0)
- [deviceCompliancePolicy](https://learn.microsoft.com/graph/api/resources/intune-shared-devicecompliancepolicy?view=graph-rest-1.0)
- [deviceConfiguration](https://learn.microsoft.com/graph/api/resources/intune-shared-deviceconfiguration?view=graph-rest-1.0)
- [deviceEnrollmentConfiguration](https://learn.microsoft.com/graph/api/resources/intune-shared-deviceenrollmentconfiguration?view=graph-rest-1.0)
- [deviceManagementConfigurationChoiceSettingDefinition](https://learn.microsoft.com/graph/api/resources/intune-shared-devicemanagementconfigurationchoicesettingdefinition?view=graph-rest-1.0)
- [deviceManagementConfigurationRedirectSettingDefinition](https://learn.microsoft.com/graph/api/resources/intune-shared-devicemanagementconfigurationredirectsettingdefinition?view=graph-rest-1.0)
- [deviceManagementConfigurationSettingDefinition](https://learn.microsoft.com/graph/api/resources/intune-shared-devicemanagementconfigurationsettingdefinition?view=graph-rest-1.0)
- [deviceManagementConfigurationSettingGroupDefinition](https://learn.microsoft.com/graph/api/resources/intune-shared-devicemanagementconfigurationsettinggroupdefinition?view=graph-rest-1.0)
- [deviceManagementConfigurationSimpleSettingDefinition](https://learn.microsoft.com/graph/api/resources/intune-shared-devicemanagementconfigurationsimplesettingdefinition?view=graph-rest-1.0)
- [deviceManagementDerivedCredentialSettings](https://learn.microsoft.com/graph/api/resources/intune-shared-devicemanagementderivedcredentialsettings?view=graph-rest-1.0)
- [deviceManagementScript](https://learn.microsoft.com/graph/api/resources/intune-shared-devicemanagementscript?view=graph-rest-1.0)
- [enrollmentTimeDeviceMembershipTargetResult](https://learn.microsoft.com/graph/api/resources/intune-shared-enrollmenttimedevicemembershiptargetresult?view=graph-rest-1.0)
- [iosManagedAppProtection](https://learn.microsoft.com/graph/api/resources/intune-shared-iosmanagedappprotection?view=graph-rest-1.0)
- [keyLongValuePair](https://learn.microsoft.com/graph/api/resources/intune-shared-keylongvaluepair?view=graph-rest-1.0)
- [mobileAppTroubleshootingEvent](https://learn.microsoft.com/graph/api/resources/intune-shared-mobileapptroubleshootingevent?view=graph-rest-1.0)
- [report](https://learn.microsoft.com/graph/api/resources/intune-shared-report?view=graph-rest-1.0)
- [reportRoot](https://learn.microsoft.com/graph/api/resources/intune-shared-reportroot?view=graph-rest-1.0)
- [intune-shared-runstate](https://learn.microsoft.com/graph/api/resources/intune-shared-runstate?view=graph-rest-1.0)
- [targetedManagedAppConfiguration](https://learn.microsoft.com/graph/api/resources/intune-shared-targetedmanagedappconfiguration?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/intune-shared-user?view=graph-rest-1.0)
- [windowsDomainJoinConfiguration](https://learn.microsoft.com/graph/api/resources/intune-shared-windowsdomainjoinconfiguration?view=graph-rest-1.0)
- [windowsUpdateState](https://learn.microsoft.com/graph/api/resources/intune-shared-windowsupdatestate?view=graph-rest-1.0)
- [windowsDriverUpdateInventory](https://learn.microsoft.com/graph/api/resources/intune-softwareupdate-windowsdriverupdateinventory?view=graph-rest-1.0)
- [windowsDriverUpdateProfile](https://learn.microsoft.com/graph/api/resources/intune-softwareupdate-windowsdriverupdateprofile?view=graph-rest-1.0)
- [windowsDriverUpdateProfileAssignment](https://learn.microsoft.com/graph/api/resources/intune-softwareupdate-windowsdriverupdateprofileassignment?view=graph-rest-1.0)
- [windowsFeatureUpdateCatalogItem](https://learn.microsoft.com/graph/api/resources/intune-softwareupdate-windowsfeatureupdatecatalogitem?view=graph-rest-1.0)
- [windowsFeatureUpdateProfile](https://learn.microsoft.com/graph/api/resources/intune-softwareupdate-windowsfeatureupdateprofile?view=graph-rest-1.0)
- [windowsFeatureUpdateProfileAssignment](https://learn.microsoft.com/graph/api/resources/intune-softwareupdate-windowsfeatureupdateprofileassignment?view=graph-rest-1.0)
- [windowsQualityUpdateCatalogItem](https://learn.microsoft.com/graph/api/resources/intune-softwareupdate-windowsqualityupdatecatalogitem?view=graph-rest-1.0)
- [windowsQualityUpdateCatalogItemPolicyDetail](https://learn.microsoft.com/graph/api/resources/intune-softwareupdate-windowsqualityupdatecatalogitempolicydetail?view=graph-rest-1.0)
- [windowsQualityUpdatePolicy](https://learn.microsoft.com/graph/api/resources/intune-softwareupdate-windowsqualityupdatepolicy?view=graph-rest-1.0)
- [windowsQualityUpdatePolicyAssignment](https://learn.microsoft.com/graph/api/resources/intune-softwareupdate-windowsqualityupdatepolicyassignment?view=graph-rest-1.0)
- [windowsQualityUpdateProfile](https://learn.microsoft.com/graph/api/resources/intune-softwareupdate-windowsqualityupdateprofile?view=graph-rest-1.0)
- [windowsQualityUpdateProfileAssignment](https://learn.microsoft.com/graph/api/resources/intune-softwareupdate-windowsqualityupdateprofileassignment?view=graph-rest-1.0)
- [windowsUpdateCatalogItem](https://learn.microsoft.com/graph/api/resources/intune-softwareupdate-windowsupdatecatalogitem?view=graph-rest-1.0)
- [managedDeviceSummarizedAppState](https://learn.microsoft.com/graph/api/resources/intune-troubleshooting-manageddevicesummarizedappstate?view=graph-rest-1.0)
- [mobileAppIntentAndState](https://learn.microsoft.com/graph/api/resources/intune-troubleshooting-mobileappintentandstate?view=graph-rest-1.0)
- [aggregatedPolicyCompliance](https://learn.microsoft.com/graph/api/resources/managedtenants-aggregatedpolicycompliance?view=graph-rest-1.0)
- [deviceCompliancePolicySettingStateSummary](https://learn.microsoft.com/graph/api/resources/managedtenants-devicecompliancepolicysettingstatesummary?view=graph-rest-1.0)
