# DeviceManagementServiceConfig.Read.All

> Allows the app to read Microsoft Intune service properties including device enrollment and third party service connection configuration.

Source: https://graphpermissions.merill.net/permission/DeviceManagementServiceConfig.Read.All.html
Data checked: 2026-12-08

## Permission types

### Application

- Display name: Read Microsoft Intune configuration
- Description: Allows the app to read Microsoft Intune service properties including device enrollment and third party service connection configuration, without a signed-in user.
- ID: 06a5fe6d-c49d-46a7-b082-56b1b14103c7
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read Microsoft Intune configuration
- Description: Allows the app to read Microsoft Intune service properties including device enrollment and third party service connection configuration.
- ID: 8696daa5-bce5-4b2e-83f9-51b6defc4e1e
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## Notes

Using the Microsoft Graph APIs to configure Intune controls and policies still requires that the Intune service is [correctly licensed](https://docs.microsoft.com/mem/intune/fundamentals/licenses) by the customer.

These permissions aren't supported for personal Microsoft accounts.

## APIs (124)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/createremotehelpsessionresponse` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/createremotehelpsessionresponse/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceAppManagement/sideLoadingKeys` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceAppManagement/sideLoadingKeys/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceAppManagement/vppTokens` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementVppToken, Get-MgBetaDeviceAppManagementVppToken |
| GET | `/deviceAppManagement/vppTokens/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceAppManagementVppToken, Get-MgBetaDeviceAppManagementVppToken |
| GET | `/deviceAppManagement/vppTokens/getLicensesForApp` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devicemanagement` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceManagement, Get-MgBetaDeviceManagement |
| GET | `/deviceManagement/applePushNotificationCertificate` | v1.0, beta | Application, Delegated |  | DeviceManagementServiceConfig.ReadWrite.All (Application) | Get-MgDeviceManagementApplePushNotificationCertificate, Get-MgBetaDeviceManagementApplePushNotificationCertificate |
| GET | `/deviceManagement/appleUserInitiatedEnrollmentProfiles` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementAppleUserInitiatedEnrollmentProfile |
| GET | `/deviceManagement/appleUserInitiatedEnrollmentProfiles/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementAppleUserInitiatedEnrollmentProfile |
| GET | `/deviceManagement/appleUserInitiatedEnrollmentProfiles/{id}/assignments` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementAppleUserInitiatedEnrollmentProfileAssignment |
| GET | `/deviceManagement/appleUserInitiatedEnrollmentProfiles/{id}/assignments/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementAppleUserInitiatedEnrollmentProfileAssignment |
| GET | `/deviceManagement/complianceManagementPartners` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementComplianceManagementPartner, Get-MgBetaDeviceManagementComplianceManagementPartner |
| GET | `/deviceManagement/complianceManagementPartners/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementComplianceManagementPartner, Get-MgBetaDeviceManagementComplianceManagementPartner |
| GET | `/deviceManagement/conditionalAccessSettings` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementConditionalAccessSetting, Get-MgBetaDeviceManagementConditionalAccessSetting |
| GET | `/deviceManagement/dataSharingConsents/{id}` | beta | Application, Delegated |  | DeviceManagementServiceConfig.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementDataSharingConsent |
| GET | `/deviceManagement/depOnboardingSettings` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementDepOnboardingSetting |
| GET | `/deviceManagement/depOnboardingSettings/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementDepOnboardingSetting |
| GET | `/deviceManagement/depOnboardingSettings/{id}/defaultIosEnrollmentProfile` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementDepOnboardingSettingDefaultIoEnrollmentProfile |
| GET | `/deviceManagement/depOnboardingSettings/{id}/defaultMacOsEnrollmentProfile` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementDepOnboardingSettingDefaultMacOSEnrollmentProfile |
| GET | `/deviceManagement/depOnboardingSettings/{id}/defaultTvOSEnrollmentProfile` | beta | Application, Delegated |  |  | Get-MgBetaDeviceManagementDepOnboardingSettingDefaultTvOSEnrollmentProfile |
| GET | `/deviceManagement/depOnboardingSettings/{id}/defaultVisionOSEnrollmentProfile` | beta | Application, Delegated |  |  | Get-MgBetaDeviceManagementDepOnboardingSettingDefaultVisionOSEnrollmentProfile |
| GET | `/deviceManagement/depOnboardingSettings/{id}/enrollmentProfiles` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementDepOnboardingSettingEnrollmentProfile |
| GET | `/deviceManagement/depOnboardingSettings/{id}/enrollmentProfiles/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementDepOnboardingSettingEnrollmentProfile |
| GET | `/deviceManagement/depOnboardingSettings/{id}/enrollmentProfiles/{id}/exportMobileConfig` | beta | Application, Delegated | Application, Delegated |  | Export-MgBetaDeviceManagementDepOnboardingSettingEnrollmentProfileMobileConfig |
| POST | `/deviceManagement/depOnboardingSettings/{id}/generateEncryptionPublicKey` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaDeviceManagementDepOnboardingSettingEncryptionPublicKey |
| GET | `/deviceManagement/depOnboardingSettings/{id}/getEncryptionPublicKey` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementDepOnboardingSettingEncryptionPublicKey |
| GET | `/deviceManagement/depOnboardingSettings/{id}/importedAppleDeviceIdentities` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementDepOnboardingSettingImportedAppleDeviceIdentity |
| GET | `/deviceManagement/depOnboardingSettings/{id}/importedAppleDeviceIdentities/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementDepOnboardingSettingImportedAppleDeviceIdentity |
| POST | `/deviceManagement/depOnboardingSettings/{id}/releaseAppleDevices` | beta | Application, Delegated |  |  | Publish-MgBetaDeviceManagementDepOnboardingSettingAppleDevice |
| GET | `/deviceManagement/depOnboardingSettings/getExpiringVppTokenCount` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/derivedCredentials` | beta | Application, Delegated |  |  | Get-MgBetaDeviceManagementDerivedCredential |
| GET | `/deviceManagement/derivedCredentials/{id}` | beta | Application, Delegated |  |  | Get-MgBetaDeviceManagementDerivedCredential |
| GET | `/deviceManagement/deviceConfigurations/{id}` | beta |  |  |  | Get-MgBetaDeviceManagementDeviceConfiguration |
| GET | `/deviceManagement/deviceConfigurations/{id}/groupAssignments/{id}/deviceConfiguration` | beta |  |  |  | Get-MgBetaDeviceManagementDeviceConfigurationGroupAssignmentDeviceConfiguration |
| GET | `/deviceManagement/deviceConfigurations/{id}/microsoft.graph.windowsDomainJoinConfiguration/networkAccessConfigurations/{id}` | beta |  |  |  |  |
| GET | `/deviceManagement/deviceEnrollmentConfigurations` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementDeviceEnrollmentConfiguration, Get-MgBetaDeviceManagementDeviceEnrollmentConfiguration |
| GET | `/deviceManagement/deviceEnrollmentConfigurations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementDeviceEnrollmentConfiguration, Get-MgBetaDeviceManagementDeviceEnrollmentConfiguration |
| GET | `/deviceManagement/deviceEnrollmentConfigurations/{id}/assignments` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementDeviceEnrollmentConfigurationAssignment, Get-MgBetaDeviceManagementDeviceEnrollmentConfigurationAssignment |
| GET | `/deviceManagement/deviceEnrollmentConfigurations/{id}/assignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementDeviceEnrollmentConfigurationAssignment, Get-MgBetaDeviceManagementDeviceEnrollmentConfigurationAssignment |
| POST | `/devicemanagement/deviceenrollmentconfigurations/createenrollmentnotificationconfiguration` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaDeviceManagementDeviceEnrollmentConfigurationEnrollmentNotificationConfiguration |
| POST | `/deviceManagement/deviceEnrollmentConfigurations/hasPayloadLinks` | beta | Application, Delegated |  |  | Invoke-MgBetaHasDeviceManagementDeviceEnrollmentConfigurationPayloadLink |
| GET | `/deviceManagement/deviceManagementPartners` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementPartner, Get-MgBetaDeviceManagementPartner |
| GET | `/deviceManagement/deviceManagementPartners/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementPartner, Get-MgBetaDeviceManagementPartner |
| POST | `/deviceManagement/deviceManagementPartners/{id}/terminate` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgTerminateDeviceManagementPartner |
| GET | `/deviceManagement/exchangeConnectors` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementExchangeConnector, Get-MgBetaDeviceManagementExchangeConnector |
| GET | `/deviceManagement/exchangeConnectors/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementExchangeConnector, Get-MgBetaDeviceManagementExchangeConnector |
| GET | `/deviceManagement/exchangeOnPremisesPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementExchangeOnPremisePolicy |
| GET | `/deviceManagement/exchangeOnPremisesPolicy` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/exchangeOnPremisesPolicy/conditionalAccessSettings` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devicemanagement/getallowedremoteassistanceactions` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/getSuggestedEnrollmentLimit` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/importedDeviceIdentities` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementImportedDeviceIdentity |
| GET | `/deviceManagement/importedDeviceIdentities/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementImportedDeviceIdentity |
| POST | `/devicemanagement/importeddeviceidentities/searchexistingidentities` | beta | Application, Delegated | Application, Delegated |  | Search-MgBetaDeviceManagementImportedDeviceIdentityExistingIdentity |
| GET | `/deviceManagement/importedWindowsAutopilotDeviceIdentities` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementImportedWindowsAutopilotDeviceIdentity, Get-MgBetaDeviceManagementImportedWindowsAutopilotDeviceIdentity |
| GET | `/deviceManagement/importedWindowsAutopilotDeviceIdentities/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementImportedWindowsAutopilotDeviceIdentity, Get-MgBetaDeviceManagementImportedWindowsAutopilotDeviceIdentity |
| GET | `/deviceManagement/intuneBrandingProfiles` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceManagementIntuneBrandingProfile |
| GET | `/deviceManagement/intuneBrandingProfiles/{id}` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceManagementIntuneBrandingProfile |
| GET | `/deviceManagement/intuneBrandingProfiles/{id}/assignments` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceManagementIntuneBrandingProfileAssignment |
| GET | `/deviceManagement/intuneBrandingProfiles/{id}/assignments/{id}` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceManagementIntuneBrandingProfileAssignment |
| GET | `/deviceManagement/mobileThreatDefenseConnectors` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementMobileThreatDefenseConnector, Get-MgBetaDeviceManagementMobileThreatDefenseConnector |
| GET | `/deviceManagement/mobileThreatDefenseConnectors/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementMobileThreatDefenseConnector, Get-MgBetaDeviceManagementMobileThreatDefenseConnector |
| GET | `/devicemanagement/notificationmessagetemplates` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementNotificationMessageTemplate, Get-MgBetaDeviceManagementNotificationMessageTemplate |
| GET | `/devicemanagement/notificationmessagetemplates/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementNotificationMessageTemplate, Get-MgBetaDeviceManagementNotificationMessageTemplate |
| GET | `/devicemanagement/notificationmessagetemplates/{id}/localizednotificationmessages` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementNotificationMessageTemplateLocalizedNotificationMessage, Get-MgBetaDeviceManagementNotificationMessageTemplateLocalizedNotificationMessage |
| GET | `/devicemanagement/notificationmessagetemplates/{id}/localizednotificationmessages/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementNotificationMessageTemplateLocalizedNotificationMessage, Get-MgBetaDeviceManagementNotificationMessageTemplateLocalizedNotificationMessage |
| GET | `/deviceManagement/remoteAssistancePartners` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementRemoteAssistancePartner, Get-MgBetaDeviceManagementRemoteAssistancePartner |
| GET | `/deviceManagement/remoteAssistancePartners/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementRemoteAssistancePartner, Get-MgBetaDeviceManagementRemoteAssistancePartner |
| GET | `/deviceManagement/remoteAssistanceSettings` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/devicemanagement/reportremoteassistance` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/devicemanagement/reportremotehelpsessionstarttime` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/reports` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementReport |
| POST | `/devicemanagement/reports/getremoteassistancemonitoractivesessionsreport` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/devicemanagement/reports/getremoteassistancemonitoravgsessiontimereport` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/devicemanagement/reports/getremoteassistancemonitortotalsessionsreport` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/devicemanagement/reports/getremoteassistancesessionsreport` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementReportRemoteAssistanceSessionReport |
| GET | `/deviceManagement/resourceAccessProfiles` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementResourceAccessProfile |
| GET | `/deviceManagement/resourceAccessProfiles/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementResourceAccessProfile |
| GET | `/deviceManagement/resourceAccessProfiles/{id}/assignments` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementResourceAccessProfileAssignment |
| GET | `/deviceManagement/resourceAccessProfiles/{id}/assignments/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementResourceAccessProfileAssignment |
| GET | `/devicemanagement/telecomexpensemanagementpartners` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementTelecomExpenseManagementPartner |
| GET | `/devicemanagement/telecomexpensemanagementpartners/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementTelecomExpenseManagementPartner |
| GET | `/deviceManagement/termsAndConditions` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementTermAndCondition, Get-MgBetaDeviceManagementTermAndCondition |
| GET | `/deviceManagement/termsAndConditions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementTermAndCondition, Get-MgBetaDeviceManagementTermAndCondition |
| GET | `/deviceManagement/termsAndConditions/{id}/acceptanceStatuses` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementTermAndConditionAcceptanceStatus, Get-MgBetaDeviceManagementTermAndConditionAcceptanceStatus |
| GET | `/deviceManagement/termsAndConditions/{id}/acceptanceStatuses/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementTermAndConditionAcceptanceStatus, Get-MgBetaDeviceManagementTermAndConditionAcceptanceStatus |
| GET | `/deviceManagement/termsAndConditions/{id}/acceptanceStatuses/{id}/termsAndConditions` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementTermAndConditionAcceptanceStatusTermAndCondition, Get-MgBetaDeviceManagementTermAndConditionAcceptanceStatusTermAndCondition |
| GET | `/deviceManagement/termsAndConditions/{id}/assignments` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementTermAndConditionAssignment, Get-MgBetaDeviceManagementTermAndConditionAssignment |
| GET | `/deviceManagement/termsAndConditions/{id}/assignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementTermAndConditionAssignment, Get-MgBetaDeviceManagementTermAndConditionAssignment |
| GET | `/deviceManagement/termsAndConditions/{id}/groupAssignments` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementTermAndConditionGroupAssignment |
| GET | `/deviceManagement/termsAndConditions/{id}/groupAssignments/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementTermAndConditionGroupAssignment |
| GET | `/deviceManagement/termsAndConditions/{id}/groupAssignments/{id}/termsAndConditions` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementTermAndConditionGroupAssignmentTermAndCondition |
| GET | `/deviceManagement/windowsAutopilotDeploymentProfiles` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementWindowsAutopilotDeploymentProfile |
| GET | `/deviceManagement/windowsAutopilotDeploymentProfiles/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementWindowsAutopilotDeploymentProfile |
| POST | `/deviceManagement/windowsAutopilotDeploymentProfiles/hasPayloadLinks` | beta | Application, Delegated |  |  | Invoke-MgBetaHasDeviceManagementWindowsAutopilotDeploymentProfilePayloadLink |
| GET | `/deviceManagement/windowsAutopilotDeviceIdentities` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementWindowsAutopilotDeviceIdentity, Get-MgBetaDeviceManagementWindowsAutopilotDeviceIdentity |
| GET | `/deviceManagement/windowsAutopilotDeviceIdentities/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementWindowsAutopilotDeviceIdentity, Get-MgBetaDeviceManagementWindowsAutopilotDeviceIdentity |
| GET | `/deviceManagement/windowsAutopilotDeviceIdentities/{id}/deploymentProfile` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementWindowsAutopilotDeviceIdentityDeploymentProfile |
| GET | `/deviceManagement/windowsAutopilotDeviceIdentities/{id}/deploymentProfile/assignedDevices` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/windowsAutopilotDeviceIdentities/{id}/deploymentProfile/assignedDevices/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/devicemanagement/windowsautopilotdeviceidentities/{id}/deploymentprofile/assigneddevices/{id}/unassignuserfromdevice` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/windowsAutopilotDeviceIdentities/{id}/deploymentProfile/assignedDevices/deleteDevices` | beta | Application, Delegated |  |  |  |
| GET | `/deviceManagement/windowsAutopilotDeviceIdentities/{id}/deploymentProfile/assignments` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/windowsAutopilotDeviceIdentities/{id}/deploymentProfile/assignments/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/windowsAutopilotDeviceIdentities/{id}/deploymentProfile/microsoft.graph.activeDirectoryWindowsAutopilotDeploymentProfile/domainJoinConfiguration` | beta | Application, Delegated |  |  |  |
| GET | `/deviceManagement/windowsAutopilotDeviceIdentities/{id}/intendedDeploymentProfile` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementWindowsAutopilotDeviceIdentityIntendedDeploymentProfile |
| POST | `/devicemanagement/windowsautopilotdeviceidentities/{id}/unassignuserfromdevice` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgUnassignDeviceManagementWindowsAutopilotDeviceIdentityUserFromDevice, Invoke-MgBetaUnassignDeviceManagementWindowsAutopilotDeviceIdentityUserFromDevice |
| POST | `/deviceManagement/windowsAutopilotDeviceIdentities/deleteDevices` | v1.0, beta | Application, Delegated |  |  |  |
| GET | `/deviceManagement/windowsAutopilotSettings` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementWindowsAutopilotSetting |
| GET | `/extendremotehelpsessionresponse` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/extendremotehelpsessionresponse/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/organization` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgOrganization, Get-MgBetaOrganization |
| GET | `/organization/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgOrganization, Get-MgBetaOrganization |
| GET | `/remotehelpsessionretrieveresponse` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/remotehelpsessionretrieveresponse/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/requestremotehelpsessionaccessresponse` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/requestremotehelpsessionaccessresponse/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users` | v1.0, beta | Application, Delegated |  | User.Read.All (Application), User.ReadBasic.All (Delegated) | Get-MgUser, Get-MgBetaUser |
| GET | `/users/{id}` | v1.0, beta | Application, Delegated |  | User.Read.All (Application), User.Read (Delegated) | Get-MgUser, Get-MgBetaUser |
| GET | `/users/{id}/exportDeviceAndAppManagementData` | v1.0, beta | Application, Delegated | Application, Delegated |  | Export-MgUserDeviceAndAppManagementData, Export-MgBetaUserDeviceAndAppManagementData |
| GET | `/users/{id}/getEffectiveDeviceEnrollmentConfigurations` | beta | Application, Delegated |  |  | Get-MgBetaUserEffectiveDeviceEnrollmentConfiguration |
| GET | `/users/microsoft.graph.AgentUser` | v1.0, beta | Application, Delegated |  | User.ReadBasic.All (Application) |  |

## Data it exposes

- [agentUser](https://learn.microsoft.com/graph/api/resources/agentuser?view=graph-rest-1.0)
- [termsAndConditions](https://learn.microsoft.com/graph/api/resources/intune-companyterms-termsandconditions?view=graph-rest-1.0)
- [termsAndConditionsAcceptanceStatus](https://learn.microsoft.com/graph/api/resources/intune-companyterms-termsandconditionsacceptancestatus?view=graph-rest-1.0)
- [termsAndConditionsAssignment](https://learn.microsoft.com/graph/api/resources/intune-companyterms-termsandconditionsassignment?view=graph-rest-1.0)
- [termsAndConditionsGroupAssignment](https://learn.microsoft.com/graph/api/resources/intune-companyterms-termsandconditionsgroupassignment?view=graph-rest-1.0)
- [applePushNotificationCertificate](https://learn.microsoft.com/graph/api/resources/intune-devices-applepushnotificationcertificate?view=graph-rest-1.0)
- [dataSharingConsent](https://learn.microsoft.com/graph/api/resources/intune-devices-datasharingconsent?view=graph-rest-1.0)
- [activeDirectoryWindowsAutopilotDeploymentProfile](https://learn.microsoft.com/graph/api/resources/intune-enrollment-activedirectorywindowsautopilotdeploymentprofile?view=graph-rest-1.0)
- [appleEnrollmentProfileAssignment](https://learn.microsoft.com/graph/api/resources/intune-enrollment-appleenrollmentprofileassignment?view=graph-rest-1.0)
- [appleUserInitiatedEnrollmentProfile](https://learn.microsoft.com/graph/api/resources/intune-enrollment-appleuserinitiatedenrollmentprofile?view=graph-rest-1.0)
- [azureADWindowsAutopilotDeploymentProfile](https://learn.microsoft.com/graph/api/resources/intune-enrollment-azureadwindowsautopilotdeploymentprofile?view=graph-rest-1.0)
- [deletedWindowsAutopilotDeviceState](https://learn.microsoft.com/graph/api/resources/intune-enrollment-deletedwindowsautopilotdevicestate?view=graph-rest-1.0)
- [depEnrollmentBaseProfile](https://learn.microsoft.com/graph/api/resources/intune-enrollment-depenrollmentbaseprofile?view=graph-rest-1.0)
- [depEnrollmentProfile](https://learn.microsoft.com/graph/api/resources/intune-enrollment-depenrollmentprofile?view=graph-rest-1.0)
- [depIOSEnrollmentProfile](https://learn.microsoft.com/graph/api/resources/intune-enrollment-depiosenrollmentprofile?view=graph-rest-1.0)
- [depMacOSEnrollmentProfile](https://learn.microsoft.com/graph/api/resources/intune-enrollment-depmacosenrollmentprofile?view=graph-rest-1.0)
- [depOnboardingSetting](https://learn.microsoft.com/graph/api/resources/intune-enrollment-deponboardingsetting?view=graph-rest-1.0)
- [depTvOSEnrollmentProfile](https://learn.microsoft.com/graph/api/resources/intune-enrollment-deptvosenrollmentprofile?view=graph-rest-1.0)
- [depVisionOSEnrollmentProfile](https://learn.microsoft.com/graph/api/resources/intune-enrollment-depvisionosenrollmentprofile?view=graph-rest-1.0)
- [enrollmentProfile](https://learn.microsoft.com/graph/api/resources/intune-enrollment-enrollmentprofile?view=graph-rest-1.0)
- [importedAppleDeviceIdentity](https://learn.microsoft.com/graph/api/resources/intune-enrollment-importedappledeviceidentity?view=graph-rest-1.0)
- [importedAppleDeviceIdentityResult](https://learn.microsoft.com/graph/api/resources/intune-enrollment-importedappledeviceidentityresult?view=graph-rest-1.0)
- [importedDeviceIdentity](https://learn.microsoft.com/graph/api/resources/intune-enrollment-importeddeviceidentity?view=graph-rest-1.0)
- [importedDeviceIdentityResult](https://learn.microsoft.com/graph/api/resources/intune-enrollment-importeddeviceidentityresult?view=graph-rest-1.0)
- [importedWindowsAutopilotDeviceIdentity](https://learn.microsoft.com/graph/api/resources/intune-enrollment-importedwindowsautopilotdeviceidentity?view=graph-rest-1.0)
- [suggestedEnrollmentLimit](https://learn.microsoft.com/graph/api/resources/intune-enrollment-suggestedenrollmentlimit?view=graph-rest-1.0)
- [windowsAutopilotDeploymentProfileAssignment](https://learn.microsoft.com/graph/api/resources/intune-enrollment-windowsautopilotdeploymentprofileassignment?view=graph-rest-1.0)
- [windowsAutopilotDeviceIdentity](https://learn.microsoft.com/graph/api/resources/intune-enrollment-windowsautopilotdeviceidentity?view=graph-rest-1.0)
- [windowsAutopilotSettings](https://learn.microsoft.com/graph/api/resources/intune-enrollment-windowsautopilotsettings?view=graph-rest-1.0)
- [complianceManagementPartner](https://learn.microsoft.com/graph/api/resources/intune-onboarding-compliancemanagementpartner?view=graph-rest-1.0)
- [deviceAndAppManagementData](https://learn.microsoft.com/graph/api/resources/intune-onboarding-deviceandappmanagementdata?view=graph-rest-1.0)
- [deviceComanagementAuthorityConfiguration](https://learn.microsoft.com/graph/api/resources/intune-onboarding-devicecomanagementauthorityconfiguration?view=graph-rest-1.0)
- [deviceEnrollmentConfiguration](https://learn.microsoft.com/graph/api/resources/intune-onboarding-deviceenrollmentconfiguration?view=graph-rest-1.0)
- [deviceEnrollmentLimitConfiguration](https://learn.microsoft.com/graph/api/resources/intune-onboarding-deviceenrollmentlimitconfiguration?view=graph-rest-1.0)
- [deviceEnrollmentNotificationConfiguration](https://learn.microsoft.com/graph/api/resources/intune-onboarding-deviceenrollmentnotificationconfiguration?view=graph-rest-1.0)
- [deviceEnrollmentPlatformRestrictionConfiguration](https://learn.microsoft.com/graph/api/resources/intune-onboarding-deviceenrollmentplatformrestrictionconfiguration?view=graph-rest-1.0)
- [deviceEnrollmentPlatformRestrictionsConfiguration](https://learn.microsoft.com/graph/api/resources/intune-onboarding-deviceenrollmentplatformrestrictionsconfiguration?view=graph-rest-1.0)
- [deviceEnrollmentWindowsHelloForBusinessConfiguration](https://learn.microsoft.com/graph/api/resources/intune-onboarding-deviceenrollmentwindowshelloforbusinessconfiguration?view=graph-rest-1.0)
- [deviceManagementExchangeConnector](https://learn.microsoft.com/graph/api/resources/intune-onboarding-devicemanagementexchangeconnector?view=graph-rest-1.0)
- [deviceManagementExchangeOnPremisesPolicy](https://learn.microsoft.com/graph/api/resources/intune-onboarding-devicemanagementexchangeonpremisespolicy?view=graph-rest-1.0)
- [deviceManagementPartner](https://learn.microsoft.com/graph/api/resources/intune-onboarding-devicemanagementpartner?view=graph-rest-1.0)
- [enrollmentConfigurationAssignment](https://learn.microsoft.com/graph/api/resources/intune-onboarding-enrollmentconfigurationassignment?view=graph-rest-1.0)
- [mobileThreatDefenseConnector](https://learn.microsoft.com/graph/api/resources/intune-onboarding-mobilethreatdefenseconnector?view=graph-rest-1.0)
- [onPremisesConditionalAccessSettings](https://learn.microsoft.com/graph/api/resources/intune-onboarding-onpremisesconditionalaccesssettings?view=graph-rest-1.0)
- [organization](https://learn.microsoft.com/graph/api/resources/intune-onboarding-organization?view=graph-rest-1.0)
- [sideLoadingKey](https://learn.microsoft.com/graph/api/resources/intune-onboarding-sideloadingkey?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/intune-onboarding-user?view=graph-rest-1.0)
- [vppToken](https://learn.microsoft.com/graph/api/resources/intune-onboarding-vpptoken?view=graph-rest-1.0)
- [windows10EnrollmentCompletionPageConfiguration](https://learn.microsoft.com/graph/api/resources/intune-onboarding-windows10enrollmentcompletionpageconfiguration?view=graph-rest-1.0)
- [windowsRestoreDeviceEnrollmentConfiguration](https://learn.microsoft.com/graph/api/resources/intune-onboarding-windowsrestoredeviceenrollmentconfiguration?view=graph-rest-1.0)
- [hasPayloadLinkResultItem](https://learn.microsoft.com/graph/api/resources/intune-policyset-haspayloadlinkresultitem?view=graph-rest-1.0)
- [deviceManagementResourceAccessProfileAssignment](https://learn.microsoft.com/graph/api/resources/intune-rapolicy-devicemanagementresourceaccessprofileassignment?view=graph-rest-1.0)
- [deviceManagementResourceAccessProfileBase](https://learn.microsoft.com/graph/api/resources/intune-rapolicy-devicemanagementresourceaccessprofilebase?view=graph-rest-1.0)
- [windows10XCertificateProfile](https://learn.microsoft.com/graph/api/resources/intune-rapolicy-windows10xcertificateprofile?view=graph-rest-1.0)
- [windows10XSCEPCertificateProfile](https://learn.microsoft.com/graph/api/resources/intune-rapolicy-windows10xscepcertificateprofile?view=graph-rest-1.0)
- [windows10XTrustedRootCertificate](https://learn.microsoft.com/graph/api/resources/intune-rapolicy-windows10xtrustedrootcertificate?view=graph-rest-1.0)
- [windows10XVpnConfiguration](https://learn.microsoft.com/graph/api/resources/intune-rapolicy-windows10xvpnconfiguration?view=graph-rest-1.0)
- [windows10XWifiConfiguration](https://learn.microsoft.com/graph/api/resources/intune-rapolicy-windows10xwificonfiguration?view=graph-rest-1.0)
- [deviceManagementReports](https://learn.microsoft.com/graph/api/resources/intune-remoteassistance-devicemanagementreports?view=graph-rest-1.0)
- [remoteAssistancePartner](https://learn.microsoft.com/graph/api/resources/intune-remoteassistance-remoteassistancepartner?view=graph-rest-1.0)
- [remoteAssistanceSettings](https://learn.microsoft.com/graph/api/resources/intune-remoteassistance-remoteassistancesettings?view=graph-rest-1.0)
- [deviceEnrollmentConfiguration](https://learn.microsoft.com/graph/api/resources/intune-shared-deviceenrollmentconfiguration?view=graph-rest-1.0)
- [deviceManagementDerivedCredentialSettings](https://learn.microsoft.com/graph/api/resources/intune-shared-devicemanagementderivedcredentialsettings?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/intune-shared-user?view=graph-rest-1.0)
- [windowsAutopilotDeploymentProfile](https://learn.microsoft.com/graph/api/resources/intune-shared-windowsautopilotdeploymentprofile?view=graph-rest-1.0)
- [windowsDomainJoinConfiguration](https://learn.microsoft.com/graph/api/resources/intune-shared-windowsdomainjoinconfiguration?view=graph-rest-1.0)
- [intuneBrandingProfile](https://learn.microsoft.com/graph/api/resources/intune-wip-intunebrandingprofile?view=graph-rest-1.0)
- [intuneBrandingProfileAssignment](https://learn.microsoft.com/graph/api/resources/intune-wip-intunebrandingprofileassignment?view=graph-rest-1.0)
