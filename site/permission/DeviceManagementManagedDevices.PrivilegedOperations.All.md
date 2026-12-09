# DeviceManagementManagedDevices.PrivilegedOperations.All

> Allows the app to perform remote high impact actions such as wiping the device or resetting the passcode on devices managed by Microsoft Intune.

Source: https://graphpermissions.merill.net/permission/DeviceManagementManagedDevices.PrivilegedOperations.All.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Perform user-impacting remote actions on Microsoft Intune devices
- Description: Allows the app to perform remote high impact actions such as wiping the device or resetting the passcode on devices managed by Microsoft Intune, without a signed-in user.
- ID: 5b07b0dd-2377-4e44-a38d-703f09a0dc3c
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Perform user-impacting remote actions on Microsoft Intune devices
- Description: Allows the app to perform remote high impact actions such as wiping the device or resetting the passcode on devices managed by Microsoft Intune.
- ID: 3404d2bf-2b13-457e-a330-c24615765193
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## Notes

Using the Microsoft Graph APIs to configure Intune controls and policies still requires that the Intune service is [correctly licensed](https://docs.microsoft.com/mem/intune/fundamentals/licenses) by the customer.

These permissions aren't supported for personal Microsoft accounts.

## APIs (328)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/deviceManagement/comanagedDevices/{id}/activateDeviceEsim` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Initialize-MgBetaDeviceManagementComanagedDeviceEsim |
| POST | `/devicemanagement/comanageddevices/{id}/bypassactivationlock` | beta | Application, Delegated | Application, Delegated |  | Skip-MgBetaDeviceManagementComanagedDeviceActivationLock |
| POST | `/deviceManagement/comanagedDevices/{id}/changeAssignments` | beta | Application, Delegated |  |  | Rename-MgBetaDeviceManagementComanagedDeviceAssignment |
| POST | `/deviceManagement/comanagedDevices/{id}/cleanWindowsDevice` | beta | Application, Delegated | Application, Delegated |  | Invoke-MgBetaCleanDeviceManagementComanagedDeviceWindowsDevice |
| POST | `/deviceManagement/comanagedDevices/{id}/deleteUserFromSharedAppleDevice` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaDeviceManagementComanagedDeviceUserFromSharedAppleDevice |
| POST | `/deviceManagement/comanagedDevices/{id}/deprovision` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Invoke-MgBetaDeprovisionDeviceManagementComanagedDevice |
| POST | `/deviceManagement/comanagedDevices/{id}/disable` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Disable-MgBetaDeviceManagementComanagedDevice |
| POST | `/deviceManagement/comanagedDevices/{id}/disableLostMode` | beta | Application, Delegated | Application, Delegated |  | Disable-MgBetaDeviceManagementComanagedDeviceLostMode |
| POST | `/deviceManagement/comanagedDevices/{id}/enableLostMode` | beta | Application, Delegated | Application, Delegated |  | Enable-MgBetaDeviceManagementComanagedDeviceLostMode |
| POST | `/deviceManagement/comanagedDevices/{id}/enrollNowAction` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Invoke-MgBetaEnrollDeviceManagementComanagedDeviceNowAction |
| GET | `/deviceManagement/comanagedDevices/{id}/getFileVaultKey` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementComanagedDeviceFileVaultKey |
| POST | `/deviceManagement/comanagedDevices/{id}/initiateDeviceAttestation` | beta | Application, Delegated |  |  | Invoke-MgBetaInitiateDeviceManagementComanagedDeviceAttestation |
| POST | `/deviceManagement/comanagedDevices/{id}/initiateMobileDeviceManagementKeyRecovery` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Invoke-MgBetaInitiateDeviceManagementComanagedDeviceMobileDeviceManagementKeyRecovery |
| POST | `/deviceManagement/comanagedDevices/{id}/initiateOnDemandProactiveRemediation` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Invoke-MgBetaInitiateDeviceManagementComanagedDeviceOnDemandProactiveRemediation |
| POST | `/devicemanagement/comanageddevices/{id}/locatedevice` | beta | Application, Delegated | Application, Delegated |  | Find-MgBetaDeviceManagementComanagedDevice |
| POST | `/deviceManagement/comanagedDevices/{id}/logoutSharedAppleDeviceActiveUser` | beta | Application, Delegated | Application, Delegated |  | Invoke-MgBetaLogoutDeviceManagementComanagedDeviceSharedAppleDeviceActiveUser |
| POST | `/deviceManagement/comanagedDevices/{id}/pauseConfigurationRefresh` | beta | Application, Delegated |  |  | Suspend-MgBetaDeviceManagementComanagedDeviceConfigurationRefresh |
| POST | `/deviceManagement/comanagedDevices/{id}/playLostModeSound` | beta | Application, Delegated | Application, Delegated |  | Invoke-MgBetaPlayDeviceManagementComanagedDeviceLostModeSound |
| POST | `/deviceManagement/comanagedDevices/{id}/rebootNow` | beta | Application, Delegated | Application, Delegated |  | Restart-MgBetaDeviceManagementComanagedDeviceNow |
| POST | `/deviceManagement/comanagedDevices/{id}/recoverPasscode` | beta | Application, Delegated | Application, Delegated |  | Restore-MgBetaDeviceManagementComanagedDevicePasscode |
| POST | `/deviceManagement/comanagedDevices/{id}/reenable` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Invoke-MgBetaReenableDeviceManagementComanagedDevice |
| POST | `/deviceManagement/comanagedDevices/{id}/remoteLock` | beta | Application, Delegated | Application, Delegated |  | Lock-MgBetaDeviceManagementComanagedDeviceRemote |
| POST | `/deviceManagement/comanagedDevices/{id}/removeDeviceFirmwareConfigurationInterfaceManagement` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Remove-MgBetaDeviceManagementComanagedDeviceFirmwareConfigurationInterfaceManagement |
| POST | `/deviceManagement/comanagedDevices/{id}/resetPasscode` | beta | Application, Delegated | Application, Delegated |  | Reset-MgBetaDeviceManagementComanagedDevicePasscode |
| POST | `/deviceManagement/comanagedDevices/{id}/restoreManagedHomeScreen` | beta | Application, Delegated |  |  | Restore-MgBetaDeviceManagementComanagedDeviceManagedHomeScreen |
| POST | `/deviceManagement/comanagedDevices/{id}/retire` | beta | Application, Delegated | Application, Delegated |  | Invoke-MgBetaRetireDeviceManagementComanagedDevice |
| GET | `/deviceManagement/comanagedDevices/{id}/retrieveMacOSManagedDeviceLocalAdminAccountDetail` | beta | Application, Delegated |  |  | Get-MgBetaDeviceManagementComanagedDeviceMacOSManagedDeviceLocalAdminAccountDetail |
| GET | `/deviceManagement/comanagedDevices/{id}/retrieveRecoveryLockPasscode` | beta | Application, Delegated |  |  | Get-MgBetaDeviceManagementComanagedDeviceRecoveryLockPasscode |
| POST | `/deviceManagement/comanagedDevices/{id}/revokeAppleVppLicenses` | beta | Application, Delegated | Application, Delegated |  | Revoke-MgBetaDeviceManagementComanagedDeviceAppleVppLicense |
| POST | `/deviceManagement/comanagedDevices/{id}/rotateFileVaultKey` | beta | Application, Delegated | Application, Delegated |  | Invoke-MgBetaRotateDeviceManagementComanagedDeviceFileVaultKey |
| POST | `/deviceManagement/comanagedDevices/{id}/rotateLocalAdminPassword` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Invoke-MgBetaRotateDeviceManagementComanagedDeviceLocalAdminPassword |
| POST | `/deviceManagement/comanagedDevices/{id}/setDeviceName` | beta | Application, Delegated | Application, Delegated |  | Set-MgBetaDeviceManagementComanagedDeviceName |
| POST | `/deviceManagement/comanagedDevices/{id}/shutDown` | beta | Application, Delegated | Application, Delegated |  | Invoke-MgBetaDownDeviceManagementComanagedDeviceShut |
| POST | `/deviceManagement/comanagedDevices/{id}/suspendManagedHomeScreen` | beta | Application, Delegated |  |  | Suspend-MgBetaDeviceManagementComanagedDeviceManagedHomeScreen |
| POST | `/deviceManagement/comanagedDevices/{id}/syncDevice` | beta | Application, Delegated | Application, Delegated |  | Sync-MgBetaDeviceManagementComanagedDevice |
| POST | `/deviceManagement/comanagedDevices/{id}/triggerConfigurationManagerAction` | beta | Application, Delegated | Application, Delegated |  | Start-MgBetaDeviceManagementComanagedDeviceConfigurationManagerAction |
| POST | `/deviceManagement/comanagedDevices/{id}/updateWindowsDeviceAccount` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaDeviceManagementComanagedDeviceWindowsDeviceAccount |
| POST | `/deviceManagement/comanagedDevices/{id}/windowsDefenderScan` | beta | Application, Delegated | Application, Delegated |  | Invoke-MgBetaScanDeviceManagementComanagedDeviceWindowsDefender |
| POST | `/deviceManagement/comanagedDevices/{id}/windowsDefenderUpdateSignatures` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/comanagedDevices/{id}/wipe` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | Clear-MgBetaDeviceManagementComanagedDevice |
| POST | `/deviceManagement/comanagedDevices/executeAction` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Invoke-MgBetaExecuteDeviceManagementComanagedDeviceAction |
| POST | `/deviceManagement/comanagedDevices/moveDevicesToOU` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Move-MgBetaDeviceManagementComanagedDeviceToOu |
| POST | `/devicemanagement/detectedapps/{id}/manageddevices/{id}/bypassactivationlock` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/detectedApps/{id}/managedDevices/{id}/cleanWindowsDevice` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/detectedApps/{id}/managedDevices/{id}/deleteUserFromSharedAppleDevice` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/detectedApps/{id}/managedDevices/{id}/disableLostMode` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| POST | `/devicemanagement/detectedapps/{id}/manageddevices/{id}/locatedevice` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/detectedApps/{id}/managedDevices/{id}/logoutSharedAppleDeviceActiveUser` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/detectedApps/{id}/managedDevices/{id}/rebootNow` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/detectedApps/{id}/managedDevices/{id}/recoverPasscode` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/detectedApps/{id}/managedDevices/{id}/remoteLock` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/detectedApps/{id}/managedDevices/{id}/resetPasscode` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/detectedApps/{id}/managedDevices/{id}/retire` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/detectedApps/{id}/managedDevices/{id}/shutDown` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/detectedApps/{id}/managedDevices/{id}/syncDevice` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/detectedApps/{id}/managedDevices/{id}/updateWindowsDeviceAccount` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| POST | `/devicemanagement/detectedapps/{id}/manageddevices/{id}/users/{id}/manageddevices/{id}/bypassactivationlock` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/detectedApps/{id}/managedDevices/{id}/users/{id}/managedDevices/{id}/cleanWindowsDevice` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/detectedApps/{id}/managedDevices/{id}/users/{id}/managedDevices/{id}/deleteUserFromSharedAppleDevice` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/detectedApps/{id}/managedDevices/{id}/users/{id}/managedDevices/{id}/disableLostMode` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| POST | `/devicemanagement/detectedapps/{id}/manageddevices/{id}/users/{id}/manageddevices/{id}/locatedevice` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/detectedApps/{id}/managedDevices/{id}/users/{id}/managedDevices/{id}/logoutSharedAppleDeviceActiveUser` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/detectedApps/{id}/managedDevices/{id}/users/{id}/managedDevices/{id}/rebootNow` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/detectedApps/{id}/managedDevices/{id}/users/{id}/managedDevices/{id}/recoverPasscode` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/detectedApps/{id}/managedDevices/{id}/users/{id}/managedDevices/{id}/remoteLock` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/detectedApps/{id}/managedDevices/{id}/users/{id}/managedDevices/{id}/resetPasscode` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/detectedApps/{id}/managedDevices/{id}/users/{id}/managedDevices/{id}/retire` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/detectedApps/{id}/managedDevices/{id}/users/{id}/managedDevices/{id}/shutDown` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/detectedApps/{id}/managedDevices/{id}/users/{id}/managedDevices/{id}/syncDevice` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/detectedApps/{id}/managedDevices/{id}/users/{id}/managedDevices/{id}/updateWindowsDeviceAccount` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/detectedApps/{id}/managedDevices/{id}/users/{id}/managedDevices/{id}/windowsDefenderScan` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/detectedApps/{id}/managedDevices/{id}/users/{id}/managedDevices/{id}/windowsDefenderUpdateSignatures` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/detectedApps/{id}/managedDevices/{id}/users/{id}/managedDevices/{id}/wipe` | v1.0 | Application, Delegated |  | DeviceManagementManagedDevices.ReadWrite.All (Application) |  |
| POST | `/deviceManagement/detectedApps/{id}/managedDevices/{id}/users/{id}/removeAllDevicesFromManagement` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/detectedApps/{id}/managedDevices/{id}/windowsDefenderScan` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/detectedApps/{id}/managedDevices/{id}/windowsDefenderUpdateSignatures` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/detectedApps/{id}/managedDevices/{id}/wipe` | v1.0 | Application, Delegated |  | DeviceManagementManagedDevices.ReadWrite.All (Application) |  |
| POST | `/deviceManagement/deviceComplianceScripts/{id}/deviceRunStates/{id}/managedDevice/activateDeviceEsim` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/devicemanagement/devicecompliancescripts/{id}/devicerunstates/{id}/manageddevice/bypassactivationlock` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceComplianceScripts/{id}/deviceRunStates/{id}/managedDevice/changeAssignments` | beta | Application, Delegated |  |  |  |
| POST | `/deviceManagement/deviceComplianceScripts/{id}/deviceRunStates/{id}/managedDevice/cleanWindowsDevice` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceComplianceScripts/{id}/deviceRunStates/{id}/managedDevice/deleteUserFromSharedAppleDevice` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceComplianceScripts/{id}/deviceRunStates/{id}/managedDevice/deprovision` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/deviceComplianceScripts/{id}/deviceRunStates/{id}/managedDevice/disable` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/deviceComplianceScripts/{id}/deviceRunStates/{id}/managedDevice/disableLostMode` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceComplianceScripts/{id}/deviceRunStates/{id}/managedDevice/enableLostMode` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceComplianceScripts/{id}/deviceRunStates/{id}/managedDevice/enrollNowAction` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/deviceComplianceScripts/{id}/deviceRunStates/{id}/managedDevice/getFileVaultKey` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/deviceComplianceScripts/{id}/deviceRunStates/{id}/managedDevice/initiateDeviceAttestation` | beta | Application, Delegated |  |  |  |
| POST | `/deviceManagement/deviceComplianceScripts/{id}/deviceRunStates/{id}/managedDevice/initiateMobileDeviceManagementKeyRecovery` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/deviceComplianceScripts/{id}/deviceRunStates/{id}/managedDevice/initiateOnDemandProactiveRemediation` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/devicemanagement/devicecompliancescripts/{id}/devicerunstates/{id}/manageddevice/locatedevice` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceComplianceScripts/{id}/deviceRunStates/{id}/managedDevice/logoutSharedAppleDeviceActiveUser` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceComplianceScripts/{id}/deviceRunStates/{id}/managedDevice/pauseConfigurationRefresh` | beta | Application, Delegated |  |  |  |
| POST | `/deviceManagement/deviceComplianceScripts/{id}/deviceRunStates/{id}/managedDevice/playLostModeSound` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceComplianceScripts/{id}/deviceRunStates/{id}/managedDevice/rebootNow` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceComplianceScripts/{id}/deviceRunStates/{id}/managedDevice/recoverPasscode` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceComplianceScripts/{id}/deviceRunStates/{id}/managedDevice/reenable` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/deviceComplianceScripts/{id}/deviceRunStates/{id}/managedDevice/remoteLock` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceComplianceScripts/{id}/deviceRunStates/{id}/managedDevice/removeDeviceFirmwareConfigurationInterfaceManagement` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/deviceComplianceScripts/{id}/deviceRunStates/{id}/managedDevice/resetPasscode` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceComplianceScripts/{id}/deviceRunStates/{id}/managedDevice/restoreManagedHomeScreen` | beta | Application, Delegated |  |  |  |
| POST | `/deviceManagement/deviceComplianceScripts/{id}/deviceRunStates/{id}/managedDevice/retire` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/deviceComplianceScripts/{id}/deviceRunStates/{id}/managedDevice/retrieveMacOSManagedDeviceLocalAdminAccountDetail` | beta | Application, Delegated |  |  |  |
| GET | `/deviceManagement/deviceComplianceScripts/{id}/deviceRunStates/{id}/managedDevice/retrieveRecoveryLockPasscode` | beta | Application, Delegated |  |  |  |
| POST | `/deviceManagement/deviceComplianceScripts/{id}/deviceRunStates/{id}/managedDevice/revokeAppleVppLicenses` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceComplianceScripts/{id}/deviceRunStates/{id}/managedDevice/rotateFileVaultKey` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceComplianceScripts/{id}/deviceRunStates/{id}/managedDevice/rotateLocalAdminPassword` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/deviceComplianceScripts/{id}/deviceRunStates/{id}/managedDevice/setDeviceName` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceComplianceScripts/{id}/deviceRunStates/{id}/managedDevice/shutDown` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceComplianceScripts/{id}/deviceRunStates/{id}/managedDevice/suspendManagedHomeScreen` | beta | Application, Delegated |  |  |  |
| POST | `/deviceManagement/deviceComplianceScripts/{id}/deviceRunStates/{id}/managedDevice/syncDevice` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceComplianceScripts/{id}/deviceRunStates/{id}/managedDevice/triggerConfigurationManagerAction` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceComplianceScripts/{id}/deviceRunStates/{id}/managedDevice/updateWindowsDeviceAccount` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceComplianceScripts/{id}/deviceRunStates/{id}/managedDevice/windowsDefenderScan` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceComplianceScripts/{id}/deviceRunStates/{id}/managedDevice/windowsDefenderUpdateSignatures` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceComplianceScripts/{id}/deviceRunStates/{id}/managedDevice/wipe` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| POST | `/deviceManagement/deviceHealthScripts/{id}/deviceRunStates/{id}/managedDevice/activateDeviceEsim` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/devicemanagement/devicehealthscripts/{id}/devicerunstates/{id}/manageddevice/bypassactivationlock` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceHealthScripts/{id}/deviceRunStates/{id}/managedDevice/changeAssignments` | beta | Application, Delegated |  |  |  |
| POST | `/deviceManagement/deviceHealthScripts/{id}/deviceRunStates/{id}/managedDevice/cleanWindowsDevice` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceHealthScripts/{id}/deviceRunStates/{id}/managedDevice/deleteUserFromSharedAppleDevice` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceHealthScripts/{id}/deviceRunStates/{id}/managedDevice/deprovision` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/deviceHealthScripts/{id}/deviceRunStates/{id}/managedDevice/disable` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/deviceHealthScripts/{id}/deviceRunStates/{id}/managedDevice/disableLostMode` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceHealthScripts/{id}/deviceRunStates/{id}/managedDevice/enableLostMode` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceHealthScripts/{id}/deviceRunStates/{id}/managedDevice/enrollNowAction` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/deviceHealthScripts/{id}/deviceRunStates/{id}/managedDevice/getFileVaultKey` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/deviceHealthScripts/{id}/deviceRunStates/{id}/managedDevice/initiateDeviceAttestation` | beta | Application, Delegated |  |  |  |
| POST | `/deviceManagement/deviceHealthScripts/{id}/deviceRunStates/{id}/managedDevice/initiateMobileDeviceManagementKeyRecovery` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/deviceHealthScripts/{id}/deviceRunStates/{id}/managedDevice/initiateOnDemandProactiveRemediation` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/devicemanagement/devicehealthscripts/{id}/devicerunstates/{id}/manageddevice/locatedevice` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceHealthScripts/{id}/deviceRunStates/{id}/managedDevice/logoutSharedAppleDeviceActiveUser` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceHealthScripts/{id}/deviceRunStates/{id}/managedDevice/pauseConfigurationRefresh` | beta | Application, Delegated |  |  |  |
| POST | `/deviceManagement/deviceHealthScripts/{id}/deviceRunStates/{id}/managedDevice/playLostModeSound` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceHealthScripts/{id}/deviceRunStates/{id}/managedDevice/rebootNow` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceHealthScripts/{id}/deviceRunStates/{id}/managedDevice/recoverPasscode` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceHealthScripts/{id}/deviceRunStates/{id}/managedDevice/reenable` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/deviceHealthScripts/{id}/deviceRunStates/{id}/managedDevice/remoteLock` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceHealthScripts/{id}/deviceRunStates/{id}/managedDevice/removeDeviceFirmwareConfigurationInterfaceManagement` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/deviceHealthScripts/{id}/deviceRunStates/{id}/managedDevice/resetPasscode` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceHealthScripts/{id}/deviceRunStates/{id}/managedDevice/restoreManagedHomeScreen` | beta | Application, Delegated |  |  |  |
| POST | `/deviceManagement/deviceHealthScripts/{id}/deviceRunStates/{id}/managedDevice/retire` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/deviceHealthScripts/{id}/deviceRunStates/{id}/managedDevice/retrieveMacOSManagedDeviceLocalAdminAccountDetail` | beta | Application, Delegated |  |  |  |
| GET | `/deviceManagement/deviceHealthScripts/{id}/deviceRunStates/{id}/managedDevice/retrieveRecoveryLockPasscode` | beta | Application, Delegated |  |  |  |
| POST | `/deviceManagement/deviceHealthScripts/{id}/deviceRunStates/{id}/managedDevice/revokeAppleVppLicenses` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceHealthScripts/{id}/deviceRunStates/{id}/managedDevice/rotateFileVaultKey` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceHealthScripts/{id}/deviceRunStates/{id}/managedDevice/rotateLocalAdminPassword` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/deviceHealthScripts/{id}/deviceRunStates/{id}/managedDevice/setDeviceName` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceHealthScripts/{id}/deviceRunStates/{id}/managedDevice/shutDown` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceHealthScripts/{id}/deviceRunStates/{id}/managedDevice/suspendManagedHomeScreen` | beta | Application, Delegated |  |  |  |
| POST | `/deviceManagement/deviceHealthScripts/{id}/deviceRunStates/{id}/managedDevice/syncDevice` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceHealthScripts/{id}/deviceRunStates/{id}/managedDevice/triggerConfigurationManagerAction` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceHealthScripts/{id}/deviceRunStates/{id}/managedDevice/updateWindowsDeviceAccount` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceHealthScripts/{id}/deviceRunStates/{id}/managedDevice/windowsDefenderScan` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceHealthScripts/{id}/deviceRunStates/{id}/managedDevice/windowsDefenderUpdateSignatures` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceHealthScripts/{id}/deviceRunStates/{id}/managedDevice/wipe` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/activateDeviceEsim` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/devicemanagement/devicemanagementscripts/{id}/devicerunstates/{id}/manageddevice/bypassactivationlock` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/changeAssignments` | beta | Application, Delegated |  |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/cleanWindowsDevice` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/deleteUserFromSharedAppleDevice` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/deprovision` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/detectedApps/{id}/managedDevices/{id}/activateDeviceEsim` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/devicemanagement/devicemanagementscripts/{id}/devicerunstates/{id}/manageddevice/detectedapps/{id}/manageddevices/{id}/bypassactivationlock` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/detectedApps/{id}/managedDevices/{id}/changeAssignments` | beta | Application, Delegated |  |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/detectedApps/{id}/managedDevices/{id}/cleanWindowsDevice` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/detectedApps/{id}/managedDevices/{id}/deleteUserFromSharedAppleDevice` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/detectedApps/{id}/managedDevices/{id}/deprovision` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/detectedApps/{id}/managedDevices/{id}/disable` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/detectedApps/{id}/managedDevices/{id}/disableLostMode` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/detectedApps/{id}/managedDevices/{id}/enableLostMode` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/detectedApps/{id}/managedDevices/{id}/enrollNowAction` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/detectedApps/{id}/managedDevices/{id}/getFileVaultKey` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/detectedApps/{id}/managedDevices/{id}/initiateDeviceAttestation` | beta | Application, Delegated |  |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/detectedApps/{id}/managedDevices/{id}/initiateMobileDeviceManagementKeyRecovery` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/detectedApps/{id}/managedDevices/{id}/initiateOnDemandProactiveRemediation` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/devicemanagement/devicemanagementscripts/{id}/devicerunstates/{id}/manageddevice/detectedapps/{id}/manageddevices/{id}/locatedevice` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/detectedApps/{id}/managedDevices/{id}/logoutSharedAppleDeviceActiveUser` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/detectedApps/{id}/managedDevices/{id}/pauseConfigurationRefresh` | beta | Application, Delegated |  |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/detectedApps/{id}/managedDevices/{id}/playLostModeSound` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/detectedApps/{id}/managedDevices/{id}/rebootNow` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/detectedApps/{id}/managedDevices/{id}/recoverPasscode` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/detectedApps/{id}/managedDevices/{id}/reenable` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/detectedApps/{id}/managedDevices/{id}/remoteLock` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/detectedApps/{id}/managedDevices/{id}/removeDeviceFirmwareConfigurationInterfaceManagement` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/detectedApps/{id}/managedDevices/{id}/resetPasscode` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/detectedApps/{id}/managedDevices/{id}/restoreManagedHomeScreen` | beta | Application, Delegated |  |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/detectedApps/{id}/managedDevices/{id}/retire` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/detectedApps/{id}/managedDevices/{id}/retrieveMacOSManagedDeviceLocalAdminAccountDetail` | beta | Application, Delegated |  |  |  |
| GET | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/detectedApps/{id}/managedDevices/{id}/retrieveRecoveryLockPasscode` | beta | Application, Delegated |  |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/detectedApps/{id}/managedDevices/{id}/revokeAppleVppLicenses` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/detectedApps/{id}/managedDevices/{id}/rotateFileVaultKey` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/detectedApps/{id}/managedDevices/{id}/rotateLocalAdminPassword` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/detectedApps/{id}/managedDevices/{id}/setDeviceName` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/detectedApps/{id}/managedDevices/{id}/shutDown` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/detectedApps/{id}/managedDevices/{id}/suspendManagedHomeScreen` | beta | Application, Delegated |  |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/detectedApps/{id}/managedDevices/{id}/syncDevice` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/detectedApps/{id}/managedDevices/{id}/triggerConfigurationManagerAction` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/detectedApps/{id}/managedDevices/{id}/updateWindowsDeviceAccount` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/detectedApps/{id}/managedDevices/{id}/windowsDefenderScan` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/detectedApps/{id}/managedDevices/{id}/windowsDefenderUpdateSignatures` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/detectedApps/{id}/managedDevices/{id}/wipe` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/detectedApps/{id}/managedDevices/executeAction` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/detectedApps/{id}/managedDevices/moveDevicesToOU` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/disable` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/disableLostMode` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/enableLostMode` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/enrollNowAction` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/getFileVaultKey` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/initiateDeviceAttestation` | beta | Application, Delegated |  |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/initiateMobileDeviceManagementKeyRecovery` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/initiateOnDemandProactiveRemediation` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/devicemanagement/devicemanagementscripts/{id}/devicerunstates/{id}/manageddevice/locatedevice` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/logoutSharedAppleDeviceActiveUser` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/pauseConfigurationRefresh` | beta | Application, Delegated |  |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/playLostModeSound` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/rebootNow` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/recoverPasscode` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/reenable` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/remoteLock` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/removeDeviceFirmwareConfigurationInterfaceManagement` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/resetPasscode` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/restoreManagedHomeScreen` | beta | Application, Delegated |  |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/retire` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/retrieveMacOSManagedDeviceLocalAdminAccountDetail` | beta | Application, Delegated |  |  |  |
| GET | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/retrieveRecoveryLockPasscode` | beta | Application, Delegated |  |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/revokeAppleVppLicenses` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/rotateFileVaultKey` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/rotateLocalAdminPassword` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/setDeviceName` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/shutDown` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/suspendManagedHomeScreen` | beta | Application, Delegated |  |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/syncDevice` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/triggerConfigurationManagerAction` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/updateWindowsDeviceAccount` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/users/{id}/managedDevices/{id}/activateDeviceEsim` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/devicemanagement/devicemanagementscripts/{id}/devicerunstates/{id}/manageddevice/users/{id}/manageddevices/{id}/bypassactivationlock` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/users/{id}/managedDevices/{id}/changeAssignments` | beta | Application, Delegated |  |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/users/{id}/managedDevices/{id}/cleanWindowsDevice` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/users/{id}/managedDevices/{id}/deleteUserFromSharedAppleDevice` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/users/{id}/managedDevices/{id}/deprovision` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/users/{id}/managedDevices/{id}/disable` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/users/{id}/managedDevices/{id}/disableLostMode` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/users/{id}/managedDevices/{id}/enableLostMode` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/users/{id}/managedDevices/{id}/enrollNowAction` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/users/{id}/managedDevices/{id}/getFileVaultKey` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/users/{id}/managedDevices/{id}/initiateDeviceAttestation` | beta | Application, Delegated |  |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/users/{id}/managedDevices/{id}/initiateMobileDeviceManagementKeyRecovery` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/users/{id}/managedDevices/{id}/initiateOnDemandProactiveRemediation` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/devicemanagement/devicemanagementscripts/{id}/devicerunstates/{id}/manageddevice/users/{id}/manageddevices/{id}/locatedevice` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/users/{id}/managedDevices/{id}/logoutSharedAppleDeviceActiveUser` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/users/{id}/managedDevices/{id}/pauseConfigurationRefresh` | beta | Application, Delegated |  |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/users/{id}/managedDevices/{id}/playLostModeSound` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/users/{id}/managedDevices/{id}/rebootNow` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/users/{id}/managedDevices/{id}/recoverPasscode` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/users/{id}/managedDevices/{id}/reenable` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/users/{id}/managedDevices/{id}/remoteLock` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/users/{id}/managedDevices/{id}/removeDeviceFirmwareConfigurationInterfaceManagement` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/users/{id}/managedDevices/{id}/resetPasscode` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/users/{id}/managedDevices/{id}/restoreManagedHomeScreen` | beta | Application, Delegated |  |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/users/{id}/managedDevices/{id}/retire` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/users/{id}/managedDevices/{id}/retrieveMacOSManagedDeviceLocalAdminAccountDetail` | beta | Application, Delegated |  |  |  |
| GET | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/users/{id}/managedDevices/{id}/retrieveRecoveryLockPasscode` | beta | Application, Delegated |  |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/users/{id}/managedDevices/{id}/revokeAppleVppLicenses` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/users/{id}/managedDevices/{id}/rotateFileVaultKey` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/users/{id}/managedDevices/{id}/rotateLocalAdminPassword` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/users/{id}/managedDevices/{id}/setDeviceName` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/users/{id}/managedDevices/{id}/shutDown` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/users/{id}/managedDevices/{id}/suspendManagedHomeScreen` | beta | Application, Delegated |  |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/users/{id}/managedDevices/{id}/syncDevice` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/users/{id}/managedDevices/{id}/triggerConfigurationManagerAction` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/users/{id}/managedDevices/{id}/updateWindowsDeviceAccount` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/users/{id}/managedDevices/{id}/windowsDefenderScan` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/users/{id}/managedDevices/{id}/windowsDefenderUpdateSignatures` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/users/{id}/managedDevices/{id}/wipe` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/users/{id}/managedDevices/executeAction` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/users/{id}/managedDevices/moveDevicesToOU` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/users/{id}/removeAllDevicesFromManagement` | beta | Application, Delegated |  |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/windowsDefenderScan` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/windowsDefenderUpdateSignatures` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/wipe` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/deviceManagement/hardwarePasswordDetails` | beta | Application, Delegated |  |  |  |
| GET | `/deviceManagement/hardwarePasswordDetails/{id}` | beta | Application, Delegated |  |  |  |
| DELETE | `/deviceManagement/hardwarePasswordDetails/{id}` | beta | Application, Delegated |  |  |  |
| POST | `/deviceManagement/managedDevices/{id}/activateDeviceEsim` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Initialize-MgBetaDeviceManagementManagedDeviceEsim |
| POST | `/devicemanagement/manageddevices/{id}/bypassactivationlock` | v1.0, beta | Application, Delegated | Application, Delegated |  | Skip-MgDeviceManagementManagedDeviceActivationLock, Skip-MgBetaDeviceManagementManagedDeviceActivationLock |
| POST | `/deviceManagement/managedDevices/{id}/changeAssignments` | beta | Application, Delegated |  |  | Rename-MgBetaDeviceManagementManagedDeviceAssignment |
| POST | `/deviceManagement/managedDevices/{id}/cleanWindowsDevice` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgCleanDeviceManagementManagedDeviceWindowsDevice, Invoke-MgBetaCleanDeviceManagementManagedDeviceWindowsDevice |
| POST | `/deviceManagement/managedDevices/{id}/deleteUserFromSharedAppleDevice` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgDeviceManagementManagedDeviceUserFromSharedAppleDevice, Remove-MgBetaDeviceManagementManagedDeviceUserFromSharedAppleDevice |
| POST | `/deviceManagement/managedDevices/{id}/deprovision` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Invoke-MgBetaDeprovisionDeviceManagementManagedDevice |
| POST | `/deviceManagement/managedDevices/{id}/disable` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Disable-MgBetaDeviceManagementManagedDevice |
| POST | `/deviceManagement/managedDevices/{id}/disableLostMode` | v1.0, beta | Application, Delegated | Application, Delegated |  | Disable-MgDeviceManagementManagedDeviceLostMode, Disable-MgBetaDeviceManagementManagedDeviceLostMode |
| POST | `/deviceManagement/managedDevices/{id}/enableLostMode` | beta | Application, Delegated | Application, Delegated |  | Enable-MgBetaDeviceManagementManagedDeviceLostMode |
| POST | `/deviceManagement/managedDevices/{id}/enrollNowAction` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Invoke-MgBetaEnrollDeviceManagementManagedDeviceNowAction |
| GET | `/deviceManagement/managedDevices/{id}/getFileVaultKey` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementManagedDeviceFileVaultKey |
| GET | `/devicemanagement/manageddevices/{id}/getsyncstatus` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementManagedDeviceSyncStatus |
| POST | `/deviceManagement/managedDevices/{id}/initiateDeviceAttestation` | beta | Application, Delegated |  |  | Invoke-MgBetaInitiateDeviceManagementManagedDeviceAttestation |
| POST | `/deviceManagement/managedDevices/{id}/initiateMobileDeviceManagementKeyRecovery` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Invoke-MgBetaInitiateDeviceManagementManagedDeviceMobileDeviceManagementKeyRecovery |
| POST | `/deviceManagement/managedDevices/{id}/initiateOnDemandProactiveRemediation` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Invoke-MgBetaInitiateDeviceManagementManagedDeviceOnDemandProactiveRemediation |
| POST | `/devicemanagement/manageddevices/{id}/locatedevice` | v1.0, beta | Application, Delegated | Application, Delegated |  | Find-MgDeviceManagementManagedDevice, Find-MgBetaDeviceManagementManagedDevice |
| POST | `/deviceManagement/managedDevices/{id}/logoutSharedAppleDeviceActiveUser` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgLogoutDeviceManagementManagedDeviceSharedAppleDeviceActiveUser, Invoke-MgBetaLogoutDeviceManagementManagedDeviceSharedAppleDeviceActiveUser |
| POST | `/deviceManagement/managedDevices/{id}/pauseConfigurationRefresh` | beta | Application, Delegated |  |  | Suspend-MgBetaDeviceManagementManagedDeviceConfigurationRefresh |
| POST | `/deviceManagement/managedDevices/{id}/playLostModeSound` | beta | Application, Delegated | Application, Delegated |  | Invoke-MgBetaPlayDeviceManagementManagedDeviceLostModeSound |
| POST | `/deviceManagement/managedDevices/{id}/rebootNow` | v1.0, beta | Application, Delegated | Application, Delegated |  | Restart-MgDeviceManagementManagedDeviceNow, Restart-MgBetaDeviceManagementManagedDeviceNow |
| POST | `/deviceManagement/managedDevices/{id}/recoverPasscode` | v1.0, beta | Application, Delegated | Application, Delegated |  | Restore-MgDeviceManagementManagedDevicePasscode, Restore-MgBetaDeviceManagementManagedDevicePasscode |
| POST | `/deviceManagement/managedDevices/{id}/reenable` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Invoke-MgBetaReenableDeviceManagementManagedDevice |
| POST | `/deviceManagement/managedDevices/{id}/remoteLock` | v1.0, beta | Application, Delegated | Application, Delegated |  | Lock-MgDeviceManagementManagedDeviceRemote, Lock-MgBetaDeviceManagementManagedDeviceRemote |
| POST | `/deviceManagement/managedDevices/{id}/removeDeviceFirmwareConfigurationInterfaceManagement` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Remove-MgBetaDeviceManagementManagedDeviceFirmwareConfigurationInterfaceManagement |
| POST | `/deviceManagement/managedDevices/{id}/resetPasscode` | v1.0, beta | Application, Delegated | Application, Delegated |  | Reset-MgDeviceManagementManagedDevicePasscode, Reset-MgBetaDeviceManagementManagedDevicePasscode |
| POST | `/deviceManagement/managedDevices/{id}/restoreManagedHomeScreen` | beta | Application, Delegated |  |  | Restore-MgBetaDeviceManagementManagedDeviceManagedHomeScreen |
| POST | `/deviceManagement/managedDevices/{id}/retire` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgRetireDeviceManagementManagedDevice, Invoke-MgBetaRetireDeviceManagementManagedDevice |
| GET | `/deviceManagement/managedDevices/{id}/retrieveMacOSManagedDeviceLocalAdminAccountDetail` | beta | Application, Delegated |  |  | Get-MgBetaDeviceManagementManagedDeviceMacOSManagedDeviceLocalAdminAccountDetail |
| GET | `/deviceManagement/managedDevices/{id}/retrieveRecoveryLockPasscode` | beta | Application, Delegated |  |  | Get-MgBetaDeviceManagementManagedDeviceRecoveryLockPasscode |
| POST | `/deviceManagement/managedDevices/{id}/revokeAppleVppLicenses` | beta | Application, Delegated | Application, Delegated |  | Revoke-MgBetaDeviceManagementManagedDeviceAppleVppLicense |
| POST | `/deviceManagement/managedDevices/{id}/rotateFileVaultKey` | beta | Application, Delegated | Application, Delegated |  | Invoke-MgBetaRotateDeviceManagementManagedDeviceFileVaultKey |
| POST | `/deviceManagement/managedDevices/{id}/rotateLocalAdminPassword` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Invoke-MgBetaRotateDeviceManagementManagedDeviceLocalAdminPassword |
| POST | `/deviceManagement/managedDevices/{id}/setDeviceName` | beta | Application, Delegated | Application, Delegated |  | Set-MgBetaDeviceManagementManagedDeviceName |
| POST | `/deviceManagement/managedDevices/{id}/shutDown` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgDownDeviceManagementManagedDeviceShut, Invoke-MgBetaDownDeviceManagementManagedDeviceShut |
| POST | `/deviceManagement/managedDevices/{id}/suspendManagedHomeScreen` | beta | Application, Delegated |  |  | Suspend-MgBetaDeviceManagementManagedDeviceManagedHomeScreen |
| POST | `/deviceManagement/managedDevices/{id}/syncDevice` | v1.0, beta | Application, Delegated | Application, Delegated |  | Sync-MgDeviceManagementManagedDevice, Sync-MgBetaDeviceManagementManagedDevice |
| POST | `/deviceManagement/managedDevices/{id}/triggerConfigurationManagerAction` | beta | Application, Delegated | Application, Delegated |  | Start-MgBetaDeviceManagementManagedDeviceConfigurationManagerAction |
| POST | `/deviceManagement/managedDevices/{id}/updateWindowsDeviceAccount` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDeviceManagementManagedDeviceWindowsDeviceAccount, Update-MgBetaDeviceManagementManagedDeviceWindowsDeviceAccount |
| POST | `/deviceManagement/managedDevices/{id}/windowsDefenderScan` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgScanDeviceManagementManagedDeviceWindowsDefender, Invoke-MgBetaScanDeviceManagementManagedDeviceWindowsDefender |
| POST | `/deviceManagement/managedDevices/{id}/windowsDefenderUpdateSignatures` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/managedDevices/{id}/wipe` | v1.0, beta | Application, Delegated |  | DeviceManagementManagedDevices.ReadWrite.All (Application) | Clear-MgDeviceManagementManagedDevice, Clear-MgBetaDeviceManagementManagedDevice |
| POST | `/deviceManagement/managedDevices/executeAction` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Invoke-MgBetaExecuteDeviceManagementManagedDeviceAction |
| POST | `/deviceManagement/managedDevices/moveDevicesToOU` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Move-MgBetaDeviceManagementManagedDeviceToOu |

## Data it exposes

- [hardwarePasswordDetail](https://learn.microsoft.com/graph/api/resources/intune-deviceconfig-hardwarepassworddetail?view=graph-rest-1.0)
- [bulkManagedDeviceActionResult](https://learn.microsoft.com/graph/api/resources/intune-devices-bulkmanageddeviceactionresult?view=graph-rest-1.0)
- [configurationManagerAction](https://learn.microsoft.com/graph/api/resources/intune-devices-configurationmanageraction?view=graph-rest-1.0)
- [deviceAssignmentItem](https://learn.microsoft.com/graph/api/resources/intune-devices-deviceassignmentitem?view=graph-rest-1.0)
- [macOSManagedDeviceLocalAdminAccountDetail](https://learn.microsoft.com/graph/api/resources/intune-devices-macosmanageddevicelocaladminaccountdetail?view=graph-rest-1.0)
- [intune-devices-manageddeviceremoteaction](https://learn.microsoft.com/graph/api/resources/intune-devices-manageddeviceremoteaction?view=graph-rest-1.0)
- [intune-devices-obliterationbehavior](https://learn.microsoft.com/graph/api/resources/intune-devices-obliterationbehavior?view=graph-rest-1.0)
- [updateWindowsDeviceAccountActionParameter](https://learn.microsoft.com/graph/api/resources/intune-devices-updatewindowsdeviceaccountactionparameter?view=graph-rest-1.0)
