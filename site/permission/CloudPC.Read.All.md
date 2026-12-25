# CloudPC.Read.All

> Allows the app to read the properties of Cloud PCs on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/CloudPC.Read.All.html
Last changed: 2026-12-18 (2 APIs added)
Data checked: 2026-12-25

## Permission types

### Application

- Display name: Read Cloud PCs
- Description: Allows the app to read the properties of Cloud PCs, without a signed-in user.
- ID: a9e09520-8ed4-4cde-838e-4fdea192c227
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read Cloud PCs
- Description: Allows the app to read the properties of Cloud PCs on behalf of the signed-in user.
- ID: 5252ec4e-fd40-4d92-8c68-89dd1d3c6110
- Admin consent required: No
- Microsoft privilege level: 3 (High)

## APIs (154)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/devicemanagement/manageddevices/{id}/getcloudpcreviewstatus` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devicemanagement/monitoring/adminhighlights` | beta | Delegated | Delegated |  |  |
| GET | `/devicemanagement/monitoring/adminhighlights/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/devicemanagement/monitoring/adminhighlights/retrieveAdminHighlightActions` | beta | Delegated | Delegated |  |  |
| GET | `/deviceManagement/monitoring/alertRecords` | beta | Delegated | Delegated |  | Get-MgBetaDeviceManagementMonitoringAlertRecord |
| GET | `/deviceManagement/monitoring/alertRecords/{id}` | beta | Delegated | Delegated |  | Get-MgBetaDeviceManagementMonitoringAlertRecord |
| GET | `/deviceManagement/monitoring/alertRecords/getPortalNotifications` | beta | Delegated | Delegated |  | Get-MgBetaDeviceManagementMonitoringAlertRecordPortalNotification |
| GET | `/deviceManagement/monitoring/alertRules` | beta | Delegated | Delegated |  | Get-MgBetaDeviceManagementMonitoringAlertRule |
| GET | `/deviceManagement/monitoring/alertRules/{id}` | beta | Delegated | Delegated |  | Get-MgBetaDeviceManagementMonitoringAlertRule |
| GET | `/devicemanagement/virtualendpoint/acquireazuremapsaccesstoken` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/deviceManagement/virtualEndpoint/auditEvents` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementVirtualEndpointAuditEvent, Get-MgBetaDeviceManagementVirtualEndpointAuditEvent |
| GET | `/deviceManagement/virtualEndpoint/auditEvents/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementVirtualEndpointAuditEvent, Get-MgBetaDeviceManagementVirtualEndpointAuditEvent |
| GET | `/deviceManagement/virtualEndpoint/auditEvents/getAuditActivityTypes` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementVirtualEndpointAuditEventAuditActivityType |
| GET | `/deviceManagement/virtualEndpoint/bulkActions` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementVirtualEndpointBulkAction |
| GET | `/deviceManagement/virtualEndpoint/bulkActions/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementVirtualEndpointBulkAction |
| GET | `/deviceManagement/virtualEndpoint/cloudApps` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/virtualEndpoint/cloudApps/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/virtualEndpoint/cloudApps/retrieveDiscoveredApps(sourceId={id},provisioningPolicyId=@provisioningPolicyId)` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/virtualEndpoint/cloudPcPools` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/virtualEndpoint/cloudPcPools/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/virtualEndpoint/cloudPcPools/{id}/assignments` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/virtualEndpoint/cloudPcPools/{id}/assignments/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devicemanagement/virtualendpoint/cloudpcpools/{id}/microsoft.graph.cloudpcagentpool/retrievereprovisionschedule` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devicemanagement/virtualendpoint/cloudpcpools/{id}/operations` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devicemanagement/virtualendpoint/cloudpcpools/{id}/operations/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devicemanagement/virtualendpoint/cloudpcpools/{id}/operations/microsoft.graph.cloudpcpoolfailbackoperation` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devicemanagement/virtualendpoint/cloudpcpools/{id}/operations/microsoft.graph.cloudpcpoolfailoveroperation` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devicemanagement/virtualendpoint/cloudpcpools/{id}/operations/microsoft.graph.cloudpcpoolreprovisionoperation` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devicemanagement/virtualendpoint/cloudpcpools/{id}/operations/microsoft.graph.cloudpcpoolsyncmetadataoperation` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devicemanagement/virtualendpoint/cloudpcpools/microsoft.graph.cloudpcagentpool` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devicemanagement/virtualendpoint/cloudpcpools/microsoft.graph.cloudpcflexpool` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devicemanagement/virtualendpoint/cloudpcprivateresourceaccessconfigurations` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devicemanagement/virtualendpoint/cloudpcprivateresourceaccessconfigurations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/virtualEndpoint/cloudPCs` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementVirtualEndpointCloudPc, Get-MgBetaDeviceManagementVirtualEndpointCloudPc |
| GET | `/deviceManagement/virtualEndpoint/cloudPCs/{id}` | v1.0 | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementVirtualEndpointCloudPc |
| GET | `/deviceManagement/virtualEndpoint/cloudPCs/{id}/getCloudPcConnectivityHistory` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devicemanagement/virtualendpoint/cloudpcs/{id}/getCloudPcLaunchInfo` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/virtualEndpoint/cloudPCs/{id}/getSupportedCloudPcRemoteActions` | beta | Delegated | Delegated |  |  |
| GET | `/devicemanagement/virtualendpoint/cloudpcs/{id}/retrievecloudpcconnectivityhistory` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/virtualEndpoint/cloudPCs/{id}/retrieveFlexCloudPcAccessConfiguration` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/virtualEndpoint/cloudPCs/{id}/retrieveFlexCloudPcConfigurationDetail` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/virtualEndpoint/cloudPCs/{id}/retrieveFrontlineCloudPcDetail` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/virtualEndpoint/cloudPCs/{id}/retrieveReviewStatus` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/virtualEndpoint/cloudPCs/{id}/setReviewStatus` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/virtualEndpoint/cloudPCs/getProvisionedCloudPCs(groupId='{id}',servicePlanId='{id}')` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/virtualEndpoint/cloudPCs/retrieveCloudPcCountByStatus?customFilter={id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/virtualEndpoint/crossCloudGovernmentOrganizationMapping` | beta | Delegated | Delegated |  | Get-MgBetaDeviceManagementVirtualEndpointCrossCloudGovernmentOrganizationMapping |
| GET | `/deviceManagement/virtualEndpoint/deviceImages` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementVirtualEndpointDeviceImage, Get-MgBetaDeviceManagementVirtualEndpointDeviceImage |
| GET | `/deviceManagement/virtualEndpoint/deviceImages/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementVirtualEndpointDeviceImage, Get-MgBetaDeviceManagementVirtualEndpointDeviceImage |
| GET | `/deviceManagement/virtualEndpoint/deviceImages/getSourceImages` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementVirtualEndpointDeviceImageSourceImage |
| GET | `/deviceManagement/virtualEndpoint/externalPartners` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/virtualEndpoint/externalPartners/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/virtualEndpoint/externalPartners/{id}/retrieveActionReports` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/virtualEndpoint/externalPartners/{id}/retrieveDeployAgentActionResults(activityId='{id}',cloudPcId='{id}')` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/virtualEndpoint/externalPartnerSettings` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementVirtualEndpointExternalPartnerSetting |
| GET | `/deviceManagement/virtualEndpoint/externalPartnerSettings/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementVirtualEndpointExternalPartnerSetting |
| GET | `/devicemanagement/virtualendpoint/flexserviceplans` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devicemanagement/virtualendpoint/flexserviceplans/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/virtualEndpoint/frontLineServicePlans` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementVirtualEndpointFrontLineServicePlan |
| GET | `/deviceManagement/virtualEndpoint/frontLineServicePlans/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementVirtualEndpointFrontLineServicePlan |
| GET | `/deviceManagement/virtualEndpoint/galleryImages` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementVirtualEndpointGalleryImage, Get-MgBetaDeviceManagementVirtualEndpointGalleryImage |
| GET | `/deviceManagement/virtualEndpoint/galleryImages/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementVirtualEndpointGalleryImage, Get-MgBetaDeviceManagementVirtualEndpointGalleryImage |
| GET | `/deviceManagement/virtualEndpoint/getEffectivePermissions` | beta | Delegated | Delegated |  |  |
| GET | `/deviceManagement/virtualEndpoint/managedLicenses` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/virtualEndpoint/managedLicenses/retrieveManagedLicenseOperation(operationRequestId='{id}')` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/virtualEndpoint/onPremisesConnections` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementVirtualEndpointOnPremiseConnection, Get-MgBetaDeviceManagementVirtualEndpointOnPremiseConnection |
| GET | `/deviceManagement/virtualEndpoint/onPremisesConnections/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementVirtualEndpointOnPremiseConnection, Get-MgBetaDeviceManagementVirtualEndpointOnPremiseConnection |
| GET | `/devicemanagement/virtualendpoint/organizationConfiguration` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/virtualEndpoint/organizationSettings` | beta | Application, Delegated |  | CloudPC.ReadWrite.All (Application) | Get-MgBetaDeviceManagementVirtualEndpointOrganizationSetting |
| PATCH | `/deviceManagement/virtualEndpoint/organizationSettings` | beta | Application, Delegated |  | CloudPC.ReadWrite.All (Application) | Update-MgBetaDeviceManagementVirtualEndpointOrganizationSetting |
| GET | `/deviceManagement/virtualEndpoint/provisioningPolicies` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementVirtualEndpointProvisioningPolicy, Get-MgBetaDeviceManagementVirtualEndpointProvisioningPolicy |
| GET | `/deviceManagement/virtualEndpoint/provisioningPolicies/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementVirtualEndpointProvisioningPolicy, Get-MgBetaDeviceManagementVirtualEndpointProvisioningPolicy |
| GET | `/devicemanagement/virtualendpoint/provisioningpolicies/{id}/assignments/{id}/cloudPCUserSettingsPersistence` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devicemanagement/virtualendpoint/provisioningpolicies/{id}/assignments/{id}/cloudPCUserSettingsPersistence/retrieveUserSettingsPersistenceProfiles(configurationId={id})` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/virtualEndpoint/provisioningPolicies/{id}/assignments/{id}/cloudPCUserSettingsPersistence/retrieveUserSettingsPersistenceProfileUsage(configurationId='{id}')` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/virtualEndpoint/provisioningPolicies/{id}/assignments/{id}/userSettingsPersistenceDetail` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/virtualEndpoint/provisioningPolicies/{id}/assignments/{id}/userSettingsPersistenceDetail/userProfileSnapshots` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/devicemanagement/virtualendpoint/provisioningpolicies/retrievebyuserids` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/virtualEndpoint/report/retrieveCloudPcConfigurationMonitoringReports` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/virtualEndpoint/report/retrieveCloudPcLicenseUtilizationReports` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/virtualEndpoint/report/retrieveCloudPcTabularReports` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/virtualEndpoint/report/retrieveCloudPcTenantMonitoringReports` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/virtualEndpoint/report/retrieveCloudPcUserDeviceReports` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/devicemanagement/virtualendpoint/report/retrievedailyaggregatedremoteconnectionreports` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/virtualEndpoint/reports/getActionStatusReports` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/virtualEndpoint/reports/getCloudPCPerformanceReport` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/virtualEndpoint/reports/getCloudPcRecommendationReports` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/virtualEndpoint/reports/getConnectionQualityReports` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/virtualEndpoint/reports/getDailyAggregatedRemoteConnectionReports` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/virtualEndpoint/reports/getFrontlineReport` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/virtualEndpoint/reports/getInaccessibleCloudPcReports` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/virtualEndpoint/reports/getRawRemoteConnectionReports` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/virtualEndpoint/reports/getRealTimeRemoteConnectionLatency(cloudPcId='id')` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/virtualEndpoint/reports/getRealTimeRemoteConnectionStatus(cloudPcId='id')` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/virtualEndpoint/reports/getRemoteConnectionHistoricalReports` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/virtualEndpoint/reports/getSharedUseLicenseUsageReport` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/virtualEndpoint/reports/getTotalAggregatedRemoteConnectionReports` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/virtualEndpoint/reports/retrieveBulkActionStatusReport` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/virtualEndpoint/reports/retrieveCloudPcPerformanceMetricsReport` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/virtualEndpoint/reports/retrieveCloudPcSettingStatusReport` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/virtualEndpoint/reports/retrieveCloudPcTenantMetricsReport` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/virtualEndpoint/reports/retrieveCloudPcTroubleshootReports` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/virtualEndpoint/reports/retrieveCrossRegionDisasterRecoveryReport` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/devicemanagement/virtualendpoint/reports/retrievenotificationdeliveryhistoryreports` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/virtualEndpoint/retrieveScopedPermissions` | beta | Delegated | Delegated |  |  |
| GET | `/deviceManagement/virtualEndpoint/retrieveTenantEncryptionSetting` | beta | Delegated | Delegated |  |  |
| GET | `/deviceManagement/virtualEndpoint/servicePlans` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementVirtualEndpointServicePlan, Get-MgBetaDeviceManagementVirtualEndpointServicePlan |
| GET | `/devicemanagement/virtualendpoint/settingprofiles` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devicemanagement/virtualendpoint/settingprofiles/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devicemanagement/virtualendpoint/settingprofiles/retrievedevicesettingstate(cloudpcid={id})` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devicemanagement/virtualendpoint/settingprofiles/retrievesettingcategories` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devicemanagement/virtualendpoint/settingprofiles/retrievesettingdefinitions` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devicemanagement/virtualendpoint/settingprofiles/retrievesettingtemplates` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devicemanagement/virtualendpoint/shareduseserviceplans` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devicemanagement/virtualendpoint/shareduseserviceplans/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devicemanagement/virtualendpoint/snapshots` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementVirtualEndpointSnapshot |
| GET | `/devicemanagement/virtualendpoint/snapshots/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementVirtualEndpointSnapshot |
| GET | `/deviceManagement/virtualEndpoint/snapshots/getStorageAccounts(subscriptionId='{id}')` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/virtualEndpoint/snapshots/getSubscriptions` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/virtualEndpoint/snapshots/importSnapshot` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/virtualEndpoint/snapshots/purgeImportedSnapshot` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/virtualEndpoint/snapshots/retrieveSnapshotImportResult(snapshotId='{id}')` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/virtualEndpoint/supportedRegions` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceManagementVirtualEndpointSupportedRegion |
| GET | `/deviceManagement/virtualEndpoint/userSettings` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementVirtualEndpointUserSetting, Get-MgBetaDeviceManagementVirtualEndpointUserSetting |
| GET | `/deviceManagement/virtualEndpoint/userSettings/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceManagementVirtualEndpointUserSetting, Get-MgBetaDeviceManagementVirtualEndpointUserSetting |
| GET | `/me/cloudPcPools` | beta | Delegated |  |  |  |
| GET | `/me/cloudPcPools/{id}` | beta | Delegated |  |  |  |
| GET | `/me/cloudPCs` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/cloudPCs/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/me/cloudPCs/{id}/getCloudPcLaunchInfo` | beta | Delegated | Delegated |  |  |
| GET | `/me/cloudPCs/{id}/retrieveCloudPcLaunchDetail` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/cloudPCs/{id}/retrieveFlexCloudPcAccessConfiguration` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/roleManagement/cloudPc/roleAssignments` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaRoleManagementCloudPcRoleAssignment |
| GET | `/roleManagement/cloudPC/roleAssignments/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaRoleManagementCloudPcRoleAssignment |
| GET | `/roleManagement/cloudPC/roleDefinitions` | beta | Application, Delegated |  | DeviceManagementRBAC.Read.All (Application) | Get-MgBetaRoleManagementCloudPcRoleDefinition |
| GET | `/roleManagement/cloudPC/roleDefinitions/{id}` | beta | Application, Delegated |  | DeviceManagementRBAC.Read.All (Application) | Get-MgBetaRoleManagementCloudPcRoleDefinition |
| GET | `/rolemanagement/devicemanagement/roleassignments` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaRoleManagementDeviceManagementRoleAssignment |
| GET | `/rolemanagement/devicemanagement/roleassignments/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaRoleManagementDeviceManagementRoleAssignment |
| GET | `/rolemanagement/devicemanagement/roledefinitions` | beta | Application, Delegated |  | DeviceManagementRBAC.Read.All (Application) | Get-MgBetaRoleManagementDeviceManagementRoleDefinition |
| GET | `/rolemanagement/devicemanagement/roledefinitions/{id}` | beta | Application, Delegated |  | DeviceManagementRBAC.Read.All (Application) | Get-MgBetaRoleManagementDeviceManagementRoleDefinition |
| GET | `/rolemanagement/exchange/roledefinitions` | beta | Application, Delegated |  | RoleManagement.Read.Exchange (Application) | Get-MgBetaRoleManagementExchangeRoleDefinition |
| GET | `/rolemanagement/exchange/roledefinitions/{id}` | beta | Application, Delegated |  | RoleManagement.Read.Exchange (Application) | Get-MgBetaRoleManagementExchangeRoleDefinition |
| GET | `/tenantRelationships/managedTenants/cloudPcConnections` | beta | Delegated | Delegated |  | Get-MgBetaTenantRelationshipManagedTenantCloudPcConnection |
| GET | `/tenantRelationships/managedTenants/cloudPcConnections/{id}` | beta | Delegated | Delegated |  | Get-MgBetaTenantRelationshipManagedTenantCloudPcConnection |
| GET | `/tenantRelationships/managedTenants/cloudPcDevices` | beta | Delegated | Delegated |  | Get-MgBetaTenantRelationshipManagedTenantCloudPcDevice |
| GET | `/tenantRelationships/managedTenants/cloudPcDevices/{id}` | beta | Delegated | Delegated |  | Get-MgBetaTenantRelationshipManagedTenantCloudPcDevice |
| GET | `/tenantRelationships/managedTenants/cloudPcsOverview` | beta | Delegated | Delegated |  | Get-MgBetaTenantRelationshipManagedTenantCloudPcOverview |
| GET | `/tenantRelationships/managedTenants/cloudPcsOverview/{id}` | beta | Delegated | Delegated |  | Get-MgBetaTenantRelationshipManagedTenantCloudPcOverview |
| GET | `/users/{id}/cloudpcpools` | beta | Delegated |  |  |  |
| GET | `/users/{id}/cloudpcpools/{id}` | beta | Delegated |  |  |  |
| GET | `/users/{id}/cloudpcs` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/cloudPCs/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/cloudPCs/{id}/getCloudPcLaunchInfo` | beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/cloudPCs/{id}/retrieveCloudPcLaunchDetail` | v1.0, beta | Delegated | Delegated |  |  |

## Data it exposes

- [cloudPC](https://learn.microsoft.com/graph/api/resources/cloudpc?view=graph-rest-1.0)
- [cloudPcAuditEvent](https://learn.microsoft.com/graph/api/resources/cloudpcauditevent?view=graph-rest-1.0)
- [cloudPcBulkAction](https://learn.microsoft.com/graph/api/resources/cloudpcbulkaction?view=graph-rest-1.0)
- [cloudPcCloudApp](https://learn.microsoft.com/graph/api/resources/cloudpccloudapp?view=graph-rest-1.0)
- [cloudPcCloudAppDetail](https://learn.microsoft.com/graph/api/resources/cloudpccloudappdetail?view=graph-rest-1.0)
- [cloudPcConnectivityEvent](https://learn.microsoft.com/graph/api/resources/cloudpcconnectivityevent?view=graph-rest-1.0)
- [cloudPcCrossCloudGovernmentOrganizationMapping](https://learn.microsoft.com/graph/api/resources/cloudpccrosscloudgovernmentorganizationmapping?view=graph-rest-1.0)
- [cloudPcDeviceImage](https://learn.microsoft.com/graph/api/resources/cloudpcdeviceimage?view=graph-rest-1.0)
- [cloudPcDiscoveredApp](https://learn.microsoft.com/graph/api/resources/cloudpcdiscoveredapp?view=graph-rest-1.0)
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
- [cloudPcOnPremisesConnection](https://learn.microsoft.com/graph/api/resources/cloudpconpremisesconnection?view=graph-rest-1.0)
- [cloudPcOrganizationSettings](https://learn.microsoft.com/graph/api/resources/cloudpcorganizationsettings?view=graph-rest-1.0)
- [cloudPcPool](https://learn.microsoft.com/graph/api/resources/cloudpcpool?view=graph-rest-1.0)
- [cloudPcPoolAssignment](https://learn.microsoft.com/graph/api/resources/cloudpcpoolassignment?view=graph-rest-1.0)
- [cloudPcProvisioningPolicy](https://learn.microsoft.com/graph/api/resources/cloudpcprovisioningpolicy?view=graph-rest-1.0)
- [cloudPcRemoteActionCapability](https://learn.microsoft.com/graph/api/resources/cloudpcremoteactioncapability?view=graph-rest-1.0)
- [cloudpcreportname](https://learn.microsoft.com/graph/api/resources/cloudpcreportname?view=graph-rest-1.0)
- [cloudPcReports](https://learn.microsoft.com/graph/api/resources/cloudpcreports?view=graph-rest-1.0)
- [cloudPcReviewStatus](https://learn.microsoft.com/graph/api/resources/cloudpcreviewstatus?view=graph-rest-1.0)
- [cloudPcScopedPermission](https://learn.microsoft.com/graph/api/resources/cloudpcscopedpermission?view=graph-rest-1.0)
- [cloudPcServicePlan](https://learn.microsoft.com/graph/api/resources/cloudpcserviceplan?view=graph-rest-1.0)
- [cloudPcSnapshot](https://learn.microsoft.com/graph/api/resources/cloudpcsnapshot?view=graph-rest-1.0)
- [cloudPcSnapshotImportActionDetail](https://learn.microsoft.com/graph/api/resources/cloudpcsnapshotimportactiondetail?view=graph-rest-1.0)
- [cloudPcSnapshotImportActionResult](https://learn.microsoft.com/graph/api/resources/cloudpcsnapshotimportactionresult?view=graph-rest-1.0)
- [cloudPcSourceDeviceImage](https://learn.microsoft.com/graph/api/resources/cloudpcsourcedeviceimage?view=graph-rest-1.0)
- [cloudPcStatusSummary](https://learn.microsoft.com/graph/api/resources/cloudpcstatussummary?view=graph-rest-1.0)
- [cloudPcSubscription](https://learn.microsoft.com/graph/api/resources/cloudpcsubscription?view=graph-rest-1.0)
- [cloudPcSupportedRegion](https://learn.microsoft.com/graph/api/resources/cloudpcsupportedregion?view=graph-rest-1.0)
- [cloudPcTenantEncryptionSetting](https://learn.microsoft.com/graph/api/resources/cloudpctenantencryptionsetting?view=graph-rest-1.0)
- [cloudPcUserProfileSnapshot](https://learn.microsoft.com/graph/api/resources/cloudpcuserprofilesnapshot?view=graph-rest-1.0)
- [cloudPcUserSetting](https://learn.microsoft.com/graph/api/resources/cloudpcusersetting?view=graph-rest-1.0)
- [cloudPCUserSettingsPersistenceDetail](https://learn.microsoft.com/graph/api/resources/cloudpcusersettingspersistencedetail?view=graph-rest-1.0)
- [cloudPCUserSettingsPersistenceUsageResult](https://learn.microsoft.com/graph/api/resources/cloudpcusersettingspersistenceusageresult?view=graph-rest-1.0)
- [alertRecord](https://learn.microsoft.com/graph/api/resources/devicemanagement-alertrecord?view=graph-rest-1.0)
- [alertRule](https://learn.microsoft.com/graph/api/resources/devicemanagement-alertrule?view=graph-rest-1.0)
- [portalNotification](https://learn.microsoft.com/graph/api/resources/devicemanagement-portalnotification?view=graph-rest-1.0)
- [frontlineCloudPcDetail](https://learn.microsoft.com/graph/api/resources/frontlinecloudpcdetail?view=graph-rest-1.0)
- [cloudPcConnection](https://learn.microsoft.com/graph/api/resources/managedtenants-cloudpcconnection?view=graph-rest-1.0)
- [cloudPcDevice](https://learn.microsoft.com/graph/api/resources/managedtenants-cloudpcdevice?view=graph-rest-1.0)
- [cloudPcOverview](https://learn.microsoft.com/graph/api/resources/managedtenants-cloudpcoverview?view=graph-rest-1.0)
- [unifiedRoleAssignment](https://learn.microsoft.com/graph/api/resources/unifiedroleassignment?view=graph-rest-1.0)
- [unifiedRoleAssignmentMultiple](https://learn.microsoft.com/graph/api/resources/unifiedroleassignmentmultiple?view=graph-rest-1.0)
