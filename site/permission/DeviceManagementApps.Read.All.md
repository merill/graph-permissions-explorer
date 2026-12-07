# DeviceManagementApps.Read.All

> Allows the app to read the properties, group assignments and status of apps, app configurations and app protection policies managed by Microsoft Intune.

Source: https://graphpermissions.merill.net/permission/DeviceManagementApps.Read.All.html
Data checked: 2026-12-07

## Permission types

### Application

- Display name: Read Microsoft Intune apps
- Description: Allows the app to read the properties, group assignments and status of apps, app configurations and app protection policies managed by Microsoft Intune, without a signed-in user.
- ID: 7a6ee1e7-141e-4cec-ae74-d9db155731ff
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read Microsoft Intune apps
- Description: Allows the app to read the properties, group assignments and status of apps, app configurations and app protection policies managed by Microsoft Intune.
- ID: 4edf5f54-4666-44af-9de9-0144fb4b6e8c
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## Notes

Using the Microsoft Graph APIs to configure Intune controls and policies still requires that the Intune service is [correctly licensed](https://docs.microsoft.com/mem/intune/fundamentals/licenses) by the customer.

These permissions aren't supported for personal Microsoft accounts.

## APIs (253)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `**CollectionURIformicrosoft.management.services.api.appVulnerabilityManagedDevicenotfound` | beta | Application, Delegated |  |  |  |
| GET | `**CollectionURIformicrosoft.management.services.api.appVulnerabilityMobileAppnotfound` | beta | Application, Delegated |  |  |  |
| GET | `**CollectionURIformicrosoft.management.services.api.vulnerableManagedDevicenotfound` | beta | Application, Delegated |  |  |  |
| GET | `**EntityURIformicrosoft.management.services.api.appVulnerabilityManagedDevicenotfound` | beta | Application, Delegated |  |  |  |
| GET | `**EntityURIformicrosoft.management.services.api.appVulnerabilityMobileAppnotfound` | beta | Application, Delegated |  |  |  |
| GET | `**EntityURIformicrosoft.management.services.api.vulnerableManagedDevicenotfound` | beta | Application, Delegated |  |  |  |
| GET | `/deviceAppManagement` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagement, Get-MgBetaDeviceAppManagement |
| GET | `/deviceAppManagement/androidManagedAppProtections` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementAndroidManagedAppProtection, Get-MgBetaDeviceAppManagementAndroidManagedAppProtection |
| GET | `/deviceAppManagement/androidManagedAppProtections/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementAndroidManagedAppProtection, Get-MgBetaDeviceAppManagementAndroidManagedAppProtection |
| GET | `/deviceAppManagement/androidManagedAppProtections/{id}/apps` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementAndroidManagedAppProtectionApp, Get-MgBetaDeviceAppManagementAndroidManagedAppProtectionApp |
| GET | `/deviceAppManagement/androidManagedAppProtections/{id}/apps/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementAndroidManagedAppProtectionApp, Get-MgBetaDeviceAppManagementAndroidManagedAppProtectionApp |
| GET | `/deviceAppManagement/androidManagedAppProtections/{id}/assignments` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementAndroidManagedAppProtectionAssignment, Get-MgBetaDeviceAppManagementAndroidManagedAppProtectionAssignment |
| GET | `/deviceAppManagement/androidManagedAppProtections/{id}/assignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementAndroidManagedAppProtectionAssignment, Get-MgBetaDeviceAppManagementAndroidManagedAppProtectionAssignment |
| GET | `/deviceAppManagement/androidManagedAppProtections/{id}/deploymentSummary` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementAndroidManagedAppProtectionDeploymentSummary, Get-MgBetaDeviceAppManagementAndroidManagedAppProtectionDeploymentSummary |
| POST | `/deviceAppManagement/androidManagedAppProtections/hasPayloadLinks` | beta | Application, Delegated |  |  | Invoke-MgBetaHasDeviceAppManagementAndroidManagedAppProtectionPayloadLink |
| GET | `/deviceAppManagement/defaultManagedAppProtections` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementDefaultManagedAppProtection, Get-MgBetaDeviceAppManagementDefaultManagedAppProtection |
| GET | `/deviceAppManagement/defaultManagedAppProtections/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementDefaultManagedAppProtection, Get-MgBetaDeviceAppManagementDefaultManagedAppProtection |
| GET | `/deviceAppManagement/defaultManagedAppProtections/{id}/apps` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementDefaultManagedAppProtectionApp, Get-MgBetaDeviceAppManagementDefaultManagedAppProtectionApp |
| GET | `/deviceAppManagement/defaultManagedAppProtections/{id}/apps/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementDefaultManagedAppProtectionApp, Get-MgBetaDeviceAppManagementDefaultManagedAppProtectionApp |
| GET | `/deviceAppManagement/defaultManagedAppProtections/{id}/deploymentSummary` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementDefaultManagedAppProtectionDeploymentSummary, Get-MgBetaDeviceAppManagementDefaultManagedAppProtectionDeploymentSummary |
| GET | `/deviceAppManagement/deviceAppManagementTasks` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceAppManagementTask |
| GET | `/deviceAppManagement/deviceAppManagementTasks/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceAppManagementTask |
| GET | `/deviceappmanagement/enterprisecodesigningcertificates` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementEnterpriseCodeSigningCertificate |
| GET | `/deviceAppManagement/enterpriseCodeSigningCertificates/{id}` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceAppManagement/iosLobAppProvisioningConfigurations` | beta | Application, Delegated |  |  | Get-MgBetaDeviceAppManagementiOSLobAppProvisioningConfiguration |
| GET | `/deviceAppManagement/iosLobAppProvisioningConfigurations/{id}` | beta | Application, Delegated |  |  | Get-MgBetaDeviceAppManagementiOSLobAppProvisioningConfiguration |
| GET | `/deviceAppManagement/iosLobAppProvisioningConfigurations/{id}/assignments` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementiOSLobAppProvisioningConfigurationAssignment |
| GET | `/deviceAppManagement/iosLobAppProvisioningConfigurations/{id}/assignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementiOSLobAppProvisioningConfigurationAssignment |
| GET | `/deviceAppManagement/iosLobAppProvisioningConfigurations/{id}/deviceStatuses` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Get-MgBetaDeviceAppManagementiOSLobAppProvisioningConfigurationDeviceStatus |
| GET | `/deviceAppManagement/iosLobAppProvisioningConfigurations/{id}/deviceStatuses/{id}` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Get-MgBetaDeviceAppManagementiOSLobAppProvisioningConfigurationDeviceStatus |
| GET | `/deviceAppManagement/iosLobAppProvisioningConfigurations/{id}/groupAssignments` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Get-MgBetaDeviceAppManagementiOSLobAppProvisioningConfigurationGroupAssignment |
| GET | `/deviceAppManagement/iosLobAppProvisioningConfigurations/{id}/groupAssignments/{id}` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Get-MgBetaDeviceAppManagementiOSLobAppProvisioningConfigurationGroupAssignment |
| GET | `/deviceAppManagement/iosLobAppProvisioningConfigurations/{id}/userStatuses` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Get-MgBetaDeviceAppManagementiOSLobAppProvisioningConfigurationUserStatus |
| GET | `/deviceAppManagement/iosLobAppProvisioningConfigurations/{id}/userStatuses/{id}` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Get-MgBetaDeviceAppManagementiOSLobAppProvisioningConfigurationUserStatus |
| POST | `/deviceAppManagement/iosLobAppProvisioningConfigurations/hasPayloadLinks` | beta | Application, Delegated |  |  | Invoke-MgBetaHasDeviceAppManagementiOSLobAppProvisioningConfigurationPayloadLink |
| GET | `/deviceAppManagement/iosManagedAppProtections` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementiOSManagedAppProtection, Get-MgBetaDeviceAppManagementiOSManagedAppProtection |
| GET | `/deviceAppManagement/iosManagedAppProtections/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementiOSManagedAppProtection, Get-MgBetaDeviceAppManagementiOSManagedAppProtection |
| GET | `/deviceAppManagement/iosManagedAppProtections/{id}/apps` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementiOSManagedAppProtectionApp, Get-MgBetaDeviceAppManagementiOSManagedAppProtectionApp |
| GET | `/deviceAppManagement/iosManagedAppProtections/{id}/apps/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementiOSManagedAppProtectionApp, Get-MgBetaDeviceAppManagementiOSManagedAppProtectionApp |
| GET | `/deviceAppManagement/iosManagedAppProtections/{id}/assignments` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementiOSManagedAppProtectionAssignment, Get-MgBetaDeviceAppManagementiOSManagedAppProtectionAssignment |
| GET | `/deviceAppManagement/iosManagedAppProtections/{id}/assignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementiOSManagedAppProtectionAssignment, Get-MgBetaDeviceAppManagementiOSManagedAppProtectionAssignment |
| GET | `/deviceAppManagement/iosManagedAppProtections/{id}/deploymentSummary` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementiOSManagedAppProtectionDeploymentSummary, Get-MgBetaDeviceAppManagementiOSManagedAppProtectionDeploymentSummary |
| POST | `/deviceAppManagement/iosManagedAppProtections/hasPayloadLinks` | beta | Application, Delegated |  |  | Invoke-MgBetaHasDeviceAppManagementiOSManagedAppProtectionPayloadLink |
| GET | `/deviceAppManagement/managedAppPolicies` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementManagedAppPolicy, Get-MgBetaDeviceAppManagementManagedAppPolicy |
| GET | `/deviceAppManagement/managedAppPolicies/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementManagedAppPolicy, Get-MgBetaDeviceAppManagementManagedAppPolicy |
| GET | `/deviceAppManagement/managedAppRegistrations` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementManagedAppRegistration, Get-MgBetaDeviceAppManagementManagedAppRegistration |
| GET | `/deviceAppManagement/managedAppRegistrations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementManagedAppRegistration, Get-MgBetaDeviceAppManagementManagedAppRegistration |
| GET | `/deviceAppManagement/managedAppRegistrations/{id}/appliedPolicies` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementManagedAppRegistrationAppliedPolicy, Get-MgBetaDeviceAppManagementManagedAppRegistrationAppliedPolicy |
| GET | `/deviceAppManagement/managedAppRegistrations/{id}/appliedPolicies/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementManagedAppRegistrationAppliedPolicy, Get-MgBetaDeviceAppManagementManagedAppRegistrationAppliedPolicy |
| GET | `/deviceAppManagement/managedAppRegistrations/{id}/intendedPolicies` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementManagedAppRegistrationIntendedPolicy, Get-MgBetaDeviceAppManagementManagedAppRegistrationIntendedPolicy |
| GET | `/deviceAppManagement/managedAppRegistrations/{id}/intendedPolicies/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementManagedAppRegistrationIntendedPolicy, Get-MgBetaDeviceAppManagementManagedAppRegistrationIntendedPolicy |
| GET | `/deviceAppManagement/managedAppRegistrations/{id}/managedAppLogCollectionRequests` | beta | Application, Delegated |  |  | Get-MgBetaDeviceAppManagementManagedAppRegistrationManagedAppLogCollectionRequest |
| GET | `/deviceAppManagement/managedAppRegistrations/{id}/managedAppLogCollectionRequests/{id}` | beta | Application, Delegated |  |  | Get-MgBetaDeviceAppManagementManagedAppRegistrationManagedAppLogCollectionRequest |
| GET | `/deviceAppManagement/managedAppRegistrations/{id}/operations` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementManagedAppRegistrationOperation, Get-MgBetaDeviceAppManagementManagedAppRegistrationOperation |
| GET | `/deviceAppManagement/managedAppRegistrations/{id}/operations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementManagedAppRegistrationOperation, Get-MgBetaDeviceAppManagementManagedAppRegistrationOperation |
| GET | `/deviceAppManagement/managedAppRegistrations/getUserIdsWithFlaggedAppRegistration` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementManagedAppRegistrationUserIdWithFlaggedAppRegistration, Get-MgBetaDeviceAppManagementManagedAppRegistrationUserIdWithFlaggedAppRegistration |
| GET | `/deviceAppManagement/managedAppStatuses` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementManagedAppStatus, Get-MgBetaDeviceAppManagementManagedAppStatus |
| GET | `/deviceAppManagement/managedAppStatuses/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementManagedAppStatus, Get-MgBetaDeviceAppManagementManagedAppStatus |
| GET | `/deviceAppManagement/managedEBookCategories` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementManagedEBookCategory |
| GET | `/deviceAppManagement/managedEBookCategories/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementManagedEBookCategory |
| GET | `/deviceAppManagement/managedEBooks` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementManagedEBook, Get-MgBetaDeviceAppManagementManagedEBook |
| GET | `/deviceAppManagement/managedEBooks/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementManagedEBook, Get-MgBetaDeviceAppManagementManagedEBook |
| GET | `/deviceAppManagement/managedEBooks/{id}/assignments` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementManagedEBookAssignment, Get-MgBetaDeviceAppManagementManagedEBookAssignment |
| GET | `/deviceAppManagement/managedEBooks/{id}/assignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementManagedEBookAssignment, Get-MgBetaDeviceAppManagementManagedEBookAssignment |
| GET | `/deviceAppManagement/managedEBooks/{id}/categories` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceAppManagement/managedEBooks/{id}/categories/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceAppManagement/managedEBooks/{id}/deviceStates` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementManagedEBookDeviceState, Get-MgBetaDeviceAppManagementManagedEBookDeviceState |
| GET | `/deviceAppManagement/managedEBooks/{id}/deviceStates/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementManagedEBookDeviceState, Get-MgBetaDeviceAppManagementManagedEBookDeviceState |
| GET | `/deviceAppManagement/managedEBooks/{id}/installSummary` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementManagedEBookInstallSummary, Get-MgBetaDeviceAppManagementManagedEBookInstallSummary |
| GET | `/deviceAppManagement/managedEBooks/{id}/userStateSummary` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementManagedEBookUserStateSummary, Get-MgBetaDeviceAppManagementManagedEBookUserStateSummary |
| GET | `/deviceAppManagement/managedEBooks/{id}/userStateSummary/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementManagedEBookUserStateSummary, Get-MgBetaDeviceAppManagementManagedEBookUserStateSummary |
| GET | `/deviceAppManagement/managedEBooks/{id}/userStateSummary/{id}/deviceStates` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementManagedEBookUserStateSummaryDeviceState, Get-MgBetaDeviceAppManagementManagedEBookUserStateSummaryDeviceState |
| GET | `/deviceAppManagement/managedEBooks/{id}/userStateSummary/{id}/deviceStates/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementManagedEBookUserStateSummaryDeviceState, Get-MgBetaDeviceAppManagementManagedEBookUserStateSummaryDeviceState |
| GET | `/deviceAppManagement/mdmWindowsInformationProtectionPolicies` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementMdmWindowsInformationProtectionPolicy, Get-MgBetaDeviceAppManagementMdmWindowsInformationProtectionPolicy |
| GET | `/deviceAppManagement/mdmWindowsInformationProtectionPolicies/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementMdmWindowsInformationProtectionPolicy, Get-MgBetaDeviceAppManagementMdmWindowsInformationProtectionPolicy |
| GET | `/deviceAppManagement/mdmWindowsInformationProtectionPolicies/{id}/assignments` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementMdmWindowsInformationProtectionPolicyAssignment, Get-MgBetaDeviceAppManagementMdmWindowsInformationProtectionPolicyAssignment |
| GET | `/deviceAppManagement/mdmWindowsInformationProtectionPolicies/{id}/assignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementMdmWindowsInformationProtectionPolicyAssignment, Get-MgBetaDeviceAppManagementMdmWindowsInformationProtectionPolicyAssignment |
| GET | `/deviceAppManagement/mdmWindowsInformationProtectionPolicies/{id}/exemptAppLockerFiles` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementMdmWindowsInformationProtectionPolicyExemptAppLockerFile, Get-MgBetaDeviceAppManagementMdmWindowsInformationProtectionPolicyExemptAppLockerFile |
| GET | `/deviceAppManagement/mdmWindowsInformationProtectionPolicies/{id}/exemptAppLockerFiles/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementMdmWindowsInformationProtectionPolicyExemptAppLockerFile, Get-MgBetaDeviceAppManagementMdmWindowsInformationProtectionPolicyExemptAppLockerFile |
| GET | `/deviceAppManagement/mdmWindowsInformationProtectionPolicies/{id}/protectedAppLockerFiles` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementMdmWindowsInformationProtectionPolicyProtectedAppLockerFile, Get-MgBetaDeviceAppManagementMdmWindowsInformationProtectionPolicyProtectedAppLockerFile |
| GET | `/deviceAppManagement/mdmWindowsInformationProtectionPolicies/{id}/protectedAppLockerFiles/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementMdmWindowsInformationProtectionPolicyProtectedAppLockerFile, Get-MgBetaDeviceAppManagementMdmWindowsInformationProtectionPolicyProtectedAppLockerFile |
| POST | `/deviceAppManagement/mdmWindowsInformationProtectionPolicies/hasPayloadLinks` | beta | Application, Delegated |  |  | Invoke-MgBetaHasDeviceAppManagementMdmWindowsInformationProtectionPolicyPayloadLink |
| GET | `/deviceAppManagement/mobileAppCategories` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementMobileAppCategory, Get-MgBetaDeviceAppManagementMobileAppCategory |
| GET | `/deviceAppManagement/mobileAppCategories/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementMobileAppCategory, Get-MgBetaDeviceAppManagementMobileAppCategory |
| GET | `/deviceAppManagement/mobileAppConfigurations` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementMobileAppConfiguration, Get-MgBetaDeviceAppManagementMobileAppConfiguration |
| GET | `/deviceAppManagement/mobileAppConfigurations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementMobileAppConfiguration, Get-MgBetaDeviceAppManagementMobileAppConfiguration |
| GET | `/deviceAppManagement/mobileAppConfigurations/{id}/assignments` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementMobileAppConfigurationAssignment, Get-MgBetaDeviceAppManagementMobileAppConfigurationAssignment |
| GET | `/deviceAppManagement/mobileAppConfigurations/{id}/assignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementMobileAppConfigurationAssignment, Get-MgBetaDeviceAppManagementMobileAppConfigurationAssignment |
| GET | `/deviceAppManagement/mobileAppConfigurations/{id}/deviceStatuses` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementMobileAppConfigurationDeviceStatus, Get-MgBetaDeviceAppManagementMobileAppConfigurationDeviceStatus |
| GET | `/deviceAppManagement/mobileAppConfigurations/{id}/deviceStatuses/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementMobileAppConfigurationDeviceStatus, Get-MgBetaDeviceAppManagementMobileAppConfigurationDeviceStatus |
| GET | `/deviceAppManagement/mobileAppConfigurations/{id}/deviceStatusSummary` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementMobileAppConfigurationDeviceStatusSummary, Get-MgBetaDeviceAppManagementMobileAppConfigurationDeviceStatusSummary |
| GET | `/deviceAppManagement/mobileAppConfigurations/{id}/userStatuses` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementMobileAppConfigurationUserStatus, Get-MgBetaDeviceAppManagementMobileAppConfigurationUserStatus |
| GET | `/deviceAppManagement/mobileAppConfigurations/{id}/userStatuses/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementMobileAppConfigurationUserStatus, Get-MgBetaDeviceAppManagementMobileAppConfigurationUserStatus |
| GET | `/deviceAppManagement/mobileAppConfigurations/{id}/userStatusSummary` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementMobileAppConfigurationUserStatusSummary, Get-MgBetaDeviceAppManagementMobileAppConfigurationUserStatusSummary |
| GET | `/deviceAppManagement/mobileAppRelationships` | v1.0, beta | Application, Delegated |  |  | Get-MgDeviceAppManagementMobileAppRelationship, Get-MgBetaDeviceAppManagementMobileAppRelationship |
| GET | `/deviceAppManagement/mobileAppRelationships/{id}` | v1.0, beta | Application, Delegated |  |  | Get-MgDeviceAppManagementMobileAppRelationship, Get-MgBetaDeviceAppManagementMobileAppRelationship |
| GET | `/deviceAppManagement/mobileApps` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementMobileApp, Get-MgBetaDeviceAppManagementMobileApp |
| GET | `/deviceAppManagement/mobileApps/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementMobileApp, Get-MgBetaDeviceAppManagementMobileApp |
| GET | `/deviceAppManagement/mobileApps/{id}/assignments` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementMobileAppAssignment, Get-MgBetaDeviceAppManagementMobileAppAssignment |
| GET | `/deviceAppManagement/mobileApps/{id}/assignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementMobileAppAssignment, Get-MgBetaDeviceAppManagementMobileAppAssignment |
| GET | `/deviceAppManagement/mobileApps/{id}/categories` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceAppManagement/mobileApps/{id}/categories/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceAppManagement/mobileApps/{id}/contentVersions` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceAppManagement/mobileApps/{id}/contentVersions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceAppManagement/mobileApps/{id}/contentVersions/{id}/containedApps` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceAppManagement/mobileApps/{id}/contentVersions/{id}/containedApps/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceAppManagement/mobileApps/{id}/contentVersions/{id}/files` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceAppManagement/mobileApps/{id}/contentVersions/{id}/files/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceAppManagement/mobileApps/{id}/contentVersions/{id}/scripts` | beta | Application, Delegated |  |  |  |
| GET | `/deviceAppManagement/mobileApps/{id}/contentVersions/{id}/scripts/{id}` | beta | Application, Delegated |  |  |  |
| GET | `/deviceAppManagement/mobileApps/{id}/deviceStatuses` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceAppManagement/mobileApps/{id}/deviceStatuses/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceAppManagement/mobileApps/{id}/deviceStatuses/{id}/app` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceAppManagement/mobileApps/{id}/deviceStatuses/{id}/app/getRelatedAppStates` | beta |  |  |  |  |
| POST | `/deviceAppManagement/mobileApps/{id}/enableApplicableArchitectures` | v1.0, beta | Application, Delegated |  |  |  |
| GET | `/deviceAppManagement/mobileApps/{id}/getRelatedAppStates` | beta |  |  |  |  |
| GET | `/deviceAppManagement/mobileApps/{id}/installSummary` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.iosVppApp/assignedLicenses` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Get-MgBetaDeviceAppManagementMobileAppAsIoVppAppAssignedLicense |
| GET | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.iosVppApp/assignedLicenses/{id}` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Get-MgBetaDeviceAppManagementMobileAppAsIoVppAppAssignedLicense |
| GET | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.macOsVppApp/assignedLicenses` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) |  |
| GET | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.macOsVppApp/assignedLicenses/{id}` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) |  |
| GET | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.managedMobileLobApp/contentVersions` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementMobileAppAsManagedMobileLobAppContentVersion, Get-MgBetaDeviceAppManagementMobileAppAsManagedMobileLobAppContentVersion |
| GET | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.managedMobileLobApp/contentVersions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementMobileAppAsManagedMobileLobAppContentVersion, Get-MgBetaDeviceAppManagementMobileAppAsManagedMobileLobAppContentVersion |
| GET | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.microsoftStoreForBusinessApp/containedApps` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Get-MgBetaDeviceAppManagementMobileAppAsMicrosoftStoreForBusinessAppContainedApp |
| GET | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.microsoftStoreForBusinessApp/containedApps/{id}` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Get-MgBetaDeviceAppManagementMobileAppAsMicrosoftStoreForBusinessAppContainedApp |
| GET | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.mobileLobApp/contentVersions` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.mobileLobApp/contentVersions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.windowsUniversalAppX/committedContainedApps` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementMobileAppAsWindowsUniversalAppXCommittedContainedApp, Get-MgBetaDeviceAppManagementMobileAppAsWindowsUniversalAppXCommittedContainedApp |
| GET | `/deviceAppManagement/mobileApps/{id}/microsoft.graph.windowsUniversalAppX/committedContainedApps/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementMobileAppAsWindowsUniversalAppXCommittedContainedApp, Get-MgBetaDeviceAppManagementMobileAppAsWindowsUniversalAppXCommittedContainedApp |
| GET | `/deviceAppManagement/mobileApps/{id}/relationships` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) |  |
| GET | `/deviceAppManagement/mobileApps/{id}/relationships/{id}` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) |  |
| GET | `/deviceAppManagement/mobileApps/{id}/targetAssignments` | beta | Application, Delegated |  |  |  |
| GET | `/deviceAppManagement/mobileApps/{id}/targetAssignments/{id}` | beta | Application, Delegated |  |  |  |
| GET | `/deviceAppManagement/mobileApps/{id}/userStatuses` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceAppManagement/mobileApps/{id}/userStatuses/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceAppManagement/mobileApps/{id}/userStatuses/{id}/app` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceAppManagement/mobileApps/{id}/userStatuses/{id}/app/getRelatedAppStates` | beta |  |  |  |  |
| GET | `/deviceAppManagement/mobileApps/{id}/userStatuses/{id}/deviceStatuses` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceAppManagement/mobileApps/{id}/userStatuses/{id}/deviceStatuses/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceAppManagement/mobileApps/getMobileAppCount` | beta |  |  |  |  |
| GET | `/deviceAppManagement/mobileApps/getPublishingConstraints` | beta | Application, Delegated |  |  |  |
| GET | `/deviceAppManagement/mobileApps/getTopMobileApps` | beta |  |  |  |  |
| POST | `/deviceAppManagement/mobileApps/hasPayloadLinks` | beta | Application, Delegated |  |  | Invoke-MgBetaHasDeviceAppManagementMobileAppPayloadLink |
| GET | `/deviceappmanagement/symanteccodesigningcertificate` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Get-MgBetaDeviceAppManagementSymantecCodeSigningCertificate |
| GET | `/deviceAppManagement/targetedManagedAppConfigurations` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementTargetedManagedAppConfiguration, Get-MgBetaDeviceAppManagementTargetedManagedAppConfiguration |
| GET | `/deviceAppManagement/targetedManagedAppConfigurations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementTargetedManagedAppConfiguration, Get-MgBetaDeviceAppManagementTargetedManagedAppConfiguration |
| GET | `/deviceAppManagement/targetedManagedAppConfigurations/{id}/apps` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementTargetedManagedAppConfigurationApp, Get-MgBetaDeviceAppManagementTargetedManagedAppConfigurationApp |
| GET | `/deviceAppManagement/targetedManagedAppConfigurations/{id}/apps/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementTargetedManagedAppConfigurationApp, Get-MgBetaDeviceAppManagementTargetedManagedAppConfigurationApp |
| GET | `/deviceAppManagement/targetedManagedAppConfigurations/{id}/assignments` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementTargetedManagedAppConfigurationAssignment, Get-MgBetaDeviceAppManagementTargetedManagedAppConfigurationAssignment |
| GET | `/deviceAppManagement/targetedManagedAppConfigurations/{id}/assignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementTargetedManagedAppConfigurationAssignment, Get-MgBetaDeviceAppManagementTargetedManagedAppConfigurationAssignment |
| POST | `/deviceAppManagement/targetedManagedAppConfigurations/{id}/changeSettings` | beta | Application, Delegated |  |  | Rename-MgBetaDeviceAppManagementTargetedManagedAppConfigurationSetting |
| GET | `/deviceAppManagement/targetedManagedAppConfigurations/{id}/deploymentSummary` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementTargetedManagedAppConfigurationDeploymentSummary, Get-MgBetaDeviceAppManagementTargetedManagedAppConfigurationDeploymentSummary |
| GET | `/deviceappmanagement/targetedmanagedappconfigurations/{id}/settings` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceAppManagementTargetedManagedAppConfigurationSetting |
| GET | `/deviceAppManagement/targetedManagedAppConfigurations/{id}/settings/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceAppManagementTargetedManagedAppConfigurationSetting |
| GET | `/deviceappmanagement/targetedmanagedappconfigurations/{id}/settings/{id}/settingdefinitions` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceAppManagementTargetedManagedAppConfigurationSettingDefinition |
| GET | `/deviceAppManagement/targetedManagedAppConfigurations/{id}/settings/{id}/settingDefinitions/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceAppManagementTargetedManagedAppConfigurationSettingDefinition |
| POST | `/deviceAppManagement/targetedManagedAppConfigurations/hasPayloadLinks` | beta | Application, Delegated |  |  | Invoke-MgBetaHasDeviceAppManagementTargetedManagedAppConfigurationPayloadLink |
| GET | `/deviceAppManagement/vppTokens` | v1.0, beta | Application, Delegated |  | DeviceManagementServiceConfig.Read.All (Application) | Get-MgDeviceAppManagementVppToken, Get-MgBetaDeviceAppManagementVppToken |
| GET | `/deviceAppManagement/vppTokens/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementServiceConfig.Read.All (Application) | Get-MgDeviceAppManagementVppToken, Get-MgBetaDeviceAppManagementVppToken |
| GET | `/deviceAppManagement/wdacSupplementalPolicies` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementWdacSupplementalPolicy |
| GET | `/deviceAppManagement/wdacSupplementalPolicies/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementWdacSupplementalPolicy |
| GET | `/deviceAppManagement/wdacSupplementalPolicies/{id}/assignments` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementWdacSupplementalPolicyAssignment |
| GET | `/deviceAppManagement/wdacSupplementalPolicies/{id}/assignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementWdacSupplementalPolicyAssignment |
| GET | `/deviceAppManagement/wdacSupplementalPolicies/{id}/deploySummary` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementWdacSupplementalPolicyDeploySummary |
| GET | `/deviceAppManagement/wdacSupplementalPolicies/{id}/deviceStatuses` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementWdacSupplementalPolicyDeviceStatus |
| GET | `/deviceAppManagement/wdacSupplementalPolicies/{id}/deviceStatuses/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceAppManagementWdacSupplementalPolicyDeviceStatus |
| GET | `/deviceAppManagement/wdacSupplementalPolicies/{id}/deviceStatuses/{id}/policy` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceAppManagement/windowsInformationProtectionDeviceRegistrations` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceAppManagementWindowsInformationProtectionDeviceRegistration |
| GET | `/deviceAppManagement/windowsInformationProtectionDeviceRegistrations/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceAppManagementWindowsInformationProtectionDeviceRegistration |
| GET | `/deviceAppManagement/windowsInformationProtectionPolicies` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementWindowsInformationProtectionPolicy, Get-MgBetaDeviceAppManagementWindowsInformationProtectionPolicy |
| GET | `/deviceAppManagement/windowsInformationProtectionPolicies/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementWindowsInformationProtectionPolicy, Get-MgBetaDeviceAppManagementWindowsInformationProtectionPolicy |
| GET | `/deviceAppManagement/windowsInformationProtectionPolicies/{id}/assignments` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementWindowsInformationProtectionPolicyAssignment, Get-MgBetaDeviceAppManagementWindowsInformationProtectionPolicyAssignment |
| GET | `/deviceAppManagement/windowsInformationProtectionPolicies/{id}/assignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementWindowsInformationProtectionPolicyAssignment, Get-MgBetaDeviceAppManagementWindowsInformationProtectionPolicyAssignment |
| GET | `/deviceAppManagement/windowsInformationProtectionPolicies/{id}/exemptAppLockerFiles` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementWindowsInformationProtectionPolicyExemptAppLockerFile, Get-MgBetaDeviceAppManagementWindowsInformationProtectionPolicyExemptAppLockerFile |
| GET | `/deviceAppManagement/windowsInformationProtectionPolicies/{id}/exemptAppLockerFiles/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementWindowsInformationProtectionPolicyExemptAppLockerFile, Get-MgBetaDeviceAppManagementWindowsInformationProtectionPolicyExemptAppLockerFile |
| GET | `/deviceAppManagement/windowsInformationProtectionPolicies/{id}/protectedAppLockerFiles` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementWindowsInformationProtectionPolicyProtectedAppLockerFile, Get-MgBetaDeviceAppManagementWindowsInformationProtectionPolicyProtectedAppLockerFile |
| GET | `/deviceAppManagement/windowsInformationProtectionPolicies/{id}/protectedAppLockerFiles/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementWindowsInformationProtectionPolicyProtectedAppLockerFile, Get-MgBetaDeviceAppManagementWindowsInformationProtectionPolicyProtectedAppLockerFile |
| GET | `/deviceAppManagement/windowsInformationProtectionWipeActions` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceAppManagementWindowsInformationProtectionWipeAction |
| GET | `/deviceAppManagement/windowsInformationProtectionWipeActions/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceAppManagementWindowsInformationProtectionWipeAction |
| GET | `/deviceAppManagement/windowsManagedAppProtections` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceAppManagementWindowsManagedAppProtection |
| GET | `/deviceAppManagement/windowsManagedAppProtections/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceAppManagementWindowsManagedAppProtection |
| GET | `/deviceAppManagement/windowsManagedAppProtections/{id}/apps` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceAppManagementWindowsManagedAppProtectionApp |
| GET | `/deviceAppManagement/windowsManagedAppProtections/{id}/apps/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceAppManagementWindowsManagedAppProtectionApp |
| GET | `/deviceAppManagement/windowsManagedAppProtections/{id}/assignments` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceAppManagementWindowsManagedAppProtectionAssignment |
| GET | `/deviceAppManagement/windowsManagedAppProtections/{id}/assignments/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceAppManagementWindowsManagedAppProtectionAssignment |
| GET | `/deviceAppManagement/windowsManagedAppProtections/{id}/deploymentSummary` | beta | Application, Delegated |  |  | Get-MgBetaDeviceAppManagementWindowsManagedAppProtectionDeploymentSummary |
| GET | `/deviceAppManagement/windowsManagementApp` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceAppManagementWindowsManagementApp |
| GET | `/deviceAppManagement/windowsManagementApp/healthStates` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceAppManagement/windowsManagementApp/setAsManagedInstaller` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/devicemanagement` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagement, Get-MgBetaDeviceManagement |
| GET | `/deviceManagement/auditEvents` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementAuditEvent, Get-MgBetaDeviceManagementAuditEvent |
| GET | `/deviceManagement/auditEvents/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementAuditEvent, Get-MgBetaDeviceManagementAuditEvent |
| GET | `/deviceManagement/auditEvents/getAuditActivityTypes` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/auditEvents/getAuditCategories` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementAuditEventAuditCategory |
| GET | `/deviceManagement/configManagerCollections` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/configManagerCollections/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/configManagerCollections/getPolicySummary` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/devicemanagement/intunebrandingprofiles` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementIntuneBrandingProfile |
| GET | `/devicemanagement/intunebrandingprofiles/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementIntuneBrandingProfile |
| GET | `/devicemanagement/intunebrandingprofiles/{id}/assignments` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementIntuneBrandingProfileAssignment |
| GET | `/devicemanagement/intunebrandingprofiles/{id}/assignments/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementIntuneBrandingProfileAssignment |
| GET | `/deviceManagement/reports` | v1.0, beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgDeviceManagementReport, Get-MgBetaDeviceManagementReport |
| GET | `/deviceManagement/reports/cachedReportConfigurations` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementReportCachedReportConfiguration |
| GET | `/deviceManagement/reports/cachedReportConfigurations/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementReportCachedReportConfiguration |
| GET | `/deviceManagement/reports/exportJobs` | v1.0, beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgDeviceManagementReportExportJob, Get-MgBetaDeviceManagementReportExportJob |
| GET | `/deviceManagement/reports/exportJobs/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgDeviceManagementReportExportJob, Get-MgBetaDeviceManagementReportExportJob |
| POST | `/deviceManagement/reports/getCachedReport` | v1.0, beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Get-MgDeviceManagementReportCachedReport, Get-MgBetaDeviceManagementReportCachedReport |
| POST | `/deviceManagement/reports/getCompliancePolicyNonComplianceReport` | v1.0, beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Get-MgDeviceManagementReportCompliancePolicyNonComplianceReport, Get-MgBetaDeviceManagementReportCompliancePolicyNonComplianceReport |
| POST | `/deviceManagement/reports/getCompliancePolicyNonComplianceSummaryReport` | v1.0, beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Get-MgDeviceManagementReportCompliancePolicyNonComplianceSummaryReport, Get-MgBetaDeviceManagementReportCompliancePolicyNonComplianceSummaryReport |
| POST | `/deviceManagement/reports/getComplianceSettingNonComplianceReport` | v1.0, beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Get-MgDeviceManagementReportComplianceSettingNonComplianceReport, Get-MgBetaDeviceManagementReportComplianceSettingNonComplianceReport |
| POST | `/deviceManagement/reports/getConfigurationPolicyNonComplianceReport` | v1.0, beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Get-MgDeviceManagementReportConfigurationPolicyNonComplianceReport, Get-MgBetaDeviceManagementReportConfigurationPolicyNonComplianceReport |
| POST | `/deviceManagement/reports/getConfigurationPolicyNonComplianceSummaryReport` | v1.0, beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Get-MgDeviceManagementReportConfigurationPolicyNonComplianceSummaryReport, Get-MgBetaDeviceManagementReportConfigurationPolicyNonComplianceSummaryReport |
| POST | `/deviceManagement/reports/getConfigurationSettingNonComplianceReport` | v1.0, beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Get-MgDeviceManagementReportConfigurationSettingNonComplianceReport, Get-MgBetaDeviceManagementReportConfigurationSettingNonComplianceReport |
| POST | `/deviceManagement/reports/getDeviceManagementIntentPerSettingContributingProfiles` | v1.0, beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Get-MgDeviceManagementReportDeviceManagementIntentPerSettingContributingProfile, Get-MgBetaDeviceManagementReportDeviceManagementIntentPerSettingContributingProfile |
| POST | `/deviceManagement/reports/getDeviceManagementIntentSettingsReport` | v1.0, beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Get-MgDeviceManagementReportDeviceManagementIntentSettingReport, Get-MgBetaDeviceManagementReportDeviceManagementIntentSettingReport |
| POST | `/deviceManagement/reports/getDeviceNonComplianceReport` | v1.0, beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Get-MgDeviceManagementReportDeviceNonComplianceReport, Get-MgBetaDeviceManagementReportDeviceNonComplianceReport |
| POST | `/deviceManagement/reports/getDevicePoliciesComplianceReport` | v1.0, beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementReportDevicePolicyComplianceReport |
| POST | `/deviceManagement/reports/getDevicePolicySettingsComplianceReport` | v1.0, beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementReportDevicePolicySettingComplianceReport |
| POST | `/deviceManagement/reports/getDevicesStatusByPolicyPlatformComplianceReport` | v1.0, beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementReportDeviceStatusByPolicyPlatformComplianceReport |
| POST | `/deviceManagement/reports/getDevicesStatusBySettingReport` | v1.0, beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementReportDeviceStatusBySettingReport |
| POST | `/deviceManagement/reports/getDeviceStatusByCompliacePolicyReport` | v1.0, beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementReportDeviceStatusByCompliacePolicyReport |
| POST | `/deviceManagement/reports/getDeviceStatusByCompliancePolicySettingReport` | v1.0, beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementReportDeviceStatusByCompliancePolicySettingReport |
| POST | `/deviceManagement/reports/getDeviceStatusSummaryByCompliacePolicyReport` | v1.0, beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementReportDeviceStatusSummaryByCompliacePolicyReport |
| POST | `/deviceManagement/reports/getDeviceStatusSummaryByCompliancePolicySettingsReport` | v1.0, beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementReportDeviceStatusSummaryByCompliancePolicySettingReport |
| POST | `/deviceManagement/reports/getDevicesWithoutCompliancePolicyReport` | v1.0, beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Get-MgDeviceManagementReportDeviceWithoutCompliancePolicyReport, Get-MgBetaDeviceManagementReportDeviceWithoutCompliancePolicyReport |
| POST | `/deviceManagement/reports/getHistoricalReport` | v1.0, beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Get-MgDeviceManagementReportHistoricalReport, Get-MgBetaDeviceManagementReportHistoricalReport |
| POST | `/devicemanagement/reports/getmobileapplicationmanagementappconfigurationreport` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementReportMobileApplicationManagementAppConfigurationReport |
| POST | `/devicemanagement/reports/getmobileapplicationmanagementappregistrationsummaryreport` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementReportMobileApplicationManagementAppRegistrationSummaryReport |
| POST | `/deviceManagement/reports/getNoncompliantDevicesAndSettingsReport` | v1.0, beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Get-MgDeviceManagementReportNoncompliantDeviceAndSettingReport, Get-MgBetaDeviceManagementReportNoncompliantDeviceAndSettingReport |
| POST | `/deviceManagement/reports/getPolicyNonComplianceMetadata` | v1.0, beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Get-MgDeviceManagementReportPolicyNonComplianceMetadata, Get-MgBetaDeviceManagementReportPolicyNonComplianceMetadata |
| POST | `/deviceManagement/reports/getPolicyNonComplianceReport` | v1.0, beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Get-MgDeviceManagementReportPolicyNonComplianceReport, Get-MgBetaDeviceManagementReportPolicyNonComplianceReport |
| POST | `/deviceManagement/reports/getPolicyNonComplianceSummaryReport` | v1.0, beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Get-MgDeviceManagementReportPolicyNonComplianceSummaryReport, Get-MgBetaDeviceManagementReportPolicyNonComplianceSummaryReport |
| POST | `/deviceManagement/reports/getReportFilters` | v1.0, beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Get-MgDeviceManagementReportFilter, Get-MgBetaDeviceManagementReportFilter |
| POST | `/deviceManagement/reports/getSettingComplianceAggReport` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/reports/getSettingNonComplianceReport` | v1.0, beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Get-MgDeviceManagementReportSettingNonComplianceReport, Get-MgBetaDeviceManagementReportSettingNonComplianceReport |
| GET | `/deviceManagement/reports/reportSchedules` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/reports/reportSchedules/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/reports/retrieveAndroidWorkProfileDeviceMigrationStatuses` | beta | Application, Delegated |  |  | Get-MgBetaDeviceManagementReportAndroidWorkProfileDeviceMigrationStatus |
| POST | `/deviceManagement/reports/retrieveAppleDeviceOSUpdateStatus` | beta | Application, Delegated |  |  | Get-MgBetaDeviceManagementReportAppleDeviceOSUpdateStatus |
| POST | `/deviceManagement/reports/retrieveAppleOSUpdateFailures` | beta | Application, Delegated |  |  | Get-MgBetaDeviceManagementReportAppleOSUpdateFailure |
| POST | `/deviceManagement/reports/retrieveEnrollmentTimeGroupingFailureReport` | beta | Application, Delegated |  |  | Get-MgBetaDeviceManagementReportEnrollmentTimeGroupingFailureReport |
| GET | `/deviceManagement/windowsInformationProtectionAppLearningSummaries` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementWindowsInformationProtectionAppLearningSummary, Get-MgBetaDeviceManagementWindowsInformationProtectionAppLearningSummary |
| GET | `/deviceManagement/windowsInformationProtectionAppLearningSummaries/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementWindowsInformationProtectionAppLearningSummary, Get-MgBetaDeviceManagementWindowsInformationProtectionAppLearningSummary |
| GET | `/deviceManagement/windowsInformationProtectionNetworkLearningSummaries` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementWindowsInformationProtectionNetworkLearningSummary, Get-MgBetaDeviceManagementWindowsInformationProtectionNetworkLearningSummary |
| GET | `/deviceManagement/windowsInformationProtectionNetworkLearningSummaries/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementWindowsInformationProtectionNetworkLearningSummary, Get-MgBetaDeviceManagementWindowsInformationProtectionNetworkLearningSummary |
| GET | `/users` | v1.0, beta | Application, Delegated |  | User.Read.All (Application), User.ReadBasic.All (Delegated) | Get-MgUser, Get-MgBetaUser |
| GET | `/users/{id}` | v1.0, beta | Application, Delegated |  | User.Read.All (Application), User.Read (Delegated) | Get-MgUser, Get-MgBetaUser |
| GET | `/users/{id}/getManagedAppDiagnosticStatuses` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserManagedAppDiagnosticStatus, Get-MgBetaUserManagedAppDiagnosticStatus |
| GET | `/users/{id}/getManagedAppPolicies` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserManagedAppPolicy, Get-MgBetaUserManagedAppPolicy |
| GET | `/users/{id}/isManagedAppUserBlocked` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Test-MgBetaUserManagedAppUserBlocked |
| POST | `/users/{id}/wipeManagedAppRegistrationsByAzureAdDeviceId` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Clear-MgBetaUserManagedAppRegistrationByAzureAdDeviceId |
| GET | `/users/getManagedAppBlockedUsers` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaUserManagedAppBlockedUser |
| GET | `/users/microsoft.graph.AgentUser` | v1.0, beta | Application, Delegated |  | User.ReadBasic.All (Application) |  |

## Data it exposes

- [agentUser](https://learn.microsoft.com/graph/api/resources/agentuser?view=graph-rest-1.0)
- [androidForWorkApp](https://learn.microsoft.com/graph/api/resources/intune-apps-androidforworkapp?view=graph-rest-1.0)
- [androidForWorkMobileAppConfiguration](https://learn.microsoft.com/graph/api/resources/intune-apps-androidforworkmobileappconfiguration?view=graph-rest-1.0)
- [androidLobApp](https://learn.microsoft.com/graph/api/resources/intune-apps-androidlobapp?view=graph-rest-1.0)
- [androidManagedStoreApp](https://learn.microsoft.com/graph/api/resources/intune-apps-androidmanagedstoreapp?view=graph-rest-1.0)
- [androidManagedStoreAppConfiguration](https://learn.microsoft.com/graph/api/resources/intune-apps-androidmanagedstoreappconfiguration?view=graph-rest-1.0)
- [androidManagedStoreWebApp](https://learn.microsoft.com/graph/api/resources/intune-apps-androidmanagedstorewebapp?view=graph-rest-1.0)
- [androidStoreApp](https://learn.microsoft.com/graph/api/resources/intune-apps-androidstoreapp?view=graph-rest-1.0)
- [deviceAndAppManagementDeploymentAssignment](https://learn.microsoft.com/graph/api/resources/intune-apps-deviceandappmanagementdeploymentassignment?view=graph-rest-1.0)
- [deviceAndAppManagementPayloadAssignment](https://learn.microsoft.com/graph/api/resources/intune-apps-deviceandappmanagementpayloadassignment?view=graph-rest-1.0)
- [enterpriseCodeSigningCertificate](https://learn.microsoft.com/graph/api/resources/intune-apps-enterprisecodesigningcertificate?view=graph-rest-1.0)
- [iosiPadOSWebClip](https://learn.microsoft.com/graph/api/resources/intune-apps-iosipadoswebclip?view=graph-rest-1.0)
- [iosLobApp](https://learn.microsoft.com/graph/api/resources/intune-apps-ioslobapp?view=graph-rest-1.0)
- [iosLobAppProvisioningConfigurationAssignment](https://learn.microsoft.com/graph/api/resources/intune-apps-ioslobappprovisioningconfigurationassignment?view=graph-rest-1.0)
- [iosMobileAppConfiguration](https://learn.microsoft.com/graph/api/resources/intune-apps-iosmobileappconfiguration?view=graph-rest-1.0)
- [iosStoreApp](https://learn.microsoft.com/graph/api/resources/intune-apps-iosstoreapp?view=graph-rest-1.0)
- [iosVppApp](https://learn.microsoft.com/graph/api/resources/intune-apps-iosvppapp?view=graph-rest-1.0)
- [iosVppAppAssignedDeviceLicense](https://learn.microsoft.com/graph/api/resources/intune-apps-iosvppappassigneddevicelicense?view=graph-rest-1.0)
- [iosVppAppAssignedLicense](https://learn.microsoft.com/graph/api/resources/intune-apps-iosvppappassignedlicense?view=graph-rest-1.0)
- [iosVppAppAssignedUserLicense](https://learn.microsoft.com/graph/api/resources/intune-apps-iosvppappassigneduserlicense?view=graph-rest-1.0)
- [macOSDmgApp](https://learn.microsoft.com/graph/api/resources/intune-apps-macosdmgapp?view=graph-rest-1.0)
- [macOSLobApp](https://learn.microsoft.com/graph/api/resources/intune-apps-macoslobapp?view=graph-rest-1.0)
- [macOSMdatpApp](https://learn.microsoft.com/graph/api/resources/intune-apps-macosmdatpapp?view=graph-rest-1.0)
- [macOSMicrosoftDefenderApp](https://learn.microsoft.com/graph/api/resources/intune-apps-macosmicrosoftdefenderapp?view=graph-rest-1.0)
- [macOSMicrosoftEdgeApp](https://learn.microsoft.com/graph/api/resources/intune-apps-macosmicrosoftedgeapp?view=graph-rest-1.0)
- [macOSOfficeSuiteApp](https://learn.microsoft.com/graph/api/resources/intune-apps-macosofficesuiteapp?view=graph-rest-1.0)
- [macOSPkgApp](https://learn.microsoft.com/graph/api/resources/intune-apps-macospkgapp?view=graph-rest-1.0)
- [macOsVppApp](https://learn.microsoft.com/graph/api/resources/intune-apps-macosvppapp?view=graph-rest-1.0)
- [macOsVppAppAssignedLicense](https://learn.microsoft.com/graph/api/resources/intune-apps-macosvppappassignedlicense?view=graph-rest-1.0)
- [macOSWebClip](https://learn.microsoft.com/graph/api/resources/intune-apps-macoswebclip?view=graph-rest-1.0)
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
- [mobileAppInstallStatus](https://learn.microsoft.com/graph/api/resources/intune-apps-mobileappinstallstatus?view=graph-rest-1.0)
- [mobileAppInstallSummary](https://learn.microsoft.com/graph/api/resources/intune-apps-mobileappinstallsummary?view=graph-rest-1.0)
- [mobileAppProvisioningConfigGroupAssignment](https://learn.microsoft.com/graph/api/resources/intune-apps-mobileappprovisioningconfiggroupassignment?view=graph-rest-1.0)
- [mobileAppPublishingConstraints](https://learn.microsoft.com/graph/api/resources/intune-apps-mobileapppublishingconstraints?view=graph-rest-1.0)
- [mobileAppRelationship](https://learn.microsoft.com/graph/api/resources/intune-apps-mobileapprelationship?view=graph-rest-1.0)
- [mobileAppRelationshipState](https://learn.microsoft.com/graph/api/resources/intune-apps-mobileapprelationshipstate?view=graph-rest-1.0)
- [mobileAppSupersedence](https://learn.microsoft.com/graph/api/resources/intune-apps-mobileappsupersedence?view=graph-rest-1.0)
- [mobileContainedApp](https://learn.microsoft.com/graph/api/resources/intune-apps-mobilecontainedapp?view=graph-rest-1.0)
- [mobileLobApp](https://learn.microsoft.com/graph/api/resources/intune-apps-mobilelobapp?view=graph-rest-1.0)
- [officeSuiteApp](https://learn.microsoft.com/graph/api/resources/intune-apps-officesuiteapp?view=graph-rest-1.0)
- [userAppInstallStatus](https://learn.microsoft.com/graph/api/resources/intune-apps-userappinstallstatus?view=graph-rest-1.0)
- [webApp](https://learn.microsoft.com/graph/api/resources/intune-apps-webapp?view=graph-rest-1.0)
- [win32LobApp](https://learn.microsoft.com/graph/api/resources/intune-apps-win32lobapp?view=graph-rest-1.0)
- [win32LobAppInstallPowerShellScript](https://learn.microsoft.com/graph/api/resources/intune-apps-win32lobappinstallpowershellscript?view=graph-rest-1.0)
- [win32LobAppScript](https://learn.microsoft.com/graph/api/resources/intune-apps-win32lobappscript?view=graph-rest-1.0)
- [win32LobAppUninstallPowerShellScript](https://learn.microsoft.com/graph/api/resources/intune-apps-win32lobappuninstallpowershellscript?view=graph-rest-1.0)
- [windowsAppX](https://learn.microsoft.com/graph/api/resources/intune-apps-windowsappx?view=graph-rest-1.0)
- [intune-apps-windowsarchitecture](https://learn.microsoft.com/graph/api/resources/intune-apps-windowsarchitecture?view=graph-rest-1.0)
- [windowsAutoUpdateCatalogApp](https://learn.microsoft.com/graph/api/resources/intune-apps-windowsautoupdatecatalogapp?view=graph-rest-1.0)
- [windowsMicrosoftEdgeApp](https://learn.microsoft.com/graph/api/resources/intune-apps-windowsmicrosoftedgeapp?view=graph-rest-1.0)
- [windowsMobileMSI](https://learn.microsoft.com/graph/api/resources/intune-apps-windowsmobilemsi?view=graph-rest-1.0)
- [windowsPhone81AppX](https://learn.microsoft.com/graph/api/resources/intune-apps-windowsphone81appx?view=graph-rest-1.0)
- [windowsPhone81AppXBundle](https://learn.microsoft.com/graph/api/resources/intune-apps-windowsphone81appxbundle?view=graph-rest-1.0)
- [windowsPhone81StoreApp](https://learn.microsoft.com/graph/api/resources/intune-apps-windowsphone81storeapp?view=graph-rest-1.0)
- [windowsPhoneXAP](https://learn.microsoft.com/graph/api/resources/intune-apps-windowsphonexap?view=graph-rest-1.0)
- [windowsStoreApp](https://learn.microsoft.com/graph/api/resources/intune-apps-windowsstoreapp?view=graph-rest-1.0)
- [windowsUniversalAppX](https://learn.microsoft.com/graph/api/resources/intune-apps-windowsuniversalappx?view=graph-rest-1.0)
- [windowsUniversalAppXContainedApp](https://learn.microsoft.com/graph/api/resources/intune-apps-windowsuniversalappxcontainedapp?view=graph-rest-1.0)
- [windowsWebApp](https://learn.microsoft.com/graph/api/resources/intune-apps-windowswebapp?view=graph-rest-1.0)
- [winGetApp](https://learn.microsoft.com/graph/api/resources/intune-apps-wingetapp?view=graph-rest-1.0)
- [auditEvent](https://learn.microsoft.com/graph/api/resources/intune-auditing-auditevent?view=graph-rest-1.0)
- [deviceAppManagement](https://learn.microsoft.com/graph/api/resources/intune-books-deviceappmanagement?view=graph-rest-1.0)
- [deviceInstallState](https://learn.microsoft.com/graph/api/resources/intune-books-deviceinstallstate?view=graph-rest-1.0)
- [eBookInstallSummary](https://learn.microsoft.com/graph/api/resources/intune-books-ebookinstallsummary?view=graph-rest-1.0)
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
- [defaultManagedAppProtection](https://learn.microsoft.com/graph/api/resources/intune-mam-defaultmanagedappprotection?view=graph-rest-1.0)
- [deviceManagementConfigurationChoiceSettingCollectionDefinition](https://learn.microsoft.com/graph/api/resources/intune-mam-devicemanagementconfigurationchoicesettingcollectiondefinition?view=graph-rest-1.0)
- [deviceManagementConfigurationSetting](https://learn.microsoft.com/graph/api/resources/intune-mam-devicemanagementconfigurationsetting?view=graph-rest-1.0)
- [deviceManagementConfigurationSettingGroupCollectionDefinition](https://learn.microsoft.com/graph/api/resources/intune-mam-devicemanagementconfigurationsettinggroupcollectiondefinition?view=graph-rest-1.0)
- [deviceManagementConfigurationSimpleSettingCollectionDefinition](https://learn.microsoft.com/graph/api/resources/intune-mam-devicemanagementconfigurationsimplesettingcollectiondefinition?view=graph-rest-1.0)
- [deviceManagementReports](https://learn.microsoft.com/graph/api/resources/intune-mam-devicemanagementreports?view=graph-rest-1.0)
- [iosManagedAppProtection](https://learn.microsoft.com/graph/api/resources/intune-mam-iosmanagedappprotection?view=graph-rest-1.0)
- [iosManagedAppRegistration](https://learn.microsoft.com/graph/api/resources/intune-mam-iosmanagedappregistration?view=graph-rest-1.0)
- [managedAppConfiguration](https://learn.microsoft.com/graph/api/resources/intune-mam-managedappconfiguration?view=graph-rest-1.0)
- [managedAppDiagnosticStatus](https://learn.microsoft.com/graph/api/resources/intune-mam-managedappdiagnosticstatus?view=graph-rest-1.0)
- [managedAppLogCollectionRequest](https://learn.microsoft.com/graph/api/resources/intune-mam-managedapplogcollectionrequest?view=graph-rest-1.0)
- [managedAppOperation](https://learn.microsoft.com/graph/api/resources/intune-mam-managedappoperation?view=graph-rest-1.0)
- [managedAppPolicy](https://learn.microsoft.com/graph/api/resources/intune-mam-managedapppolicy?view=graph-rest-1.0)
- [managedAppPolicyDeploymentSummary](https://learn.microsoft.com/graph/api/resources/intune-mam-managedapppolicydeploymentsummary?view=graph-rest-1.0)
- [managedAppProtection](https://learn.microsoft.com/graph/api/resources/intune-mam-managedappprotection?view=graph-rest-1.0)
- [managedAppRegistration](https://learn.microsoft.com/graph/api/resources/intune-mam-managedappregistration?view=graph-rest-1.0)
- [managedAppStatus](https://learn.microsoft.com/graph/api/resources/intune-mam-managedappstatus?view=graph-rest-1.0)
- [managedAppStatusRaw](https://learn.microsoft.com/graph/api/resources/intune-mam-managedappstatusraw?view=graph-rest-1.0)
- [managedMobileApp](https://learn.microsoft.com/graph/api/resources/intune-mam-managedmobileapp?view=graph-rest-1.0)
- [mdmWindowsInformationProtectionPolicy](https://learn.microsoft.com/graph/api/resources/intune-mam-mdmwindowsinformationprotectionpolicy?view=graph-rest-1.0)
- [targetedManagedAppConfiguration](https://learn.microsoft.com/graph/api/resources/intune-mam-targetedmanagedappconfiguration?view=graph-rest-1.0)
- [targetedManagedAppPolicyAssignment](https://learn.microsoft.com/graph/api/resources/intune-mam-targetedmanagedapppolicyassignment?view=graph-rest-1.0)
- [targetedManagedAppProtection](https://learn.microsoft.com/graph/api/resources/intune-mam-targetedmanagedappprotection?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/intune-mam-user?view=graph-rest-1.0)
- [windowsInformationProtection](https://learn.microsoft.com/graph/api/resources/intune-mam-windowsinformationprotection?view=graph-rest-1.0)
- [windowsInformationProtectionAppLockerFile](https://learn.microsoft.com/graph/api/resources/intune-mam-windowsinformationprotectionapplockerfile?view=graph-rest-1.0)
- [windowsInformationProtectionDeviceRegistration](https://learn.microsoft.com/graph/api/resources/intune-mam-windowsinformationprotectiondeviceregistration?view=graph-rest-1.0)
- [windowsInformationProtectionPolicy](https://learn.microsoft.com/graph/api/resources/intune-mam-windowsinformationprotectionpolicy?view=graph-rest-1.0)
- [windowsInformationProtectionWipeAction](https://learn.microsoft.com/graph/api/resources/intune-mam-windowsinformationprotectionwipeaction?view=graph-rest-1.0)
- [windowsManagedAppProtection](https://learn.microsoft.com/graph/api/resources/intune-mam-windowsmanagedappprotection?view=graph-rest-1.0)
- [windowsManagedAppRegistration](https://learn.microsoft.com/graph/api/resources/intune-mam-windowsmanagedappregistration?view=graph-rest-1.0)
- [deviceAppManagement](https://learn.microsoft.com/graph/api/resources/intune-onboarding-deviceappmanagement?view=graph-rest-1.0)
- [vppToken](https://learn.microsoft.com/graph/api/resources/intune-onboarding-vpptoken?view=graph-rest-1.0)
- [appVulnerabilityManagedDevice](https://learn.microsoft.com/graph/api/resources/intune-partnerintegration-appvulnerabilitymanageddevice?view=graph-rest-1.0)
- [appVulnerabilityMobileApp](https://learn.microsoft.com/graph/api/resources/intune-partnerintegration-appvulnerabilitymobileapp?view=graph-rest-1.0)
- [appVulnerabilityTask](https://learn.microsoft.com/graph/api/resources/intune-partnerintegration-appvulnerabilitytask?view=graph-rest-1.0)
- [configManagerCollection](https://learn.microsoft.com/graph/api/resources/intune-partnerintegration-configmanagercollection?view=graph-rest-1.0)
- [configManagerPolicySummary](https://learn.microsoft.com/graph/api/resources/intune-partnerintegration-configmanagerpolicysummary?view=graph-rest-1.0)
- [deviceAppManagement](https://learn.microsoft.com/graph/api/resources/intune-partnerintegration-deviceappmanagement?view=graph-rest-1.0)
- [deviceAppManagementTask](https://learn.microsoft.com/graph/api/resources/intune-partnerintegration-deviceappmanagementtask?view=graph-rest-1.0)
- [securityConfigurationTask](https://learn.microsoft.com/graph/api/resources/intune-partnerintegration-securityconfigurationtask?view=graph-rest-1.0)
- [unmanagedDeviceDiscoveryTask](https://learn.microsoft.com/graph/api/resources/intune-partnerintegration-unmanageddevicediscoverytask?view=graph-rest-1.0)
- [vulnerableManagedDevice](https://learn.microsoft.com/graph/api/resources/intune-partnerintegration-vulnerablemanageddevice?view=graph-rest-1.0)
- [hasPayloadLinkResultItem](https://learn.microsoft.com/graph/api/resources/intune-policyset-haspayloadlinkresultitem?view=graph-rest-1.0)
- [deviceManagementCachedReportConfiguration](https://learn.microsoft.com/graph/api/resources/intune-reporting-devicemanagementcachedreportconfiguration?view=graph-rest-1.0)
- [deviceManagementExportJob](https://learn.microsoft.com/graph/api/resources/intune-reporting-devicemanagementexportjob?view=graph-rest-1.0)
- [deviceManagementReports](https://learn.microsoft.com/graph/api/resources/intune-reporting-devicemanagementreports?view=graph-rest-1.0)
- [deviceManagementReportSchedule](https://learn.microsoft.com/graph/api/resources/intune-reporting-devicemanagementreportschedule?view=graph-rest-1.0)
- [androidManagedAppProtection](https://learn.microsoft.com/graph/api/resources/intune-shared-androidmanagedappprotection?view=graph-rest-1.0)
- [deviceAppManagement](https://learn.microsoft.com/graph/api/resources/intune-shared-deviceappmanagement?view=graph-rest-1.0)
- [deviceManagementConfigurationChoiceSettingDefinition](https://learn.microsoft.com/graph/api/resources/intune-shared-devicemanagementconfigurationchoicesettingdefinition?view=graph-rest-1.0)
- [deviceManagementConfigurationRedirectSettingDefinition](https://learn.microsoft.com/graph/api/resources/intune-shared-devicemanagementconfigurationredirectsettingdefinition?view=graph-rest-1.0)
- [deviceManagementConfigurationSettingDefinition](https://learn.microsoft.com/graph/api/resources/intune-shared-devicemanagementconfigurationsettingdefinition?view=graph-rest-1.0)
- [deviceManagementConfigurationSettingGroupDefinition](https://learn.microsoft.com/graph/api/resources/intune-shared-devicemanagementconfigurationsettinggroupdefinition?view=graph-rest-1.0)
- [deviceManagementConfigurationSimpleSettingDefinition](https://learn.microsoft.com/graph/api/resources/intune-shared-devicemanagementconfigurationsimplesettingdefinition?view=graph-rest-1.0)
- [iosLobAppProvisioningConfiguration](https://learn.microsoft.com/graph/api/resources/intune-shared-ioslobappprovisioningconfiguration?view=graph-rest-1.0)
- [iosManagedAppProtection](https://learn.microsoft.com/graph/api/resources/intune-shared-iosmanagedappprotection?view=graph-rest-1.0)
- [mdmWindowsInformationProtectionPolicy](https://learn.microsoft.com/graph/api/resources/intune-shared-mdmwindowsinformationprotectionpolicy?view=graph-rest-1.0)
- [mobileApp](https://learn.microsoft.com/graph/api/resources/intune-shared-mobileapp?view=graph-rest-1.0)
- [targetedManagedAppConfiguration](https://learn.microsoft.com/graph/api/resources/intune-shared-targetedmanagedappconfiguration?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/intune-shared-user?view=graph-rest-1.0)
- [deviceAppManagement](https://learn.microsoft.com/graph/api/resources/intune-unlock-deviceappmanagement?view=graph-rest-1.0)
- [windowsDefenderApplicationControlSupplementalPolicy](https://learn.microsoft.com/graph/api/resources/intune-unlock-windowsdefenderapplicationcontrolsupplementalpolicy?view=graph-rest-1.0)
- [windowsDefenderApplicationControlSupplementalPolicyAssignment](https://learn.microsoft.com/graph/api/resources/intune-unlock-windowsdefenderapplicationcontrolsupplementalpolicyassignment?view=graph-rest-1.0)
- [windowsDefenderApplicationControlSupplementalPolicyDeploymentStatus](https://learn.microsoft.com/graph/api/resources/intune-unlock-windowsdefenderapplicationcontrolsupplementalpolicydeploymentstatus?view=graph-rest-1.0)
- [windowsDefenderApplicationControlSupplementalPolicyDeploymentSummary](https://learn.microsoft.com/graph/api/resources/intune-unlock-windowsdefenderapplicationcontrolsupplementalpolicydeploymentsummary?view=graph-rest-1.0)
- [windowsInformationProtectionAppLearningSummary](https://learn.microsoft.com/graph/api/resources/intune-wip-windowsinformationprotectionapplearningsummary?view=graph-rest-1.0)
- [windowsInformationProtectionNetworkLearningSummary](https://learn.microsoft.com/graph/api/resources/intune-wip-windowsinformationprotectionnetworklearningsummary?view=graph-rest-1.0)
