# NetworkAccessPolicy.Read.All

> Allows the app to read your organization's security and routing network access policies on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/NetworkAccessPolicy.Read.All.html
Data checked: 2026-12-07

## Permission types

### Application

- Display name: Read all security and routing policies for network access
- Description: Allows the app to read your organization's network access policies, without a signed-in user.
- ID: 8a3d36bf-cb46-4bcc-bec9-8d92829dab84
- Admin consent required: Yes
- Microsoft privilege level: unknown

### Delegated

- Display name: Read security and routing policies for network access
- Description: Allows the app to read your organization's security and routing network access policies on behalf of the signed-in user.
- ID: ba22922b-752c-446f-89d7-a2d92398fceb
- Admin consent required: No
- Microsoft privilege level: unknown

## APIs (19)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/filteringProfiles/{id}/policies` | beta | Delegated | Delegated |  |  |
| GET | `/networkAccess/connectivity/branches/{id}/forwardingProfiles` | beta | Delegated | Delegated |  | Get-MgBetaNetworkAccessConnectivityBranchForwardingProfile |
| GET | `/networkaccess/filteringPolicies/{id}` | beta | Delegated | Delegated |  | Get-MgBetaNetworkAccessFilteringPolicy |
| GET | `/networkaccess/filteringPolicies/{id}?$expand=policyRules` | beta | Delegated | Delegated |  | Get-MgBetaNetworkAccessFilteringPolicy |
| GET | `/networkAccess/filteringProfiles/{id}/policies/{id}/policy` | beta | Delegated | Delegated |  |  |
| GET | `/networkAccess/forwardingProfiles/{id}/policies/` | beta | Delegated | Delegated |  | Get-MgBetaNetworkAccessForwardingProfilePolicy |
| GET | `/networkAccess/reports/entitiesSummaries(startDateTime={id},endDateTime={id})` | beta | Delegated | Delegated |  | Invoke-MgBetaEntityNetworkAccessReportSummary |
| GET | `/networkAccess/reports/getCloudApplicationReport(startDateTime={id},endDateTime={id})` | beta | Delegated | Delegated |  | Get-MgBetaNetworkAccessReportCloudApplicationReport |
| GET | `/networkAccess/reports/getCrossTenantSummary(startDateTime={id},endDateTime={id},discoveryPivotDateTime={id})` | beta | Delegated | Delegated |  | Get-MgBetaNetworkAccessReportCrossTenantSummary |
| GET | `/networkAccess/reports/getDestinationSummaries(startDateTime={id},endDateTime={id},aggregatedBy={id})` | beta | Delegated | Delegated |  | Get-MgBetaNetworkAccessReportDestinationSummary |
| GET | `/networkAccess/reports/getDeviceUsageSummary(startDateTime={id},endDateTime={id},activityPivotDateTime={id})` | beta | Delegated | Delegated |  | Get-MgBetaNetworkAccessReportDeviceUsageSummary |
| GET | `/networkAccess/reports/transactionSummaries(startDateTime={id},endDateTime={id})` | beta | Application, Delegated | Application, Delegated |  | Invoke-MgBetaTransactionNetworkAccessReportSummary |
| GET | `/networkAccess/settings/forwardingOptions` | beta | Delegated | Delegated |  | Get-MgBetaNetworkAccessSettingForwardingOption |
| GET | `/networkAccess/tenantStatus` | beta | Delegated | Delegated |  | Get-MgBetaNetworkAccessTenantStatus |
| GET | `/networkAccessRoot/reports/crossTenantAccessReport(startDateTime={id},endDateTime={id})` | beta | Delegated | Delegated |  |  |
| GET | `/networkAccessRoot/reports/destinationReport(startDateTime={id},endDateTime={id})` | beta | Delegated | Delegated |  |  |
| GET | `/networkAccessRoot/reports/deviceReport(startDateTime={id},endDateTime={id})` | beta | Delegated | Delegated |  |  |
| GET | `/networkAccessRoot/reports/userReport(startDateTime={id},endDateTime={id})` | beta | Delegated | Delegated |  |  |
| GET | `/networkAccessRoot/reports/webCategoryReport(startDateTime={id},endDateTime={id})` | beta | Delegated | Delegated |  |  |

