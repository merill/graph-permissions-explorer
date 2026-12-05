# DeviceManagementManagedDevices.Read.All

> Allows the app to read the properties of devices managed by Microsoft Intune.

Source: https://graphpermissions.merill.net/permission/DeviceManagementManagedDevices.Read.All.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Read Microsoft Intune devices
- Description: Allows the app to read the properties of devices managed by Microsoft Intune, without a signed-in user.
- ID: 2f51be20-0bb4-4fed-bf7b-db946066c75e
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read Microsoft Intune devices
- Description: Allows the app to read the properties of devices managed by Microsoft Intune.
- ID: 314874da-47d6-4978-88dc-cf0d37f0bb82
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## Notes

Using the Microsoft Graph APIs to configure Intune controls and policies still requires that the Intune service is [correctly licensed](https://docs.microsoft.com/mem/intune/fundamentals/licenses) by the customer.

These permissions aren't supported for personal Microsoft accounts.

## APIs (396)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/deviceAppManagement` | beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgBetaDeviceAppManagement |
| GET | `/deviceappmanagement/windowsmanagementapp` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceAppManagementWindowsManagementApp |
| GET | `/deviceappmanagement/windowsmanagementapp/healthstates` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceAppManagement/windowsManagementApp/healthStates/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceappmanagement/windowsmanagementapp/setasmanagedinstaller` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/devicemanagement` | v1.0, beta | Application, Delegated |  | DeviceManagementApps.Read.All (Application) | Get-MgDeviceManagement, Get-MgBetaDeviceManagement |
| GET | `/devicemanagement/applepushnotificationcertificate` | v1.0, beta | Application, Delegated |  | DeviceManagementServiceConfig.ReadWrite.All (Application) | Get-MgDeviceManagementApplePushNotificationCertificate, Get-MgBetaDeviceManagementApplePushNotificationCertificate |
| GET | `/deviceManagement/autopilotEvents` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementAutopilotEvent |
| GET | `/deviceManagement/autopilotEvents/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementAutopilotEvent |
| GET | `/deviceManagement/autopilotEvents/{id}/policyStatusDetails` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/autopilotEvents/{id}/policyStatusDetails/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/cloudPCConnectivityIssues` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/cloudPCConnectivityIssues/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/comanagedDevices` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementComanagedDevice |
| GET | `/deviceManagement/comanagedDevices/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementComanagedDevice |
| POST | `/devicemanagement/comanageddevices/{id}/activatedeviceesim` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Initialize-MgBetaDeviceManagementComanagedDeviceEsim |
| POST | `/devicemanagement/comanageddevices/{id}/deprovision` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Invoke-MgBetaDeprovisionDeviceManagementComanagedDevice |
| POST | `/devicemanagement/comanageddevices/{id}/disable` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Disable-MgBetaDeviceManagementComanagedDevice |
| POST | `/devicemanagement/comanageddevices/{id}/enrollnowaction` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Invoke-MgBetaEnrollDeviceManagementComanagedDeviceNowAction |
| GET | `/devicemanagement/comanageddevices/{id}/getfilevaultkey` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementComanagedDeviceFileVaultKey |
| GET | `/devicemanagement/comanageddevices/{id}/getoemwarranty` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/devicemanagement/comanageddevices/{id}/initiatemobiledevicemanagementkeyrecovery` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Invoke-MgBetaInitiateDeviceManagementComanagedDeviceMobileDeviceManagementKeyRecovery |
| POST | `/devicemanagement/comanageddevices/{id}/initiateondemandproactiveremediation` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Invoke-MgBetaInitiateDeviceManagementComanagedDeviceOnDemandProactiveRemediation |
| POST | `/devicemanagement/comanageddevices/{id}/reenable` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Invoke-MgBetaReenableDeviceManagementComanagedDevice |
| POST | `/devicemanagement/comanageddevices/{id}/removedevicefirmwareconfigurationinterfacemanagement` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Remove-MgBetaDeviceManagementComanagedDeviceFirmwareConfigurationInterfaceManagement |
| GET | `/deviceManagement/comanagedDevices/{id}/retrieveDeviceLocalAdminAccountDetail` | beta | Application, Delegated |  |  | Get-MgBetaDeviceManagementComanagedDeviceLocalAdminAccountDetail |
| POST | `/devicemanagement/comanageddevices/{id}/rotatelocaladminpassword` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Invoke-MgBetaRotateDeviceManagementComanagedDeviceLocalAdminPassword |
| GET | `/deviceManagement/comanagedDevices/appDiagnostics` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/comanagedDevices/downloadAppDiagnostics` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Invoke-MgBetaDownloadDeviceManagementComanagedDeviceAppDiagnostic |
| POST | `/deviceManagement/comanagedDevices/downloadPowerliftAppDiagnostic` | beta | Application, Delegated |  |  | Invoke-MgBetaDownloadDeviceManagementComanagedDevicePowerliftAppDiagnostic |
| POST | `/devicemanagement/comanageddevices/executeaction` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Invoke-MgBetaExecuteDeviceManagementComanagedDeviceAction |
| POST | `/devicemanagement/comanageddevices/movedevicestoou` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Move-MgBetaDeviceManagementComanagedDeviceToOu |
| GET | `/deviceManagement/comanagedDevices/retrievePowerliftAppDiagnosticsDetails` | beta | Application, Delegated |  |  |  |
| GET | `/deviceManagement/comanagementEligibleDevices` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementComanagementEligibleDevice |
| GET | `/deviceManagement/comanagementEligibleDevices/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementComanagementEligibleDevice |
| GET | `/deviceManagement/detectedApps` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementDetectedApp, Get-MgBetaDeviceManagementDetectedApp |
| GET | `/deviceManagement/detectedApps/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementDetectedApp, Get-MgBetaDeviceManagementDetectedApp |
| GET | `/deviceManagement/detectedApps/{id}/managedDevices` | v1.0 | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementDetectedAppManagedDevice |
| GET | `/deviceManagement/detectedApps/{id}/managedDevices/{id}` | v1.0 | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementDetectedAppManagedDevice |
| GET | `/deviceManagement/detectedApps/{id}/managedDevices/{id}/deviceCategory` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/detectedApps/{id}/managedDevices/{id}/logCollectionRequests/{id}/createDownloadUrl` | v1.0 | Application, Delegated |  |  |  |
| GET | `/deviceManagement/detectedApps/{id}/managedDevices/{id}/users` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/detectedApps/{id}/managedDevices/{id}/users/{id}` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/detectedApps/{id}/managedDevices/{id}/users/{id}/managedDevices` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/detectedApps/{id}/managedDevices/{id}/users/{id}/managedDevices/{id}` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/detectedApps/{id}/managedDevices/{id}/windowsProtectionState` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/detectedApps/{id}/managedDevices/{id}/windowsProtectionState/detectedMalwareState` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/detectedApps/{id}/managedDevices/{id}/windowsProtectionState/detectedMalwareState/{id}` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/deviceCategories` | v1.0, beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgDeviceManagementDeviceCategory, Get-MgBetaDeviceManagementDeviceCategory |
| GET | `/deviceManagement/deviceCategories/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgDeviceManagementDeviceCategory, Get-MgBetaDeviceManagementDeviceCategory |
| GET | `/devicemanagement/devicecompliancescripts` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/devicemanagement/devicecompliancescripts/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/deviceComplianceScripts/{id}/deviceRunStates` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/deviceComplianceScripts/{id}/deviceRunStates/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/deviceComplianceScripts/{id}/deviceRunStates/{id}/managedDevice` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/devicemanagement/devicecompliancescripts/{id}/devicerunstates/{id}/manageddevice/activatedeviceesim` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/devicemanagement/devicecompliancescripts/{id}/devicerunstates/{id}/manageddevice/deprovision` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/devicemanagement/devicecompliancescripts/{id}/devicerunstates/{id}/manageddevice/disable` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/devicemanagement/devicecompliancescripts/{id}/devicerunstates/{id}/manageddevice/enrollnowaction` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/devicemanagement/devicecompliancescripts/{id}/devicerunstates/{id}/manageddevice/getfilevaultkey` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/devicemanagement/devicecompliancescripts/{id}/devicerunstates/{id}/manageddevice/getoemwarranty` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/devicemanagement/devicecompliancescripts/{id}/devicerunstates/{id}/manageddevice/initiatemobiledevicemanagementkeyrecovery` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/devicemanagement/devicecompliancescripts/{id}/devicerunstates/{id}/manageddevice/initiateondemandproactiveremediation` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/devicemanagement/devicecompliancescripts/{id}/devicerunstates/{id}/manageddevice/reenable` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/devicemanagement/devicecompliancescripts/{id}/devicerunstates/{id}/manageddevice/removedevicefirmwareconfigurationinterfacemanagement` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/deviceComplianceScripts/{id}/deviceRunStates/{id}/managedDevice/retrieveDeviceLocalAdminAccountDetail` | beta | Application, Delegated |  |  |  |
| POST | `/devicemanagement/devicecompliancescripts/{id}/devicerunstates/{id}/manageddevice/rotatelocaladminpassword` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/deviceComplianceScripts/{id}/runSummary` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/devicemanagement/devicecustomattributeshellscripts` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/devicemanagement/devicecustomattributeshellscripts/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/deviceCustomAttributeShellScripts/{id}/assignments` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/deviceCustomAttributeShellScripts/{id}/assignments/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/devicemanagement/devicecustomattributeshellscripts/{id}/devicerunstates` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/deviceCustomAttributeShellScripts/{id}/deviceRunStates/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/devicemanagement/devicecustomattributeshellscripts/{id}/groupassignments` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/deviceCustomAttributeShellScripts/{id}/groupAssignments/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/devicemanagement/devicecustomattributeshellscripts/{id}/runsummary` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/devicemanagement/devicecustomattributeshellscripts/{id}/userrunstates` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/deviceCustomAttributeShellScripts/{id}/userRunStates/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/deviceHealthScripts/{id}/deviceRunStates/{id}/managedDevice` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementDeviceHealthScriptDeviceRunStateManagedDevice |
| POST | `/devicemanagement/devicehealthscripts/{id}/devicerunstates/{id}/manageddevice/activatedeviceesim` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/devicemanagement/devicehealthscripts/{id}/devicerunstates/{id}/manageddevice/deprovision` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/devicemanagement/devicehealthscripts/{id}/devicerunstates/{id}/manageddevice/disable` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/devicemanagement/devicehealthscripts/{id}/devicerunstates/{id}/manageddevice/enrollnowaction` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/devicemanagement/devicehealthscripts/{id}/devicerunstates/{id}/manageddevice/getfilevaultkey` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/devicemanagement/devicehealthscripts/{id}/devicerunstates/{id}/manageddevice/getoemwarranty` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/devicemanagement/devicehealthscripts/{id}/devicerunstates/{id}/manageddevice/initiatemobiledevicemanagementkeyrecovery` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/devicemanagement/devicehealthscripts/{id}/devicerunstates/{id}/manageddevice/initiateondemandproactiveremediation` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/devicemanagement/devicehealthscripts/{id}/devicerunstates/{id}/manageddevice/reenable` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/devicemanagement/devicehealthscripts/{id}/devicerunstates/{id}/manageddevice/removedevicefirmwareconfigurationinterfacemanagement` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/deviceHealthScripts/{id}/deviceRunStates/{id}/managedDevice/retrieveDeviceLocalAdminAccountDetail` | beta | Application, Delegated |  |  |  |
| POST | `/devicemanagement/devicehealthscripts/{id}/devicerunstates/{id}/manageddevice/rotatelocaladminpassword` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/deviceManagementScripts/{id}/assignments` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementScriptAssignment |
| GET | `/deviceManagement/deviceManagementScripts/{id}/assignments/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementScriptAssignment |
| GET | `/devicemanagement/devicemanagementscripts/{id}/devicerunstates` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementScriptDeviceRunState |
| GET | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementScriptDeviceRunState |
| GET | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementScriptDeviceRunStateManagedDevice |
| POST | `/devicemanagement/devicemanagementscripts/{id}/devicerunstates/{id}/manageddevice/activatedeviceesim` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/devicemanagement/devicemanagementscripts/{id}/devicerunstates/{id}/manageddevice/deprovision` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/detectedApps` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/detectedApps/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/detectedApps/{id}/managedDevices` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/detectedApps/{id}/managedDevices/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/devicemanagement/devicemanagementscripts/{id}/devicerunstates/{id}/manageddevice/detectedapps/{id}/manageddevices/{id}/activatedeviceesim` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/devicemanagement/devicemanagementscripts/{id}/devicerunstates/{id}/manageddevice/detectedapps/{id}/manageddevices/{id}/deprovision` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/devicemanagement/devicemanagementscripts/{id}/devicerunstates/{id}/manageddevice/detectedapps/{id}/manageddevices/{id}/disable` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/devicemanagement/devicemanagementscripts/{id}/devicerunstates/{id}/manageddevice/detectedapps/{id}/manageddevices/{id}/enrollnowaction` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/devicemanagement/devicemanagementscripts/{id}/devicerunstates/{id}/manageddevice/detectedapps/{id}/manageddevices/{id}/getfilevaultkey` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/devicemanagement/devicemanagementscripts/{id}/devicerunstates/{id}/manageddevice/detectedapps/{id}/manageddevices/{id}/getoemwarranty` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/devicemanagement/devicemanagementscripts/{id}/devicerunstates/{id}/manageddevice/detectedapps/{id}/manageddevices/{id}/initiatemobiledevicemanagementkeyrecovery` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/devicemanagement/devicemanagementscripts/{id}/devicerunstates/{id}/manageddevice/detectedapps/{id}/manageddevices/{id}/initiateondemandproactiveremediation` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/devicemanagement/devicemanagementscripts/{id}/devicerunstates/{id}/manageddevice/detectedapps/{id}/manageddevices/{id}/reenable` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/devicemanagement/devicemanagementscripts/{id}/devicerunstates/{id}/manageddevice/detectedapps/{id}/manageddevices/{id}/removedevicefirmwareconfigurationinterfacemanagement` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/detectedApps/{id}/managedDevices/{id}/retrieveDeviceLocalAdminAccountDetail` | beta | Application, Delegated |  |  |  |
| POST | `/devicemanagement/devicemanagementscripts/{id}/devicerunstates/{id}/manageddevice/detectedapps/{id}/manageddevices/{id}/rotatelocaladminpassword` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/detectedApps/{id}/managedDevices/appDiagnostics` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/detectedApps/{id}/managedDevices/downloadAppDiagnostics` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/detectedApps/{id}/managedDevices/downloadPowerliftAppDiagnostic` | beta | Application, Delegated |  |  |  |
| POST | `/devicemanagement/devicemanagementscripts/{id}/devicerunstates/{id}/manageddevice/detectedapps/{id}/manageddevices/executeaction` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/devicemanagement/devicemanagementscripts/{id}/devicerunstates/{id}/manageddevice/detectedapps/{id}/manageddevices/movedevicestoou` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/detectedApps/{id}/managedDevices/retrievePowerliftAppDiagnosticsDetails` | beta | Application, Delegated |  |  |  |
| GET | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/deviceCategory` | beta | Application, Delegated |  |  |  |
| POST | `/devicemanagement/devicemanagementscripts/{id}/devicerunstates/{id}/manageddevice/disable` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/devicemanagement/devicemanagementscripts/{id}/devicerunstates/{id}/manageddevice/enrollnowaction` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/devicemanagement/devicemanagementscripts/{id}/devicerunstates/{id}/manageddevice/getfilevaultkey` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/devicemanagement/devicemanagementscripts/{id}/devicerunstates/{id}/manageddevice/getoemwarranty` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/devicemanagement/devicemanagementscripts/{id}/devicerunstates/{id}/manageddevice/initiatemobiledevicemanagementkeyrecovery` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/devicemanagement/devicemanagementscripts/{id}/devicerunstates/{id}/manageddevice/initiateondemandproactiveremediation` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/logCollectionRequests` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/logCollectionRequests/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/logCollectionRequests/{id}/createDownloadUrl` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/logCollectionRequests/{id}/downloadDeviceLogs` | beta | Application, Delegated |  |  |  |
| POST | `/devicemanagement/devicemanagementscripts/{id}/devicerunstates/{id}/manageddevice/reenable` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/devicemanagement/devicemanagementscripts/{id}/devicerunstates/{id}/manageddevice/removedevicefirmwareconfigurationinterfacemanagement` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/retrieveDeviceLocalAdminAccountDetail` | beta | Application, Delegated |  |  |  |
| POST | `/devicemanagement/devicemanagementscripts/{id}/devicerunstates/{id}/manageddevice/rotatelocaladminpassword` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/users` | beta | Application, Delegated |  |  |  |
| GET | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/users/{id}` | beta | Application, Delegated |  |  |  |
| GET | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/users/{id}/getLoggedOnManagedDevices` | beta | Application, Delegated |  |  |  |
| GET | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/users/{id}/managedDevices` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/users/{id}/managedDevices/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/devicemanagement/devicemanagementscripts/{id}/devicerunstates/{id}/manageddevice/users/{id}/manageddevices/{id}/activatedeviceesim` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/devicemanagement/devicemanagementscripts/{id}/devicerunstates/{id}/manageddevice/users/{id}/manageddevices/{id}/deprovision` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/devicemanagement/devicemanagementscripts/{id}/devicerunstates/{id}/manageddevice/users/{id}/manageddevices/{id}/disable` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/devicemanagement/devicemanagementscripts/{id}/devicerunstates/{id}/manageddevice/users/{id}/manageddevices/{id}/enrollnowaction` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/devicemanagement/devicemanagementscripts/{id}/devicerunstates/{id}/manageddevice/users/{id}/manageddevices/{id}/getfilevaultkey` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/devicemanagement/devicemanagementscripts/{id}/devicerunstates/{id}/manageddevice/users/{id}/manageddevices/{id}/getoemwarranty` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/devicemanagement/devicemanagementscripts/{id}/devicerunstates/{id}/manageddevice/users/{id}/manageddevices/{id}/initiatemobiledevicemanagementkeyrecovery` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/devicemanagement/devicemanagementscripts/{id}/devicerunstates/{id}/manageddevice/users/{id}/manageddevices/{id}/initiateondemandproactiveremediation` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/devicemanagement/devicemanagementscripts/{id}/devicerunstates/{id}/manageddevice/users/{id}/manageddevices/{id}/reenable` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/devicemanagement/devicemanagementscripts/{id}/devicerunstates/{id}/manageddevice/users/{id}/manageddevices/{id}/removedevicefirmwareconfigurationinterfacemanagement` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/users/{id}/managedDevices/{id}/retrieveDeviceLocalAdminAccountDetail` | beta | Application, Delegated |  |  |  |
| POST | `/devicemanagement/devicemanagementscripts/{id}/devicerunstates/{id}/manageddevice/users/{id}/manageddevices/{id}/rotatelocaladminpassword` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/users/{id}/managedDevices/appDiagnostics` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/users/{id}/managedDevices/downloadAppDiagnostics` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/users/{id}/managedDevices/downloadPowerliftAppDiagnostic` | beta | Application, Delegated |  |  |  |
| POST | `/devicemanagement/devicemanagementscripts/{id}/devicerunstates/{id}/manageddevice/users/{id}/manageddevices/executeaction` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/devicemanagement/devicemanagementscripts/{id}/devicerunstates/{id}/manageddevice/users/{id}/manageddevices/movedevicestoou` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/users/{id}/managedDevices/retrievePowerliftAppDiagnosticsDetails` | beta | Application, Delegated |  |  |  |
| GET | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/windowsProtectionState` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/windowsProtectionState/detectedMalwareState` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates/{id}/managedDevice/windowsProtectionState/detectedMalwareState/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/devicemanagement/devicemanagementscripts/{id}/groupassignments` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementScriptGroupAssignment |
| GET | `/deviceManagement/deviceManagementScripts/{id}/groupAssignments/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementScriptGroupAssignment |
| GET | `/devicemanagement/devicemanagementscripts/{id}/runsummary` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementScriptRunSummary |
| GET | `/devicemanagement/devicemanagementscripts/{id}/userrunstates` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementScriptUserRunState |
| GET | `/deviceManagement/deviceManagementScripts/{id}/userRunStates/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementScriptUserRunState |
| GET | `/devicemanagement/devicemanagementscripts/{id}/userrunstates/{id}/devicerunstates` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementScriptUserRunStateDeviceRunState |
| GET | `/deviceManagement/deviceManagementScripts/{id}/userRunStates/{id}/deviceRunStates/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementScriptUserRunStateDeviceRunState |
| GET | `/devicemanagement/deviceshellscripts` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementDeviceShellScript |
| GET | `/devicemanagement/deviceshellscripts/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementDeviceShellScript |
| GET | `/deviceManagement/deviceShellScripts/{id}/assignments` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementDeviceShellScriptAssignment |
| GET | `/deviceManagement/deviceShellScripts/{id}/assignments/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementDeviceShellScriptAssignment |
| GET | `/devicemanagement/deviceshellscripts/{id}/devicerunstates` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementDeviceShellScriptDeviceRunState |
| GET | `/deviceManagement/deviceShellScripts/{id}/deviceRunStates/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementDeviceShellScriptDeviceRunState |
| GET | `/devicemanagement/deviceshellscripts/{id}/groupassignments` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementDeviceShellScriptGroupAssignment |
| GET | `/deviceManagement/deviceShellScripts/{id}/groupAssignments/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementDeviceShellScriptGroupAssignment |
| GET | `/devicemanagement/deviceshellscripts/{id}/runsummary` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementDeviceShellScriptRunSummary |
| GET | `/devicemanagement/deviceshellscripts/{id}/userrunstates` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementDeviceShellScriptUserRunState |
| GET | `/deviceManagement/deviceShellScripts/{id}/userRunStates/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementDeviceShellScriptUserRunState |
| GET | `/deviceManagement/getComanagedDevicesSummary` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementComanagedDeviceSummary |
| GET | `/deviceManagement/getComanagementEligibleDevicesSummary` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementComanagementEligibleDeviceSummary |
| GET | `/deviceManagement/managedDeviceCleanupRules` | beta | Application, Delegated |  |  | Get-MgBetaDeviceManagementManagedDeviceCleanupRule |
| GET | `/deviceManagement/managedDeviceCleanupRules/{id}` | beta | Application, Delegated |  |  | Get-MgBetaDeviceManagementManagedDeviceCleanupRule |
| GET | `/deviceManagement/managedDeviceOverview` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementManagedDeviceOverview, Get-MgBetaDeviceManagementManagedDeviceOverview |
| GET | `/deviceManagement/managedDevices` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementManagedDevice, Get-MgBetaDeviceManagementManagedDevice |
| GET | `/deviceManagement/managedDevices/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementManagedDevice, Get-MgBetaDeviceManagementManagedDevice |
| POST | `/devicemanagement/manageddevices/{id}/activatedeviceesim` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Initialize-MgBetaDeviceManagementManagedDeviceEsim |
| POST | `/devicemanagement/manageddevices/{id}/deprovision` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Invoke-MgBetaDeprovisionDeviceManagementManagedDevice |
| POST | `/devicemanagement/manageddevices/{id}/disable` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Disable-MgBetaDeviceManagementManagedDevice |
| POST | `/devicemanagement/manageddevices/{id}/enrollnowaction` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Invoke-MgBetaEnrollDeviceManagementManagedDeviceNowAction |
| GET | `/devicemanagement/manageddevices/{id}/getfilevaultkey` | v1.0, beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementManagedDeviceFileVaultKey |
| GET | `/devicemanagement/manageddevices/{id}/getoemwarranty` | v1.0, beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/devicemanagement/manageddevices/{id}/initiatemobiledevicemanagementkeyrecovery` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Invoke-MgBetaInitiateDeviceManagementManagedDeviceMobileDeviceManagementKeyRecovery |
| POST | `/devicemanagement/manageddevices/{id}/initiateondemandproactiveremediation` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Invoke-MgBetaInitiateDeviceManagementManagedDeviceOnDemandProactiveRemediation |
| POST | `/devicemanagement/manageddevices/{id}/reenable` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Invoke-MgBetaReenableDeviceManagementManagedDevice |
| POST | `/devicemanagement/manageddevices/{id}/removedevicefirmwareconfigurationinterfacemanagement` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Remove-MgBetaDeviceManagementManagedDeviceFirmwareConfigurationInterfaceManagement |
| GET | `/deviceManagement/managedDevices/{id}/retrieveDeviceLocalAdminAccountDetail` | beta | Application, Delegated |  |  | Get-MgBetaDeviceManagementManagedDeviceLocalAdminAccountDetail |
| POST | `/devicemanagement/manageddevices/{id}/rotatelocaladminpassword` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Invoke-MgBetaRotateDeviceManagementManagedDeviceLocalAdminPassword |
| GET | `/devicemanagement/manageddevices/{id}/shieldingstate` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/devicemanagement/manageddevices/{id}/shieldingstate/controls` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/devicemanagement/manageddevices/{id}/shieldingstate/controls/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/devicemanagement/manageddevices/{id}/shieldingstate/events` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/devicemanagement/manageddevices/{id}/shieldingstate/events/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/deviceManagement/managedDevices/appDiagnostics` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/managedDevices/downloadAppDiagnostics` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Invoke-MgBetaDownloadDeviceManagementManagedDeviceAppDiagnostic |
| POST | `/deviceManagement/managedDevices/downloadPowerliftAppDiagnostic` | beta | Application, Delegated |  |  | Invoke-MgBetaDownloadDeviceManagementManagedDevicePowerliftAppDiagnostic |
| POST | `/devicemanagement/manageddevices/executeaction` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Invoke-MgBetaExecuteDeviceManagementManagedDeviceAction |
| POST | `/devicemanagement/manageddevices/movedevicestoou` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Move-MgBetaDeviceManagementManagedDeviceToOu |
| GET | `/deviceManagement/managedDevices/retrievePowerliftAppDiagnosticsDetails` | beta | Application, Delegated |  |  |  |
| GET | `/deviceManagement/mobileAppTroubleshootingEvents` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementMobileAppTroubleshootingEvent, Get-MgBetaDeviceManagementMobileAppTroubleshootingEvent |
| GET | `/deviceManagement/mobileAppTroubleshootingEvents/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementMobileAppTroubleshootingEvent, Get-MgBetaDeviceManagementMobileAppTroubleshootingEvent |
| GET | `/deviceManagement/mobileAppTroubleshootingEvents/{id}/appLogCollectionRequests` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementMobileAppTroubleshootingEventAppLogCollectionRequest, Get-MgBetaDeviceManagementMobileAppTroubleshootingEventAppLogCollectionRequest |
| GET | `/deviceManagement/mobileAppTroubleshootingEvents/{id}/appLogCollectionRequests/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementMobileAppTroubleshootingEventAppLogCollectionRequest, Get-MgBetaDeviceManagementMobileAppTroubleshootingEventAppLogCollectionRequest |
| POST | `/deviceManagement/mobileAppTroubleshootingEvents/{id}/appLogCollectionRequests/{id}/createDownloadUrl` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgDeviceManagementMobileAppTroubleshootingEventAppLogCollectionRequestDownloadUrl, New-MgBetaDeviceManagementMobileAppTroubleshootingEventAppLogCollectionRequestDownloadUrl |
| GET | `/devicemanagement/oemwarrantyinformationonboarding` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/devicemanagement/oemwarrantyinformationonboarding/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/devicemanagement/oemwarrantyinformationonboarding/{id}/disable` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/devicemanagement/oemwarrantyinformationonboarding/{id}/enable` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/privilegeManagementElevations` | beta | Application, Delegated |  |  |  |
| GET | `/deviceManagement/privilegeManagementElevations/{id}` | beta | Application, Delegated |  |  |  |
| GET | `/deviceManagement/remoteActionAudits` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementRemoteActionAudit |
| GET | `/deviceManagement/remoteActionAudits/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementRemoteActionAudit |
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
| GET | `/deviceManagement/tenantAttachRBAC` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/devicemanagement/tenantattachrbac/enable` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/devicemanagement/tenantattachrbac/getstate` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/troubleshootingEvents` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementTroubleshootingEvent, Get-MgBetaDeviceManagementTroubleshootingEvent |
| GET | `/deviceManagement/troubleshootingEvents/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementTroubleshootingEvent, Get-MgBetaDeviceManagementTroubleshootingEvent |
| GET | `/deviceManagement/userExperienceAnalyticsAnomaly` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/userExperienceAnalyticsAnomaly/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/userExperienceAnalyticsAnomalyCorrelationGroupOverview` | beta | Application, Delegated |  |  |  |
| GET | `/deviceManagement/userExperienceAnalyticsAnomalyCorrelationGroupOverview/{id}` | beta | Application, Delegated |  |  |  |
| GET | `/deviceManagement/userExperienceAnalyticsAnomalyDevice` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/userExperienceAnalyticsAnomalyDevice/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/userExperienceAnalyticsAppHealthApplicationPerformance` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/userExperienceAnalyticsAppHealthApplicationPerformance/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/userExperienceAnalyticsAppHealthApplicationPerformanceByAppVersion` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/userExperienceAnalyticsAppHealthApplicationPerformanceByAppVersion/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/userExperienceAnalyticsAppHealthApplicationPerformanceByAppVersionDetails` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/userExperienceAnalyticsAppHealthApplicationPerformanceByAppVersionDetails/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/userExperienceAnalyticsAppHealthApplicationPerformanceByAppVersionDeviceId` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/userExperienceAnalyticsAppHealthApplicationPerformanceByAppVersionDeviceId/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/userExperienceAnalyticsAppHealthApplicationPerformanceByOSVersion` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/userExperienceAnalyticsAppHealthApplicationPerformanceByOSVersion/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/userExperienceAnalyticsAppHealthDeviceModelPerformance` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/userExperienceAnalyticsAppHealthDeviceModelPerformance/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/userExperienceAnalyticsAppHealthDevicePerformance` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/userExperienceAnalyticsAppHealthDevicePerformance/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/userExperienceAnalyticsAppHealthDevicePerformanceDetails` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/userExperienceAnalyticsAppHealthDevicePerformanceDetails/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/userExperienceAnalyticsAppHealthOSVersionPerformance` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/userExperienceAnalyticsAppHealthOSVersionPerformance/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/userExperienceAnalyticsAppHealthOverview` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/userExperienceAnalyticsBaselines` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/userExperienceAnalyticsBaselines/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/userExperienceAnalyticsBaselines/{id}/appHealthMetrics` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/userExperienceAnalyticsBaselines/{id}/batteryHealthMetrics` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/userExperienceAnalyticsBaselines/{id}/bestPracticesMetrics` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/userExperienceAnalyticsBaselines/{id}/deviceBootPerformanceMetrics` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/userExperienceAnalyticsBaselines/{id}/deviceBootPerformanceMetrics/metricValues` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/userExperienceAnalyticsBaselines/{id}/deviceBootPerformanceMetrics/metricValues/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/userExperienceAnalyticsBaselines/{id}/rebootAnalyticsMetrics` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/userExperienceAnalyticsBaselines/{id}/resourcePerformanceMetrics` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/userExperienceAnalyticsBaselines/{id}/workFromAnywhereMetrics` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/userExperienceAnalyticsBatteryHealthAppImpact` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/userExperienceAnalyticsBatteryHealthAppImpact/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/userExperienceAnalyticsBatteryHealthCapacityDetails` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/userExperienceAnalyticsBatteryHealthDeviceAppImpact` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/userExperienceAnalyticsBatteryHealthDeviceAppImpact/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/userExperienceAnalyticsBatteryHealthDevicePerformance` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/userExperienceAnalyticsBatteryHealthDevicePerformance/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/userExperienceAnalyticsBatteryHealthDeviceRuntimeHistory` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/userExperienceAnalyticsBatteryHealthDeviceRuntimeHistory/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/userExperienceAnalyticsBatteryHealthModelPerformance` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/userExperienceAnalyticsBatteryHealthModelPerformance/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/userExperienceAnalyticsBatteryHealthOsPerformance` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/userExperienceAnalyticsBatteryHealthOsPerformance/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/userExperienceAnalyticsBatteryHealthRuntimeDetails` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/userExperienceAnalyticsCategories/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/userExperienceAnalyticsDeviceMetricHistory` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/userExperienceAnalyticsDeviceMetricHistory/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/userExperienceAnalyticsDevicePerformance` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/userExperienceAnalyticsDevicePerformance/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/userExperienceAnalyticsDevicePerformance/summarizeDevicePerformanceDevices` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/userExperienceAnalyticsDeviceScope` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/devicemanagement/userexperienceanalyticsdevicescope/triggerdevicescopeaction` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/userExperienceAnalyticsDeviceScopes` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/userExperienceAnalyticsDeviceScopes/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/devicemanagement/userexperienceanalyticsdevicescopes/{id}/triggerdevicescopeaction` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/userExperienceAnalyticsDeviceScores` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/userExperienceAnalyticsDeviceScores/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/userExperienceAnalyticsDeviceStartupHistory` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/userExperienceAnalyticsDeviceStartupHistory/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/userExperienceAnalyticsDeviceStartupProcesses` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/userExperienceAnalyticsDeviceStartupProcesses/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/userExperienceAnalyticsDeviceStartupProcessPerformance` | v1.0, beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/userExperienceAnalyticsDeviceStartupProcessPerformance/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/userExperienceAnalyticsDevicesWithoutCloudIdentity` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/userExperienceAnalyticsDevicesWithoutCloudIdentity/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/userExperienceAnalyticsDeviceTimelineEvents/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/userExperienceAnalyticsImpactingProcess` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/userExperienceAnalyticsImpactingProcess/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/userExperienceAnalyticsMetricHistory` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/userExperienceAnalyticsMetricHistory/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/userExperienceAnalyticsMetricHistory/{id}/userExperienceAnalyticsMetric` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/userExperienceAnalyticsModelScores` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/userExperienceAnalyticsModelScores/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/userExperienceAnalyticsNotAutopilotReadyDevice` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/userExperienceAnalyticsNotAutopilotReadyDevice/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/userExperienceAnalyticsOverview` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/userExperienceAnalyticsRegressionSummary` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/userExperienceAnalyticsRegressionSummary/summarizeDeviceRegressionPerformance` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/userExperienceAnalyticsRemoteConnection` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/userExperienceAnalyticsRemoteConnection/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/userExperienceAnalyticsResourcePerformance` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/userExperienceAnalyticsResourcePerformance/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/userExperienceAnalyticsScoreHistory` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/userExperienceAnalyticsScoreHistory/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/userExperienceAnalyticsSummarizedDeviceScopes` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Invoke-MgBetaExperienceDeviceManagement |
| GET | `/deviceManagement/userExperienceAnalyticsSummarizeWorkFromAnywhereDevices` | v1.0, beta | Application, Delegated |  | DeviceManagementManagedDevices.ReadWrite.All (Application) | Invoke-MgExperienceDeviceManagement |
| GET | `/deviceManagement/userExperienceAnalyticsWorkFromAnywhereHardwareReadinessMetric` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/userExperienceAnalyticsWorkFromAnywhereMetrics` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/userExperienceAnalyticsWorkFromAnywhereMetrics/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/userExperienceAnalyticsWorkFromAnywhereMetrics/{id}/metricDevices` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/userExperienceAnalyticsWorkFromAnywhereMetrics/{id}/metricDevices/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/userExperienceAnalyticsWorkFromAnywhereModelPerformance` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/userExperienceAnalyticsWorkFromAnywhereModelPerformance/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/windowsMalwareInformation` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementWindowsMalwareInformation, Get-MgBetaDeviceManagementWindowsMalwareInformation |
| GET | `/deviceManagement/windowsMalwareInformation/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementWindowsMalwareInformation, Get-MgBetaDeviceManagementWindowsMalwareInformation |
| GET | `/deviceManagement/windowsMalwareInformation/{id}/deviceMalwareStates` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementWindowsMalwareInformationDeviceMalwareState, Get-MgBetaDeviceManagementWindowsMalwareInformationDeviceMalwareState |
| GET | `/deviceManagement/windowsMalwareInformation/{id}/deviceMalwareStates/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementWindowsMalwareInformationDeviceMalwareState, Get-MgBetaDeviceManagementWindowsMalwareInformationDeviceMalwareState |
| GET | `/devicemanagement/windowsmalwareinformation/{id}/windowsdevicesprotectionstate/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/reports` | v1.0, beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/reports/managedDeviceEnrollmentAbandonmentDetails` | beta | Application, Delegated |  |  |  |
| GET | `/reports/managedDeviceEnrollmentAbandonmentSummary` | beta | Application, Delegated |  |  |  |
| GET | `/reports/managedDeviceEnrollmentFailureDetails` | v1.0, beta | Application, Delegated |  | DeviceManagementManagedDevices.ReadWrite.All (Application) | Get-MgReportManagedDeviceEnrollmentFailureDetail, Get-MgBetaReportManagedDeviceEnrollmentFailureDetail |
| GET | `/reports/managedDeviceEnrollmentFailureTrends` | beta | Application, Delegated |  |  | Get-MgBetaReportManagedDeviceEnrollmentFailureTrend |
| GET | `/reports/managedDeviceEnrollmentTopFailures` | v1.0, beta | Application, Delegated |  | DeviceManagementManagedDevices.ReadWrite.All (Application) | Get-MgReportManagedDeviceEnrollmentTopFailure, Get-MgBetaReportManagedDeviceEnrollmentTopFailure |
| GET | `/tenantRelationships/managedTenants/deviceCompliancePolicySettingStateSummaries` | beta | Delegated | Delegated |  | Get-MgBetaTenantRelationshipManagedTenantDeviceCompliancePolicySettingStateSummary |
| GET | `/tenantRelationships/managedTenants/managedDeviceCompliances` | beta | Delegated | Delegated |  | Get-MgBetaTenantRelationshipManagedTenantManagedDeviceCompliance |
| GET | `/tenantRelationships/managedTenants/managedDeviceCompliances/{id}` | beta | Delegated | Delegated |  | Get-MgBetaTenantRelationshipManagedTenantManagedDeviceCompliance |
| GET | `/tenantRelationships/managedTenants/managedDeviceComplianceTrends` | beta | Delegated | Delegated |  | Get-MgBetaTenantRelationshipManagedTenantManagedDeviceComplianceTrend |
| GET | `/tenantRelationships/managedTenants/managedDeviceComplianceTrends/{id}` | beta | Delegated | Delegated |  | Get-MgBetaTenantRelationshipManagedTenantManagedDeviceComplianceTrend |
| GET | `/tenantRelationships/managedTenants/windowsDeviceMalwareStates` | beta | Delegated | Delegated |  | Get-MgBetaTenantRelationshipManagedTenantWindowsDeviceMalwareState |
| GET | `/tenantRelationships/managedTenants/windowsDeviceMalwareStates/{id}` | beta | Delegated | Delegated |  | Get-MgBetaTenantRelationshipManagedTenantWindowsDeviceMalwareState |
| GET | `/tenantRelationships/managedTenants/windowsProtectionStates` | beta | Delegated | Delegated |  | Get-MgBetaTenantRelationshipManagedTenantWindowsProtectionState |
| GET | `/tenantRelationships/managedTenants/windowsProtectionStates/{id}` | beta | Delegated | Delegated |  | Get-MgBetaTenantRelationshipManagedTenantWindowsProtectionState |
| GET | `/users` | v1.0, beta | Application, Delegated |  | User.Read.All (Application), User.ReadBasic.All (Delegated) | Get-MgUser, Get-MgBetaUser |
| GET | `/users/{id}` | v1.0, beta | Application, Delegated |  | User.Read.All (Application), User.Read (Delegated) | Get-MgUser, Get-MgBetaUser |
| GET | `/users/{id}/getLoggedOnManagedDevices` | beta |  |  |  | Get-MgBetaUserLoggedOnManagedDevice |
| GET | `/users/{id}/getManagedDevicesWithAppFailures` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserManagedDeviceWithAppFailure, Get-MgBetaUserManagedDeviceWithAppFailure |
| GET | `/users/{id}/getManagedDevicesWithFailedOrPendingApps` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaUserManagedDeviceWithFailedApp, Invoke-MgBetaPendingUserApp |
| GET | `/users/{id}/mobileAppIntentAndStates` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaUserMobileAppIntentAndState |
| GET | `/users/{id}/mobileAppIntentAndStates/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaUserMobileAppIntentAndState |
| GET | `/users/{id}/mobileAppTroubleshootingEvents` | beta | Application, Delegated |  |  | Get-MgBetaUserMobileAppTroubleshootingEvent |
| GET | `/users/{id}/mobileAppTroubleshootingEvents/{id}` | beta | Application, Delegated |  |  | Get-MgBetaUserMobileAppTroubleshootingEvent |
| GET | `/users/{id}/retrieveManagedDevicesWithAppInstallationIssues` | beta | Application, Delegated |  |  | Get-MgBetaUserManagedDeviceWithAppInstallationIssue |
| GET | `/users/microsoft.graph.AgentUser` | v1.0, beta | Application, Delegated |  | User.ReadBasic.All (Application) |  |

## Data it exposes

- [agentUser](https://learn.microsoft.com/graph/api/resources/agentuser?view=graph-rest-1.0)
- [appLogCollectionDownloadDetails](https://learn.microsoft.com/graph/api/resources/intune-devices-applogcollectiondownloaddetails?view=graph-rest-1.0)
- [appLogCollectionRequest](https://learn.microsoft.com/graph/api/resources/intune-devices-applogcollectionrequest?view=graph-rest-1.0)
- [cloudPCConnectivityIssue](https://learn.microsoft.com/graph/api/resources/intune-devices-cloudpcconnectivityissue?view=graph-rest-1.0)
- [comanagedDevicesSummary](https://learn.microsoft.com/graph/api/resources/intune-devices-comanageddevicessummary?view=graph-rest-1.0)
- [comanagementEligibleDevice](https://learn.microsoft.com/graph/api/resources/intune-devices-comanagementeligibledevice?view=graph-rest-1.0)
- [comanagementEligibleDevicesSummary](https://learn.microsoft.com/graph/api/resources/intune-devices-comanagementeligibledevicessummary?view=graph-rest-1.0)
- [detectedApp](https://learn.microsoft.com/graph/api/resources/intune-devices-detectedapp?view=graph-rest-1.0)
- [deviceCategory](https://learn.microsoft.com/graph/api/resources/intune-devices-devicecategory?view=graph-rest-1.0)
- [deviceComplianceScriptDeviceState](https://learn.microsoft.com/graph/api/resources/intune-devices-devicecompliancescriptdevicestate?view=graph-rest-1.0)
- [deviceComplianceScriptRunSummary](https://learn.microsoft.com/graph/api/resources/intune-devices-devicecompliancescriptrunsummary?view=graph-rest-1.0)
- [deviceLocalAdminAccountDetail](https://learn.microsoft.com/graph/api/resources/intune-devices-devicelocaladminaccountdetail?view=graph-rest-1.0)
- [deviceLogCollectionResponse](https://learn.microsoft.com/graph/api/resources/intune-devices-devicelogcollectionresponse?view=graph-rest-1.0)
- [deviceManagementScriptAssignment](https://learn.microsoft.com/graph/api/resources/intune-devices-devicemanagementscriptassignment?view=graph-rest-1.0)
- [deviceManagementScriptDeviceState](https://learn.microsoft.com/graph/api/resources/intune-devices-devicemanagementscriptdevicestate?view=graph-rest-1.0)
- [deviceManagementScriptGroupAssignment](https://learn.microsoft.com/graph/api/resources/intune-devices-devicemanagementscriptgroupassignment?view=graph-rest-1.0)
- [deviceManagementScriptUserState](https://learn.microsoft.com/graph/api/resources/intune-devices-devicemanagementscriptuserstate?view=graph-rest-1.0)
- [malwareStateForWindowsDevice](https://learn.microsoft.com/graph/api/resources/intune-devices-malwarestateforwindowsdevice?view=graph-rest-1.0)
- [managedDevice](https://learn.microsoft.com/graph/api/resources/intune-devices-manageddevice?view=graph-rest-1.0)
- [managedDeviceCleanupRule](https://learn.microsoft.com/graph/api/resources/intune-devices-manageddevicecleanuprule?view=graph-rest-1.0)
- [managedDeviceOverview](https://learn.microsoft.com/graph/api/resources/intune-devices-manageddeviceoverview?view=graph-rest-1.0)
- [mobileAppTroubleshootingEvent](https://learn.microsoft.com/graph/api/resources/intune-devices-mobileapptroubleshootingevent?view=graph-rest-1.0)
- [powerliftAppDiagnosticDownloadRequest](https://learn.microsoft.com/graph/api/resources/intune-devices-powerliftappdiagnosticdownloadrequest?view=graph-rest-1.0)
- [powerliftDownloadRequest](https://learn.microsoft.com/graph/api/resources/intune-devices-powerliftdownloadrequest?view=graph-rest-1.0)
- [powerliftIncidentDetail](https://learn.microsoft.com/graph/api/resources/intune-devices-powerliftincidentdetail?view=graph-rest-1.0)
- [powerliftIncidentMetadata](https://learn.microsoft.com/graph/api/resources/intune-devices-powerliftincidentmetadata?view=graph-rest-1.0)
- [privilegeManagementElevation](https://learn.microsoft.com/graph/api/resources/intune-devices-privilegemanagementelevation?view=graph-rest-1.0)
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
- [windowsDeviceMalwareState](https://learn.microsoft.com/graph/api/resources/intune-devices-windowsdevicemalwarestate?view=graph-rest-1.0)
- [windowsMalwareInformation](https://learn.microsoft.com/graph/api/resources/intune-devices-windowsmalwareinformation?view=graph-rest-1.0)
- [windowsManagedDevice](https://learn.microsoft.com/graph/api/resources/intune-devices-windowsmanageddevice?view=graph-rest-1.0)
- [windowsManagementAppHealthState](https://learn.microsoft.com/graph/api/resources/intune-devices-windowsmanagementapphealthstate?view=graph-rest-1.0)
- [windowsProtectionState](https://learn.microsoft.com/graph/api/resources/intune-devices-windowsprotectionstate?view=graph-rest-1.0)
- [deviceCategory](https://learn.microsoft.com/graph/api/resources/intune-onboarding-devicecategory?view=graph-rest-1.0)
- [deviceManagementCachedReportConfiguration](https://learn.microsoft.com/graph/api/resources/intune-reporting-devicemanagementcachedreportconfiguration?view=graph-rest-1.0)
- [deviceManagementExportJob](https://learn.microsoft.com/graph/api/resources/intune-reporting-devicemanagementexportjob?view=graph-rest-1.0)
- [deviceManagementReports](https://learn.microsoft.com/graph/api/resources/intune-reporting-devicemanagementreports?view=graph-rest-1.0)
- [deviceManagementReportSchedule](https://learn.microsoft.com/graph/api/resources/intune-reporting-devicemanagementreportschedule?view=graph-rest-1.0)
- [deviceAppManagement](https://learn.microsoft.com/graph/api/resources/intune-shared-deviceappmanagement?view=graph-rest-1.0)
- [deviceCategory](https://learn.microsoft.com/graph/api/resources/intune-shared-devicecategory?view=graph-rest-1.0)
- [mobileAppTroubleshootingEvent](https://learn.microsoft.com/graph/api/resources/intune-shared-mobileapptroubleshootingevent?view=graph-rest-1.0)
- [report](https://learn.microsoft.com/graph/api/resources/intune-shared-report?view=graph-rest-1.0)
- [reportRoot](https://learn.microsoft.com/graph/api/resources/intune-shared-reportroot?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/intune-shared-user?view=graph-rest-1.0)
- [appleVppTokenTroubleshootingEvent](https://learn.microsoft.com/graph/api/resources/intune-troubleshooting-applevpptokentroubleshootingevent?view=graph-rest-1.0)
- [deviceManagementAutopilotEvent](https://learn.microsoft.com/graph/api/resources/intune-troubleshooting-devicemanagementautopilotevent?view=graph-rest-1.0)
- [deviceManagementAutopilotPolicyStatusDetail](https://learn.microsoft.com/graph/api/resources/intune-troubleshooting-devicemanagementautopilotpolicystatusdetail?view=graph-rest-1.0)
- [deviceManagementTroubleshootingEvent](https://learn.microsoft.com/graph/api/resources/intune-troubleshooting-devicemanagementtroubleshootingevent?view=graph-rest-1.0)
- [enrollmentTroubleshootingEvent](https://learn.microsoft.com/graph/api/resources/intune-troubleshooting-enrollmenttroubleshootingevent?view=graph-rest-1.0)
- [managedDeviceSummarizedAppState](https://learn.microsoft.com/graph/api/resources/intune-troubleshooting-manageddevicesummarizedappstate?view=graph-rest-1.0)
- [mobileAppIntentAndState](https://learn.microsoft.com/graph/api/resources/intune-troubleshooting-mobileappintentandstate?view=graph-rest-1.0)
- [report](https://learn.microsoft.com/graph/api/resources/intune-troubleshooting-report?view=graph-rest-1.0)
- [reportRoot](https://learn.microsoft.com/graph/api/resources/intune-troubleshooting-reportroot?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/intune-troubleshooting-user?view=graph-rest-1.0)
- [deviceCompliancePolicySettingStateSummary](https://learn.microsoft.com/graph/api/resources/managedtenants-devicecompliancepolicysettingstatesummary?view=graph-rest-1.0)
- [managedDeviceCompliance](https://learn.microsoft.com/graph/api/resources/managedtenants-manageddevicecompliance?view=graph-rest-1.0)
- [managedDeviceComplianceTrend](https://learn.microsoft.com/graph/api/resources/managedtenants-manageddevicecompliancetrend?view=graph-rest-1.0)
- [windowsDeviceMalwareState](https://learn.microsoft.com/graph/api/resources/managedtenants-windowsdevicemalwarestate?view=graph-rest-1.0)
- [windowsProtectionState](https://learn.microsoft.com/graph/api/resources/managedtenants-windowsprotectionstate?view=graph-rest-1.0)
