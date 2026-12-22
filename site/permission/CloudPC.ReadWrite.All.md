# CloudPC.ReadWrite.All

> Allows the app to read and write the properties of Cloud PCs on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/CloudPC.ReadWrite.All.html
Last changed: 2026-12-18 (2 APIs added)
Data checked: 2026-12-22

## Permission types

### Application

- Display name: Read and write Cloud PCs
- Description: Allows the app to read and write the properties of Cloud PCs, without a signed-in user.
- ID: 3b4349e1-8cf5-45a3-95b7-69d1751d3e6a
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write Cloud PCs
- Description: Allows the app to read and write the properties of Cloud PCs on behalf of the signed-in user.
- ID: 9d77138f-f0e2-47ba-ab33-cd246c8b79d1
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (277)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/devicemanagement/manageddevices/{id}/getcloudpcremoteactionresults` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devicemanagement/manageddevices/{id}/getcloudpcreviewstatus` | v1.0, beta | Application, Delegated |  | CloudPC.Read.All (Application) |  |
| POST | `/devicemanagement/manageddevices/{id}/setcloudpcreviewstatus` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/devicemanagement/manageddevices/bulkreprovisioncloudpc` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/devicemanagement/manageddevices/bulkrestorecloudpc` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/devicemanagement/manageddevices/bulksetcloudpcreviewstatus` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/devicemanagement/monitoring/adminhighlights/{id}/dismiss` | beta | Delegated | Delegated |  |  |
| GET | `/deviceManagement/monitoring/alertRecords` | beta | Delegated |  | CloudPC.Read.All (Delegated) | Get-MgBetaDeviceManagementMonitoringAlertRecord |
| GET | `/deviceManagement/monitoring/alertRecords/{id}` | beta | Delegated |  | CloudPC.Read.All (Delegated) | Get-MgBetaDeviceManagementMonitoringAlertRecord |
| POST | `/deviceManagement/monitoring/alertRecords/{id}/setPortalNotificationAsSent` | beta | Delegated | Delegated |  | Set-MgBetaDeviceManagementMonitoringAlertRecordPortalNotificationAsSent |
| POST | `/deviceManagement/monitoring/alertRecords/changeAlertRecordsPortalNotificationAsSent` | beta | Application, Delegated | Application, Delegated |  | Rename-MgBetaDeviceManagementMonitoringAlertRecordPortalNotificationAsSent |
| GET | `/deviceManagement/monitoring/alertRecords/getPortalNotifications` | beta | Delegated |  | CloudPC.Read.All (Delegated) | Get-MgBetaDeviceManagementMonitoringAlertRecordPortalNotification |
| GET | `/deviceManagement/monitoring/alertRules` | beta | Delegated | Delegated |  | Get-MgBetaDeviceManagementMonitoringAlertRule |
| POST | `/deviceManagement/monitoring/alertRules` | beta | Delegated | Delegated |  | New-MgBetaDeviceManagementMonitoringAlertRule |
| GET | `/deviceManagement/monitoring/alertRules/{id}` | beta | Delegated | Delegated |  | Get-MgBetaDeviceManagementMonitoringAlertRule |
| PATCH | `/deviceManagement/monitoring/alertRules/{id}` | beta | Delegated | Delegated |  | Update-MgBetaDeviceManagementMonitoringAlertRule |
| GET | `/devicemanagement/virtualendpoint/acquireazuremapsaccesstoken` | v1.0, beta | Delegated |  | CloudPC.Read.All (Delegated) |  |
| GET | `/deviceManagement/virtualEndpoint/auditEvents` | v1.0, beta | Application, Delegated |  | CloudPC.Read.All (Application) | Get-MgDeviceManagementVirtualEndpointAuditEvent, Get-MgBetaDeviceManagementVirtualEndpointAuditEvent |
| GET | `/deviceManagement/virtualEndpoint/auditEvents/{id}` | v1.0, beta | Application, Delegated |  | CloudPC.Read.All (Application) | Get-MgDeviceManagementVirtualEndpointAuditEvent, Get-MgBetaDeviceManagementVirtualEndpointAuditEvent |
| GET | `/deviceManagement/virtualEndpoint/auditEvents/getAuditActivityTypes` | v1.0, beta | Application, Delegated |  | CloudPC.Read.All (Application) | Get-MgDeviceManagementVirtualEndpointAuditEventAuditActivityType |
| GET | `/deviceManagement/virtualEndpoint/bulkActions` | beta | Application, Delegated |  | CloudPC.Read.All (Application) | Get-MgBetaDeviceManagementVirtualEndpointBulkAction |
| POST | `/deviceManagement/virtualEndpoint/bulkActions` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaDeviceManagementVirtualEndpointBulkAction |
| GET | `/deviceManagement/virtualEndpoint/bulkActions/{id}` | beta | Application, Delegated |  | CloudPC.Read.All (Application) | Get-MgBetaDeviceManagementVirtualEndpointBulkAction |
| POST | `/deviceManagement/virtualEndpoint/bulkActions/{id}/retry` | beta | Delegated | Delegated |  |  |
| POST | `/deviceManagement/virtualEndpoint/cloudApps` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/virtualEndpoint/cloudApps/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/deviceManagement/virtualEndpoint/cloudApps/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/deviceManagement/virtualEndpoint/cloudApps/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/devicemanagement/virtualendpoint/cloudApps/assign` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/virtualEndpoint/cloudApps/publish` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/virtualEndpoint/cloudApps/reset` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/virtualEndpoint/cloudApps/retrieveDiscoveredApps(sourceId={id},provisioningPolicyId=@provisioningPolicyId)` | beta | Application, Delegated |  | CloudPC.Read.All (Application) |  |
| POST | `/deviceManagement/virtualEndpoint/cloudApps/unpublish` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/virtualEndpoint/cloudPcPools` | beta | Application, Delegated |  | CloudPC.Read.All (Application) |  |
| POST | `/deviceManagement/virtualEndpoint/cloudPcPools` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/virtualEndpoint/cloudPcPools/{id}` | beta | Application, Delegated |  | CloudPC.Read.All (Application) |  |
| PATCH | `/deviceManagement/virtualEndpoint/cloudPcPools/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/deviceManagement/virtualEndpoint/cloudPcPools/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/virtualEndpoint/cloudPcPools/{id}/assignments` | beta | Application, Delegated |  | CloudPC.Read.All (Application) |  |
| POST | `/deviceManagement/virtualEndpoint/cloudPcPools/{id}/assignments` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/virtualEndpoint/cloudPcPools/{id}/assignments/{id}` | beta | Application, Delegated |  | CloudPC.Read.All (Application) |  |
| DELETE | `/deviceManagement/virtualEndpoint/cloudPcPools/{id}/assignments/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devicemanagement/virtualendpoint/cloudpcpools/{id}/microsoft.graph.cloudpcagentpool/retrievereprovisionschedule` | beta | Application, Delegated |  | CloudPC.Read.All (Application) |  |
| POST | `/devicemanagement/virtualendpoint/cloudpcpools/{id}/microsoft.graph.cloudpcagentpool/schedulereprovisiontask` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devicemanagement/virtualendpoint/cloudpcpools/{id}/operations` | beta | Application, Delegated |  | CloudPC.Read.All (Application) |  |
| POST | `/devicemanagement/virtualendpoint/cloudpcpools/{id}/operations` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devicemanagement/virtualendpoint/cloudpcpools/{id}/operations/{id}` | beta | Application, Delegated |  | CloudPC.Read.All (Application) |  |
| GET | `/devicemanagement/virtualendpoint/cloudpcpools/{id}/operations/microsoft.graph.cloudpcpoolfailbackoperation` | beta | Application, Delegated |  | CloudPC.Read.All (Application) |  |
| GET | `/devicemanagement/virtualendpoint/cloudpcpools/{id}/operations/microsoft.graph.cloudpcpoolfailoveroperation` | beta | Application, Delegated |  | CloudPC.Read.All (Application) |  |
| GET | `/devicemanagement/virtualendpoint/cloudpcpools/{id}/operations/microsoft.graph.cloudpcpoolreprovisionoperation` | beta | Application, Delegated |  | CloudPC.Read.All (Application) |  |
| GET | `/devicemanagement/virtualendpoint/cloudpcpools/{id}/operations/microsoft.graph.cloudpcpoolsyncmetadataoperation` | beta | Application, Delegated |  | CloudPC.Read.All (Application) |  |
| GET | `/devicemanagement/virtualendpoint/cloudpcpools/microsoft.graph.cloudpcagentpool` | beta | Application, Delegated |  | CloudPC.Read.All (Application) |  |
| GET | `/devicemanagement/virtualendpoint/cloudpcpools/microsoft.graph.cloudpcflexpool` | beta | Application, Delegated |  | CloudPC.Read.All (Application) |  |
| GET | `/devicemanagement/virtualendpoint/cloudpcprivateresourceaccessconfigurations` | v1.0, beta | Application, Delegated |  | CloudPC.Read.All (Application) |  |
| POST | `/devicemanagement/virtualendpoint/cloudpcprivateresourceaccessconfigurations` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/devicemanagement/virtualendpoint/cloudpcprivateresourceaccessconfigurations/{id}` | v1.0, beta | Application, Delegated |  | CloudPC.Read.All (Application) |  |
| PATCH | `/devicemanagement/virtualendpoint/cloudpcprivateresourceaccessconfigurations/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/devicemanagement/virtualendpoint/cloudpcprivateresourceaccessconfigurations/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/devicemanagement/virtualendpoint/cloudpcprivateresourceaccessconfigurations/{id}/retry` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/devicemanagement/virtualendpoint/cloudpcprivateresourceaccessconfigurations/validatedestination` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/deviceManagement/virtualEndpoint/cloudPCs` | v1.0, beta | Application, Delegated |  | CloudPC.Read.All (Application) | Get-MgDeviceManagementVirtualEndpointCloudPc, Get-MgBetaDeviceManagementVirtualEndpointCloudPc |
| GET | `/deviceManagement/virtualEndpoint/cloudPCs/{id}` | v1.0 | Application, Delegated |  | CloudPC.Read.All (Application) | Get-MgDeviceManagementVirtualEndpointCloudPc |
| POST | `/deviceManagement/virtualEndpoint/cloudPCs/{id}/changeUserAccountType` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/virtualEndpoint/cloudPCs/{id}/createSnapshot` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/virtualEndpoint/cloudPCs/{id}/endGracePeriod` | v1.0, beta | Application, Delegated | Application, Delegated |  | Stop-MgDeviceManagementVirtualEndpointCloudPcGracePeriod |
| GET | `/deviceManagement/virtualEndpoint/cloudPCs/{id}/getCloudPcConnectivityHistory` | beta | Application, Delegated |  | CloudPC.Read.All (Application) |  |
| GET | `/devicemanagement/virtualendpoint/cloudpcs/{id}/getCloudPcLaunchInfo` | v1.0, beta | Application, Delegated |  | CloudPC.Read.All (Application) |  |
| GET | `/deviceManagement/virtualEndpoint/cloudPCs/{id}/getSupportedCloudPcRemoteActions` | beta | Application | Application |  |  |
| POST | `/deviceManagement/virtualEndpoint/cloudPCs/{id}/poweroff` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/virtualEndpoint/cloudPCs/{id}/poweron` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/devicemanagement/virtualendpoint/cloudpcs/{id}/reassignpolicy` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/virtualEndpoint/cloudPCs/{id}/reboot` | v1.0 | Application, Delegated | Application, Delegated |  | Restart-MgDeviceManagementVirtualEndpointCloudPc |
| POST | `/deviceManagement/virtualEndpoint/cloudPCs/{id}/relocate` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/virtualEndpoint/cloudPCs/{id}/rename` | v1.0 | Application, Delegated | Application, Delegated |  | Rename-MgDeviceManagementVirtualEndpointCloudPc |
| POST | `/devicemanagement/virtualendpoint/cloudpcs/{id}/reprovision` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgReprovisionDeviceManagementVirtualEndpointCloudPc |
| POST | `/deviceManagement/virtualEndpoint/cloudPCs/{id}/resize` | v1.0, beta | Application, Delegated | Application, Delegated |  | Resize-MgDeviceManagementVirtualEndpointCloudPc |
| POST | `/deviceManagement/virtualEndpoint/cloudPCs/{id}/restore` | v1.0, beta | Application, Delegated | Application, Delegated |  | Restore-MgDeviceManagementVirtualEndpointCloudPc |
| GET | `/devicemanagement/virtualendpoint/cloudpcs/{id}/retrievecloudpcconnectivityhistory` | v1.0, beta | Application, Delegated |  | CloudPC.Read.All (Application) |  |
| GET | `/deviceManagement/virtualEndpoint/cloudPCs/{id}/retrieveCloudPcRemoteActionResults` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/virtualEndpoint/cloudPCs/{id}/retrieveFlexCloudPcAccessConfiguration` | beta | Application, Delegated |  | CloudPC.Read.All (Application) |  |
| GET | `/deviceManagement/virtualEndpoint/cloudPCs/{id}/retrieveFlexCloudPcConfigurationDetail` | beta | Application, Delegated |  | CloudPC.Read.All (Application) |  |
| GET | `/deviceManagement/virtualEndpoint/cloudPCs/{id}/retrieveFrontlineCloudPcDetail` | beta | Application, Delegated |  | CloudPC.Read.All (Application) |  |
| GET | `/deviceManagement/virtualEndpoint/cloudPCs/{id}/retrieveReviewStatus` | beta | Application, Delegated |  | CloudPC.Read.All (Application) |  |
| GET | `/deviceManagement/virtualEndpoint/cloudPCs/{id}/retrieveSnapshots` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/virtualEndpoint/cloudPCs/{id}/retryPartnerAgentInstallation` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/virtualEndpoint/cloudPCs/{id}/setDeviceName` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/virtualEndpoint/cloudPCs/{id}/setReviewStatus` | beta | Application, Delegated |  | CloudPC.Read.All (Application) |  |
| POST | `/deviceManagement/virtualEndpoint/cloudPCs/{id}/shareSnapshot` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/devicemanagement/virtualendpoint/cloudpcs/{id}/start` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/devicemanagement/virtualendpoint/cloudpcs/{id}/stop` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/virtualEndpoint/cloudPCs/{id}/troubleshoot` | v1.0 | Application, Delegated | Application, Delegated |  | Invoke-MgTroubleshootDeviceManagementVirtualEndpointCloudPc |
| GET | `/deviceManagement/virtualEndpoint/cloudPCs/getProvisionedCloudPCs(groupId='{id}',servicePlanId='{id}')` | beta | Application, Delegated |  | CloudPC.Read.All (Application) |  |
| GET | `/deviceManagement/virtualEndpoint/cloudPCs/retrieveCloudPcCountByStatus?customFilter={id}` | beta | Application, Delegated |  | CloudPC.Read.All (Application) |  |
| POST | `/deviceManagement/virtualEndpoint/cloudPCs/validateBulkResize` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/virtualEndpoint/crossCloudGovernmentOrganizationMapping` | beta | Delegated | Delegated |  | Get-MgBetaDeviceManagementVirtualEndpointCrossCloudGovernmentOrganizationMapping |
| POST | `/deviceManagement/virtualEndpoint/crossCloudGovernmentOrganizationMapping` | beta | Delegated | Delegated |  |  |
| PATCH | `/devicemanagement/virtualendpoint/deviceimages` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/virtualEndpoint/deviceImages` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementVirtualEndpointDeviceImage, Get-MgBetaDeviceManagementVirtualEndpointDeviceImage |
| POST | `/deviceManagement/virtualEndpoint/deviceImages` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgDeviceManagementVirtualEndpointDeviceImage, New-MgBetaDeviceManagementVirtualEndpointDeviceImage |
| GET | `/deviceManagement/virtualEndpoint/deviceImages/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementVirtualEndpointDeviceImage, Get-MgBetaDeviceManagementVirtualEndpointDeviceImage |
| DELETE | `/deviceManagement/virtualEndpoint/deviceImages/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgDeviceManagementVirtualEndpointDeviceImage, Remove-MgBetaDeviceManagementVirtualEndpointDeviceImage |
| POST | `/deviceManagement/virtualEndpoint/deviceImages/{id}/retryUpload` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/virtualEndpoint/deviceImages/{id}/reupload` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/virtualEndpoint/deviceImages/getSourceImages` | v1.0, beta | Application, Delegated |  | CloudPC.Read.All (Application) | Get-MgDeviceManagementVirtualEndpointDeviceImageSourceImage |
| GET | `/deviceManagement/virtualEndpoint/externalPartners` | beta | Application, Delegated |  | CloudPC.Read.All (Application) |  |
| POST | `/deviceManagement/virtualEndpoint/externalPartners` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/virtualEndpoint/externalPartners/{id}` | beta | Application, Delegated |  | CloudPC.Read.All (Application) |  |
| PATCH | `/deviceManagement/virtualEndpoint/externalPartners/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/virtualEndpoint/externalPartners/{id}/retrieveActionReports` | beta | Application, Delegated |  | CloudPC.Read.All (Application) |  |
| GET | `/deviceManagement/virtualEndpoint/externalPartners/{id}/retrieveDeployAgentActionResults(activityId='{id}',cloudPcId='{id}')` | beta | Application, Delegated |  | CloudPC.Read.All (Application) |  |
| GET | `/deviceManagement/virtualEndpoint/externalPartnerSettings` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementVirtualEndpointExternalPartnerSetting |
| POST | `/deviceManagement/virtualEndpoint/externalPartnerSettings` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaDeviceManagementVirtualEndpointExternalPartnerSetting |
| GET | `/deviceManagement/virtualEndpoint/externalPartnerSettings/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementVirtualEndpointExternalPartnerSetting |
| PATCH | `/deviceManagement/virtualEndpoint/externalPartnerSettings/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaDeviceManagementVirtualEndpointExternalPartnerSetting |
| GET | `/devicemanagement/virtualendpoint/flexserviceplans` | v1.0, beta | Application, Delegated |  | CloudPC.Read.All (Application) |  |
| GET | `/devicemanagement/virtualendpoint/flexserviceplans/{id}` | v1.0, beta | Application, Delegated |  | CloudPC.Read.All (Application) |  |
| GET | `/deviceManagement/virtualEndpoint/frontLineServicePlans` | beta | Application, Delegated |  | CloudPC.Read.All (Application) | Get-MgBetaDeviceManagementVirtualEndpointFrontLineServicePlan |
| GET | `/deviceManagement/virtualEndpoint/frontLineServicePlans/{id}` | beta | Application, Delegated |  | CloudPC.Read.All (Application) | Get-MgBetaDeviceManagementVirtualEndpointFrontLineServicePlan |
| GET | `/deviceManagement/virtualEndpoint/galleryImages` | v1.0, beta | Application, Delegated |  | CloudPC.Read.All (Application) | Get-MgDeviceManagementVirtualEndpointGalleryImage, Get-MgBetaDeviceManagementVirtualEndpointGalleryImage |
| GET | `/deviceManagement/virtualEndpoint/galleryImages/{id}` | v1.0, beta | Application, Delegated |  | CloudPC.Read.All (Application) | Get-MgDeviceManagementVirtualEndpointGalleryImage, Get-MgBetaDeviceManagementVirtualEndpointGalleryImage |
| GET | `/deviceManagement/virtualEndpoint/getEffectivePermissions` | beta | Delegated |  | CloudPC.Read.All (Delegated) |  |
| GET | `/deviceManagement/virtualEndpoint/managedLicenses` | beta | Application, Delegated |  | CloudPC.Read.All (Application) |  |
| GET | `/deviceManagement/virtualEndpoint/managedLicenses/retrieveManagedLicenseOperation(operationRequestId='{id}')` | beta | Application, Delegated |  | CloudPC.Read.All (Application) |  |
| POST | `/deviceManagement/virtualEndpoint/managedLicenses/submitManagedLicenseOperation` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/virtualEndpoint/onPremisesConnections` | v1.0, beta | Application, Delegated |  | CloudPC.Read.All (Application) | Get-MgDeviceManagementVirtualEndpointOnPremiseConnection, Get-MgBetaDeviceManagementVirtualEndpointOnPremiseConnection |
| POST | `/deviceManagement/virtualEndpoint/onPremisesConnections` | v1.0, beta | Delegated | Delegated |  | New-MgDeviceManagementVirtualEndpointOnPremiseConnection, New-MgBetaDeviceManagementVirtualEndpointOnPremiseConnection |
| GET | `/deviceManagement/virtualEndpoint/onPremisesConnections/{id}` | v1.0, beta | Application, Delegated |  | CloudPC.Read.All (Application) | Get-MgDeviceManagementVirtualEndpointOnPremiseConnection, Get-MgBetaDeviceManagementVirtualEndpointOnPremiseConnection |
| PATCH | `/deviceManagement/virtualEndpoint/onPremisesConnections/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgDeviceManagementVirtualEndpointOnPremiseConnection, Update-MgBetaDeviceManagementVirtualEndpointOnPremiseConnection |
| DELETE | `/deviceManagement/virtualEndpoint/onPremisesConnections/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgDeviceManagementVirtualEndpointOnPremiseConnection, Remove-MgBetaDeviceManagementVirtualEndpointOnPremiseConnection |
| POST | `/deviceManagement/virtualEndpoint/onPremisesConnections/{id}/runHealthChecks` | v1.0, beta | Delegated | Delegated |  | Start-MgDeviceManagementVirtualEndpointOnPremiseConnectionHealthCheck |
| POST | `/deviceManagement/virtualEndpoint/onPremisesConnections/{id}/updateAdDomainPassword` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDeviceManagementVirtualEndpointOnPremiseConnectionAdDomainPassword |
| POST | `/deviceManagement/virtualEndpoint/organizationAction` | beta | Delegated | Delegated |  |  |
| POST | `/devicemanagement/virtualendpoint/organizationConfiguration` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/devicemanagement/virtualendpoint/organizationConfiguration` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/devicemanagement/virtualendpoint/organizationConfiguration` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/virtualEndpoint/organizationSettings` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementVirtualEndpointOrganizationSetting |
| PATCH | `/deviceManagement/virtualEndpoint/organizationSettings` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaDeviceManagementVirtualEndpointOrganizationSetting |
| GET | `/deviceManagement/virtualEndpoint/provisioningPolicies` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementVirtualEndpointProvisioningPolicy, Get-MgBetaDeviceManagementVirtualEndpointProvisioningPolicy |
| POST | `/deviceManagement/virtualEndpoint/provisioningPolicies` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgDeviceManagementVirtualEndpointProvisioningPolicy, New-MgBetaDeviceManagementVirtualEndpointProvisioningPolicy |
| GET | `/deviceManagement/virtualEndpoint/provisioningPolicies/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementVirtualEndpointProvisioningPolicy, Get-MgBetaDeviceManagementVirtualEndpointProvisioningPolicy |
| PATCH | `/deviceManagement/virtualEndpoint/provisioningPolicies/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDeviceManagementVirtualEndpointProvisioningPolicy, Update-MgBetaDeviceManagementVirtualEndpointProvisioningPolicy |
| DELETE | `/deviceManagement/virtualEndpoint/provisioningPolicies/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgDeviceManagementVirtualEndpointProvisioningPolicy, Remove-MgBetaDeviceManagementVirtualEndpointProvisioningPolicy |
| POST | `/deviceManagement/virtualEndpoint/provisioningPolicies/{id}/apply` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/virtualEndpoint/provisioningPolicies/{id}/assign` | v1.0, beta | Application, Delegated | Application, Delegated |  | Set-MgDeviceManagementVirtualEndpointProvisioningPolicy |
| POST | `/deviceManagement/virtualEndpoint/provisioningPolicies/{id}/assignments/{id}/cloudPCUserSettingsPersistence/batchCleanupUserSettingsPersistenceProfile` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/virtualEndpoint/provisioningPolicies/{id}/assignments/{id}/userSettingsPersistenceDetail` | beta | Application, Delegated |  | CloudPC.Read.All (Application) |  |
| PATCH | `/deviceManagement/virtualEndpoint/provisioningPolicies/{id}/assignments/{id}/userSettingsPersistenceDetail` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/devicemanagement/virtualendpoint/provisioningpolicies/{id}/assignments/{id}/userSettingsPersistenceDetail/batchCleanupUserSettingsPersistenceProfile` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/virtualEndpoint/provisioningPolicies/{id}/assignments/{id}/userSettingsPersistenceDetail/bulkCreateUserProfileSnapshot` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/virtualEndpoint/provisioningPolicies/{id}/assignments/{id}/userSettingsPersistenceDetail/bulkExportUserProfileSnapshot` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/virtualEndpoint/provisioningPolicies/{id}/assignments/{id}/userSettingsPersistenceDetail/retrieveUserSettingsPersistenceProfiles(configurationId='{id}')` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devicemanagement/virtualendpoint/provisioningpolicies/{id}/assignments/{id}/userSettingsPersistenceDetail/retrieveUserSettingsPersistenceProfileUsage(configurationId={id})` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/virtualEndpoint/provisioningPolicies/{id}/assignments/{id}/userSettingsPersistenceDetail/userProfileSnapshots` | beta | Application, Delegated |  | CloudPC.Read.All (Application) |  |
| POST | `/deviceManagement/virtualEndpoint/provisioningPolicies/{id}/assignments/{id}/userSettingsPersistenceDetail/userProfileSnapshots/{id}/restore` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/virtualEndpoint/provisioningPolicies/{id}/retrievePolicyApplyActionResult` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/virtualEndpoint/provisioningPolicies/{id}/retrievePolicyApplySchedule` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/virtualEndpoint/provisioningPolicies/{id}/retrievePolicyUpdateStatusResult` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/virtualEndpoint/provisioningPolicies/{id}/retry` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/virtualEndpoint/provisioningPolicies/{id}/schedulePolicyApplyTask` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/devicemanagement/virtualendpoint/provisioningpolicies/{id}/selfdeprovision` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/devicemanagement/virtualendpoint/provisioningpolicies/{id}/selfprovision` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/virtualEndpoint/provisioningPolicies/applyConfig` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/devicemanagement/virtualendpoint/provisioningpolicies/retrievebyuserids` | v1.0, beta | Application, Delegated |  | CloudPC.Read.All (Application) |  |
| GET | `/devicemanagement/virtualendpoint/provisioningpolicies/retrieveUserProvisioningPolicies(userId={id})` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/virtualEndpoint/report/retrieveCloudPcClientAppUsageReport` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/virtualEndpoint/report/retrieveCloudPcConfigurationMonitoringReports` | v1.0, beta | Application, Delegated |  | CloudPC.Read.All (Application) |  |
| POST | `/deviceManagement/virtualEndpoint/report/retrieveCloudPcLicenseUtilizationReports` | v1.0, beta | Application, Delegated |  | CloudPC.Read.All (Application) |  |
| POST | `/deviceManagement/virtualEndpoint/report/retrieveCloudPcRecommendationReports` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementVirtualEndpointReportCloudPcRecommendationReport |
| POST | `/deviceManagement/virtualEndpoint/report/retrieveCloudPcTabularReports` | v1.0, beta | Application, Delegated |  | CloudPC.Read.All (Application) |  |
| POST | `/deviceManagement/virtualEndpoint/report/retrieveCloudPcTenantMonitoringReports` | v1.0, beta | Application, Delegated |  | CloudPC.Read.All (Application) |  |
| POST | `/deviceManagement/virtualEndpoint/report/retrieveCloudPcUserDeviceReports` | v1.0, beta | Application, Delegated |  | CloudPC.Read.All (Application) |  |
| POST | `/devicemanagement/virtualendpoint/report/retrievedailyaggregatedremoteconnectionreports` | v1.0, beta | Application, Delegated |  | CloudPC.Read.All (Application) |  |
| POST | `/deviceManagement/virtualEndpoint/reports/exportJobs` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaDeviceManagementVirtualEndpointReportExportJob |
| GET | `/deviceManagement/virtualEndpoint/reports/exportJobs/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementVirtualEndpointReportExportJob |
| POST | `/deviceManagement/virtualEndpoint/reports/getActionStatusReports` | beta | Application, Delegated |  | CloudPC.Read.All (Application) |  |
| POST | `/deviceManagement/virtualEndpoint/reports/getCloudPCPerformanceReport` | beta | Application, Delegated |  | CloudPC.Read.All (Application) |  |
| POST | `/deviceManagement/virtualEndpoint/reports/getCloudPcRecommendationReports` | beta | Application, Delegated |  | CloudPC.Read.All (Application) |  |
| POST | `/deviceManagement/virtualEndpoint/reports/getConnectionQualityReports` | beta | Application, Delegated |  | CloudPC.Read.All (Application) |  |
| POST | `/deviceManagement/virtualEndpoint/reports/getDailyAggregatedRemoteConnectionReports` | beta | Application, Delegated |  | CloudPC.Read.All (Application) |  |
| POST | `/deviceManagement/virtualEndpoint/reports/getFrontlineReport` | beta | Application, Delegated |  | CloudPC.Read.All (Application) |  |
| POST | `/deviceManagement/virtualEndpoint/reports/getInaccessibleCloudPcReports` | beta | Application, Delegated |  | CloudPC.Read.All (Application) |  |
| POST | `/deviceManagement/virtualEndpoint/reports/getRawRemoteConnectionReports` | beta | Application, Delegated |  | CloudPC.Read.All (Application) |  |
| GET | `/deviceManagement/virtualEndpoint/reports/getRealTimeRemoteConnectionLatency(cloudPcId='id')` | beta | Application, Delegated |  | CloudPC.Read.All (Application) |  |
| GET | `/deviceManagement/virtualEndpoint/reports/getRealTimeRemoteConnectionStatus(cloudPcId='id')` | beta | Application, Delegated |  | CloudPC.Read.All (Application) |  |
| POST | `/deviceManagement/virtualEndpoint/reports/getRemoteConnectionHistoricalReports` | beta | Application, Delegated |  | CloudPC.Read.All (Application) |  |
| POST | `/deviceManagement/virtualEndpoint/reports/getSharedUseLicenseUsageReport` | beta | Application, Delegated |  | CloudPC.Read.All (Application) |  |
| POST | `/deviceManagement/virtualEndpoint/reports/getTotalAggregatedRemoteConnectionReports` | beta | Application, Delegated |  | CloudPC.Read.All (Application) |  |
| POST | `/deviceManagement/virtualEndpoint/reports/retrieveBulkActionStatusReport` | beta | Application, Delegated |  | CloudPC.Read.All (Application) |  |
| POST | `/deviceManagement/virtualEndpoint/reports/retrieveCloudPcPerformanceMetricsReport` | beta | Application, Delegated |  | CloudPC.Read.All (Application) |  |
| POST | `/deviceManagement/virtualEndpoint/reports/retrieveCloudPcRecommendationReports` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/virtualEndpoint/reports/retrieveCloudPcSettingStatusReport` | beta | Application, Delegated |  | CloudPC.Read.All (Application) |  |
| POST | `/deviceManagement/virtualEndpoint/reports/retrieveCloudPcTenantMetricsReport` | beta | Application, Delegated |  | CloudPC.Read.All (Application) |  |
| POST | `/deviceManagement/virtualEndpoint/reports/retrieveCloudPcTroubleshootReports` | beta | Application, Delegated |  | CloudPC.Read.All (Application) |  |
| POST | `/deviceManagement/virtualEndpoint/reports/retrieveCrossRegionDisasterRecoveryReport` | beta | Application, Delegated |  | CloudPC.Read.All (Application) |  |
| POST | `/devicemanagement/virtualendpoint/reports/retrievenotificationdeliveryhistoryreports` | beta | Application, Delegated |  | CloudPC.Read.All (Application) |  |
| GET | `/deviceManagement/virtualEndpoint/retrieveOrganizationActionDetail(actionType='{id}')` | beta | Delegated | Delegated |  |  |
| GET | `/deviceManagement/virtualEndpoint/retrieveScopedPermissions` | beta | Delegated |  | CloudPC.Read.All (Delegated) |  |
| GET | `/deviceManagement/virtualEndpoint/servicePlans` | v1.0, beta | Application, Delegated |  | CloudPC.Read.All (Application) | Get-MgDeviceManagementVirtualEndpointServicePlan, Get-MgBetaDeviceManagementVirtualEndpointServicePlan |
| GET | `/devicemanagement/virtualendpoint/settingprofiles` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/devicemanagement/virtualendpoint/settingprofiles` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devicemanagement/virtualendpoint/settingprofiles/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/devicemanagement/virtualendpoint/settingprofiles/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/devicemanagement/virtualendpoint/settingprofiles/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/devicemanagement/virtualendpoint/settingprofiles/{id}/assign` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/devicemanagement/virtualendpoint/settingprofiles/reorder` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/devicemanagement/virtualendpoint/settingprofiles/uploadimage` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devicemanagement/virtualendpoint/shareduseserviceplans` | v1.0, beta | Application, Delegated |  | CloudPC.Read.All (Application) |  |
| GET | `/devicemanagement/virtualendpoint/shareduseserviceplans/{id}` | v1.0, beta | Application, Delegated |  | CloudPC.Read.All (Application) |  |
| GET | `/devicemanagement/virtualendpoint/snapshots` | beta | Application, Delegated |  | CloudPC.Read.All (Application) | Get-MgBetaDeviceManagementVirtualEndpointSnapshot |
| GET | `/devicemanagement/virtualendpoint/snapshots/{id}` | beta | Application, Delegated |  | CloudPC.Read.All (Application) | Get-MgBetaDeviceManagementVirtualEndpointSnapshot |
| GET | `/deviceManagement/virtualEndpoint/snapshots/getStorageAccounts(subscriptionId='{id}')` | beta | Application, Delegated |  | CloudPC.Read.All (Application) |  |
| GET | `/deviceManagement/virtualEndpoint/snapshots/getSubscriptions` | beta | Application, Delegated |  | CloudPC.Read.All (Application) |  |
| POST | `/deviceManagement/virtualEndpoint/snapshots/importSnapshot` | beta | Application, Delegated |  | CloudPC.Read.All (Application) |  |
| POST | `/deviceManagement/virtualEndpoint/snapshots/purgeImportedSnapshot` | beta | Application, Delegated |  | CloudPC.Read.All (Application) |  |
| GET | `/deviceManagement/virtualEndpoint/snapshots/retrieveSnapshotImportResult(snapshotId='{id}')` | beta | Application, Delegated |  | CloudPC.Read.All (Application) |  |
| GET | `/deviceManagement/virtualEndpoint/supportedRegions` | beta | Application, Delegated |  | CloudPC.Read.All (Application) | Get-MgBetaDeviceManagementVirtualEndpointSupportedRegion |
| GET | `/deviceManagement/virtualEndpoint/userSettings` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementVirtualEndpointUserSetting, Get-MgBetaDeviceManagementVirtualEndpointUserSetting |
| POST | `/deviceManagement/virtualEndpoint/userSettings` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgDeviceManagementVirtualEndpointUserSetting, New-MgBetaDeviceManagementVirtualEndpointUserSetting |
| GET | `/deviceManagement/virtualEndpoint/userSettings/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementVirtualEndpointUserSetting, Get-MgBetaDeviceManagementVirtualEndpointUserSetting |
| PATCH | `/deviceManagement/virtualEndpoint/userSettings/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDeviceManagementVirtualEndpointUserSetting, Update-MgBetaDeviceManagementVirtualEndpointUserSetting |
| DELETE | `/deviceManagement/virtualEndpoint/userSettings/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgDeviceManagementVirtualEndpointUserSetting, Remove-MgBetaDeviceManagementVirtualEndpointUserSetting |
| POST | `/deviceManagement/virtualEndpoint/userSettings/{id}/assign` | v1.0, beta | Application, Delegated | Application, Delegated |  | Set-MgDeviceManagementVirtualEndpointUserSetting |
| GET | `/me/cloudPcPools` | beta | Delegated |  |  |  |
| GET | `/me/cloudPcPools/{id}` | beta | Delegated |  |  |  |
| GET | `/me/cloudPCs` | v1.0, beta | Delegated |  | CloudPC.Read.All (Delegated) |  |
| GET | `/me/cloudPCs/{id}` | beta | Application, Delegated |  | CloudPC.Read.All (Application) |  |
| GET | `/me/cloudPCs/{id}/getCloudPcLaunchInfo` | beta | Delegated |  | CloudPC.Read.All (Delegated) |  |
| GET | `/me/cloudPCs/{id}/getFrontlineCloudPcAccessState` | beta | Application | Application |  |  |
| POST | `/me/cloudPCs/{id}/reboot` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/me/cloudPCs/{id}/rename` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/me/cloudPCs/{id}/reprovision` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/me/cloudPCs/{id}/retrieveCloudPcLaunchDetail` | v1.0, beta | Delegated |  | CloudPC.Read.All (Delegated) |  |
| GET | `/me/cloudPCs/{id}/retrieveFlexCloudPcAccessConfiguration` | beta | Application, Delegated |  | CloudPC.Read.All (Application) |  |
| POST | `/me/cloudPCs/{id}/start` | beta | Delegated | Delegated |  |  |
| POST | `/me/cloudPCs/{id}/stop` | beta | Delegated | Delegated |  |  |
| POST | `/me/cloudPCs/{id}/troubleshoot` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/rolemanagement/cloudpc/roleassignments` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/roleManagement/cloudPc/roleAssignments` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaRoleManagementCloudPcRoleAssignment |
| POST | `/roleManagement/cloudPC/roleAssignments` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaRoleManagementCloudPcRoleAssignment |
| GET | `/roleManagement/cloudPC/roleAssignments/{id}` | beta | Application, Delegated |  | CloudPC.Read.All (Application) | Get-MgBetaRoleManagementCloudPcRoleAssignment |
| PATCH | `/roleManagement/cloudPC/roleAssignments/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaRoleManagementCloudPcRoleAssignment |
| DELETE | `/roleManagement/cloudPC/roleAssignments/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaRoleManagementCloudPcRoleAssignment |
| POST | `/rolemanagement/cloudpc/roledefinitions` | beta | Application, Delegated |  | DeviceManagementRBAC.ReadWrite.All (Application) | New-MgBetaRoleManagementCloudPcRoleDefinition |
| GET | `/roleManagement/cloudPC/roleDefinitions` | beta | Application, Delegated |  | DeviceManagementRBAC.Read.All (Application) | Get-MgBetaRoleManagementCloudPcRoleDefinition |
| PATCH | `/rolemanagement/cloudpc/roledefinitions/{id}` | beta | Application, Delegated |  | DeviceManagementRBAC.ReadWrite.All (Application) | Update-MgBetaRoleManagementCloudPcRoleDefinition |
| DELETE | `/rolemanagement/cloudpc/roledefinitions/{id}` | beta | Application, Delegated |  | DeviceManagementRBAC.ReadWrite.All (Application) | Remove-MgBetaRoleManagementCloudPcRoleDefinition |
| GET | `/roleManagement/cloudPC/roleDefinitions/{id}` | beta | Application, Delegated |  | DeviceManagementRBAC.Read.All (Application) | Get-MgBetaRoleManagementCloudPcRoleDefinition |
| GET | `/rolemanagement/devicemanagement/roleassignments` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaRoleManagementDeviceManagementRoleAssignment |
| POST | `/rolemanagement/devicemanagement/roleassignments` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaRoleManagementDeviceManagementRoleAssignment |
| PATCH | `/rolemanagement/devicemanagement/roleassignments` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/rolemanagement/devicemanagement/roleassignments/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaRoleManagementDeviceManagementRoleAssignment |
| DELETE | `/rolemanagement/devicemanagement/roleassignments/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaRoleManagementDeviceManagementRoleAssignment |
| GET | `/rolemanagement/devicemanagement/roledefinitions` | beta | Application, Delegated |  | DeviceManagementRBAC.Read.All (Application) | Get-MgBetaRoleManagementDeviceManagementRoleDefinition |
| POST | `/roleManagement/deviceManagement/roleDefinitions` | beta | Application, Delegated |  | RoleManagement.ReadWrite.Defender (Application) | New-MgBetaRoleManagementDeviceManagementRoleDefinition |
| GET | `/rolemanagement/devicemanagement/roledefinitions/{id}` | beta | Application, Delegated |  | DeviceManagementRBAC.Read.All (Application) | Get-MgBetaRoleManagementDeviceManagementRoleDefinition |
| PATCH | `/roleManagement/deviceManagement/roleDefinitions/{id}` | beta | Application, Delegated |  | DeviceManagementRBAC.ReadWrite.All (Application) | Update-MgBetaRoleManagementDeviceManagementRoleDefinition |
| DELETE | `/roleManagement/deviceManagement/roleDefinitions/{id}` | beta | Application, Delegated |  | DeviceManagementRBAC.ReadWrite.All (Application) | Remove-MgBetaRoleManagementDeviceManagementRoleDefinition |
| GET | `/rolemanagement/exchange/roledefinitions` | beta | Application, Delegated |  | RoleManagement.Read.Exchange (Application) | Get-MgBetaRoleManagementExchangeRoleDefinition |
| GET | `/rolemanagement/exchange/roledefinitions/{id}` | beta | Application, Delegated |  | RoleManagement.Read.Exchange (Application) | Get-MgBetaRoleManagementExchangeRoleDefinition |
| GET | `/tenantRelationships/managedTenants/cloudPcConnections` | beta | Delegated |  | CloudPC.Read.All (Delegated) | Get-MgBetaTenantRelationshipManagedTenantCloudPcConnection |
| GET | `/tenantRelationships/managedTenants/cloudPcConnections/{id}` | beta | Delegated |  | CloudPC.Read.All (Delegated) | Get-MgBetaTenantRelationshipManagedTenantCloudPcConnection |
| GET | `/tenantRelationships/managedTenants/cloudPcDevices` | beta | Delegated |  | CloudPC.Read.All (Delegated) | Get-MgBetaTenantRelationshipManagedTenantCloudPcDevice |
| GET | `/tenantRelationships/managedTenants/cloudPcDevices/{id}` | beta | Delegated |  | CloudPC.Read.All (Delegated) | Get-MgBetaTenantRelationshipManagedTenantCloudPcDevice |
| GET | `/tenantRelationships/managedTenants/cloudPcsOverview` | beta | Delegated |  | CloudPC.Read.All (Delegated) | Get-MgBetaTenantRelationshipManagedTenantCloudPcOverview |
| GET | `/tenantRelationships/managedTenants/cloudPcsOverview/{id}` | beta | Delegated |  | CloudPC.Read.All (Delegated) | Get-MgBetaTenantRelationshipManagedTenantCloudPcOverview |
| GET | `/users/{id}/cloudpcpools` | beta | Delegated |  |  |  |
| GET | `/users/{id}/cloudpcpools/{id}` | beta | Delegated |  |  |  |
| GET | `/users/{id}/cloudpcs` | v1.0, beta | Delegated |  | CloudPC.Read.All (Delegated) |  |
| GET | `/users/{id}/cloudPCs/{id}` | beta | Application, Delegated |  | CloudPC.Read.All (Application) |  |
| GET | `/users/{id}/cloudPCs/{id}/getCloudPcLaunchInfo` | beta | Delegated |  | CloudPC.Read.All (Delegated) |  |
| POST | `/users/{id}/cloudPCs/{id}/reboot` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/users/{id}/cloudPCs/{id}/rename` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/users/{id}/cloudPCs/{id}/reprovision` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/cloudPCs/{id}/retrieveCloudPcLaunchDetail` | v1.0, beta | Delegated |  | CloudPC.Read.All (Delegated) |  |
| POST | `/users/{id}/cloudPCs/{id}/start` | beta | Delegated | Delegated |  |  |
| POST | `/users/{id}/cloudPCs/{id}/stop` | beta | Delegated | Delegated |  |  |
| POST | `/users/{id}/cloudPCs/{id}/troubleshoot` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [cloudPC](https://learn.microsoft.com/graph/api/resources/cloudpc?view=graph-rest-1.0)
- [cloudPcAgentPool](https://learn.microsoft.com/graph/api/resources/cloudpcagentpool?view=graph-rest-1.0)
- [cloudPcAgentPoolBillingConfiguration](https://learn.microsoft.com/graph/api/resources/cloudpcagentpoolbillingconfiguration?view=graph-rest-1.0)
- [cloudPcAgentPoolScalingPolicy](https://learn.microsoft.com/graph/api/resources/cloudpcagentpoolscalingpolicy?view=graph-rest-1.0)
- [cloudPcAuditEvent](https://learn.microsoft.com/graph/api/resources/cloudpcauditevent?view=graph-rest-1.0)
- [cloudPcAutopilotConfiguration](https://learn.microsoft.com/graph/api/resources/cloudpcautopilotconfiguration?view=graph-rest-1.0)
- [cloudPcBulkAction](https://learn.microsoft.com/graph/api/resources/cloudpcbulkaction?view=graph-rest-1.0)
- [cloudPcBulkCreateSnapshot](https://learn.microsoft.com/graph/api/resources/cloudpcbulkcreatesnapshot?view=graph-rest-1.0)
- [cloudPcBulkSetDeviceName](https://learn.microsoft.com/graph/api/resources/cloudpcbulksetdevicename?view=graph-rest-1.0)
- [cloudPcCloudApp](https://learn.microsoft.com/graph/api/resources/cloudpccloudapp?view=graph-rest-1.0)
- [cloudPcCloudAppDetail](https://learn.microsoft.com/graph/api/resources/cloudpccloudappdetail?view=graph-rest-1.0)
- [cloudPcConfiguration](https://learn.microsoft.com/graph/api/resources/cloudpcconfiguration?view=graph-rest-1.0)
- [cloudPcConnectivityEvent](https://learn.microsoft.com/graph/api/resources/cloudpcconnectivityevent?view=graph-rest-1.0)
- [cloudPcCrossCloudGovernmentOrganizationMapping](https://learn.microsoft.com/graph/api/resources/cloudpccrosscloudgovernmentorganizationmapping?view=graph-rest-1.0)
- [cloudPcCrossRegionDisasterRecoverySetting](https://learn.microsoft.com/graph/api/resources/cloudpccrossregiondisasterrecoverysetting?view=graph-rest-1.0)
- [cloudPcDeviceImage](https://learn.microsoft.com/graph/api/resources/cloudpcdeviceimage?view=graph-rest-1.0)
- [cloudPcDiscoveredApp](https://learn.microsoft.com/graph/api/resources/cloudpcdiscoveredapp?view=graph-rest-1.0)
- [cloudPcDomainJoinConfiguration](https://learn.microsoft.com/graph/api/resources/cloudpcdomainjoinconfiguration?view=graph-rest-1.0)
- [cloudPcDomainJoinCredential](https://learn.microsoft.com/graph/api/resources/cloudpcdomainjoincredential?view=graph-rest-1.0)
- [cloudPcExportJob](https://learn.microsoft.com/graph/api/resources/cloudpcexportjob?view=graph-rest-1.0)
- [cloudPcExternalPartner](https://learn.microsoft.com/graph/api/resources/cloudpcexternalpartner?view=graph-rest-1.0)
- [cloudPcExternalPartnerActionReport](https://learn.microsoft.com/graph/api/resources/cloudpcexternalpartneractionreport?view=graph-rest-1.0)
- [cloudPcExternalPartnerActionResult](https://learn.microsoft.com/graph/api/resources/cloudpcexternalpartneractionresult?view=graph-rest-1.0)
- [cloudpcexternalpartnersetting](https://learn.microsoft.com/graph/api/resources/cloudpcexternalpartnersetting?view=graph-rest-1.0)
- [cloudPcFlexAccessConfiguration](https://learn.microsoft.com/graph/api/resources/cloudpcflexaccessconfiguration?view=graph-rest-1.0)
- [cloudPcFlexConfigurationDetail](https://learn.microsoft.com/graph/api/resources/cloudpcflexconfigurationdetail?view=graph-rest-1.0)
- [cloudPcForensicStorageAccount](https://learn.microsoft.com/graph/api/resources/cloudpcforensicstorageaccount?view=graph-rest-1.0)
- [cloudPcFrontLineServicePlan](https://learn.microsoft.com/graph/api/resources/cloudpcfrontlineserviceplan?view=graph-rest-1.0)
- [cloudPcGalleryImage](https://learn.microsoft.com/graph/api/resources/cloudpcgalleryimage?view=graph-rest-1.0)
- [cloudPcLaunchDetail](https://learn.microsoft.com/graph/api/resources/cloudpclaunchdetail?view=graph-rest-1.0)
- [cloudpclaunchinfo](https://learn.microsoft.com/graph/api/resources/cloudpclaunchinfo?view=graph-rest-1.0)
- [cloudPcManagedLicense](https://learn.microsoft.com/graph/api/resources/cloudpcmanagedlicense?view=graph-rest-1.0)
- [cloudPcManagedLicenseExtendAccess](https://learn.microsoft.com/graph/api/resources/cloudpcmanagedlicenseextendaccess?view=graph-rest-1.0)
- [cloudPcManagedLicenseOperation](https://learn.microsoft.com/graph/api/resources/cloudpcmanagedlicenseoperation?view=graph-rest-1.0)
- [cloudPcManagedLicenseOperationResult](https://learn.microsoft.com/graph/api/resources/cloudpcmanagedlicenseoperationresult?view=graph-rest-1.0)
- [cloudPcMicrosoftHostedNetworkConfiguration](https://learn.microsoft.com/graph/api/resources/cloudpcmicrosofthostednetworkconfiguration?view=graph-rest-1.0)
- [cloudPcNetworkConfiguration](https://learn.microsoft.com/graph/api/resources/cloudpcnetworkconfiguration?view=graph-rest-1.0)
- [cloudPcOnPremisesConnection](https://learn.microsoft.com/graph/api/resources/cloudpconpremisesconnection?view=graph-rest-1.0)
- [cloudPcOnPremisesConnectionStatusDetail](https://learn.microsoft.com/graph/api/resources/cloudpconpremisesconnectionstatusdetail?view=graph-rest-1.0)
- [cloudpconpremisesconnectionstatusdetails](https://learn.microsoft.com/graph/api/resources/cloudpconpremisesconnectionstatusdetails?view=graph-rest-1.0)
- [cloudPcOrganizationActionDetail](https://learn.microsoft.com/graph/api/resources/cloudpcorganizationactiondetail?view=graph-rest-1.0)
- [cloudPcOrganizationSettings](https://learn.microsoft.com/graph/api/resources/cloudpcorganizationsettings?view=graph-rest-1.0)
- [cloudPcPolicyPendingApplyStatusResult](https://learn.microsoft.com/graph/api/resources/cloudpcpolicypendingapplystatusresult?view=graph-rest-1.0)
- [cloudPcPolicyScheduledApplyActionDetail](https://learn.microsoft.com/graph/api/resources/cloudpcpolicyscheduledapplyactiondetail?view=graph-rest-1.0)
- [cloudPcPool](https://learn.microsoft.com/graph/api/resources/cloudpcpool?view=graph-rest-1.0)
- [cloudPcPoolAssignment](https://learn.microsoft.com/graph/api/resources/cloudpcpoolassignment?view=graph-rest-1.0)
- [cloudPcPoolCapabilityConfiguration](https://learn.microsoft.com/graph/api/resources/cloudpcpoolcapabilityconfiguration?view=graph-rest-1.0)
- [cloudPcProvisioningPolicy](https://learn.microsoft.com/graph/api/resources/cloudpcprovisioningpolicy?view=graph-rest-1.0)
- [cloudPcProvisioningPolicyAssignment](https://learn.microsoft.com/graph/api/resources/cloudpcprovisioningpolicyassignment?view=graph-rest-1.0)
- [cloudPcProvisioningPolicyAutopatch](https://learn.microsoft.com/graph/api/resources/cloudpcprovisioningpolicyautopatch?view=graph-rest-1.0)
- [cloudPcRemoteActionCapability](https://learn.microsoft.com/graph/api/resources/cloudpcremoteactioncapability?view=graph-rest-1.0)
- [cloudPcRemoteActionResult](https://learn.microsoft.com/graph/api/resources/cloudpcremoteactionresult?view=graph-rest-1.0)
- [cloudPcReport](https://learn.microsoft.com/graph/api/resources/cloudpcreport?view=graph-rest-1.0)
- [cloudpcreportname](https://learn.microsoft.com/graph/api/resources/cloudpcreportname?view=graph-rest-1.0)
- [cloudPcReports](https://learn.microsoft.com/graph/api/resources/cloudpcreports?view=graph-rest-1.0)
- [cloudPcResizeValidationResult](https://learn.microsoft.com/graph/api/resources/cloudpcresizevalidationresult?view=graph-rest-1.0)
- [cloudPcRestorePointSetting](https://learn.microsoft.com/graph/api/resources/cloudpcrestorepointsetting?view=graph-rest-1.0)
- [cloudPcReviewStatus](https://learn.microsoft.com/graph/api/resources/cloudpcreviewstatus?view=graph-rest-1.0)
- [cloudPcScopedPermission](https://learn.microsoft.com/graph/api/resources/cloudpcscopedpermission?view=graph-rest-1.0)
- [cloudPcServicePlan](https://learn.microsoft.com/graph/api/resources/cloudpcserviceplan?view=graph-rest-1.0)
- [cloudPcSnapshot](https://learn.microsoft.com/graph/api/resources/cloudpcsnapshot?view=graph-rest-1.0)
- [cloudPcSnapshotImportActionDetail](https://learn.microsoft.com/graph/api/resources/cloudpcsnapshotimportactiondetail?view=graph-rest-1.0)
- [cloudPcSnapshotImportActionResult](https://learn.microsoft.com/graph/api/resources/cloudpcsnapshotimportactionresult?view=graph-rest-1.0)
- [cloudPcSourceDeviceImage](https://learn.microsoft.com/graph/api/resources/cloudpcsourcedeviceimage?view=graph-rest-1.0)
- [cloudPcStatusSummary](https://learn.microsoft.com/graph/api/resources/cloudpcstatussummary?view=graph-rest-1.0)
- [cloudPcStorageConfiguration](https://learn.microsoft.com/graph/api/resources/cloudpcstorageconfiguration?view=graph-rest-1.0)
- [cloudPcSubscription](https://learn.microsoft.com/graph/api/resources/cloudpcsubscription?view=graph-rest-1.0)
- [cloudPcSupportedRegion](https://learn.microsoft.com/graph/api/resources/cloudpcsupportedregion?view=graph-rest-1.0)
- [cloudPcUserProfileBulkActionResult](https://learn.microsoft.com/graph/api/resources/cloudpcuserprofilebulkactionresult?view=graph-rest-1.0)
- [cloudPcUserProfileSnapshot](https://learn.microsoft.com/graph/api/resources/cloudpcuserprofilesnapshot?view=graph-rest-1.0)
- [cloudPcUserProfileSnapshotCreateBulkActionResult](https://learn.microsoft.com/graph/api/resources/cloudpcuserprofilesnapshotcreatebulkactionresult?view=graph-rest-1.0)
- [cloudPcUserProfileSnapshotExportBulkActionResult](https://learn.microsoft.com/graph/api/resources/cloudpcuserprofilesnapshotexportbulkactionresult?view=graph-rest-1.0)
- [cloudPcUserProfileSnapshotStorageDetail](https://learn.microsoft.com/graph/api/resources/cloudpcuserprofilesnapshotstoragedetail?view=graph-rest-1.0)
- [cloudPcUserSetting](https://learn.microsoft.com/graph/api/resources/cloudpcusersetting?view=graph-rest-1.0)
- [cloudPcUserSettingAssignment](https://learn.microsoft.com/graph/api/resources/cloudpcusersettingassignment?view=graph-rest-1.0)
- [cloudPCUserSettingsPersistenceAutoCleanupDetail](https://learn.microsoft.com/graph/api/resources/cloudpcusersettingspersistenceautocleanupdetail?view=graph-rest-1.0)
- [cloudPcUserSettingsPersistenceConfiguration](https://learn.microsoft.com/graph/api/resources/cloudpcusersettingspersistenceconfiguration?view=graph-rest-1.0)
- [cloudPCUserSettingsPersistenceDetail](https://learn.microsoft.com/graph/api/resources/cloudpcusersettingspersistencedetail?view=graph-rest-1.0)
- [cloudPCUserSettingsPersistenceProfile](https://learn.microsoft.com/graph/api/resources/cloudpcusersettingspersistenceprofile?view=graph-rest-1.0)
- [cloudPcUserSettingsPersistenceSnapshotConfiguration](https://learn.microsoft.com/graph/api/resources/cloudpcusersettingspersistencesnapshotconfiguration?view=graph-rest-1.0)
- [cloudPcWindowsSetting](https://learn.microsoft.com/graph/api/resources/cloudpcwindowssetting?view=graph-rest-1.0)
- [cloudPcWindowsSettings](https://learn.microsoft.com/graph/api/resources/cloudpcwindowssettings?view=graph-rest-1.0)
- [alertRecord](https://learn.microsoft.com/graph/api/resources/devicemanagement-alertrecord?view=graph-rest-1.0)
- [alertRule](https://learn.microsoft.com/graph/api/resources/devicemanagement-alertrule?view=graph-rest-1.0)
- [notificationChannel](https://learn.microsoft.com/graph/api/resources/devicemanagement-notificationchannel?view=graph-rest-1.0)
- [portalNotification](https://learn.microsoft.com/graph/api/resources/devicemanagement-portalnotification?view=graph-rest-1.0)
- [ruleCondition](https://learn.microsoft.com/graph/api/resources/devicemanagement-rulecondition?view=graph-rest-1.0)
- [ruleThreshold](https://learn.microsoft.com/graph/api/resources/devicemanagement-rulethreshold?view=graph-rest-1.0)
- [frontlineCloudPcDetail](https://learn.microsoft.com/graph/api/resources/frontlinecloudpcdetail?view=graph-rest-1.0)
- [cloudPcConnection](https://learn.microsoft.com/graph/api/resources/managedtenants-cloudpcconnection?view=graph-rest-1.0)
- [cloudPcDevice](https://learn.microsoft.com/graph/api/resources/managedtenants-cloudpcdevice?view=graph-rest-1.0)
- [cloudPcOverview](https://learn.microsoft.com/graph/api/resources/managedtenants-cloudpcoverview?view=graph-rest-1.0)
- [microsoftManagedDesktop](https://learn.microsoft.com/graph/api/resources/microsoftmanageddesktop?view=graph-rest-1.0)
- [unifiedRoleAssignment](https://learn.microsoft.com/graph/api/resources/unifiedroleassignment?view=graph-rest-1.0)
- [unifiedRoleAssignmentMultiple](https://learn.microsoft.com/graph/api/resources/unifiedroleassignmentmultiple?view=graph-rest-1.0)
- [unifiedRoleDefinition](https://learn.microsoft.com/graph/api/resources/unifiedroledefinition?view=graph-rest-1.0)
- [unifiedRolePermission](https://learn.microsoft.com/graph/api/resources/unifiedrolepermission?view=graph-rest-1.0)
