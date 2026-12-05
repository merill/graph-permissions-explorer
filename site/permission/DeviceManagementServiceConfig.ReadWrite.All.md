# DeviceManagementServiceConfig.ReadWrite.All

> Allows the app to read and write Microsoft Intune service properties including device enrollment and third party service connection configuration.

Source: https://graphpermissions.merill.net/permission/DeviceManagementServiceConfig.ReadWrite.All.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Read and write Microsoft Intune configuration
- Description: Allows the app to read and write Microsoft Intune service properties including device enrollment and third party service connection configuration, without a signed-in user.
- ID: 5ac13192-7ace-4fcf-b828-1a26f28068ee
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write Microsoft Intune configuration
- Description: Allows the app to read and write Microsoft Intune service properties including device enrollment and third party service connection configuration.
- ID: 662ed50a-ac44-4eef-ad86-62eed9be2a29
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## Notes

Using the Microsoft Graph APIs to configure Intune controls and policies still requires that the Intune service is [correctly licensed](https://docs.microsoft.com/mem/intune/fundamentals/licenses) by the customer.

These permissions aren't supported for personal Microsoft accounts.

## APIs (317)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/createremotehelpsessionresponse` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/createremotehelpsessionresponse` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/createremotehelpsessionresponse/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/createremotehelpsessionresponse/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/createremotehelpsessionresponse/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceAppManagement/sideLoadingKeys` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceAppManagement/sideLoadingKeys` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceAppManagement/sideLoadingKeys/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/deviceAppManagement/sideLoadingKeys/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/deviceAppManagement/sideLoadingKeys/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceAppManagement/vppTokens` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementVppToken, Get-MgBetaDeviceAppManagementVppToken |
| POST | `/deviceAppManagement/vppTokens` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgDeviceAppManagementVppToken, New-MgBetaDeviceAppManagementVppToken |
| GET | `/deviceAppManagement/vppTokens/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementVppToken, Get-MgBetaDeviceAppManagementVppToken |
| PATCH | `/deviceAppManagement/vppTokens/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDeviceAppManagementVppToken, Update-MgBetaDeviceAppManagementVppToken |
| DELETE | `/deviceAppManagement/vppTokens/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgDeviceAppManagementVppToken, Remove-MgBetaDeviceAppManagementVppToken |
| POST | `/deviceAppManagement/vppTokens/{id}/revokeLicenses` | beta | Application, Delegated | Application, Delegated |  | Revoke-MgBetaDeviceAppManagementVppTokenLicense |
| POST | `/deviceAppManagement/vppTokens/{id}/syncLicenses` | v1.0, beta | Application, Delegated | Application, Delegated |  | Sync-MgDeviceAppManagementVppTokenLicense, Sync-MgBetaDeviceAppManagementVppTokenLicense |
| GET | `/deviceAppManagement/vppTokens/getLicensesForApp` | beta | Application, Delegated |  | DeviceManagementServiceConfig.Read.All (Application) |  |
| POST | `/deviceAppManagement/vppTokens/syncLicenseCounts` | beta | Application, Delegated | Application, Delegated |  | Sync-MgBetaDeviceAppManagementVppTokenLicenseCount |
| GET | `/devicemanagement` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceManagement, Get-MgBetaDeviceManagement |
| PATCH | `/devicemanagement` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Update-MgDeviceManagement, Update-MgBetaDeviceManagement |
| GET | `/deviceManagement/applePushNotificationCertificate` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementApplePushNotificationCertificate, Get-MgBetaDeviceManagementApplePushNotificationCertificate |
| PATCH | `/deviceManagement/applePushNotificationCertificate` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDeviceManagementApplePushNotificationCertificate, Update-MgBetaDeviceManagementApplePushNotificationCertificate |
| GET | `/deviceManagement/applePushNotificationCertificate/downloadApplePushNotificationCertificateSigningRequest` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgDownloadDeviceManagementApplePushNotificationCertificateApplePushNotificationCertificateSigningRequest |
| POST | `/deviceManagement/applePushNotificationCertificate/generateApplePushNotificationCertificateSigningRequest` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/appleUserInitiatedEnrollmentProfiles` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementAppleUserInitiatedEnrollmentProfile |
| POST | `/deviceManagement/appleUserInitiatedEnrollmentProfiles` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaDeviceManagementAppleUserInitiatedEnrollmentProfile |
| GET | `/deviceManagement/appleUserInitiatedEnrollmentProfiles/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementAppleUserInitiatedEnrollmentProfile |
| PATCH | `/deviceManagement/appleUserInitiatedEnrollmentProfiles/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaDeviceManagementAppleUserInitiatedEnrollmentProfile |
| DELETE | `/deviceManagement/appleUserInitiatedEnrollmentProfiles/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaDeviceManagementAppleUserInitiatedEnrollmentProfile |
| GET | `/deviceManagement/appleUserInitiatedEnrollmentProfiles/{id}/assignments` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementAppleUserInitiatedEnrollmentProfileAssignment |
| POST | `/deviceManagement/appleUserInitiatedEnrollmentProfiles/{id}/assignments` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaDeviceManagementAppleUserInitiatedEnrollmentProfileAssignment |
| GET | `/deviceManagement/appleUserInitiatedEnrollmentProfiles/{id}/assignments/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementAppleUserInitiatedEnrollmentProfileAssignment |
| PATCH | `/deviceManagement/appleUserInitiatedEnrollmentProfiles/{id}/assignments/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaDeviceManagementAppleUserInitiatedEnrollmentProfileAssignment |
| DELETE | `/deviceManagement/appleUserInitiatedEnrollmentProfiles/{id}/assignments/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaDeviceManagementAppleUserInitiatedEnrollmentProfileAssignment |
| POST | `/deviceManagement/appleUserInitiatedEnrollmentProfiles/{id}/setPriority` | beta | Application, Delegated | Application, Delegated |  | Set-MgBetaDeviceManagementAppleUserInitiatedEnrollmentProfilePriority |
| POST | `/deviceManagement/cartToClassAssociations` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | New-MgBetaDeviceManagementCartToClassAssociation |
| PATCH | `/deviceManagement/cartToClassAssociations/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | Update-MgBetaDeviceManagementCartToClassAssociation |
| DELETE | `/deviceManagement/cartToClassAssociations/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | Remove-MgBetaDeviceManagementCartToClassAssociation |
| POST | `/deviceManagement/comanagedDevices/{id}/sendCustomNotificationToCompanyPortal` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | Send-MgBetaDeviceManagementComanagedDeviceCustomNotificationToCompanyPortal |
| GET | `/deviceManagement/complianceManagementPartners` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementComplianceManagementPartner, Get-MgBetaDeviceManagementComplianceManagementPartner |
| POST | `/deviceManagement/complianceManagementPartners` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgDeviceManagementComplianceManagementPartner, New-MgBetaDeviceManagementComplianceManagementPartner |
| GET | `/deviceManagement/complianceManagementPartners/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementComplianceManagementPartner, Get-MgBetaDeviceManagementComplianceManagementPartner |
| PATCH | `/deviceManagement/complianceManagementPartners/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDeviceManagementComplianceManagementPartner, Update-MgBetaDeviceManagementComplianceManagementPartner |
| DELETE | `/deviceManagement/complianceManagementPartners/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgDeviceManagementComplianceManagementPartner, Remove-MgBetaDeviceManagementComplianceManagementPartner |
| GET | `/deviceManagement/conditionalAccessSettings` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementConditionalAccessSetting, Get-MgBetaDeviceManagementConditionalAccessSetting |
| PATCH | `/deviceManagement/conditionalAccessSettings` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDeviceManagementConditionalAccessSetting, Update-MgBetaDeviceManagementConditionalAccessSetting |
| GET | `/deviceManagement/dataSharingConsents` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementDataSharingConsent |
| POST | `/deviceManagement/dataSharingConsents` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaDeviceManagementDataSharingConsent |
| GET | `/deviceManagement/dataSharingConsents/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementDataSharingConsent |
| PATCH | `/deviceManagement/dataSharingConsents/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaDeviceManagementDataSharingConsent |
| DELETE | `/deviceManagement/dataSharingConsents/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaDeviceManagementDataSharingConsent |
| POST | `/deviceManagement/dataSharingConsents/{id}/consentToDataSharing` | beta | Application, Delegated | Application, Delegated |  | Invoke-MgBetaConsentDeviceManagementDataSharingConsentToDataSharing |
| GET | `/deviceManagement/depOnboardingSettings` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementDepOnboardingSetting |
| POST | `/deviceManagement/depOnboardingSettings` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaDeviceManagementDepOnboardingSetting |
| GET | `/deviceManagement/depOnboardingSettings/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementDepOnboardingSetting |
| PATCH | `/deviceManagement/depOnboardingSettings/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaDeviceManagementDepOnboardingSetting |
| DELETE | `/deviceManagement/depOnboardingSettings/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaDeviceManagementDepOnboardingSetting |
| GET | `/deviceManagement/depOnboardingSettings/{id}/defaultIosEnrollmentProfile` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementDepOnboardingSettingDefaultIoEnrollmentProfile |
| PATCH | `/deviceManagement/depOnboardingSettings/{id}/defaultIosEnrollmentProfile` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/deviceManagement/depOnboardingSettings/{id}/defaultIosEnrollmentProfile` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/depOnboardingSettings/{id}/defaultMacOsEnrollmentProfile` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementDepOnboardingSettingDefaultMacOSEnrollmentProfile |
| PATCH | `/deviceManagement/depOnboardingSettings/{id}/defaultMacOsEnrollmentProfile` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/deviceManagement/depOnboardingSettings/{id}/defaultMacOsEnrollmentProfile` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/depOnboardingSettings/{id}/defaultTvOSEnrollmentProfile` | beta | Application, Delegated |  |  | Get-MgBetaDeviceManagementDepOnboardingSettingDefaultTvOSEnrollmentProfile |
| PATCH | `/deviceManagement/depOnboardingSettings/{id}/defaultTvOSEnrollmentProfile` | beta | Application, Delegated |  |  |  |
| DELETE | `/deviceManagement/depOnboardingSettings/{id}/defaultTvOSEnrollmentProfile` | beta | Application, Delegated |  |  |  |
| GET | `/deviceManagement/depOnboardingSettings/{id}/defaultVisionOSEnrollmentProfile` | beta | Application, Delegated |  |  | Get-MgBetaDeviceManagementDepOnboardingSettingDefaultVisionOSEnrollmentProfile |
| PATCH | `/deviceManagement/depOnboardingSettings/{id}/defaultVisionOSEnrollmentProfile` | beta | Application, Delegated |  |  |  |
| DELETE | `/deviceManagement/depOnboardingSettings/{id}/defaultVisionOSEnrollmentProfile` | beta | Application, Delegated |  |  |  |
| GET | `/deviceManagement/depOnboardingSettings/{id}/enrollmentProfiles` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementDepOnboardingSettingEnrollmentProfile |
| POST | `/deviceManagement/depOnboardingSettings/{id}/enrollmentProfiles` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaDeviceManagementDepOnboardingSettingEnrollmentProfile |
| GET | `/deviceManagement/depOnboardingSettings/{id}/enrollmentProfiles/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementDepOnboardingSettingEnrollmentProfile |
| PATCH | `/deviceManagement/depOnboardingSettings/{id}/enrollmentProfiles/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaDeviceManagementDepOnboardingSettingEnrollmentProfile |
| DELETE | `/deviceManagement/depOnboardingSettings/{id}/enrollmentProfiles/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaDeviceManagementDepOnboardingSettingEnrollmentProfile |
| GET | `/deviceManagement/depOnboardingSettings/{id}/enrollmentProfiles/{id}/exportMobileConfig` | beta | Application, Delegated |  | DeviceManagementServiceConfig.Read.All (Application) | Export-MgBetaDeviceManagementDepOnboardingSettingEnrollmentProfileMobileConfig |
| POST | `/deviceManagement/depOnboardingSettings/{id}/enrollmentProfiles/{id}/setDefaultProfile` | beta | Application, Delegated | Application, Delegated |  | Set-MgBetaDeviceManagementDepOnboardingSettingEnrollmentProfileDefaultProfile |
| POST | `/deviceManagement/depOnboardingSettings/{id}/enrollmentProfiles/{id}/updateDeviceProfileAssignment` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaDeviceManagementDepOnboardingSettingEnrollmentProfileDeviceProfileAssignment |
| POST | `/deviceManagement/depOnboardingSettings/{id}/generateEncryptionPublicKey` | beta | Application, Delegated |  | DeviceManagementServiceConfig.Read.All (Application) | New-MgBetaDeviceManagementDepOnboardingSettingEncryptionPublicKey |
| GET | `/deviceManagement/depOnboardingSettings/{id}/getEncryptionPublicKey` | beta | Application, Delegated |  | DeviceManagementServiceConfig.Read.All (Application) | Get-MgBetaDeviceManagementDepOnboardingSettingEncryptionPublicKey |
| GET | `/deviceManagement/depOnboardingSettings/{id}/importedAppleDeviceIdentities` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementDepOnboardingSettingImportedAppleDeviceIdentity |
| POST | `/deviceManagement/depOnboardingSettings/{id}/importedAppleDeviceIdentities` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaDeviceManagementDepOnboardingSettingImportedAppleDeviceIdentity |
| GET | `/deviceManagement/depOnboardingSettings/{id}/importedAppleDeviceIdentities/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementDepOnboardingSettingImportedAppleDeviceIdentity |
| PATCH | `/deviceManagement/depOnboardingSettings/{id}/importedAppleDeviceIdentities/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaDeviceManagementDepOnboardingSettingImportedAppleDeviceIdentity |
| DELETE | `/deviceManagement/depOnboardingSettings/{id}/importedAppleDeviceIdentities/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaDeviceManagementDepOnboardingSettingImportedAppleDeviceIdentity |
| POST | `/deviceManagement/depOnboardingSettings/{id}/importedAppleDeviceIdentities/importAppleDeviceIdentityList` | beta | Application, Delegated | Application, Delegated |  | Import-MgBetaDeviceManagementDepOnboardingSettingImportedAppleDeviceIdentityAppleDeviceIdentityList |
| POST | `/deviceManagement/depOnboardingSettings/{id}/shareForSchoolDataSyncService` | beta | Application, Delegated | Application, Delegated |  | Invoke-MgBetaShareDeviceManagementDepOnboardingSettingForSchoolDataSyncService |
| POST | `/deviceManagement/depOnboardingSettings/{id}/syncWithAppleDeviceEnrollmentProgram` | beta | Application, Delegated | Application, Delegated |  | Sync-MgBetaDeviceManagementDepOnboardingSettingWithAppleDeviceEnrollmentProgram |
| POST | `/deviceManagement/depOnboardingSettings/{id}/unshareForSchoolDataSyncService` | beta | Application, Delegated | Application, Delegated |  | Invoke-MgBetaGraphDeviceManagementDepOnboardingSetting |
| POST | `/deviceManagement/depOnboardingSettings/{id}/uploadDepToken` | beta | Application, Delegated | Application, Delegated |  | Invoke-MgBetaUploadDeviceManagementDepOnboardingSettingDepToken |
| GET | `/deviceManagement/depOnboardingSettings/getExpiringVppTokenCount` | beta | Application, Delegated |  | DeviceManagementServiceConfig.Read.All (Application) |  |
| GET | `/deviceManagement/derivedCredentials` | beta | Application, Delegated |  |  | Get-MgBetaDeviceManagementDerivedCredential |
| POST | `/deviceManagement/derivedCredentials` | beta | Application, Delegated |  |  | New-MgBetaDeviceManagementDerivedCredential |
| GET | `/deviceManagement/derivedCredentials/{id}` | beta | Application, Delegated |  |  | Get-MgBetaDeviceManagementDerivedCredential |
| PATCH | `/deviceManagement/derivedCredentials/{id}` | beta | Application, Delegated |  |  | Update-MgBetaDeviceManagementDerivedCredential |
| DELETE | `/deviceManagement/derivedCredentials/{id}` | beta | Application, Delegated |  |  | Remove-MgBetaDeviceManagementDerivedCredential |
| POST | `/deviceManagement/deviceComplianceScripts/{id}/deviceRunStates/{id}/managedDevice/sendCustomNotificationToCompanyPortal` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/deviceManagement/deviceConfigurations/{id}` | beta |  |  |  | Get-MgBetaDeviceManagementDeviceConfiguration |
| PATCH | `/deviceManagement/deviceConfigurations/{id}` | beta |  |  |  | Update-MgBetaDeviceManagementDeviceConfiguration |
| GET | `/deviceManagement/deviceConfigurations/{id}/groupAssignments/{id}/deviceConfiguration` | beta |  |  |  | Get-MgBetaDeviceManagementDeviceConfigurationGroupAssignmentDeviceConfiguration |
| PATCH | `/deviceManagement/deviceConfigurations/{id}/groupAssignments/{id}/deviceConfiguration` | beta |  |  |  |  |
| GET | `/deviceManagement/deviceConfigurations/{id}/microsoft.graph.windowsDomainJoinConfiguration/networkAccessConfigurations/{id}` | beta |  |  |  |  |
| PATCH | `/deviceManagement/deviceConfigurations/{id}/microsoft.graph.windowsDomainJoinConfiguration/networkAccessConfigurations/{id}` | beta |  |  |  |  |
| GET | `/deviceManagement/deviceEnrollmentConfigurations` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementDeviceEnrollmentConfiguration, Get-MgBetaDeviceManagementDeviceEnrollmentConfiguration |
| POST | `/deviceManagement/deviceEnrollmentConfigurations` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgDeviceManagementDeviceEnrollmentConfiguration, New-MgBetaDeviceManagementDeviceEnrollmentConfiguration |
| GET | `/deviceManagement/deviceEnrollmentConfigurations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementDeviceEnrollmentConfiguration, Get-MgBetaDeviceManagementDeviceEnrollmentConfiguration |
| PATCH | `/deviceManagement/deviceEnrollmentConfigurations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDeviceManagementDeviceEnrollmentConfiguration, Update-MgBetaDeviceManagementDeviceEnrollmentConfiguration |
| DELETE | `/deviceManagement/deviceEnrollmentConfigurations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgDeviceManagementDeviceEnrollmentConfiguration, Remove-MgBetaDeviceManagementDeviceEnrollmentConfiguration |
| POST | `/deviceManagement/deviceEnrollmentConfigurations/{id}/assign` | v1.0, beta | Application, Delegated | Application, Delegated |  | Set-MgDeviceManagementDeviceEnrollmentConfiguration, Set-MgBetaDeviceManagementDeviceEnrollmentConfiguration |
| GET | `/deviceManagement/deviceEnrollmentConfigurations/{id}/assignments` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementDeviceEnrollmentConfigurationAssignment, Get-MgBetaDeviceManagementDeviceEnrollmentConfigurationAssignment |
| POST | `/deviceManagement/deviceEnrollmentConfigurations/{id}/assignments` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgDeviceManagementDeviceEnrollmentConfigurationAssignment, New-MgBetaDeviceManagementDeviceEnrollmentConfigurationAssignment |
| GET | `/deviceManagement/deviceEnrollmentConfigurations/{id}/assignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementDeviceEnrollmentConfigurationAssignment, Get-MgBetaDeviceManagementDeviceEnrollmentConfigurationAssignment |
| PATCH | `/deviceManagement/deviceEnrollmentConfigurations/{id}/assignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDeviceManagementDeviceEnrollmentConfigurationAssignment, Update-MgBetaDeviceManagementDeviceEnrollmentConfigurationAssignment |
| DELETE | `/deviceManagement/deviceEnrollmentConfigurations/{id}/assignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgDeviceManagementDeviceEnrollmentConfigurationAssignment, Remove-MgBetaDeviceManagementDeviceEnrollmentConfigurationAssignment |
| POST | `/deviceManagement/deviceEnrollmentConfigurations/{id}/setPriority` | v1.0, beta | Application, Delegated | Application, Delegated |  | Set-MgDeviceManagementDeviceEnrollmentConfigurationPriority, Set-MgBetaDeviceManagementDeviceEnrollmentConfigurationPriority |
| POST | `/deviceManagement/deviceEnrollmentConfigurations/createEnrollmentNotificationConfiguration` | beta | Application, Delegated |  | DeviceManagementServiceConfig.Read.All (Application) | New-MgBetaDeviceManagementDeviceEnrollmentConfigurationEnrollmentNotificationConfiguration |
| POST | `/deviceManagement/deviceEnrollmentConfigurations/hasPayloadLinks` | beta | Application, Delegated |  |  | Invoke-MgBetaHasDeviceManagementDeviceEnrollmentConfigurationPayloadLink |
| POST | `/deviceManagement/deviceHealthScripts/{id}/deviceRunStates/{id}/managedDevice/sendCustomNotificationToCompanyPortal` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/deviceManagement/deviceManagementPartners` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementPartner, Get-MgBetaDeviceManagementPartner |
| POST | `/deviceManagement/deviceManagementPartners` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgDeviceManagementPartner, New-MgBetaDeviceManagementPartner |
| GET | `/deviceManagement/deviceManagementPartners/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementPartner, Get-MgBetaDeviceManagementPartner |
| PATCH | `/deviceManagement/deviceManagementPartners/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDeviceManagementPartner, Update-MgBetaDeviceManagementPartner |
| DELETE | `/deviceManagement/deviceManagementPartners/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgDeviceManagementPartner, Remove-MgBetaDeviceManagementPartner |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/detectedApps/{id}/managedDevices/{id}/sendCustomNotificationToCompanyPortal` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/sendCustomNotificationToCompanyPortal` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/users/{id}/managedDevices/{id}/sendCustomNotificationToCompanyPortal` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| POST | `/deviceManagement/enableAndroidDeviceAdministratorEnrollment` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/enableEndpointPrivilegeManagement` | beta | Application, Delegated |  |  |  |
| POST | `/deviceManagement/enableLegacyPcManagement` | beta | Application, Delegated |  |  |  |
| POST | `/deviceManagement/enableTenantAndroidPersonalWorkProfileWebEnrollmentSetting` | beta | Application, Delegated |  |  |  |
| POST | `/deviceManagement/enableTenantPerPermissionsScopeTagSetting` | beta | Application, Delegated |  |  |  |
| POST | `/deviceManagement/enableUnlicensedAdminstrators` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/exchangeConnectors` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementExchangeConnector, Get-MgBetaDeviceManagementExchangeConnector |
| POST | `/deviceManagement/exchangeConnectors` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgDeviceManagementExchangeConnector, New-MgBetaDeviceManagementExchangeConnector |
| GET | `/deviceManagement/exchangeConnectors/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementExchangeConnector, Get-MgBetaDeviceManagementExchangeConnector |
| PATCH | `/deviceManagement/exchangeConnectors/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDeviceManagementExchangeConnector, Update-MgBetaDeviceManagementExchangeConnector |
| DELETE | `/deviceManagement/exchangeConnectors/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgDeviceManagementExchangeConnector, Remove-MgBetaDeviceManagementExchangeConnector |
| POST | `/deviceManagement/exchangeConnectors/{id}/sync` | v1.0, beta | Application, Delegated | Application, Delegated |  | Sync-MgDeviceManagementExchangeConnector |
| GET | `/deviceManagement/exchangeOnPremisesPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementExchangeOnPremisePolicy |
| PATCH | `/deviceManagement/exchangeOnPremisesPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaDeviceManagementExchangeOnPremisePolicy |
| GET | `/deviceManagement/exchangeOnPremisesPolicy` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/deviceManagement/exchangeOnPremisesPolicy` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/exchangeOnPremisesPolicy/conditionalAccessSettings` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/deviceManagement/exchangeOnPremisesPolicy/conditionalAccessSettings` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devicemanagement/getallowedremoteassistanceactions` | beta | Application, Delegated |  | DeviceManagementServiceConfig.Read.All (Application) |  |
| GET | `/deviceManagement/getSuggestedEnrollmentLimit` | beta | Application, Delegated |  | DeviceManagementServiceConfig.Read.All (Application) |  |
| GET | `/deviceManagement/importedDeviceIdentities` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementImportedDeviceIdentity |
| POST | `/deviceManagement/importedDeviceIdentities` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaDeviceManagementImportedDeviceIdentity |
| GET | `/deviceManagement/importedDeviceIdentities/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementImportedDeviceIdentity |
| PATCH | `/deviceManagement/importedDeviceIdentities/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaDeviceManagementImportedDeviceIdentity |
| DELETE | `/deviceManagement/importedDeviceIdentities/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaDeviceManagementImportedDeviceIdentity |
| POST | `/deviceManagement/importedDeviceIdentities/importDeviceIdentityList` | beta | Application, Delegated | Application, Delegated |  | Import-MgBetaDeviceManagementImportedDeviceIdentityList |
| POST | `/deviceManagement/importedDeviceIdentities/searchExistingIdentities` | beta | Application, Delegated |  | DeviceManagementServiceConfig.Read.All (Application) | Search-MgBetaDeviceManagementImportedDeviceIdentityExistingIdentity |
| GET | `/deviceManagement/importedWindowsAutopilotDeviceIdentities` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementImportedWindowsAutopilotDeviceIdentity, Get-MgBetaDeviceManagementImportedWindowsAutopilotDeviceIdentity |
| POST | `/deviceManagement/importedWindowsAutopilotDeviceIdentities` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgDeviceManagementImportedWindowsAutopilotDeviceIdentity, New-MgBetaDeviceManagementImportedWindowsAutopilotDeviceIdentity |
| GET | `/deviceManagement/importedWindowsAutopilotDeviceIdentities/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementImportedWindowsAutopilotDeviceIdentity, Get-MgBetaDeviceManagementImportedWindowsAutopilotDeviceIdentity |
| DELETE | `/deviceManagement/importedWindowsAutopilotDeviceIdentities/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgDeviceManagementImportedWindowsAutopilotDeviceIdentity, Remove-MgBetaDeviceManagementImportedWindowsAutopilotDeviceIdentity |
| POST | `/deviceManagement/importedWindowsAutopilotDeviceIdentities/import` | v1.0, beta | Application, Delegated | Application, Delegated |  | Import-MgDeviceManagementImportedWindowsAutopilotDeviceIdentity, Import-MgBetaDeviceManagementImportedWindowsAutopilotDeviceIdentity |
| GET | `/deviceManagement/intuneBrandingProfiles` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceManagementIntuneBrandingProfile |
| POST | `/deviceManagement/intuneBrandingProfiles` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | New-MgBetaDeviceManagementIntuneBrandingProfile |
| GET | `/deviceManagement/intuneBrandingProfiles/{id}` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceManagementIntuneBrandingProfile |
| DELETE | `/deviceManagement/intuneBrandingProfiles/{id}` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Remove-MgBetaDeviceManagementIntuneBrandingProfile |
| POST | `/deviceManagement/intuneBrandingProfiles/{id}/assign` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) |  |
| GET | `/deviceManagement/intuneBrandingProfiles/{id}/assignments` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceManagementIntuneBrandingProfileAssignment |
| GET | `/deviceManagement/intuneBrandingProfiles/{id}/assignments/{id}` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceManagementIntuneBrandingProfileAssignment |
| POST | `/deviceManagement/managedDevices/{id}/sendCustomNotificationToCompanyPortal` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | Send-MgBetaDeviceManagementManagedDeviceCustomNotificationToCompanyPortal |
| GET | `/deviceManagement/mobileThreatDefenseConnectors` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementMobileThreatDefenseConnector, Get-MgBetaDeviceManagementMobileThreatDefenseConnector |
| POST | `/deviceManagement/mobileThreatDefenseConnectors` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgDeviceManagementMobileThreatDefenseConnector, New-MgBetaDeviceManagementMobileThreatDefenseConnector |
| GET | `/deviceManagement/mobileThreatDefenseConnectors/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementMobileThreatDefenseConnector, Get-MgBetaDeviceManagementMobileThreatDefenseConnector |
| PATCH | `/deviceManagement/mobileThreatDefenseConnectors/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDeviceManagementMobileThreatDefenseConnector, Update-MgBetaDeviceManagementMobileThreatDefenseConnector |
| DELETE | `/deviceManagement/mobileThreatDefenseConnectors/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgDeviceManagementMobileThreatDefenseConnector, Remove-MgBetaDeviceManagementMobileThreatDefenseConnector |
| PATCH | `/deviceManagement/ndesConnectors/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | Update-MgBetaDeviceManagementNdeConnector |
| DELETE | `/deviceManagement/ndesConnectors/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | Remove-MgBetaDeviceManagementNdeConnector |
| GET | `/devicemanagement/notificationmessagetemplates` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementNotificationMessageTemplate, Get-MgBetaDeviceManagementNotificationMessageTemplate |
| POST | `/devicemanagement/notificationmessagetemplates` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgDeviceManagementNotificationMessageTemplate, New-MgBetaDeviceManagementNotificationMessageTemplate |
| GET | `/devicemanagement/notificationmessagetemplates/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementNotificationMessageTemplate, Get-MgBetaDeviceManagementNotificationMessageTemplate |
| PATCH | `/devicemanagement/notificationmessagetemplates/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDeviceManagementNotificationMessageTemplate, Update-MgBetaDeviceManagementNotificationMessageTemplate |
| DELETE | `/devicemanagement/notificationmessagetemplates/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgDeviceManagementNotificationMessageTemplate, Remove-MgBetaDeviceManagementNotificationMessageTemplate |
| GET | `/devicemanagement/notificationmessagetemplates/{id}/localizednotificationmessages` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementNotificationMessageTemplateLocalizedNotificationMessage, Get-MgBetaDeviceManagementNotificationMessageTemplateLocalizedNotificationMessage |
| POST | `/devicemanagement/notificationmessagetemplates/{id}/localizednotificationmessages` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgDeviceManagementNotificationMessageTemplateLocalizedNotificationMessage, New-MgBetaDeviceManagementNotificationMessageTemplateLocalizedNotificationMessage |
| GET | `/devicemanagement/notificationmessagetemplates/{id}/localizednotificationmessages/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementNotificationMessageTemplateLocalizedNotificationMessage, Get-MgBetaDeviceManagementNotificationMessageTemplateLocalizedNotificationMessage |
| PATCH | `/devicemanagement/notificationmessagetemplates/{id}/localizednotificationmessages/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDeviceManagementNotificationMessageTemplateLocalizedNotificationMessage, Update-MgBetaDeviceManagementNotificationMessageTemplateLocalizedNotificationMessage |
| DELETE | `/devicemanagement/notificationmessagetemplates/{id}/localizednotificationmessages/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgDeviceManagementNotificationMessageTemplateLocalizedNotificationMessage, Remove-MgBetaDeviceManagementNotificationMessageTemplateLocalizedNotificationMessage |
| POST | `/devicemanagement/notificationmessagetemplates/{id}/sendtestmessage` | v1.0, beta | Application, Delegated | Application, Delegated |  | Send-MgDeviceManagementNotificationMessageTemplateTestMessage, Send-MgBetaDeviceManagementNotificationMessageTemplateTestMessage |
| GET | `/deviceManagement/remoteAssistancePartners` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementRemoteAssistancePartner, Get-MgBetaDeviceManagementRemoteAssistancePartner |
| POST | `/deviceManagement/remoteAssistancePartners` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgDeviceManagementRemoteAssistancePartner, New-MgBetaDeviceManagementRemoteAssistancePartner |
| GET | `/deviceManagement/remoteAssistancePartners/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementRemoteAssistancePartner, Get-MgBetaDeviceManagementRemoteAssistancePartner |
| PATCH | `/deviceManagement/remoteAssistancePartners/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDeviceManagementRemoteAssistancePartner, Update-MgBetaDeviceManagementRemoteAssistancePartner |
| DELETE | `/deviceManagement/remoteAssistancePartners/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgDeviceManagementRemoteAssistancePartner, Remove-MgBetaDeviceManagementRemoteAssistancePartner |
| POST | `/deviceManagement/remoteAssistancePartners/{id}/beginOnboarding` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgBeginDeviceManagementRemoteAssistancePartnerOnboarding |
| POST | `/deviceManagement/remoteAssistancePartners/{id}/disconnect` | v1.0, beta | Application, Delegated | Application, Delegated |  | Disconnect-MgDeviceManagementRemoteAssistancePartner |
| GET | `/deviceManagement/remoteAssistanceSettings` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/deviceManagement/remoteAssistanceSettings` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/reports` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementReport |
| PATCH | `/deviceManagement/reports` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | Update-MgBetaDeviceManagementReport |
| POST | `/devicemanagement/reports/getremoteassistancemonitoractivesessionsreport` | v1.0, beta | Application, Delegated |  | DeviceManagementServiceConfig.Read.All (Application) |  |
| POST | `/devicemanagement/reports/getremoteassistancemonitoravgsessiontimereport` | v1.0, beta | Application, Delegated |  | DeviceManagementServiceConfig.Read.All (Application) |  |
| POST | `/devicemanagement/reports/getremoteassistancemonitortotalsessionsreport` | v1.0, beta | Application, Delegated |  | DeviceManagementServiceConfig.Read.All (Application) |  |
| POST | `/deviceManagement/reports/getRemoteAssistanceSessionsReport` | beta | Application, Delegated |  | DeviceManagementServiceConfig.Read.All (Application) | Get-MgBetaDeviceManagementReportRemoteAssistanceSessionReport |
| GET | `/deviceManagement/resourceAccessProfiles` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementResourceAccessProfile |
| POST | `/deviceManagement/resourceAccessProfiles` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaDeviceManagementResourceAccessProfile |
| GET | `/deviceManagement/resourceAccessProfiles/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementResourceAccessProfile |
| PATCH | `/deviceManagement/resourceAccessProfiles/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaDeviceManagementResourceAccessProfile |
| DELETE | `/deviceManagement/resourceAccessProfiles/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaDeviceManagementResourceAccessProfile |
| POST | `/deviceManagement/resourceAccessProfiles/{id}/assign` | beta | Application, Delegated | Application, Delegated |  | Set-MgBetaDeviceManagementResourceAccessProfile |
| GET | `/deviceManagement/resourceAccessProfiles/{id}/assignments` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementResourceAccessProfileAssignment |
| POST | `/deviceManagement/resourceAccessProfiles/{id}/assignments` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaDeviceManagementResourceAccessProfileAssignment |
| GET | `/deviceManagement/resourceAccessProfiles/{id}/assignments/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementResourceAccessProfileAssignment |
| PATCH | `/deviceManagement/resourceAccessProfiles/{id}/assignments/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaDeviceManagementResourceAccessProfileAssignment |
| DELETE | `/deviceManagement/resourceAccessProfiles/{id}/assignments/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaDeviceManagementResourceAccessProfileAssignment |
| POST | `/deviceManagement/resourceAccessProfiles/queryByPlatformType` | beta | Application, Delegated | Application, Delegated |  | Invoke-MgBetaQueryDeviceManagementResourceAccessProfileByPlatformType |
| GET | `/deviceManagement/retrieveTenantPerPermissionsScopeTagSetting` | beta | Application, Delegated |  |  |  |
| POST | `/deviceManagement/sendCustomNotificationToCompanyPortal` | beta | Application, Delegated |  |  |  |
| GET | `/devicemanagement/telecomexpensemanagementpartners` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementTelecomExpenseManagementPartner |
| POST | `/devicemanagement/telecomexpensemanagementpartners` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaDeviceManagementTelecomExpenseManagementPartner |
| GET | `/devicemanagement/telecomexpensemanagementpartners/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementTelecomExpenseManagementPartner |
| PATCH | `/devicemanagement/telecomexpensemanagementpartners/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaDeviceManagementTelecomExpenseManagementPartner |
| DELETE | `/devicemanagement/telecomexpensemanagementpartners/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaDeviceManagementTelecomExpenseManagementPartner |
| GET | `/deviceManagement/termsAndConditions` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementTermAndCondition, Get-MgBetaDeviceManagementTermAndCondition |
| POST | `/deviceManagement/termsAndConditions` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgDeviceManagementTermAndCondition, New-MgBetaDeviceManagementTermAndCondition |
| GET | `/deviceManagement/termsAndConditions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementTermAndCondition, Get-MgBetaDeviceManagementTermAndCondition |
| PATCH | `/deviceManagement/termsAndConditions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDeviceManagementTermAndCondition, Update-MgBetaDeviceManagementTermAndCondition |
| DELETE | `/deviceManagement/termsAndConditions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgDeviceManagementTermAndCondition, Remove-MgBetaDeviceManagementTermAndCondition |
| GET | `/deviceManagement/termsAndConditions/{id}/acceptanceStatuses` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementTermAndConditionAcceptanceStatus, Get-MgBetaDeviceManagementTermAndConditionAcceptanceStatus |
| POST | `/deviceManagement/termsAndConditions/{id}/acceptanceStatuses` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgDeviceManagementTermAndConditionAcceptanceStatus, New-MgBetaDeviceManagementTermAndConditionAcceptanceStatus |
| GET | `/deviceManagement/termsAndConditions/{id}/acceptanceStatuses/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementTermAndConditionAcceptanceStatus, Get-MgBetaDeviceManagementTermAndConditionAcceptanceStatus |
| PATCH | `/deviceManagement/termsAndConditions/{id}/acceptanceStatuses/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDeviceManagementTermAndConditionAcceptanceStatus, Update-MgBetaDeviceManagementTermAndConditionAcceptanceStatus |
| DELETE | `/deviceManagement/termsAndConditions/{id}/acceptanceStatuses/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgDeviceManagementTermAndConditionAcceptanceStatus, Remove-MgBetaDeviceManagementTermAndConditionAcceptanceStatus |
| GET | `/deviceManagement/termsAndConditions/{id}/acceptanceStatuses/{id}/termsAndConditions` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementTermAndConditionAcceptanceStatusTermAndCondition, Get-MgBetaDeviceManagementTermAndConditionAcceptanceStatusTermAndCondition |
| PATCH | `/deviceManagement/termsAndConditions/{id}/acceptanceStatuses/{id}/termsAndConditions` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/deviceManagement/termsAndConditions/{id}/acceptanceStatuses/{id}/termsAndConditions` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/termsAndConditions/{id}/assignments` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementTermAndConditionAssignment, Get-MgBetaDeviceManagementTermAndConditionAssignment |
| POST | `/deviceManagement/termsAndConditions/{id}/assignments` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgDeviceManagementTermAndConditionAssignment, New-MgBetaDeviceManagementTermAndConditionAssignment |
| GET | `/deviceManagement/termsAndConditions/{id}/assignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementTermAndConditionAssignment, Get-MgBetaDeviceManagementTermAndConditionAssignment |
| PATCH | `/deviceManagement/termsAndConditions/{id}/assignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDeviceManagementTermAndConditionAssignment, Update-MgBetaDeviceManagementTermAndConditionAssignment |
| DELETE | `/deviceManagement/termsAndConditions/{id}/assignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgDeviceManagementTermAndConditionAssignment, Remove-MgBetaDeviceManagementTermAndConditionAssignment |
| GET | `/deviceManagement/termsAndConditions/{id}/groupAssignments` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementTermAndConditionGroupAssignment |
| POST | `/deviceManagement/termsAndConditions/{id}/groupAssignments` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaDeviceManagementTermAndConditionGroupAssignment |
| GET | `/deviceManagement/termsAndConditions/{id}/groupAssignments/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementTermAndConditionGroupAssignment |
| PATCH | `/deviceManagement/termsAndConditions/{id}/groupAssignments/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaDeviceManagementTermAndConditionGroupAssignment |
| DELETE | `/deviceManagement/termsAndConditions/{id}/groupAssignments/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaDeviceManagementTermAndConditionGroupAssignment |
| GET | `/deviceManagement/termsAndConditions/{id}/groupAssignments/{id}/termsAndConditions` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementTermAndConditionGroupAssignmentTermAndCondition |
| PATCH | `/deviceManagement/termsAndConditions/{id}/groupAssignments/{id}/termsAndConditions` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/deviceManagement/termsAndConditions/{id}/groupAssignments/{id}/termsAndConditions` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/verifyWindowsEnrollmentAutoDiscovery` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/windowsAutopilotDeploymentProfiles` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementWindowsAutopilotDeploymentProfile |
| POST | `/deviceManagement/windowsAutopilotDeploymentProfiles` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaDeviceManagementWindowsAutopilotDeploymentProfile |
| GET | `/deviceManagement/windowsAutopilotDeploymentProfiles/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementWindowsAutopilotDeploymentProfile |
| PATCH | `/deviceManagement/windowsAutopilotDeploymentProfiles/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaDeviceManagementWindowsAutopilotDeploymentProfile |
| DELETE | `/deviceManagement/windowsAutopilotDeploymentProfiles/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaDeviceManagementWindowsAutopilotDeploymentProfile |
| POST | `/deviceManagement/windowsAutopilotDeploymentProfiles/{id}/assign` | beta | Application, Delegated |  |  | Set-MgBetaDeviceManagementWindowsAutopilotDeploymentProfile |
| POST | `/deviceManagement/windowsAutopilotDeploymentProfiles/hasPayloadLinks` | beta | Application, Delegated |  |  | Invoke-MgBetaHasDeviceManagementWindowsAutopilotDeploymentProfilePayloadLink |
| GET | `/deviceManagement/windowsAutopilotDeviceIdentities` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementWindowsAutopilotDeviceIdentity, Get-MgBetaDeviceManagementWindowsAutopilotDeviceIdentity |
| POST | `/deviceManagement/windowsAutopilotDeviceIdentities` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgDeviceManagementWindowsAutopilotDeviceIdentity, New-MgBetaDeviceManagementWindowsAutopilotDeviceIdentity |
| GET | `/deviceManagement/windowsAutopilotDeviceIdentities/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementWindowsAutopilotDeviceIdentity, Get-MgBetaDeviceManagementWindowsAutopilotDeviceIdentity |
| DELETE | `/deviceManagement/windowsAutopilotDeviceIdentities/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgDeviceManagementWindowsAutopilotDeviceIdentity, Remove-MgBetaDeviceManagementWindowsAutopilotDeviceIdentity |
| POST | `/deviceManagement/windowsAutopilotDeviceIdentities/{id}/allowNextEnrollment` | beta | Application, Delegated |  |  | Invoke-MgBetaAllowDeviceManagementWindowsAutopilotDeviceIdentityNextEnrollment |
| POST | `/deviceManagement/windowsAutopilotDeviceIdentities/{id}/assignResourceAccountToDevice` | beta | Application, Delegated | Application, Delegated |  | Set-MgBetaDeviceManagementWindowsAutopilotDeviceIdentityResourceAccountToDevice |
| POST | `/deviceManagement/windowsAutopilotDeviceIdentities/{id}/assignUserToDevice` | v1.0, beta | Application, Delegated | Application, Delegated |  | Set-MgDeviceManagementWindowsAutopilotDeviceIdentityUserToDevice, Set-MgBetaDeviceManagementWindowsAutopilotDeviceIdentityUserToDevice |
| GET | `/deviceManagement/windowsAutopilotDeviceIdentities/{id}/deploymentProfile` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementWindowsAutopilotDeviceIdentityDeploymentProfile |
| PATCH | `/deviceManagement/windowsAutopilotDeviceIdentities/{id}/deploymentProfile` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/deviceManagement/windowsAutopilotDeviceIdentities/{id}/deploymentProfile` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/windowsAutopilotDeviceIdentities/{id}/deploymentProfile/assign` | beta | Application, Delegated |  |  |  |
| GET | `/deviceManagement/windowsAutopilotDeviceIdentities/{id}/deploymentProfile/assignedDevices` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/windowsAutopilotDeviceIdentities/{id}/deploymentProfile/assignedDevices` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/windowsAutopilotDeviceIdentities/{id}/deploymentProfile/assignedDevices/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/deviceManagement/windowsAutopilotDeviceIdentities/{id}/deploymentProfile/assignedDevices/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/windowsAutopilotDeviceIdentities/{id}/deploymentProfile/assignedDevices/{id}/allowNextEnrollment` | beta | Application, Delegated |  |  |  |
| POST | `/deviceManagement/windowsAutopilotDeviceIdentities/{id}/deploymentProfile/assignedDevices/{id}/assignResourceAccountToDevice` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/windowsAutopilotDeviceIdentities/{id}/deploymentProfile/assignedDevices/{id}/assignUserToDevice` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/windowsAutopilotDeviceIdentities/{id}/deploymentProfile/assignedDevices/{id}/unassignResourceAccountFromDevice` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/windowsAutopilotDeviceIdentities/{id}/deploymentProfile/assignedDevices/{id}/unassignUserFromDevice` | beta | Application, Delegated |  | DeviceManagementServiceConfig.Read.All (Application) |  |
| POST | `/deviceManagement/windowsAutopilotDeviceIdentities/{id}/deploymentProfile/assignedDevices/{id}/updateDeviceProperties` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/windowsAutopilotDeviceIdentities/{id}/deploymentProfile/assignments` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/windowsAutopilotDeviceIdentities/{id}/deploymentProfile/assignments` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/windowsAutopilotDeviceIdentities/{id}/deploymentProfile/assignments/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/deviceManagement/windowsAutopilotDeviceIdentities/{id}/deploymentProfile/assignments/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/deviceManagement/windowsAutopilotDeviceIdentities/{id}/deploymentProfile/assignments/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/windowsAutopilotDeviceIdentities/{id}/deploymentProfile/microsoft.graph.activeDirectoryWindowsAutopilotDeploymentProfile/domainJoinConfiguration` | beta | Application, Delegated |  |  |  |
| PATCH | `/deviceManagement/windowsAutopilotDeviceIdentities/{id}/deploymentProfile/microsoft.graph.activeDirectoryWindowsAutopilotDeploymentProfile/domainJoinConfiguration` | beta | Application, Delegated |  |  |  |
| GET | `/deviceManagement/windowsAutopilotDeviceIdentities/{id}/intendedDeploymentProfile` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementWindowsAutopilotDeviceIdentityIntendedDeploymentProfile |
| PATCH | `/deviceManagement/windowsAutopilotDeviceIdentities/{id}/intendedDeploymentProfile` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/deviceManagement/windowsAutopilotDeviceIdentities/{id}/intendedDeploymentProfile` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/windowsAutopilotDeviceIdentities/{id}/intendedDeploymentProfile/assign` | beta | Application, Delegated |  |  |  |
| POST | `/deviceManagement/windowsAutopilotDeviceIdentities/{id}/unassignResourceAccountFromDevice` | beta | Application, Delegated | Application, Delegated |  | Invoke-MgBetaAccountDeviceManagementWindowsAutopilotDeviceIdentity |
| POST | `/deviceManagement/windowsAutopilotDeviceIdentities/{id}/unassignUserFromDevice` | v1.0, beta | Application, Delegated |  | DeviceManagementServiceConfig.Read.All (Application) | Invoke-MgUnassignDeviceManagementWindowsAutopilotDeviceIdentityUserFromDevice, Invoke-MgBetaUnassignDeviceManagementWindowsAutopilotDeviceIdentityUserFromDevice |
| POST | `/deviceManagement/windowsAutopilotDeviceIdentities/{id}/updateDeviceProperties` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDeviceManagementWindowsAutopilotDeviceIdentityDeviceProperty, Update-MgBetaDeviceManagementWindowsAutopilotDeviceIdentityDeviceProperty |
| GET | `/deviceManagement/windowsAutopilotSettings` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementWindowsAutopilotSetting |
| PATCH | `/deviceManagement/windowsAutopilotSettings` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaDeviceManagementWindowsAutopilotSetting |
| POST | `/deviceManagement/windowsAutopilotSettings/sync` | beta | Application, Delegated | Application, Delegated |  | Sync-MgBetaDeviceManagementWindowsAutopilotSetting |
| GET | `/extendremotehelpsessionresponse` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/extendremotehelpsessionresponse` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/extendremotehelpsessionresponse/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/extendremotehelpsessionresponse/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/extendremotehelpsessionresponse/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/organization` | v1.0, beta | Application, Delegated |  | DeviceManagementServiceConfig.Read.All (Application) | Get-MgOrganization, Get-MgBetaOrganization |
| GET | `/organization/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgOrganization, Get-MgBetaOrganization |
| PATCH | `/organization/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgOrganization, Update-MgBetaOrganization |
| POST | `/organization/{id}/setMobileDeviceManagementAuthority` | v1.0, beta | Application, Delegated | Application, Delegated |  | Set-MgOrganizationMobileDeviceManagementAuthority, Set-MgBetaOrganizationMobileDeviceManagementAuthority |
| GET | `/remotehelpsessionretrieveresponse` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/remotehelpsessionretrieveresponse` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/remotehelpsessionretrieveresponse/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/remotehelpsessionretrieveresponse/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/remotehelpsessionretrieveresponse/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/requestremotehelpsessionaccessresponse` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/requestremotehelpsessionaccessresponse` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/requestremotehelpsessionaccessresponse/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/requestremotehelpsessionaccessresponse/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/requestremotehelpsessionaccessresponse/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users` | v1.0, beta | Application, Delegated |  | User.Read.All (Application), User.ReadBasic.All (Delegated) | Get-MgUser, Get-MgBetaUser |
| POST | `/users` | v1.0, beta | Application, Delegated |  |  | New-MgUser, New-MgBetaUser |
| GET | `/users/{id}` | v1.0, beta | Application, Delegated |  | User.Read.All (Application), User.Read (Delegated) | Get-MgUser, Get-MgBetaUser |
| PATCH | `/users/{id}` | v1.0, beta | Application, Delegated |  | User-Mail.ReadWrite.All (Application), User.ReadWrite (Delegated) | Update-MgUser, Update-MgBetaUser |
| DELETE | `/users/{id}` | v1.0, beta | Application, Delegated |  |  | Remove-MgUser, Remove-MgBetaUser |
| GET | `/users/{id}/exportDeviceAndAppManagementData` | v1.0, beta | Application, Delegated |  | DeviceManagementServiceConfig.Read.All (Application) | Export-MgUserDeviceAndAppManagementData, Export-MgBetaUserDeviceAndAppManagementData |
| GET | `/users/{id}/getEffectiveDeviceEnrollmentConfigurations` | beta | Application, Delegated |  |  | Get-MgBetaUserEffectiveDeviceEnrollmentConfiguration |
| GET | `/users/microsoft.graph.AgentUser` | v1.0, beta | Application, Delegated |  | User.ReadBasic.All (Application) |  |

## Data it exposes

- [agentUser](https://learn.microsoft.com/graph/api/resources/agentuser?view=graph-rest-1.0)
- [termsAndConditions](https://learn.microsoft.com/graph/api/resources/intune-companyterms-termsandconditions?view=graph-rest-1.0)
- [termsAndConditionsAcceptanceStatus](https://learn.microsoft.com/graph/api/resources/intune-companyterms-termsandconditionsacceptancestatus?view=graph-rest-1.0)
- [termsAndConditionsAssignment](https://learn.microsoft.com/graph/api/resources/intune-companyterms-termsandconditionsassignment?view=graph-rest-1.0)
- [termsAndConditionsGroupAssignment](https://learn.microsoft.com/graph/api/resources/intune-companyterms-termsandconditionsgroupassignment?view=graph-rest-1.0)
- [cartToClassAssociation](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-carttoclassassociation?view=graph-rest-1.0)
- [ndesConnector](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-ndesconnector?view=graph-rest-1.0)
- [intune-deviceconfig-ndesconnectorstate](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-ndesconnectorstate?view=graph-rest-1.0)
- [applePushNotificationCertificate](https://learn.microsoft.com/graph/api/resources/intune-devices-applepushnotificationcertificate?view=graph-rest-1.0)
- [dataSharingConsent](https://learn.microsoft.com/graph/api/resources/intune-devices-datasharingconsent?view=graph-rest-1.0)
- [activeDirectoryWindowsAutopilotDeploymentProfile](https://learn.microsoft.com/graph/api/resources/intune-enrollment-activedirectorywindowsautopilotdeploymentprofile?view=graph-rest-1.0)
- [appleEnrollmentProfileAssignment](https://learn.microsoft.com/graph/api/resources/intune-enrollment-appleenrollmentprofileassignment?view=graph-rest-1.0)
- [appleOwnerTypeEnrollmentType](https://learn.microsoft.com/graph/api/resources/intune-enrollment-appleownertypeenrollmenttype?view=graph-rest-1.0)
- [appleUserInitiatedEnrollmentProfile](https://learn.microsoft.com/graph/api/resources/intune-enrollment-appleuserinitiatedenrollmentprofile?view=graph-rest-1.0)
- [intune-enrollment-appleuserinitiatedenrollmenttype](https://learn.microsoft.com/graph/api/resources/intune-enrollment-appleuserinitiatedenrollmenttype?view=graph-rest-1.0)
- [azureADWindowsAutopilotDeploymentProfile](https://learn.microsoft.com/graph/api/resources/intune-enrollment-azureadwindowsautopilotdeploymentprofile?view=graph-rest-1.0)
- [depEnrollmentBaseProfile](https://learn.microsoft.com/graph/api/resources/intune-enrollment-depenrollmentbaseprofile?view=graph-rest-1.0)
- [depEnrollmentProfile](https://learn.microsoft.com/graph/api/resources/intune-enrollment-depenrollmentprofile?view=graph-rest-1.0)
- [depIOSEnrollmentProfile](https://learn.microsoft.com/graph/api/resources/intune-enrollment-depiosenrollmentprofile?view=graph-rest-1.0)
- [depMacOSEnrollmentProfile](https://learn.microsoft.com/graph/api/resources/intune-enrollment-depmacosenrollmentprofile?view=graph-rest-1.0)
- [depOnboardingSetting](https://learn.microsoft.com/graph/api/resources/intune-enrollment-deponboardingsetting?view=graph-rest-1.0)
- [depProfileAdminAccountPasswordRotationSetting](https://learn.microsoft.com/graph/api/resources/intune-enrollment-depprofileadminaccountpasswordrotationsetting?view=graph-rest-1.0)
- [intune-enrollment-deptokentype](https://learn.microsoft.com/graph/api/resources/intune-enrollment-deptokentype?view=graph-rest-1.0)
- [depTvOSEnrollmentProfile](https://learn.microsoft.com/graph/api/resources/intune-enrollment-deptvosenrollmentprofile?view=graph-rest-1.0)
- [depVisionOSEnrollmentProfile](https://learn.microsoft.com/graph/api/resources/intune-enrollment-depvisionosenrollmentprofile?view=graph-rest-1.0)
- [intune-enrollment-deviceplatformtype](https://learn.microsoft.com/graph/api/resources/intune-enrollment-deviceplatformtype?view=graph-rest-1.0)
- [intune-enrollment-discoverysource](https://learn.microsoft.com/graph/api/resources/intune-enrollment-discoverysource?view=graph-rest-1.0)
- [enrollmentProfile](https://learn.microsoft.com/graph/api/resources/intune-enrollment-enrollmentprofile?view=graph-rest-1.0)
- [intune-enrollment-enrollmentstate](https://learn.microsoft.com/graph/api/resources/intune-enrollment-enrollmentstate?view=graph-rest-1.0)
- [importedAppleDeviceIdentity](https://learn.microsoft.com/graph/api/resources/intune-enrollment-importedappledeviceidentity?view=graph-rest-1.0)
- [importedAppleDeviceIdentityResult](https://learn.microsoft.com/graph/api/resources/intune-enrollment-importedappledeviceidentityresult?view=graph-rest-1.0)
- [importedDeviceIdentity](https://learn.microsoft.com/graph/api/resources/intune-enrollment-importeddeviceidentity?view=graph-rest-1.0)
- [importedDeviceIdentityResult](https://learn.microsoft.com/graph/api/resources/intune-enrollment-importeddeviceidentityresult?view=graph-rest-1.0)
- [intune-enrollment-importeddeviceidentitytype](https://learn.microsoft.com/graph/api/resources/intune-enrollment-importeddeviceidentitytype?view=graph-rest-1.0)
- [importedWindowsAutopilotDeviceIdentity](https://learn.microsoft.com/graph/api/resources/intune-enrollment-importedwindowsautopilotdeviceidentity?view=graph-rest-1.0)
- [importedWindowsAutopilotDeviceIdentityState](https://learn.microsoft.com/graph/api/resources/intune-enrollment-importedwindowsautopilotdeviceidentitystate?view=graph-rest-1.0)
- [intune-enrollment-itunespairingmode](https://learn.microsoft.com/graph/api/resources/intune-enrollment-itunespairingmode?view=graph-rest-1.0)
- [managementCertificateWithThumbprint](https://learn.microsoft.com/graph/api/resources/intune-enrollment-managementcertificatewiththumbprint?view=graph-rest-1.0)
- [outOfBoxExperienceSetting](https://learn.microsoft.com/graph/api/resources/intune-enrollment-outofboxexperiencesetting?view=graph-rest-1.0)
- [outOfBoxExperienceSettings](https://learn.microsoft.com/graph/api/resources/intune-enrollment-outofboxexperiencesettings?view=graph-rest-1.0)
- [intune-enrollment-platform](https://learn.microsoft.com/graph/api/resources/intune-enrollment-platform?view=graph-rest-1.0)
- [suggestedEnrollmentLimit](https://learn.microsoft.com/graph/api/resources/intune-enrollment-suggestedenrollmentlimit?view=graph-rest-1.0)
- [windowsAutopilotDeploymentProfileAssignment](https://learn.microsoft.com/graph/api/resources/intune-enrollment-windowsautopilotdeploymentprofileassignment?view=graph-rest-1.0)
- [windowsAutopilotDeviceIdentity](https://learn.microsoft.com/graph/api/resources/intune-enrollment-windowsautopilotdeviceidentity?view=graph-rest-1.0)
- [intune-enrollment-windowsautopilotdeviceremediationstate](https://learn.microsoft.com/graph/api/resources/intune-enrollment-windowsautopilotdeviceremediationstate?view=graph-rest-1.0)
- [intune-enrollment-windowsautopilotdevicetype](https://learn.microsoft.com/graph/api/resources/intune-enrollment-windowsautopilotdevicetype?view=graph-rest-1.0)
- [intune-enrollment-windowsautopilotprofileassignmentdetailedstatus](https://learn.microsoft.com/graph/api/resources/intune-enrollment-windowsautopilotprofileassignmentdetailedstatus?view=graph-rest-1.0)
- [intune-enrollment-windowsautopilotprofileassignmentstatus](https://learn.microsoft.com/graph/api/resources/intune-enrollment-windowsautopilotprofileassignmentstatus?view=graph-rest-1.0)
- [windowsAutopilotSettings](https://learn.microsoft.com/graph/api/resources/intune-enrollment-windowsautopilotsettings?view=graph-rest-1.0)
- [intune-enrollment-windowsautopilotsyncstatus](https://learn.microsoft.com/graph/api/resources/intune-enrollment-windowsautopilotsyncstatus?view=graph-rest-1.0)
- [intune-enrollment-windowsautopilotuserlessenrollmentstatus](https://learn.microsoft.com/graph/api/resources/intune-enrollment-windowsautopilotuserlessenrollmentstatus?view=graph-rest-1.0)
- [windowsEnrollmentStatusScreenSettings](https://learn.microsoft.com/graph/api/resources/intune-enrollment-windowsenrollmentstatusscreensettings?view=graph-rest-1.0)
- [certificateConnectorSetting](https://learn.microsoft.com/graph/api/resources/intune-onboarding-certificateconnectorsetting?view=graph-rest-1.0)
- [complianceManagementPartner](https://learn.microsoft.com/graph/api/resources/intune-onboarding-compliancemanagementpartner?view=graph-rest-1.0)
- [complianceManagementPartnerAssignment](https://learn.microsoft.com/graph/api/resources/intune-onboarding-compliancemanagementpartnerassignment?view=graph-rest-1.0)
- [deviceAndAppManagementData](https://learn.microsoft.com/graph/api/resources/intune-onboarding-deviceandappmanagementdata?view=graph-rest-1.0)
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
- [intune-onboarding-devicemanagementexchangeconnectorsynctype](https://learn.microsoft.com/graph/api/resources/intune-onboarding-devicemanagementexchangeconnectorsynctype?view=graph-rest-1.0)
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
- [mobileThreatDefenseConnector](https://learn.microsoft.com/graph/api/resources/intune-onboarding-mobilethreatdefenseconnector?view=graph-rest-1.0)
- [intune-onboarding-mobilethreatpartnertenantstate](https://learn.microsoft.com/graph/api/resources/intune-onboarding-mobilethreatpartnertenantstate?view=graph-rest-1.0)
- [onPremisesConditionalAccessSettings](https://learn.microsoft.com/graph/api/resources/intune-onboarding-onpremisesconditionalaccesssettings?view=graph-rest-1.0)
- [organization](https://learn.microsoft.com/graph/api/resources/intune-onboarding-organization?view=graph-rest-1.0)
- [sideLoadingKey](https://learn.microsoft.com/graph/api/resources/intune-onboarding-sideloadingkey?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/intune-onboarding-user?view=graph-rest-1.0)
- [vppToken](https://learn.microsoft.com/graph/api/resources/intune-onboarding-vpptoken?view=graph-rest-1.0)
- [vppTokenActionResult](https://learn.microsoft.com/graph/api/resources/intune-onboarding-vpptokenactionresult?view=graph-rest-1.0)
- [intune-onboarding-vpptokenstate](https://learn.microsoft.com/graph/api/resources/intune-onboarding-vpptokenstate?view=graph-rest-1.0)
- [intune-onboarding-vpptokensyncstatus](https://learn.microsoft.com/graph/api/resources/intune-onboarding-vpptokensyncstatus?view=graph-rest-1.0)
- [windows10EnrollmentCompletionPageConfiguration](https://learn.microsoft.com/graph/api/resources/intune-onboarding-windows10enrollmentcompletionpageconfiguration?view=graph-rest-1.0)
- [intune-onboarding-windowshelloforbusinesspinusage](https://learn.microsoft.com/graph/api/resources/intune-onboarding-windowshelloforbusinesspinusage?view=graph-rest-1.0)
- [windowsRestoreDeviceEnrollmentConfiguration](https://learn.microsoft.com/graph/api/resources/intune-onboarding-windowsrestoredeviceenrollmentconfiguration?view=graph-rest-1.0)
- [hasPayloadLinkResultItem](https://learn.microsoft.com/graph/api/resources/intune-policyset-haspayloadlinkresultitem?view=graph-rest-1.0)
- [applicabilityRule](https://learn.microsoft.com/graph/api/resources/intune-rapolicy-applicabilityrule?view=graph-rest-1.0)
- [intune-rapolicy-devicemanagementderivedcredentialissuer](https://learn.microsoft.com/graph/api/resources/intune-rapolicy-devicemanagementderivedcredentialissuer?view=graph-rest-1.0)
- [intune-rapolicy-devicemanagementderivedcredentialnotificationtype](https://learn.microsoft.com/graph/api/resources/intune-rapolicy-devicemanagementderivedcredentialnotificationtype?view=graph-rest-1.0)
- [deviceManagementResourceAccessProfileAssignment](https://learn.microsoft.com/graph/api/resources/intune-rapolicy-devicemanagementresourceaccessprofileassignment?view=graph-rest-1.0)
- [deviceManagementResourceAccessProfileBase](https://learn.microsoft.com/graph/api/resources/intune-rapolicy-devicemanagementresourceaccessprofilebase?view=graph-rest-1.0)
- [intune-rapolicy-devicemanagementresourceaccessprofileintent](https://learn.microsoft.com/graph/api/resources/intune-rapolicy-devicemanagementresourceaccessprofileintent?view=graph-rest-1.0)
- [extendedKeyUsage](https://learn.microsoft.com/graph/api/resources/intune-rapolicy-extendedkeyusage?view=graph-rest-1.0)
- [intune-rapolicy-policyplatformtype](https://learn.microsoft.com/graph/api/resources/intune-rapolicy-policyplatformtype?view=graph-rest-1.0)
- [windows10XCertificateProfile](https://learn.microsoft.com/graph/api/resources/intune-rapolicy-windows10xcertificateprofile?view=graph-rest-1.0)
- [windows10XCustomSubjectAlternativeName](https://learn.microsoft.com/graph/api/resources/intune-rapolicy-windows10xcustomsubjectalternativename?view=graph-rest-1.0)
- [windows10XSCEPCertificateProfile](https://learn.microsoft.com/graph/api/resources/intune-rapolicy-windows10xscepcertificateprofile?view=graph-rest-1.0)
- [windows10XTrustedRootCertificate](https://learn.microsoft.com/graph/api/resources/intune-rapolicy-windows10xtrustedrootcertificate?view=graph-rest-1.0)
- [windows10XVpnConfiguration](https://learn.microsoft.com/graph/api/resources/intune-rapolicy-windows10xvpnconfiguration?view=graph-rest-1.0)
- [windows10XWifiConfiguration](https://learn.microsoft.com/graph/api/resources/intune-rapolicy-windows10xwificonfiguration?view=graph-rest-1.0)
- [deviceManagementReports](https://learn.microsoft.com/graph/api/resources/intune-remoteassistance-devicemanagementreports?view=graph-rest-1.0)
- [intune-remoteassistance-remoteassistanceonboardingstatus](https://learn.microsoft.com/graph/api/resources/intune-remoteassistance-remoteassistanceonboardingstatus?view=graph-rest-1.0)
- [remoteAssistancePartner](https://learn.microsoft.com/graph/api/resources/intune-remoteassistance-remoteassistancepartner?view=graph-rest-1.0)
- [remoteAssistanceSettings](https://learn.microsoft.com/graph/api/resources/intune-remoteassistance-remoteassistancesettings?view=graph-rest-1.0)
- [intune-remoteassistance-remoteassistancestate](https://learn.microsoft.com/graph/api/resources/intune-remoteassistance-remoteassistancestate?view=graph-rest-1.0)
- [intune-shared-certificatedestinationstore](https://learn.microsoft.com/graph/api/resources/intune-shared-certificatedestinationstore?view=graph-rest-1.0)
- [intune-shared-certificatestore](https://learn.microsoft.com/graph/api/resources/intune-shared-certificatestore?view=graph-rest-1.0)
- [intune-shared-certificatevalidityperiodscale](https://learn.microsoft.com/graph/api/resources/intune-shared-certificatevalidityperiodscale?view=graph-rest-1.0)
- [companyPortalBlockedAction](https://learn.microsoft.com/graph/api/resources/intune-shared-companyportalblockedaction?view=graph-rest-1.0)
- [intune-shared-deviceandappmanagementassignmentsource](https://learn.microsoft.com/graph/api/resources/intune-shared-deviceandappmanagementassignmentsource?view=graph-rest-1.0)
- [deviceAndAppManagementAssignmentTarget](https://learn.microsoft.com/graph/api/resources/intune-shared-deviceandappmanagementassignmenttarget?view=graph-rest-1.0)
- [deviceConfiguration](https://learn.microsoft.com/graph/api/resources/intune-shared-deviceconfiguration?view=graph-rest-1.0)
- [deviceEnrollmentConfiguration](https://learn.microsoft.com/graph/api/resources/intune-shared-deviceenrollmentconfiguration?view=graph-rest-1.0)
- [deviceManagementDerivedCredentialSettings](https://learn.microsoft.com/graph/api/resources/intune-shared-devicemanagementderivedcredentialsettings?view=graph-rest-1.0)
- [intune-shared-enablement](https://learn.microsoft.com/graph/api/resources/intune-shared-enablement?view=graph-rest-1.0)
- [intune-shared-enrollmentavailabilityoptions](https://learn.microsoft.com/graph/api/resources/intune-shared-enrollmentavailabilityoptions?view=graph-rest-1.0)
- [intune-shared-enrollmentstate](https://learn.microsoft.com/graph/api/resources/intune-shared-enrollmentstate?view=graph-rest-1.0)
- [intune-shared-hashalgorithms](https://learn.microsoft.com/graph/api/resources/intune-shared-hashalgorithms?view=graph-rest-1.0)
- [intune-shared-keysize](https://learn.microsoft.com/graph/api/resources/intune-shared-keysize?view=graph-rest-1.0)
- [intune-shared-keystorageprovideroption](https://learn.microsoft.com/graph/api/resources/intune-shared-keystorageprovideroption?view=graph-rest-1.0)
- [intune-shared-keyusages](https://learn.microsoft.com/graph/api/resources/intune-shared-keyusages?view=graph-rest-1.0)
- [mimeContent](https://learn.microsoft.com/graph/api/resources/intune-shared-mimecontent?view=graph-rest-1.0)
- [rgbColor](https://learn.microsoft.com/graph/api/resources/intune-shared-rgbcolor?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/intune-shared-user?view=graph-rest-1.0)
- [intune-shared-vpptokenaccounttype](https://learn.microsoft.com/graph/api/resources/intune-shared-vpptokenaccounttype?view=graph-rest-1.0)
- [windowsAutopilotDeploymentProfile](https://learn.microsoft.com/graph/api/resources/intune-shared-windowsautopilotdeploymentprofile?view=graph-rest-1.0)
- [windowsDomainJoinConfiguration](https://learn.microsoft.com/graph/api/resources/intune-shared-windowsdomainjoinconfiguration?view=graph-rest-1.0)
- [intuneBrandingProfile](https://learn.microsoft.com/graph/api/resources/intune-wip-intunebrandingprofile?view=graph-rest-1.0)
- [intuneBrandingProfileAssignment](https://learn.microsoft.com/graph/api/resources/intune-wip-intunebrandingprofileassignment?view=graph-rest-1.0)
