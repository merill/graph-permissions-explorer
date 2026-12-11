# WindowsUpdates.Read.All

> Allows the app to read all Windows update deployment settings for the organization on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/WindowsUpdates.Read.All.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Read all Windows update deployment settings
- Description: Allows the app to read all Windows update deployment settings for the organization without a signed-in user.
- ID: 50a8bf5f-b06a-4ac7-881f-3ca0c4be7550
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read all Windows update deployment settings
- Description: Allows the app to read all Windows update deployment settings for the organization on behalf of the signed-in user.
- ID: e09fef2d-bf5e-4439-affa-7c48d23bb1c2
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (73)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/admin//windows/updates/deploymentAudiences/{id}/exclusions` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin//windows/updates/deploymentAudiences/{id}/members` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/windows/updates/catalog/entries` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaWindowsUpdatesCatalogEntry |
| GET | `/admin/windows/updates/data/applicableCatalogSummaries` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/windows/updates/data/applicableCatalogSummaries/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/windows/updates/data/applicableCatalogSummaries/{id}/aggregatedDevices` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/windows/updates/data/applicableCatalogSummaries/{id}/catalogEntry` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/windows/updates/data/deviceProfiles` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/windows/updates/data/deviceProfiles/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/windows/updates/data/drivers` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/windows/updates/data/drivers/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/windows/updates/data/drivers/{id}/deviceStatuses` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/windows/updates/data/drivers/{id}/deviceStatuses/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/windows/updates/data/drivers/{id}/exportJobs` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/windows/updates/data/drivers/{id}/exportJobs/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/windows/updates/data/policyAssignments` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/windows/updates/data/policyAssignments/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/windows/updates/data/policyAssignments/{id}/deviceProfile` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/windows/updates/deploymentAudiences` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/windows/updates/deploymentAudiences/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/windows/updates/deploymentaudiences/{id}/exclusions` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/windows/updates/deploymentaudiences/{id}/members` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/windows/updates/deployments` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaWindowsUpdatesDeployment |
| GET | `/admin/windows/updates/deployments/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaWindowsUpdatesDeployment |
| GET | `/admin/windows/updates/knownIssues` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/windows/updates/knownIssues/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/windows/updates/knownIssues/Default.findByKbNumber(kbNumber={id})` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/windows/updates/knownIssues/findByKbNumber(kbNumber={id})` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/windows/updates/policies` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaWindowsUpdatesPolicy |
| GET | `/admin/windows/updates/policies/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaWindowsUpdatesPolicy |
| GET | `/admin/windows/updates/policies/{id}/applicableCatalogs` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/windows/updates/policies/{id}/applicableCatalogs/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/windows/updates/policies/{id}/applicableCatalogs/{id}/catalogEntry` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/windows/updates/policies/{id}/applicableCatalogs/{id}/devices` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/windows/updates/policies/{id}/applicableContent` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaWindowsUpdatesPolicyApplicableContent |
| GET | `/admin/windows/updates/policies/{id}/approvals` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaWindowsUpdatesPolicyApproval |
| GET | `/admin/windows/updates/policies/{id}/approvals/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaWindowsUpdatesPolicyApproval |
| GET | `/admin/windows/updates/policies/{id}/rings` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaWindowsUpdatesPolicyRing |
| GET | `/admin/windows/updates/policies/{id}/rings/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaWindowsUpdatesPolicyRing |
| GET | `/admin/windows/updates/policies/{id}/rings/microsoft.graph.windowsUpdates.driverUpdateRing` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/windows/updates/policies/{id}/rings/microsoft.graph.windowsUpdates.featureUpdateRing` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/windows/updates/policies/{id}/rings/microsoft.graph.windowsUpdates.qualityUpdateRing` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/windows/updates/policies/microsoft.graph.windowsUpdates.driverUpdatePolicy` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/windows/updates/policies/microsoft.graph.windowsUpdates.featureUpdatePolicy` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/windows/updates/policies/microsoft.graph.windowsUpdates.qualityUpdatePolicy` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/windows/updates/products` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaWindowsUpdatesProduct |
| GET | `/admin/windows/updates/products/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaWindowsUpdatesProduct |
| GET | `/admin/windows/updates/products/{id}/Default.getKnownIssuesByTimeRange(daysInPast={id},includeAllActive={id})` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/windows/updates/products/{id}/editions` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaWindowsUpdatesProductEdition |
| GET | `/admin/windows/updates/products/{id}/getKnownIssuesByTimeRange(daysInPast={id},includeAllActive={id})` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaWindowsUpdatesProductKnownIssueByTimeRange |
| GET | `/admin/windows/updates/products/{id}/knownIssues` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaWindowsUpdatesProductKnownIssue |
| GET | `/admin/windows/updates/products/Default.findByCatalogId(catalogID={id})` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/windows/updates/products/Default.findByEndOfService(monthsFromToday={id})` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/windows/updates/products/Default.findByKbNumber(kbNumber={id})` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/windows/updates/products/FindByCatalogId(catalogID='catalogID')` | beta | Application, Delegated | Application, Delegated |  | Find-MgBetaWindowsUpdatesProductByCatalogId |
| GET | `/admin/windows/updates/products/findByEndOfService(monthsFromToday={id})` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/windows/updates/products/FindByKbNumber(kbNumber={id})` | beta | Application, Delegated | Application, Delegated |  | Find-MgBetaWindowsUpdatesProductByKbNumber |
| GET | `/admin/windows/updates/resourceConnections` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaWindowsUpdatesResourceConnection |
| GET | `/admin/windows/updates/resourceConnections/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaWindowsUpdatesResourceConnection |
| GET | `/admin/windows/updates/resourceConnections/microsoft.graph.windowsUpdates.operationalInsightsConnection` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/windows/updates/tenantSettings` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/windows/updates/tenantSettings/mdmAppSettings` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/windows/updates/tenantSettings/mdmAppSettings/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/windows/updates/updatableAssets` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaWindowsUpdatesUpdatableAsset |
| GET | `/admin/windows/updates/updatableAssets/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaWindowsUpdatesUpdatableAsset |
| GET | `/admin/windows/updates/updatableAssets/{id}/microsoft.graph.windowsUpdates.updatableAssetGroup/members` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/windows/updates/updatableAssets/microsoft.graph.windowsUpdates.azureADDevice` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/windows/updates/updatableAssets/microsoft.graph.windowsUpdates.updatableAssetGroup` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/windows/updates/updatePolicies` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaWindowsUpdatesUpdatePolicy |
| GET | `/admin/windows/updates/updatePolicies/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaWindowsUpdatesUpdatePolicy |
| GET | `/admin/windows/updates/updatePolicies/{id}/complianceChanges` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaWindowsUpdatesPolicyComplianceChange |
| GET | `/admin/windows/updates/updatePolicies/{id}/complianceChanges/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaWindowsUpdatesPolicyComplianceChange |
| GET | `/admin/windows/updates/updatePolicies/{id}/complianceChanges/microsoft.graph.windowsUpdates.contentApproval` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [applicableCatalog](https://learn.microsoft.com/graph/api/resources/windowsupdates-applicablecatalog?view=graph-rest-1.0)
- [applicableCatalogSummary](https://learn.microsoft.com/graph/api/resources/windowsupdates-applicablecatalogsummary?view=graph-rest-1.0)
- [applicableContent](https://learn.microsoft.com/graph/api/resources/windowsupdates-applicablecontent?view=graph-rest-1.0)
- [applicableDevice](https://learn.microsoft.com/graph/api/resources/windowsupdates-applicabledevice?view=graph-rest-1.0)
- [azureADDevice](https://learn.microsoft.com/graph/api/resources/windowsupdates-azureaddevice?view=graph-rest-1.0)
- [catalog](https://learn.microsoft.com/graph/api/resources/windowsupdates-catalog?view=graph-rest-1.0)
- [catalogEntry](https://learn.microsoft.com/graph/api/resources/windowsupdates-catalogentry?view=graph-rest-1.0)
- [complianceChange](https://learn.microsoft.com/graph/api/resources/windowsupdates-compliancechange?view=graph-rest-1.0)
- [contentApproval](https://learn.microsoft.com/graph/api/resources/windowsupdates-contentapproval?view=graph-rest-1.0)
- [deployment](https://learn.microsoft.com/graph/api/resources/windowsupdates-deployment?view=graph-rest-1.0)
- [deploymentAudience](https://learn.microsoft.com/graph/api/resources/windowsupdates-deploymentaudience?view=graph-rest-1.0)
- [deviceProfile](https://learn.microsoft.com/graph/api/resources/windowsupdates-deviceprofile?view=graph-rest-1.0)
- [driverUpdateDeviceStatus](https://learn.microsoft.com/graph/api/resources/windowsupdates-driverupdatedevicestatus?view=graph-rest-1.0)
- [driverUpdatePolicy](https://learn.microsoft.com/graph/api/resources/windowsupdates-driverupdatepolicy?view=graph-rest-1.0)
- [driverUpdateReport](https://learn.microsoft.com/graph/api/resources/windowsupdates-driverupdatereport?view=graph-rest-1.0)
- [driverUpdateRing](https://learn.microsoft.com/graph/api/resources/windowsupdates-driverupdatering?view=graph-rest-1.0)
- [featureUpdateCatalogEntry](https://learn.microsoft.com/graph/api/resources/windowsupdates-featureupdatecatalogentry?view=graph-rest-1.0)
- [featureUpdatePolicy](https://learn.microsoft.com/graph/api/resources/windowsupdates-featureupdatepolicy?view=graph-rest-1.0)
- [featureUpdateRing](https://learn.microsoft.com/graph/api/resources/windowsupdates-featureupdatering?view=graph-rest-1.0)
- [mdmAppSetting](https://learn.microsoft.com/graph/api/resources/windowsupdates-mdmappsetting?view=graph-rest-1.0)
- [operationalInsightsConnection](https://learn.microsoft.com/graph/api/resources/windowsupdates-operationalinsightsconnection?view=graph-rest-1.0)
- [windowsUpdates policy](https://learn.microsoft.com/graph/api/resources/windowsupdates-policy?view=graph-rest-1.0)
- [policyApproval](https://learn.microsoft.com/graph/api/resources/windowsupdates-policyapproval?view=graph-rest-1.0)
- [policyAssignment](https://learn.microsoft.com/graph/api/resources/windowsupdates-policyassignment?view=graph-rest-1.0)
- [product](https://learn.microsoft.com/graph/api/resources/windowsupdates-product?view=graph-rest-1.0)
- [qualityUpdateCatalogEntry](https://learn.microsoft.com/graph/api/resources/windowsupdates-qualityupdatecatalogentry?view=graph-rest-1.0)
- [qualityUpdatePolicy](https://learn.microsoft.com/graph/api/resources/windowsupdates-qualityupdatepolicy?view=graph-rest-1.0)
- [qualityUpdateRing](https://learn.microsoft.com/graph/api/resources/windowsupdates-qualityupdatering?view=graph-rest-1.0)
- [resourceConnection](https://learn.microsoft.com/graph/api/resources/windowsupdates-resourceconnection?view=graph-rest-1.0)
- [ring](https://learn.microsoft.com/graph/api/resources/windowsupdates-ring?view=graph-rest-1.0)
- [tenantSetting](https://learn.microsoft.com/graph/api/resources/windowsupdates-tenantsetting?view=graph-rest-1.0)
- [updatableAsset](https://learn.microsoft.com/graph/api/resources/windowsupdates-updatableasset?view=graph-rest-1.0)
- [updatableAssetGroup](https://learn.microsoft.com/graph/api/resources/windowsupdates-updatableassetgroup?view=graph-rest-1.0)
- [updatePolicy](https://learn.microsoft.com/graph/api/resources/windowsupdates-updatepolicy?view=graph-rest-1.0)