## Data it exposes

- [cloudApplicationReport](https://learn.microsoft.com/graph/api/resources/networkaccess-cloudapplicationreport?view=graph-rest-1.0)
- [cloudFirewallPolicyLink](https://learn.microsoft.com/graph/api/resources/networkaccess-cloudfirewallpolicylink?view=graph-rest-1.0)
- [conditionalAccessSettings](https://learn.microsoft.com/graph/api/resources/networkaccess-conditionalaccesssettings?view=graph-rest-1.0)
- [crossTenantAccess](https://learn.microsoft.com/graph/api/resources/networkaccess-crosstenantaccess?view=graph-rest-1.0)
- [crossTenantSummary](https://learn.microsoft.com/graph/api/resources/networkaccess-crosstenantsummary?view=graph-rest-1.0)
- [destination](https://learn.microsoft.com/graph/api/resources/networkaccess-destination?view=graph-rest-1.0)
- [destinationSummary](https://learn.microsoft.com/graph/api/resources/networkaccess-destinationsummary?view=graph-rest-1.0)
- [device](https://learn.microsoft.com/graph/api/resources/networkaccess-device?view=graph-rest-1.0)
- [deviceUsageSummary](https://learn.microsoft.com/graph/api/resources/networkaccess-deviceusagesummary?view=graph-rest-1.0)
- [entitiesSummary](https://learn.microsoft.com/graph/api/resources/networkaccess-entitiessummary?view=graph-rest-1.0)
- [filteringPolicy](https://learn.microsoft.com/graph/api/resources/networkaccess-filteringpolicy?view=graph-rest-1.0)
- [filteringPolicyLink](https://learn.microsoft.com/graph/api/resources/networkaccess-filteringpolicylink?view=graph-rest-1.0)
- [filteringRule](https://learn.microsoft.com/graph/api/resources/networkaccess-filteringrule?view=graph-rest-1.0)
- [forwardingPolicyLink](https://learn.microsoft.com/graph/api/resources/networkaccess-forwardingpolicylink?view=graph-rest-1.0)
- [forwardingProfile](https://learn.microsoft.com/graph/api/resources/networkaccess-forwardingprofile?view=graph-rest-1.0)
- [fqdnFilteringRule](https://learn.microsoft.com/graph/api/resources/networkaccess-fqdnfilteringrule?view=graph-rest-1.0)
- [networkaccess-global-secure-access-api-overview](https://learn.microsoft.com/graph/api/resources/networkaccess-global-secure-access-api-overview?view=graph-rest-1.0)
- [remoteNetwork](https://learn.microsoft.com/graph/api/resources/networkaccess-remotenetwork?view=graph-rest-1.0)
- [tenantStatus](https://learn.microsoft.com/graph/api/resources/networkaccess-tenantstatus?view=graph-rest-1.0)
- [threatIntelligencePolicyLink](https://learn.microsoft.com/graph/api/resources/networkaccess-threatintelligencepolicylink?view=graph-rest-1.0)
- [tlsInspectionPolicyLink](https://learn.microsoft.com/graph/api/resources/networkaccess-tlsinspectionpolicylink?view=graph-rest-1.0)
- [transactionSummary](https://learn.microsoft.com/graph/api/resources/networkaccess-transactionsummary?view=graph-rest-1.0)
- [networkaccess-user](https://learn.microsoft.com/graph/api/resources/networkaccess-user?view=graph-rest-1.0)
- [webCategoriesSummary](https://learn.microsoft.com/graph/api/resources/networkaccess-webcategoriessummary?view=graph-rest-1.0)
- [webCategoryFilteringRule](https://learn.microsoft.com/graph/api/resources/networkaccess-webcategoryfilteringrule?view=graph-rest-1.0)
