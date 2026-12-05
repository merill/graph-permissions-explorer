# DeviceManagementManagedDevices.ReadWrite.All

> Allows the app to read and write the properties of devices managed by Microsoft Intune. Does not allow high impact operations such as remote wipe and password reset on the device’s owner.

Source: https://graphpermissions.merill.net/permission/DeviceManagementManagedDevices.ReadWrite.All.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Read and write Microsoft Intune devices
- Description: Allows the app to read and write the properties of devices managed by Microsoft Intune, without a signed-in user. Does not allow high impact operations such as remote wipe and password reset on the device’s owner
- ID: 243333ab-4d21-40cb-a475-36241daa0842
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write Microsoft Intune devices
- Description: Allows the app to read and write the properties of devices managed by Microsoft Intune. Does not allow high impact operations such as remote wipe and password reset on the device’s owner.
- ID: 44642bfe-8385-4adc-8fc6-fe3cb2c375c3
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## Notes

Using the Microsoft Graph APIs to configure Intune controls and policies still requires that the Intune service is [correctly licensed](https://docs.microsoft.com/mem/intune/fundamentals/licenses) by the customer.

These permissions aren't supported for personal Microsoft accounts.

## APIs (683)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/deviceAppManagement` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagement |
| PATCH | `/deviceAppManagement` | beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Update-MgBetaDeviceAppManagement |
| GET | `/deviceappmanagement/windowsmanagementapp` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceAppManagementWindowsManagementApp |
| PATCH | `/deviceAppManagement/windowsManagementApp` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/deviceappmanagement/windowsmanagementapp/healthstates` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceAppManagement/windowsManagementApp/healthStates` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/deviceAppManagement/windowsManagementApp/healthStates/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| PATCH | `/deviceAppManagement/windowsManagementApp/healthStates/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| DELETE | `/deviceAppManagement/windowsManagementApp/healthStates/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/devicemanagement` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceManagement, Get-MgBetaDeviceManagement |
| PATCH | `/devicemanagement` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.ReadWrite.All (Application) | Update-MgDeviceManagement, Update-MgBetaDeviceManagement |
| GET | `/deviceManagement/autopilotEvents` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementAutopilotEvent |
| POST | `/deviceManagement/autopilotEvents` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaDeviceManagementAutopilotEvent |
| GET | `/deviceManagement/autopilotEvents/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementAutopilotEvent |
| PATCH | `/deviceManagement/autopilotEvents/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaDeviceManagementAutopilotEvent |
| DELETE | `/deviceManagement/autopilotEvents/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaDeviceManagementAutopilotEvent |
| GET | `/deviceManagement/autopilotEvents/{id}/policyStatusDetails` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/autopilotEvents/{id}/policyStatusDetails` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/autopilotEvents/{id}/policyStatusDetails/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/deviceManagement/autopilotEvents/{id}/policyStatusDetails/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/deviceManagement/autopilotEvents/{id}/policyStatusDetails/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/cloudPCConnectivityIssues` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/cloudPCConnectivityIssues` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/deviceManagement/cloudPCConnectivityIssues/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| PATCH | `/deviceManagement/cloudPCConnectivityIssues/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| DELETE | `/deviceManagement/cloudPCConnectivityIssues/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/deviceManagement/comanagedDevices` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementComanagedDevice |
| POST | `/deviceManagement/comanagedDevices` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | New-MgBetaDeviceManagementComanagedDevice |
| GET | `/deviceManagement/comanagedDevices/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementComanagedDevice |
| PATCH | `/deviceManagement/comanagedDevices/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| DELETE | `/deviceManagement/comanagedDevices/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | Remove-MgBetaDeviceManagementComanagedDevice |
| POST | `/deviceManagement/comanagedDevices/{id}/bypassActivationLock` | beta | Application, Delegated |  | DeviceManagementManagedDevices.PrivilegedOperations.All (Application) | Skip-MgBetaDeviceManagementComanagedDeviceActivationLock |
| POST | `/deviceManagement/comanagedDevices/{id}/createDeviceLogCollectionRequest` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/devicemanagement/comanageddevices/{id}/getfilevaultkey` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementComanagedDeviceFileVaultKey |
| GET | `/devicemanagement/comanageddevices/{id}/getoemwarranty` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/comanagedDevices/{id}/locateDevice` | beta | Application, Delegated |  | DeviceManagementManagedDevices.PrivilegedOperations.All (Application) | Find-MgBetaDeviceManagementComanagedDevice |
| POST | `/deviceManagement/comanagedDevices/{id}/requestRemoteAssistance` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | Request-MgBetaDeviceManagementComanagedDeviceRemoteAssistance |
| GET | `/deviceManagement/comanagedDevices/{id}/retrieveDeviceLocalAdminAccountDetail` | beta | Application, Delegated |  |  | Get-MgBetaDeviceManagementComanagedDeviceLocalAdminAccountDetail |
| POST | `/deviceManagement/comanagedDevices/{id}/rotateBitLockerKeys` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | Invoke-MgBetaRotateDeviceManagementComanagedDeviceBitLockerKey |
| POST | `/deviceManagement/comanagedDevices/{id}/rotateRecoveryLockPasscode` | beta | Application, Delegated |  |  | Invoke-MgBetaRotateDeviceManagementComanagedDeviceRecoveryLockPasscode |
| POST | `/devicemanagement/comanageddevices/{id}/sendcustomnotificationtocompanyportal` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | Send-MgBetaDeviceManagementComanagedDeviceCustomNotificationToCompanyPortal |
| POST | `/devicemanagement/comanageddevices/{id}/wipe` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | Clear-MgBetaDeviceManagementComanagedDevice |
| POST | `/deviceManagement/comanagedDevices/downloadAppDiagnostics` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Invoke-MgBetaDownloadDeviceManagementComanagedDeviceAppDiagnostic |
| POST | `/deviceManagement/comanagedDevices/downloadPowerliftAppDiagnostic` | beta | Application, Delegated |  |  | Invoke-MgBetaDownloadDeviceManagementComanagedDevicePowerliftAppDiagnostic |
| GET | `/deviceManagement/comanagementEligibleDevices` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementComanagementEligibleDevice |
| POST | `/deviceManagement/comanagementEligibleDevices` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | New-MgBetaDeviceManagementComanagementEligibleDevice |
| GET | `/deviceManagement/comanagementEligibleDevices/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementComanagementEligibleDevice |
| PATCH | `/deviceManagement/comanagementEligibleDevices/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | Update-MgBetaDeviceManagementComanagementEligibleDevice |
| DELETE | `/deviceManagement/comanagementEligibleDevices/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | Remove-MgBetaDeviceManagementComanagementEligibleDevice |
| DELETE | `/deviceManagement/derivedCredentials/{id}` | beta |  |  |  | Remove-MgBetaDeviceManagementDerivedCredential |
| GET | `/deviceManagement/detectedApps` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementDetectedApp, Get-MgBetaDeviceManagementDetectedApp |
| POST | `/deviceManagement/detectedApps` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgDeviceManagementDetectedApp, New-MgBetaDeviceManagementDetectedApp |
| GET | `/deviceManagement/detectedApps/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementDetectedApp, Get-MgBetaDeviceManagementDetectedApp |
| PATCH | `/deviceManagement/detectedApps/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDeviceManagementDetectedApp, Update-MgBetaDeviceManagementDetectedApp |
| DELETE | `/deviceManagement/detectedApps/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgDeviceManagementDetectedApp, Remove-MgBetaDeviceManagementDetectedApp |
| GET | `/deviceManagement/detectedApps/{id}/managedDevices` | v1.0 | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementDetectedAppManagedDevice |
| POST | `/deviceManagement/detectedApps/{id}/managedDevices` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/detectedApps/{id}/managedDevices/{id}` | v1.0 | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementDetectedAppManagedDevice |
| PATCH | `/deviceManagement/detectedApps/{id}/managedDevices/{id}` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/deviceManagement/detectedApps/{id}/managedDevices/{id}` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/detectedApps/{id}/managedDevices/{id}/bypassActivationLock` | v1.0 | Application, Delegated |  | DeviceManagementManagedDevices.PrivilegedOperations.All (Application) |  |
| POST | `/deviceManagement/detectedApps/{id}/managedDevices/{id}/createDeviceLogCollectionRequest` | v1.0 | Application, Delegated |  |  |  |
| GET | `/deviceManagement/detectedApps/{id}/managedDevices/{id}/deviceCategory` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/deviceManagement/detectedApps/{id}/managedDevices/{id}/deviceCategory` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/detectedApps/{id}/managedDevices/{id}/locateDevice` | v1.0 | Application, Delegated |  | DeviceManagementManagedDevices.PrivilegedOperations.All (Application) |  |
| GET | `/deviceManagement/detectedApps/{id}/managedDevices/{id}/logCollectionRequests` | v1.0 | Application, Delegated |  |  |  |
| POST | `/deviceManagement/detectedApps/{id}/managedDevices/{id}/logCollectionRequests` | v1.0 | Application, Delegated |  |  |  |
| GET | `/deviceManagement/detectedApps/{id}/managedDevices/{id}/logCollectionRequests/{id}` | v1.0 | Application, Delegated |  |  |  |
| PATCH | `/deviceManagement/detectedApps/{id}/managedDevices/{id}/logCollectionRequests/{id}` | v1.0 | Application, Delegated |  |  |  |
| DELETE | `/deviceManagement/detectedApps/{id}/managedDevices/{id}/logCollectionRequests/{id}` | v1.0 | Application, Delegated |  |  |  |
| POST | `/deviceManagement/detectedApps/{id}/managedDevices/{id}/logCollectionRequests/{id}/createDownloadUrl` | v1.0 | Application, Delegated |  |  |  |
| POST | `/deviceManagement/detectedApps/{id}/managedDevices/{id}/requestRemoteAssistance` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/detectedApps/{id}/managedDevices/{id}/users` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/detectedApps/{id}/managedDevices/{id}/users` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/detectedApps/{id}/managedDevices/{id}/users/{id}` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/deviceManagement/detectedApps/{id}/managedDevices/{id}/users/{id}` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/deviceManagement/detectedApps/{id}/managedDevices/{id}/users/{id}` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/detectedApps/{id}/managedDevices/{id}/users/{id}/managedDevices` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/detectedApps/{id}/managedDevices/{id}/users/{id}/managedDevices` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/detectedApps/{id}/managedDevices/{id}/users/{id}/managedDevices/{id}` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/deviceManagement/detectedApps/{id}/managedDevices/{id}/users/{id}/managedDevices/{id}` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/deviceManagement/detectedApps/{id}/managedDevices/{id}/users/{id}/managedDevices/{id}` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/detectedApps/{id}/managedDevices/{id}/users/{id}/managedDevices/{id}/bypassActivationLock` | v1.0 | Application, Delegated |  | DeviceManagementManagedDevices.PrivilegedOperations.All (Application) |  |
| POST | `/deviceManagement/detectedApps/{id}/managedDevices/{id}/users/{id}/managedDevices/{id}/createDeviceLogCollectionRequest` | v1.0 | Application, Delegated |  |  |  |
| POST | `/deviceManagement/detectedApps/{id}/managedDevices/{id}/users/{id}/managedDevices/{id}/locateDevice` | v1.0 | Application, Delegated |  | DeviceManagementManagedDevices.PrivilegedOperations.All (Application) |  |
| POST | `/deviceManagement/detectedApps/{id}/managedDevices/{id}/users/{id}/managedDevices/{id}/requestRemoteAssistance` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| POST | `/devicemanagement/detectedapps/{id}/manageddevices/{id}/users/{id}/manageddevices/{id}/wipe` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/detectedApps/{id}/managedDevices/{id}/windowsProtectionState` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/deviceManagement/detectedApps/{id}/managedDevices/{id}/windowsProtectionState` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/detectedApps/{id}/managedDevices/{id}/windowsProtectionState/detectedMalwareState` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/detectedApps/{id}/managedDevices/{id}/windowsProtectionState/detectedMalwareState` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/detectedApps/{id}/managedDevices/{id}/windowsProtectionState/detectedMalwareState/{id}` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/deviceManagement/detectedApps/{id}/managedDevices/{id}/windowsProtectionState/detectedMalwareState/{id}` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/deviceManagement/detectedApps/{id}/managedDevices/{id}/windowsProtectionState/detectedMalwareState/{id}` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| POST | `/devicemanagement/detectedapps/{id}/manageddevices/{id}/wipe` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/deviceCategories` | v1.0, beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgDeviceManagementDeviceCategory, Get-MgBetaDeviceManagementDeviceCategory |
| POST | `/deviceManagement/deviceCategories` | v1.0, beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | New-MgDeviceManagementDeviceCategory, New-MgBetaDeviceManagementDeviceCategory |
| GET | `/deviceManagement/deviceCategories/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgDeviceManagementDeviceCategory, Get-MgBetaDeviceManagementDeviceCategory |
| PATCH | `/deviceManagement/deviceCategories/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | Update-MgDeviceManagementDeviceCategory, Update-MgBetaDeviceManagementDeviceCategory |
| DELETE | `/deviceManagement/deviceCategories/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | Remove-MgDeviceManagementDeviceCategory, Remove-MgBetaDeviceManagementDeviceCategory |
| GET | `/devicemanagement/devicecompliancescripts` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/devicemanagement/devicecompliancescripts` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/devicemanagement/devicecompliancescripts/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| PATCH | `/devicemanagement/devicecompliancescripts/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| DELETE | `/devicemanagement/devicecompliancescripts/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| POST | `/devicemanagement/devicecompliancescripts/{id}/assign` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/deviceManagement/deviceComplianceScripts/{id}/deviceRunStates` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/deviceComplianceScripts/{id}/deviceRunStates` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/deviceManagement/deviceComplianceScripts/{id}/deviceRunStates/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| PATCH | `/deviceManagement/deviceComplianceScripts/{id}/deviceRunStates/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| DELETE | `/deviceManagement/deviceComplianceScripts/{id}/deviceRunStates/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/deviceManagement/deviceComplianceScripts/{id}/deviceRunStates/{id}/managedDevice` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| PATCH | `/deviceManagement/deviceComplianceScripts/{id}/deviceRunStates/{id}/managedDevice` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| DELETE | `/deviceManagement/deviceComplianceScripts/{id}/deviceRunStates/{id}/managedDevice` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| POST | `/deviceManagement/deviceComplianceScripts/{id}/deviceRunStates/{id}/managedDevice/bypassActivationLock` | beta | Application, Delegated |  | DeviceManagementManagedDevices.PrivilegedOperations.All (Application) |  |
| POST | `/deviceManagement/deviceComplianceScripts/{id}/deviceRunStates/{id}/managedDevice/createDeviceLogCollectionRequest` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/devicemanagement/devicecompliancescripts/{id}/devicerunstates/{id}/manageddevice/getfilevaultkey` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/devicemanagement/devicecompliancescripts/{id}/devicerunstates/{id}/manageddevice/getoemwarranty` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/deviceComplianceScripts/{id}/deviceRunStates/{id}/managedDevice/locateDevice` | beta | Application, Delegated |  | DeviceManagementManagedDevices.PrivilegedOperations.All (Application) |  |
| POST | `/deviceManagement/deviceComplianceScripts/{id}/deviceRunStates/{id}/managedDevice/requestRemoteAssistance` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/deviceManagement/deviceComplianceScripts/{id}/deviceRunStates/{id}/managedDevice/retrieveDeviceLocalAdminAccountDetail` | beta | Application, Delegated |  |  |  |
| POST | `/deviceManagement/deviceComplianceScripts/{id}/deviceRunStates/{id}/managedDevice/rotateBitLockerKeys` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| POST | `/deviceManagement/deviceComplianceScripts/{id}/deviceRunStates/{id}/managedDevice/rotateRecoveryLockPasscode` | beta | Application, Delegated |  |  |  |
| POST | `/devicemanagement/devicecompliancescripts/{id}/devicerunstates/{id}/manageddevice/sendcustomnotificationtocompanyportal` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| POST | `/devicemanagement/devicecompliancescripts/{id}/devicerunstates/{id}/manageddevice/wipe` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/deviceManagement/deviceComplianceScripts/{id}/runSummary` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| PATCH | `/deviceManagement/deviceComplianceScripts/{id}/runSummary` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/devicemanagement/devicecustomattributeshellscripts` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/devicemanagement/devicecustomattributeshellscripts` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/devicemanagement/devicecustomattributeshellscripts/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| PATCH | `/devicemanagement/devicecustomattributeshellscripts/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| DELETE | `/devicemanagement/devicecustomattributeshellscripts/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| POST | `/devicemanagement/devicecustomattributeshellscripts/{id}/assign` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/deviceManagement/deviceCustomAttributeShellScripts/{id}/assignments` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/deviceCustomAttributeShellScripts/{id}/assignments` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/deviceManagement/deviceCustomAttributeShellScripts/{id}/assignments/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| PATCH | `/deviceManagement/deviceCustomAttributeShellScripts/{id}/assignments/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| DELETE | `/deviceManagement/deviceCustomAttributeShellScripts/{id}/assignments/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/devicemanagement/devicecustomattributeshellscripts/{id}/devicerunstates` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/deviceCustomAttributeShellScripts/{id}/deviceRunStates` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/deviceManagement/deviceCustomAttributeShellScripts/{id}/deviceRunStates/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| PATCH | `/deviceManagement/deviceCustomAttributeShellScripts/{id}/deviceRunStates/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| DELETE | `/deviceManagement/deviceCustomAttributeShellScripts/{id}/deviceRunStates/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/devicemanagement/devicecustomattributeshellscripts/{id}/groupassignments` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/deviceCustomAttributeShellScripts/{id}/groupAssignments` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/deviceManagement/deviceCustomAttributeShellScripts/{id}/groupAssignments/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| PATCH | `/deviceManagement/deviceCustomAttributeShellScripts/{id}/groupAssignments/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| DELETE | `/deviceManagement/deviceCustomAttributeShellScripts/{id}/groupAssignments/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/devicemanagement/devicecustomattributeshellscripts/{id}/runsummary` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| PATCH | `/deviceManagement/deviceCustomAttributeShellScripts/{id}/runSummary` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/devicemanagement/devicecustomattributeshellscripts/{id}/userrunstates` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/deviceCustomAttributeShellScripts/{id}/userRunStates` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/deviceManagement/deviceCustomAttributeShellScripts/{id}/userRunStates/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| PATCH | `/deviceManagement/deviceCustomAttributeShellScripts/{id}/userRunStates/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| DELETE | `/deviceManagement/deviceCustomAttributeShellScripts/{id}/userRunStates/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/deviceManagement/deviceHealthScripts/{id}/deviceRunStates/{id}/managedDevice` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementDeviceHealthScriptDeviceRunStateManagedDevice |
| PATCH | `/deviceManagement/deviceHealthScripts/{id}/deviceRunStates/{id}/managedDevice` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| DELETE | `/deviceManagement/deviceHealthScripts/{id}/deviceRunStates/{id}/managedDevice` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| POST | `/deviceManagement/deviceHealthScripts/{id}/deviceRunStates/{id}/managedDevice/bypassActivationLock` | beta | Application, Delegated |  | DeviceManagementManagedDevices.PrivilegedOperations.All (Application) |  |
| POST | `/deviceManagement/deviceHealthScripts/{id}/deviceRunStates/{id}/managedDevice/createDeviceLogCollectionRequest` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/devicemanagement/devicehealthscripts/{id}/devicerunstates/{id}/manageddevice/getfilevaultkey` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/devicemanagement/devicehealthscripts/{id}/devicerunstates/{id}/manageddevice/getoemwarranty` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/deviceHealthScripts/{id}/deviceRunStates/{id}/managedDevice/locateDevice` | beta | Application, Delegated |  | DeviceManagementManagedDevices.PrivilegedOperations.All (Application) |  |
| POST | `/deviceManagement/deviceHealthScripts/{id}/deviceRunStates/{id}/managedDevice/requestRemoteAssistance` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/deviceManagement/deviceHealthScripts/{id}/deviceRunStates/{id}/managedDevice/retrieveDeviceLocalAdminAccountDetail` | beta | Application, Delegated |  |  |  |
| POST | `/deviceManagement/deviceHealthScripts/{id}/deviceRunStates/{id}/managedDevice/rotateBitLockerKeys` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| POST | `/deviceManagement/deviceHealthScripts/{id}/deviceRunStates/{id}/managedDevice/rotateRecoveryLockPasscode` | beta | Application, Delegated |  |  |  |
| POST | `/devicemanagement/devicehealthscripts/{id}/devicerunstates/{id}/manageddevice/sendcustomnotificationtocompanyportal` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| POST | `/devicemanagement/devicehealthscripts/{id}/devicerunstates/{id}/manageddevice/wipe` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/deviceManagement/deviceManagementScripts/{id}/assignments` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementScriptAssignment |
| POST | `/deviceManagement/deviceManagementScripts/{id}/assignments` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | New-MgBetaDeviceManagementScriptAssignment |
| GET | `/deviceManagement/deviceManagementScripts/{id}/assignments/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementScriptAssignment |
| PATCH | `/deviceManagement/deviceManagementScripts/{id}/assignments/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | Update-MgBetaDeviceManagementScriptAssignment |
| DELETE | `/deviceManagement/deviceManagementScripts/{id}/assignments/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | Remove-MgBetaDeviceManagementScriptAssignment |
| GET | `/devicemanagement/devicemanagementscripts/{id}/devicerunstates` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementScriptDeviceRunState |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | New-MgBetaDeviceManagementScriptDeviceRunState |
| GET | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementScriptDeviceRunState |
| PATCH | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | Update-MgBetaDeviceManagementScriptDeviceRunState |
| DELETE | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | Remove-MgBetaDeviceManagementScriptDeviceRunState |
| GET | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementScriptDeviceRunStateManagedDevice |
| PATCH | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| DELETE | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/bypassActivationLock` | beta | Application, Delegated |  | DeviceManagementManagedDevices.PrivilegedOperations.All (Application) |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/createDeviceLogCollectionRequest` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/detectedApps` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/detectedApps` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/detectedApps/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| PATCH | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/detectedApps/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| DELETE | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/detectedApps/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/detectedApps/{id}/managedDevices` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/detectedApps/{id}/managedDevices` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/detectedApps/{id}/managedDevices/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| PATCH | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/detectedApps/{id}/managedDevices/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| DELETE | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/detectedApps/{id}/managedDevices/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/detectedApps/{id}/managedDevices/{id}/bypassActivationLock` | beta | Application, Delegated |  | DeviceManagementManagedDevices.PrivilegedOperations.All (Application) |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/detectedApps/{id}/managedDevices/{id}/createDeviceLogCollectionRequest` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/devicemanagement/devicemanagementscripts/{id}/devicerunstates/{id}/manageddevice/detectedapps/{id}/manageddevices/{id}/getfilevaultkey` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/devicemanagement/devicemanagementscripts/{id}/devicerunstates/{id}/manageddevice/detectedapps/{id}/manageddevices/{id}/getoemwarranty` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/detectedApps/{id}/managedDevices/{id}/locateDevice` | beta | Application, Delegated |  | DeviceManagementManagedDevices.PrivilegedOperations.All (Application) |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/detectedApps/{id}/managedDevices/{id}/requestRemoteAssistance` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/detectedApps/{id}/managedDevices/{id}/retrieveDeviceLocalAdminAccountDetail` | beta | Application, Delegated |  |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/detectedApps/{id}/managedDevices/{id}/rotateBitLockerKeys` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/detectedApps/{id}/managedDevices/{id}/rotateRecoveryLockPasscode` | beta | Application, Delegated |  |  |  |
| POST | `/devicemanagement/devicemanagementscripts/{id}/devicerunstates/{id}/manageddevice/detectedapps/{id}/manageddevices/{id}/sendcustomnotificationtocompanyportal` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| POST | `/devicemanagement/devicemanagementscripts/{id}/devicerunstates/{id}/manageddevice/detectedapps/{id}/manageddevices/{id}/wipe` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/detectedApps/{id}/managedDevices/downloadAppDiagnostics` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/detectedApps/{id}/managedDevices/downloadPowerliftAppDiagnostic` | beta | Application, Delegated |  |  |  |
| GET | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/deviceCategory` | beta | Application, Delegated |  |  |  |
| PATCH | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/deviceCategory` | beta | Application, Delegated |  |  |  |
| GET | `/devicemanagement/devicemanagementscripts/{id}/devicerunstates/{id}/manageddevice/getfilevaultkey` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/devicemanagement/devicemanagementscripts/{id}/devicerunstates/{id}/manageddevice/getoemwarranty` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/locateDevice` | beta | Application, Delegated |  | DeviceManagementManagedDevices.PrivilegedOperations.All (Application) |  |
| GET | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/logCollectionRequests` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/logCollectionRequests` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/logCollectionRequests/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| PATCH | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/logCollectionRequests/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| DELETE | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/logCollectionRequests/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/logCollectionRequests/{id}/createDownloadUrl` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/requestRemoteAssistance` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/retrieveDeviceLocalAdminAccountDetail` | beta | Application, Delegated |  |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/rotateBitLockerKeys` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/rotateRecoveryLockPasscode` | beta | Application, Delegated |  |  |  |
| POST | `/devicemanagement/devicemanagementscripts/{id}/devicerunstates/{id}/manageddevice/sendcustomnotificationtocompanyportal` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/users` | beta | Application, Delegated |  |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/users` | beta | Application, Delegated |  |  |  |
| GET | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/users/{id}` | beta | Application, Delegated |  |  |  |
| PATCH | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/users/{id}` | beta | Application, Delegated |  |  |  |
| DELETE | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/users/{id}` | beta | Application, Delegated |  |  |  |
| GET | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/users/{id}/getLoggedOnManagedDevices` | beta | Application, Delegated |  |  |  |
| GET | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/users/{id}/managedDevices` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/users/{id}/managedDevices` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/users/{id}/managedDevices/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| PATCH | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/users/{id}/managedDevices/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| DELETE | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/users/{id}/managedDevices/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/users/{id}/managedDevices/{id}/bypassActivationLock` | beta | Application, Delegated |  | DeviceManagementManagedDevices.PrivilegedOperations.All (Application) |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/users/{id}/managedDevices/{id}/createDeviceLogCollectionRequest` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/devicemanagement/devicemanagementscripts/{id}/devicerunstates/{id}/manageddevice/users/{id}/manageddevices/{id}/getfilevaultkey` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/devicemanagement/devicemanagementscripts/{id}/devicerunstates/{id}/manageddevice/users/{id}/manageddevices/{id}/getoemwarranty` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/users/{id}/managedDevices/{id}/locateDevice` | beta | Application, Delegated |  | DeviceManagementManagedDevices.PrivilegedOperations.All (Application) |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/users/{id}/managedDevices/{id}/requestRemoteAssistance` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/users/{id}/managedDevices/{id}/retrieveDeviceLocalAdminAccountDetail` | beta | Application, Delegated |  |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/users/{id}/managedDevices/{id}/rotateBitLockerKeys` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/users/{id}/managedDevices/{id}/rotateRecoveryLockPasscode` | beta | Application, Delegated |  |  |  |
| POST | `/devicemanagement/devicemanagementscripts/{id}/devicerunstates/{id}/manageddevice/users/{id}/manageddevices/{id}/sendcustomnotificationtocompanyportal` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| POST | `/devicemanagement/devicemanagementscripts/{id}/devicerunstates/{id}/manageddevice/users/{id}/manageddevices/{id}/wipe` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/users/{id}/managedDevices/downloadAppDiagnostics` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/users/{id}/managedDevices/downloadPowerliftAppDiagnostic` | beta | Application, Delegated |  |  |  |
| GET | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/windowsProtectionState` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| PATCH | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/windowsProtectionState` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/windowsProtectionState/detectedMalwareState` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/windowsProtectionState/detectedMalwareState` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/windowsProtectionState/detectedMalwareState/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| PATCH | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/windowsProtectionState/detectedMalwareState/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| DELETE | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/windowsProtectionState/detectedMalwareState/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| POST | `/devicemanagement/devicemanagementscripts/{id}/devicerunstates/{id}/manageddevice/wipe` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/devicemanagement/devicemanagementscripts/{id}/groupassignments` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementScriptGroupAssignment |
| POST | `/deviceManagement/deviceManagementScripts/{id}/groupAssignments` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | New-MgBetaDeviceManagementScriptGroupAssignment |
| GET | `/deviceManagement/deviceManagementScripts/{id}/groupAssignments/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementScriptGroupAssignment |
| PATCH | `/deviceManagement/deviceManagementScripts/{id}/groupAssignments/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | Update-MgBetaDeviceManagementScriptGroupAssignment |
| DELETE | `/deviceManagement/deviceManagementScripts/{id}/groupAssignments/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | Remove-MgBetaDeviceManagementScriptGroupAssignment |
| GET | `/devicemanagement/devicemanagementscripts/{id}/runsummary` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementScriptRunSummary |
| PATCH | `/deviceManagement/deviceManagementScripts/{id}/runSummary` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/devicemanagement/devicemanagementscripts/{id}/userrunstates` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementScriptUserRunState |
| POST | `/deviceManagement/deviceManagementScripts/{id}/userRunStates` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | New-MgBetaDeviceManagementScriptUserRunState |
| GET | `/deviceManagement/deviceManagementScripts/{id}/userRunStates/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementScriptUserRunState |
| PATCH | `/deviceManagement/deviceManagementScripts/{id}/userRunStates/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | Update-MgBetaDeviceManagementScriptUserRunState |
| DELETE | `/deviceManagement/deviceManagementScripts/{id}/userRunStates/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | Remove-MgBetaDeviceManagementScriptUserRunState |
| GET | `/devicemanagement/devicemanagementscripts/{id}/userrunstates/{id}/devicerunstates` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementScriptUserRunStateDeviceRunState |
| POST | `/deviceManagement/deviceManagementScripts/{id}/userRunStates/{id}/deviceRunStates` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | New-MgBetaDeviceManagementScriptUserRunStateDeviceRunState |
| GET | `/deviceManagement/deviceManagementScripts/{id}/userRunStates/{id}/deviceRunStates/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementScriptUserRunStateDeviceRunState |
| PATCH | `/deviceManagement/deviceManagementScripts/{id}/userRunStates/{id}/deviceRunStates/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | Update-MgBetaDeviceManagementScriptUserRunStateDeviceRunState |
| DELETE | `/deviceManagement/deviceManagementScripts/{id}/userRunStates/{id}/deviceRunStates/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | Remove-MgBetaDeviceManagementScriptUserRunStateDeviceRunState |
| GET | `/devicemanagement/deviceshellscripts` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementDeviceShellScript |
| POST | `/devicemanagement/deviceshellscripts` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | New-MgBetaDeviceManagementDeviceShellScript |
| GET | `/devicemanagement/deviceshellscripts/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementDeviceShellScript |
| PATCH | `/devicemanagement/deviceshellscripts/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | Update-MgBetaDeviceManagementDeviceShellScript |
| DELETE | `/devicemanagement/deviceshellscripts/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | Remove-MgBetaDeviceManagementDeviceShellScript |
| POST | `/devicemanagement/deviceshellscripts/{id}/assign` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | Set-MgBetaDeviceManagementDeviceShellScript |
| GET | `/deviceManagement/deviceShellScripts/{id}/assignments` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementDeviceShellScriptAssignment |
| POST | `/deviceManagement/deviceShellScripts/{id}/assignments` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | New-MgBetaDeviceManagementDeviceShellScriptAssignment |
| GET | `/deviceManagement/deviceShellScripts/{id}/assignments/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementDeviceShellScriptAssignment |
| PATCH | `/deviceManagement/deviceShellScripts/{id}/assignments/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | Update-MgBetaDeviceManagementDeviceShellScriptAssignment |
| DELETE | `/deviceManagement/deviceShellScripts/{id}/assignments/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | Remove-MgBetaDeviceManagementDeviceShellScriptAssignment |
| GET | `/devicemanagement/deviceshellscripts/{id}/devicerunstates` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementDeviceShellScriptDeviceRunState |
| POST | `/deviceManagement/deviceShellScripts/{id}/deviceRunStates` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | New-MgBetaDeviceManagementDeviceShellScriptDeviceRunState |
| GET | `/deviceManagement/deviceShellScripts/{id}/deviceRunStates/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementDeviceShellScriptDeviceRunState |
| PATCH | `/deviceManagement/deviceShellScripts/{id}/deviceRunStates/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | Update-MgBetaDeviceManagementDeviceShellScriptDeviceRunState |
| DELETE | `/deviceManagement/deviceShellScripts/{id}/deviceRunStates/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | Remove-MgBetaDeviceManagementDeviceShellScriptDeviceRunState |
| GET | `/devicemanagement/deviceshellscripts/{id}/groupassignments` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementDeviceShellScriptGroupAssignment |
| POST | `/deviceManagement/deviceShellScripts/{id}/groupAssignments` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | New-MgBetaDeviceManagementDeviceShellScriptGroupAssignment |
| GET | `/deviceManagement/deviceShellScripts/{id}/groupAssignments/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementDeviceShellScriptGroupAssignment |
| PATCH | `/deviceManagement/deviceShellScripts/{id}/groupAssignments/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | Update-MgBetaDeviceManagementDeviceShellScriptGroupAssignment |
| DELETE | `/deviceManagement/deviceShellScripts/{id}/groupAssignments/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | Remove-MgBetaDeviceManagementDeviceShellScriptGroupAssignment |
| GET | `/devicemanagement/deviceshellscripts/{id}/runsummary` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementDeviceShellScriptRunSummary |
| PATCH | `/deviceManagement/deviceShellScripts/{id}/runSummary` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/devicemanagement/deviceshellscripts/{id}/userrunstates` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementDeviceShellScriptUserRunState |
| POST | `/deviceManagement/deviceShellScripts/{id}/userRunStates` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | New-MgBetaDeviceManagementDeviceShellScriptUserRunState |
| GET | `/deviceManagement/deviceShellScripts/{id}/userRunStates/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementDeviceShellScriptUserRunState |
| PATCH | `/deviceManagement/deviceShellScripts/{id}/userRunStates/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | Update-MgBetaDeviceManagementDeviceShellScriptUserRunState |
| DELETE | `/deviceManagement/deviceShellScripts/{id}/userRunStates/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | Remove-MgBetaDeviceManagementDeviceShellScriptUserRunState |
| GET | `/deviceManagement/getComanagedDevicesSummary` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementComanagedDeviceSummary |
| GET | `/deviceManagement/getComanagementEligibleDevicesSummary` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementComanagementEligibleDeviceSummary |
| GET | `/deviceManagement/managedDeviceCleanupRules` | beta | Application, Delegated |  |  | Get-MgBetaDeviceManagementManagedDeviceCleanupRule |
| POST | `/deviceManagement/managedDeviceCleanupRules` | beta | Application, Delegated |  |  | New-MgBetaDeviceManagementManagedDeviceCleanupRule |
| GET | `/deviceManagement/managedDeviceCleanupRules/{id}` | beta | Application, Delegated |  |  | Get-MgBetaDeviceManagementManagedDeviceCleanupRule |
| PATCH | `/deviceManagement/managedDeviceCleanupRules/{id}` | beta | Application, Delegated |  |  | Update-MgBetaDeviceManagementManagedDeviceCleanupRule |
| DELETE | `/deviceManagement/managedDeviceCleanupRules/{id}` | beta | Application, Delegated |  |  | Remove-MgBetaDeviceManagementManagedDeviceCleanupRule |
| GET | `/deviceManagement/managedDeviceOverview` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementManagedDeviceOverview, Get-MgBetaDeviceManagementManagedDeviceOverview |
| PATCH | `/deviceManagement/managedDeviceOverview` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/managedDevices` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementManagedDevice, Get-MgBetaDeviceManagementManagedDevice |
| POST | `/deviceManagement/managedDevices` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgDeviceManagementManagedDevice, New-MgBetaDeviceManagementManagedDevice |
| GET | `/deviceManagement/managedDevices/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementManagedDevice, Get-MgBetaDeviceManagementManagedDevice |
| PATCH | `/deviceManagement/managedDevices/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDeviceManagementManagedDevice, Update-MgBetaDeviceManagementManagedDevice |
| DELETE | `/deviceManagement/managedDevices/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgDeviceManagementManagedDevice, Remove-MgBetaDeviceManagementManagedDevice |
| POST | `/deviceManagement/managedDevices/{id}/bypassActivationLock` | v1.0, beta | Application, Delegated |  | DeviceManagementManagedDevices.PrivilegedOperations.All (Application) | Skip-MgDeviceManagementManagedDeviceActivationLock, Skip-MgBetaDeviceManagementManagedDeviceActivationLock |
| POST | `/deviceManagement/managedDevices/{id}/createDeviceLogCollectionRequest` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devicemanagement/manageddevices/{id}/getfilevaultkey` | v1.0, beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementManagedDeviceFileVaultKey |
| GET | `/devicemanagement/manageddevices/{id}/getoemwarranty` | v1.0, beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/managedDevices/{id}/locateDevice` | v1.0, beta | Application, Delegated |  | DeviceManagementManagedDevices.PrivilegedOperations.All (Application) | Find-MgDeviceManagementManagedDevice, Find-MgBetaDeviceManagementManagedDevice |
| POST | `/deviceManagement/managedDevices/{id}/requestRemoteAssistance` | v1.0, beta | Application, Delegated | Application, Delegated |  | Request-MgDeviceManagementManagedDeviceRemoteAssistance, Request-MgBetaDeviceManagementManagedDeviceRemoteAssistance |
| GET | `/deviceManagement/managedDevices/{id}/retrieveDeviceLocalAdminAccountDetail` | beta | Application, Delegated |  |  | Get-MgBetaDeviceManagementManagedDeviceLocalAdminAccountDetail |
| POST | `/deviceManagement/managedDevices/{id}/rotateBitLockerKeys` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | Invoke-MgBetaRotateDeviceManagementManagedDeviceBitLockerKey |
| POST | `/deviceManagement/managedDevices/{id}/rotateRecoveryLockPasscode` | beta | Application, Delegated |  |  | Invoke-MgBetaRotateDeviceManagementManagedDeviceRecoveryLockPasscode |
| POST | `/devicemanagement/manageddevices/{id}/sendcustomnotificationtocompanyportal` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | Send-MgBetaDeviceManagementManagedDeviceCustomNotificationToCompanyPortal |
| POST | `/devicemanagement/manageddevices/{id}/wipe` | v1.0, beta | Application, Delegated | Application, Delegated |  | Clear-MgDeviceManagementManagedDevice, Clear-MgBetaDeviceManagementManagedDevice |
| POST | `/deviceManagement/managedDevices/downloadAppDiagnostics` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Invoke-MgBetaDownloadDeviceManagementManagedDeviceAppDiagnostic |
| POST | `/deviceManagement/managedDevices/downloadPowerliftAppDiagnostic` | beta | Application, Delegated |  |  | Invoke-MgBetaDownloadDeviceManagementManagedDevicePowerliftAppDiagnostic |
| GET | `/deviceManagement/mobileAppTroubleshootingEvents` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementMobileAppTroubleshootingEvent, Get-MgBetaDeviceManagementMobileAppTroubleshootingEvent |
| POST | `/deviceManagement/mobileAppTroubleshootingEvents` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgDeviceManagementMobileAppTroubleshootingEvent, New-MgBetaDeviceManagementMobileAppTroubleshootingEvent |
| GET | `/deviceManagement/mobileAppTroubleshootingEvents/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementMobileAppTroubleshootingEvent, Get-MgBetaDeviceManagementMobileAppTroubleshootingEvent |
| PATCH | `/deviceManagement/mobileAppTroubleshootingEvents/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDeviceManagementMobileAppTroubleshootingEvent, Update-MgBetaDeviceManagementMobileAppTroubleshootingEvent |
| DELETE | `/deviceManagement/mobileAppTroubleshootingEvents/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgDeviceManagementMobileAppTroubleshootingEvent, Remove-MgBetaDeviceManagementMobileAppTroubleshootingEvent |
| GET | `/deviceManagement/mobileAppTroubleshootingEvents/{id}/appLogCollectionRequests` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementMobileAppTroubleshootingEventAppLogCollectionRequest, Get-MgBetaDeviceManagementMobileAppTroubleshootingEventAppLogCollectionRequest |
| POST | `/deviceManagement/mobileAppTroubleshootingEvents/{id}/appLogCollectionRequests` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgDeviceManagementMobileAppTroubleshootingEventAppLogCollectionRequest, New-MgBetaDeviceManagementMobileAppTroubleshootingEventAppLogCollectionRequest |
| GET | `/deviceManagement/mobileAppTroubleshootingEvents/{id}/appLogCollectionRequests/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementMobileAppTroubleshootingEventAppLogCollectionRequest, Get-MgBetaDeviceManagementMobileAppTroubleshootingEventAppLogCollectionRequest |
| PATCH | `/deviceManagement/mobileAppTroubleshootingEvents/{id}/appLogCollectionRequests/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDeviceManagementMobileAppTroubleshootingEventAppLogCollectionRequest, Update-MgBetaDeviceManagementMobileAppTroubleshootingEventAppLogCollectionRequest |
| DELETE | `/deviceManagement/mobileAppTroubleshootingEvents/{id}/appLogCollectionRequests/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgDeviceManagementMobileAppTroubleshootingEventAppLogCollectionRequest, Remove-MgBetaDeviceManagementMobileAppTroubleshootingEventAppLogCollectionRequest |
| POST | `/deviceManagement/mobileAppTroubleshootingEvents/{id}/appLogCollectionRequests/{id}/createDownloadUrl` | v1.0, beta | Application, Delegated |  | DeviceManagementManagedDevices.Read.All (Application) | New-MgDeviceManagementMobileAppTroubleshootingEventAppLogCollectionRequestDownloadUrl, New-MgBetaDeviceManagementMobileAppTroubleshootingEventAppLogCollectionRequestDownloadUrl |
| GET | `/devicemanagement/oemwarrantyinformationonboarding` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/devicemanagement/oemwarrantyinformationonboarding` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/devicemanagement/oemwarrantyinformationonboarding/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| PATCH | `/devicemanagement/oemwarrantyinformationonboarding/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| DELETE | `/devicemanagement/oemwarrantyinformationonboarding/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/deviceManagement/privilegeManagementElevations` | beta | Application, Delegated |  |  |  |
| POST | `/deviceManagement/privilegeManagementElevations` | beta | Application, Delegated |  |  |  |
| GET | `/deviceManagement/privilegeManagementElevations/{id}` | beta | Application, Delegated |  |  |  |
| PATCH | `/deviceManagement/privilegeManagementElevations/{id}` | beta | Application, Delegated |  |  |  |
| DELETE | `/deviceManagement/privilegeManagementElevations/{id}` | beta | Application, Delegated |  |  |  |
| GET | `/deviceManagement/remoteActionAudits` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementRemoteActionAudit |
| POST | `/deviceManagement/remoteActionAudits` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | New-MgBetaDeviceManagementRemoteActionAudit |
| GET | `/deviceManagement/remoteActionAudits/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementRemoteActionAudit |
| PATCH | `/deviceManagement/remoteActionAudits/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | Update-MgBetaDeviceManagementRemoteActionAudit |
| DELETE | `/deviceManagement/remoteActionAudits/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | Remove-MgBetaDeviceManagementRemoteActionAudit |
| GET | `/deviceManagement/reports` | v1.0, beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgDeviceManagementReport, Get-MgBetaDeviceManagementReport |
| PATCH | `/deviceManagement/reports` | v1.0, beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | Update-MgDeviceManagementReport, Update-MgBetaDeviceManagementReport |
| GET | `/deviceManagement/reports/cachedReportConfigurations` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementReportCachedReportConfiguration |
| POST | `/deviceManagement/reports/cachedReportConfigurations` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/deviceManagement/reports/cachedReportConfigurations/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementReportCachedReportConfiguration |
| PATCH | `/deviceManagement/reports/cachedReportConfigurations/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| DELETE | `/deviceManagement/reports/cachedReportConfigurations/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/deviceManagement/reports/exportJobs` | v1.0, beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgDeviceManagementReportExportJob, Get-MgBetaDeviceManagementReportExportJob |
| POST | `/deviceManagement/reports/exportJobs` | v1.0, beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/deviceManagement/reports/exportJobs/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgDeviceManagementReportExportJob, Get-MgBetaDeviceManagementReportExportJob |
| PATCH | `/deviceManagement/reports/exportJobs/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| DELETE | `/deviceManagement/reports/exportJobs/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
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
| POST | `/deviceManagement/reports/getNoncompliantDevicesAndSettingsReport` | v1.0, beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Get-MgDeviceManagementReportNoncompliantDeviceAndSettingReport, Get-MgBetaDeviceManagementReportNoncompliantDeviceAndSettingReport |
| POST | `/deviceManagement/reports/getPolicyNonComplianceMetadata` | v1.0, beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Get-MgDeviceManagementReportPolicyNonComplianceMetadata, Get-MgBetaDeviceManagementReportPolicyNonComplianceMetadata |
| POST | `/deviceManagement/reports/getPolicyNonComplianceReport` | v1.0, beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Get-MgDeviceManagementReportPolicyNonComplianceReport, Get-MgBetaDeviceManagementReportPolicyNonComplianceReport |
| POST | `/deviceManagement/reports/getPolicyNonComplianceSummaryReport` | v1.0, beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Get-MgDeviceManagementReportPolicyNonComplianceSummaryReport, Get-MgBetaDeviceManagementReportPolicyNonComplianceSummaryReport |
| POST | `/deviceManagement/reports/getReportFilters` | v1.0, beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Get-MgDeviceManagementReportFilter, Get-MgBetaDeviceManagementReportFilter |
| POST | `/deviceManagement/reports/getSettingComplianceAggReport` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/reports/getSettingNonComplianceReport` | v1.0, beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Get-MgDeviceManagementReportSettingNonComplianceReport, Get-MgBetaDeviceManagementReportSettingNonComplianceReport |
| GET | `/deviceManagement/reports/reportSchedules` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/reports/reportSchedules` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/deviceManagement/reports/reportSchedules/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| PATCH | `/deviceManagement/reports/reportSchedules/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| DELETE | `/deviceManagement/reports/reportSchedules/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| POST | `/deviceManagement/sendCustomNotificationToCompanyPortal` | beta |  |  |  |  |
| GET | `/deviceManagement/tenantAttachRBAC` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| PATCH | `/deviceManagement/tenantAttachRBAC` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |

283 more APIs are listed in https://graphpermissions.merill.net/data/graph-permissions.json

## Data it exposes

- [agentUser](https://learn.microsoft.com/graph/api/resources/agentuser?view=graph-rest-1.0)
- [appLogCollectionDownloadDetails](https://learn.microsoft.com/graph/api/resources/intune-devices-applogcollectiondownloaddetails?view=graph-rest-1.0)
- [appLogCollectionRequest](https://learn.microsoft.com/graph/api/resources/intune-devices-applogcollectionrequest?view=graph-rest-1.0)
- [intune-devices-apploguploadstate](https://learn.microsoft.com/graph/api/resources/intune-devices-apploguploadstate?view=graph-rest-1.0)
- [intune-devices-chassistype](https://learn.microsoft.com/graph/api/resources/intune-devices-chassistype?view=graph-rest-1.0)
- [chromeOSDeviceProperty](https://learn.microsoft.com/graph/api/resources/intune-devices-chromeosdeviceproperty?view=graph-rest-1.0)
- [cloudPCConnectivityIssue](https://learn.microsoft.com/graph/api/resources/intune-devices-cloudpcconnectivityissue?view=graph-rest-1.0)
- [comanagedDevicesSummary](https://learn.microsoft.com/graph/api/resources/intune-devices-comanageddevicessummary?view=graph-rest-1.0)
- [comanagementEligibleDevice](https://learn.microsoft.com/graph/api/resources/intune-devices-comanagementeligibledevice?view=graph-rest-1.0)
- [comanagementEligibleDevicesSummary](https://learn.microsoft.com/graph/api/resources/intune-devices-comanagementeligibledevicessummary?view=graph-rest-1.0)
- [intune-devices-comanagementeligibletype](https://learn.microsoft.com/graph/api/resources/intune-devices-comanagementeligibletype?view=graph-rest-1.0)
- [intune-devices-compliancestate](https://learn.microsoft.com/graph/api/resources/intune-devices-compliancestate?view=graph-rest-1.0)
- [configurationManagerClientEnabledFeatures](https://learn.microsoft.com/graph/api/resources/intune-devices-configurationmanagerclientenabledfeatures?view=graph-rest-1.0)
- [configurationManagerClientHealthState](https://learn.microsoft.com/graph/api/resources/intune-devices-configurationmanagerclienthealthstate?view=graph-rest-1.0)
- [configurationManagerClientInformation](https://learn.microsoft.com/graph/api/resources/intune-devices-configurationmanagerclientinformation?view=graph-rest-1.0)
- [detectedApp](https://learn.microsoft.com/graph/api/resources/intune-devices-detectedapp?view=graph-rest-1.0)
- [intune-devices-detectedappplatformtype](https://learn.microsoft.com/graph/api/resources/intune-devices-detectedappplatformtype?view=graph-rest-1.0)
- [intune-devices-deviceactioncategory](https://learn.microsoft.com/graph/api/resources/intune-devices-deviceactioncategory?view=graph-rest-1.0)
- [deviceActionResult](https://learn.microsoft.com/graph/api/resources/intune-devices-deviceactionresult?view=graph-rest-1.0)
- [deviceCategory](https://learn.microsoft.com/graph/api/resources/intune-devices-devicecategory?view=graph-rest-1.0)
- [intune-devices-devicecleanupruleplatformtype](https://learn.microsoft.com/graph/api/resources/intune-devices-devicecleanupruleplatformtype?view=graph-rest-1.0)
- [deviceComplianceScriptDeviceState](https://learn.microsoft.com/graph/api/resources/intune-devices-devicecompliancescriptdevicestate?view=graph-rest-1.0)
- [deviceComplianceScriptRunSummary](https://learn.microsoft.com/graph/api/resources/intune-devices-devicecompliancescriptrunsummary?view=graph-rest-1.0)
- [deviceExchangeAccessStateSummary](https://learn.microsoft.com/graph/api/resources/intune-devices-deviceexchangeaccessstatesummary?view=graph-rest-1.0)
- [deviceHealthAttestationState](https://learn.microsoft.com/graph/api/resources/intune-devices-devicehealthattestationstate?view=graph-rest-1.0)
- [deviceIdentityAttestationDetail](https://learn.microsoft.com/graph/api/resources/intune-devices-deviceidentityattestationdetail?view=graph-rest-1.0)
- [deviceLocalAdminAccountDetail](https://learn.microsoft.com/graph/api/resources/intune-devices-devicelocaladminaccountdetail?view=graph-rest-1.0)
- [deviceLogCollectionRequest](https://learn.microsoft.com/graph/api/resources/intune-devices-devicelogcollectionrequest?view=graph-rest-1.0)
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
- [deviceScopeActionResult](https://learn.microsoft.com/graph/api/resources/intune-devices-devicescopeactionresult?view=graph-rest-1.0)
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
- [managedDeviceCleanupRule](https://learn.microsoft.com/graph/api/resources/intune-devices-manageddevicecleanuprule?view=graph-rest-1.0)
- [intune-devices-manageddevicemanagementfeatures](https://learn.microsoft.com/graph/api/resources/intune-devices-manageddevicemanagementfeatures?view=graph-rest-1.0)
- [managedDeviceModelsAndManufacturers](https://learn.microsoft.com/graph/api/resources/intune-devices-manageddevicemodelsandmanufacturers?view=graph-rest-1.0)
- [managedDeviceOverview](https://learn.microsoft.com/graph/api/resources/intune-devices-manageddeviceoverview?view=graph-rest-1.0)
- [intune-devices-manageddeviceownertype](https://learn.microsoft.com/graph/api/resources/intune-devices-manageddeviceownertype?view=graph-rest-1.0)
- [intune-devices-manageddevicepartnerreportedhealthstate](https://learn.microsoft.com/graph/api/resources/intune-devices-manageddevicepartnerreportedhealthstate?view=graph-rest-1.0)
- [intune-devices-managedinstallerstatus](https://learn.microsoft.com/graph/api/resources/intune-devices-managedinstallerstatus?view=graph-rest-1.0)
- [intune-devices-managementagenttype](https://learn.microsoft.com/graph/api/resources/intune-devices-managementagenttype?view=graph-rest-1.0)
- [intune-devices-managementstate](https://learn.microsoft.com/graph/api/resources/intune-devices-managementstate?view=graph-rest-1.0)
- [mobileAppTroubleshootingEvent](https://learn.microsoft.com/graph/api/resources/intune-devices-mobileapptroubleshootingevent?view=graph-rest-1.0)
- [powerliftAppDiagnosticDownloadRequest](https://learn.microsoft.com/graph/api/resources/intune-devices-powerliftappdiagnosticdownloadrequest?view=graph-rest-1.0)
- [powerliftDownloadRequest](https://learn.microsoft.com/graph/api/resources/intune-devices-powerliftdownloadrequest?view=graph-rest-1.0)
- [privilegeManagementElevation](https://learn.microsoft.com/graph/api/resources/intune-devices-privilegemanagementelevation?view=graph-rest-1.0)
- [intune-devices-privilegemanagementelevationtype](https://learn.microsoft.com/graph/api/resources/intune-devices-privilegemanagementelevationtype?view=graph-rest-1.0)
- [intune-devices-privilegemanagementendusertype](https://learn.microsoft.com/graph/api/resources/intune-devices-privilegemanagementendusertype?view=graph-rest-1.0)
- [intune-devices-privilegemanagementprocesstype](https://learn.microsoft.com/graph/api/resources/intune-devices-privilegemanagementprocesstype?view=graph-rest-1.0)
- [intune-devices-remoteaction](https://learn.microsoft.com/graph/api/resources/intune-devices-remoteaction?view=graph-rest-1.0)
- [remoteActionAudit](https://learn.microsoft.com/graph/api/resources/intune-devices-remoteactionaudit?view=graph-rest-1.0)
- [tenantAttachRBAC](https://learn.microsoft.com/graph/api/resources/intune-devices-tenantattachrbac?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/intune-devices-user?view=graph-rest-1.0)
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
- [userExperienceAnalyticsBaseline](https://learn.microsoft.com/graph/api/resources/intune-devices-userexperienceanalyticsbaseline?view=graph-rest-1.0)
- [userExperienceAnalyticsBatteryHealthAppImpact](https://learn.microsoft.com/graph/api/resources/intune-devices-userexperienceanalyticsbatteryhealthappimpact?view=graph-rest-1.0)
- [userExperienceAnalyticsBatteryHealthCapacityDetails](https://learn.microsoft.com/graph/api/resources/intune-devices-userexperienceanalyticsbatteryhealthcapacitydetails?view=graph-rest-1.0)
- [userExperienceAnalyticsBatteryHealthDeviceAppImpact](https://learn.microsoft.com/graph/api/resources/intune-devices-userexperienceanalyticsbatteryhealthdeviceappimpact?view=graph-rest-1.0)
- [userExperienceAnalyticsBatteryHealthDevicePerformance](https://learn.microsoft.com/graph/api/resources/intune-devices-userexperienceanalyticsbatteryhealthdeviceperformance?view=graph-rest-1.0)
- [userExperienceAnalyticsBatteryHealthDeviceRuntimeHistory](https://learn.microsoft.com/graph/api/resources/intune-devices-userexperienceanalyticsbatteryhealthdeviceruntimehistory?view=graph-rest-1.0)
- [userExperienceAnalyticsBatteryHealthModelPerformance](https://learn.microsoft.com/graph/api/resources/intune-devices-userexperienceanalyticsbatteryhealthmodelperformance?view=graph-rest-1.0)
- [userExperienceAnalyticsBatteryHealthOsPerformance](https://learn.microsoft.com/graph/api/resources/intune-devices-userexperienceanalyticsbatteryhealthosperformance?view=graph-rest-1.0)
- [userExperienceAnalyticsBatteryHealthRuntimeDetails](https://learn.microsoft.com/graph/api/resources/intune-devices-userexperienceanalyticsbatteryhealthruntimedetails?view=graph-rest-1.0)
- [userExperienceAnalyticsCategory](https://learn.microsoft.com/graph/api/resources/intune-devices-userexperienceanalyticscategory?view=graph-rest-1.0)
- [userExperienceAnalyticsDevicePerformance](https://learn.microsoft.com/graph/api/resources/intune-devices-userexperienceanalyticsdeviceperformance?view=graph-rest-1.0)
- [userExperienceAnalyticsDeviceScope](https://learn.microsoft.com/graph/api/resources/intune-devices-userexperienceanalyticsdevicescope?view=graph-rest-1.0)
- [userExperienceAnalyticsDeviceScopeSummary](https://learn.microsoft.com/graph/api/resources/intune-devices-userexperienceanalyticsdevicescopesummary?view=graph-rest-1.0)
- [userExperienceAnalyticsDeviceScores](https://learn.microsoft.com/graph/api/resources/intune-devices-userexperienceanalyticsdevicescores?view=graph-rest-1.0)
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
- [userExperienceAnalyticsOverview](https://learn.microsoft.com/graph/api/resources/intune-devices-userexperienceanalyticsoverview?view=graph-rest-1.0)
- [userExperienceAnalyticsRegressionSummary](https://learn.microsoft.com/graph/api/resources/intune-devices-userexperienceanalyticsregressionsummary?view=graph-rest-1.0)
- [userExperienceAnalyticsRemoteConnection](https://learn.microsoft.com/graph/api/resources/intune-devices-userexperienceanalyticsremoteconnection?view=graph-rest-1.0)
- [userExperienceAnalyticsResourcePerformance](https://learn.microsoft.com/graph/api/resources/intune-devices-userexperienceanalyticsresourceperformance?view=graph-rest-1.0)
- [userExperienceAnalyticsScoreHistory](https://learn.microsoft.com/graph/api/resources/intune-devices-userexperienceanalyticsscorehistory?view=graph-rest-1.0)
- [intune-devices-userexperienceanalyticssummarizedby](https://learn.microsoft.com/graph/api/resources/intune-devices-userexperienceanalyticssummarizedby?view=graph-rest-1.0)
- [userExperienceAnalyticsWorkFromAnywhereDevice](https://learn.microsoft.com/graph/api/resources/intune-devices-userexperienceanalyticsworkfromanywheredevice?view=graph-rest-1.0)
- [userExperienceAnalyticsWorkFromAnywhereDevicesSummary](https://learn.microsoft.com/graph/api/resources/intune-devices-userexperienceanalyticsworkfromanywheredevicessummary?view=graph-rest-1.0)
- [userExperienceAnalyticsWorkFromAnywhereHardwareReadinessMetric](https://learn.microsoft.com/graph/api/resources/intune-devices-userexperienceanalyticsworkfromanywherehardwarereadinessmetric?view=graph-rest-1.0)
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
- [deviceCategory](https://learn.microsoft.com/graph/api/resources/intune-onboarding-devicecategory?view=graph-rest-1.0)
- [intune-onboarding-microsoftstoreforbusinessportalselectionoptions](https://learn.microsoft.com/graph/api/resources/intune-onboarding-microsoftstoreforbusinessportalselectionoptions?view=graph-rest-1.0)
- [deviceManagementCachedReportConfiguration](https://learn.microsoft.com/graph/api/resources/intune-reporting-devicemanagementcachedreportconfiguration?view=graph-rest-1.0)
- [deviceManagementExportJob](https://learn.microsoft.com/graph/api/resources/intune-reporting-devicemanagementexportjob?view=graph-rest-1.0)
- [intune-reporting-devicemanagementexportjoblocalizationtype](https://learn.microsoft.com/graph/api/resources/intune-reporting-devicemanagementexportjoblocalizationtype?view=graph-rest-1.0)
- [intune-reporting-devicemanagementreportfileformat](https://learn.microsoft.com/graph/api/resources/intune-reporting-devicemanagementreportfileformat?view=graph-rest-1.0)
- [deviceManagementReports](https://learn.microsoft.com/graph/api/resources/intune-reporting-devicemanagementreports?view=graph-rest-1.0)
- [deviceManagementReportSchedule](https://learn.microsoft.com/graph/api/resources/intune-reporting-devicemanagementreportschedule?view=graph-rest-1.0)
- [intune-reporting-devicemanagementreportstatus](https://learn.microsoft.com/graph/api/resources/intune-reporting-devicemanagementreportstatus?view=graph-rest-1.0)
- [intune-reporting-devicemanagementscheduledreportrecurrence](https://learn.microsoft.com/graph/api/resources/intune-reporting-devicemanagementscheduledreportrecurrence?view=graph-rest-1.0)
- [intune-shared-actionstate](https://learn.microsoft.com/graph/api/resources/intune-shared-actionstate?view=graph-rest-1.0)
- [deviceAndAppManagementAssignmentTarget](https://learn.microsoft.com/graph/api/resources/intune-shared-deviceandappmanagementassignmenttarget?view=graph-rest-1.0)
- [deviceAppManagement](https://learn.microsoft.com/graph/api/resources/intune-shared-deviceappmanagement?view=graph-rest-1.0)
- [deviceCategory](https://learn.microsoft.com/graph/api/resources/intune-shared-devicecategory?view=graph-rest-1.0)
- [intune-shared-deviceenrollmenttype](https://learn.microsoft.com/graph/api/resources/intune-shared-deviceenrollmenttype?view=graph-rest-1.0)
- [deviceManagementDerivedCredentialSettings](https://learn.microsoft.com/graph/api/resources/intune-shared-devicemanagementderivedcredentialsettings?view=graph-rest-1.0)
- [intune-shared-enrollmentstate](https://learn.microsoft.com/graph/api/resources/intune-shared-enrollmentstate?view=graph-rest-1.0)
- [keyValuePair](https://learn.microsoft.com/graph/api/resources/intune-shared-keyvaluepair?view=graph-rest-1.0)
- [intune-shared-manageddeviceownertype](https://learn.microsoft.com/graph/api/resources/intune-shared-manageddeviceownertype?view=graph-rest-1.0)
- [intune-shared-managementagenttype](https://learn.microsoft.com/graph/api/resources/intune-shared-managementagenttype?view=graph-rest-1.0)
- [mobileAppTroubleshootingEvent](https://learn.microsoft.com/graph/api/resources/intune-shared-mobileapptroubleshootingevent?view=graph-rest-1.0)
- [intune-shared-ownertype](https://learn.microsoft.com/graph/api/resources/intune-shared-ownertype?view=graph-rest-1.0)
- [report](https://learn.microsoft.com/graph/api/resources/intune-shared-report?view=graph-rest-1.0)
- [reportRoot](https://learn.microsoft.com/graph/api/resources/intune-shared-reportroot?view=graph-rest-1.0)
- [intune-shared-runstate](https://learn.microsoft.com/graph/api/resources/intune-shared-runstate?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/intune-shared-user?view=graph-rest-1.0)
- [appleVppTokenTroubleshootingEvent](https://learn.microsoft.com/graph/api/resources/intune-troubleshooting-applevpptokentroubleshootingevent?view=graph-rest-1.0)
- [intune-troubleshooting-deviceenrollmentfailurereason](https://learn.microsoft.com/graph/api/resources/intune-troubleshooting-deviceenrollmentfailurereason?view=graph-rest-1.0)
- [deviceManagementAutopilotEvent](https://learn.microsoft.com/graph/api/resources/intune-troubleshooting-devicemanagementautopilotevent?view=graph-rest-1.0)
- [intune-troubleshooting-devicemanagementautopilotpolicycompliancestatus](https://learn.microsoft.com/graph/api/resources/intune-troubleshooting-devicemanagementautopilotpolicycompliancestatus?view=graph-rest-1.0)
- [deviceManagementAutopilotPolicyStatusDetail](https://learn.microsoft.com/graph/api/resources/intune-troubleshooting-devicemanagementautopilotpolicystatusdetail?view=graph-rest-1.0)
- [intune-troubleshooting-devicemanagementautopilotpolicytype](https://learn.microsoft.com/graph/api/resources/intune-troubleshooting-devicemanagementautopilotpolicytype?view=graph-rest-1.0)
- [deviceManagementTroubleshootingErrorDetails](https://learn.microsoft.com/graph/api/resources/intune-troubleshooting-devicemanagementtroubleshootingerrordetails?view=graph-rest-1.0)
- [deviceManagementTroubleshootingEvent](https://learn.microsoft.com/graph/api/resources/intune-troubleshooting-devicemanagementtroubleshootingevent?view=graph-rest-1.0)
- [enrollmentTroubleshootingEvent](https://learn.microsoft.com/graph/api/resources/intune-troubleshooting-enrollmenttroubleshootingevent?view=graph-rest-1.0)
- [keyValuePair](https://learn.microsoft.com/graph/api/resources/intune-troubleshooting-keyvaluepair?view=graph-rest-1.0)
- [managedDeviceSummarizedAppState](https://learn.microsoft.com/graph/api/resources/intune-troubleshooting-manageddevicesummarizedappstate?view=graph-rest-1.0)
- [mobileAppIntentAndState](https://learn.microsoft.com/graph/api/resources/intune-troubleshooting-mobileappintentandstate?view=graph-rest-1.0)
- [mobileAppIntentAndStateDetail](https://learn.microsoft.com/graph/api/resources/intune-troubleshooting-mobileappintentandstatedetail?view=graph-rest-1.0)
- [mobileAppTroubleshootingHistoryItem](https://learn.microsoft.com/graph/api/resources/intune-troubleshooting-mobileapptroubleshootinghistoryitem?view=graph-rest-1.0)
- [report](https://learn.microsoft.com/graph/api/resources/intune-troubleshooting-report?view=graph-rest-1.0)
- [reportRoot](https://learn.microsoft.com/graph/api/resources/intune-troubleshooting-reportroot?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/intune-troubleshooting-user?view=graph-rest-1.0)
- [intune-troubleshooting-windowsautopilotdeploymentstate](https://learn.microsoft.com/graph/api/resources/intune-troubleshooting-windowsautopilotdeploymentstate?view=graph-rest-1.0)
- [intune-troubleshooting-windowsautopilotenrollmenttype](https://learn.microsoft.com/graph/api/resources/intune-troubleshooting-windowsautopilotenrollmenttype?view=graph-rest-1.0)
- [deviceCompliancePolicySettingStateSummary](https://learn.microsoft.com/graph/api/resources/managedtenants-devicecompliancepolicysettingstatesummary?view=graph-rest-1.0)
- [managedDeviceCompliance](https://learn.microsoft.com/graph/api/resources/managedtenants-manageddevicecompliance?view=graph-rest-1.0)
- [managedDeviceComplianceTrend](https://learn.microsoft.com/graph/api/resources/managedtenants-manageddevicecompliancetrend?view=graph-rest-1.0)
- [windowsDeviceMalwareState](https://learn.microsoft.com/graph/api/resources/managedtenants-windowsdevicemalwarestate?view=graph-rest-1.0)
- [windowsProtectionState](https://learn.microsoft.com/graph/api/resources/managedtenants-windowsprotectionstate?view=graph-rest-1.0)
