# NetworkAccess.Read.All

> Allows the app to read all network access information on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/NetworkAccess.Read.All.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Read all network access information
- Description: Allows the app to read all network access information and configuration settings without a signed-in user.
- ID: e30060de-caa5-4331-99d3-6ac6c966a9a4
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read all network access information
- Description: Allows the app to read all network access information on behalf of the signed-in user.
- ID: 2f7013e0-ab4e-447f-a5e1-5d419950692d
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (116)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/networkAccess/antiMalwarePolicies` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/antiMalwarePolicies/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/antiMalwarePolicies/{id}/policyRules` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/antiMalwarePolicies/{id}/policyRules/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/networkAccess/classifyMcpTools` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/cloudFirewallPolicies` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaNetworkAccessCloudFirewallPolicy |
| GET | `/networkAccess/cloudFirewallPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaNetworkAccessCloudFirewallPolicy |
| GET | `/networkAccess/cloudFirewallPolicies/{id}/policyDraft` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/cloudFirewallPolicies/{id}/policyDraft/policyRules` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/cloudFirewallPolicies/{id}/policyDraft/policyRules/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/cloudFirewallPolicies/{id}/policyRules` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaNetworkAccessCloudFirewallPolicyRule |
| GET | `/networkAccess/cloudFirewallPolicies/{id}/policyRules/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaNetworkAccessCloudFirewallPolicyRule |
| GET | `/networkAccess/connectivity/branches` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaNetworkAccessConnectivityBranch |
| GET | `/networkAccess/connectivity/branches/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaNetworkAccessConnectivityBranch |
| GET | `/networkAccess/connectivity/branches/{id}/connectivityConfiguration` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaNetworkAccessConnectivityBranchConnectivityConfiguration |
| GET | `/networkAccess/connectivity/branches/{id}/deviceLinks` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaNetworkAccessConnectivityBranchDeviceLink |
| GET | `/networkAccess/connectivity/branches/{id}/deviceLinks/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaNetworkAccessConnectivityBranchDeviceLink |
| GET | `/networkAccess/connectivity/getWebCategoryByUrl(url='@url')?@url=url` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaNetworkAccessConnectivityWebCategoryByUrl |
| GET | `/networkAccess/connectivity/remoteNetworks/{id}/deviceLinks/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaNetworkAccessConnectivityRemoteNetworkDeviceLink |
| GET | `/networkAccess/connectivity/remoteNetworks/{id}/microsoft.graph.networkaccess.getRemoteNetworkLinkHealth` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/networkAccess/connectivity/remoteNetworks/microsoft.graph.networkaccess.getRemoteNetworksHealth` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/connectivity/webCategories` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/contentPolicies` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/contentPolicies/{id}/policyRules` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/contentPolicies/{id}/policyRules/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/contentTypePolicies` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/contentTypePolicies/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/contentTypePolicies/{id}/policyRules` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/contentTypePolicies/{id}/policyRules/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/deployments` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/deployments/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/networkAccess/discoverMcpTools` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/explicitForwardProxyConfig` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/explicitForwardProxyConfig/proxyAutoConfigurationFiles` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/explicitForwardProxyConfig/proxyAutoConfigurationFiles/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/featureSettings` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/featureSettings/settings` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/featureSettings/settings/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/fileDlpPolicies` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/filePolicies` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/filePolicies/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/filePolicies/{id}/policyRules` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/filePolicies/{id}/policyRules/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/filteringPolicies` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaNetworkAccessFilteringPolicy |
| GET | `/networkAccess/filteringPolicies/{id}/policyRules` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaNetworkAccessFilteringPolicyRule |
| GET | `/networkaccess/filteringPolicies/{id}/policyRules/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaNetworkAccessFilteringPolicyRule |
| GET | `/networkAccess/filteringProfiles` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaNetworkAccessFilteringProfile |
| GET | `/networkAccess/filteringProfiles/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaNetworkAccessFilteringProfile |
| GET | `/networkAccess/filteringProfiles/{id}/policies` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaNetworkAccessFilteringProfilePolicy |
| GET | `/networkAccess/filteringProfiles/{id}/policies/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaNetworkAccessFilteringProfilePolicy |
| GET | `/networkAccess/forwardingPolicies` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaNetworkAccessForwardingPolicy |
| GET | `/networkAccess/forwardingPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaNetworkAccessForwardingPolicy |
| GET | `/networkaccess/forwardingPolicies/{id}/policyRules/` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaNetworkAccessForwardingPolicyRule |
| GET | `/networkaccess/forwardingPolicies/{id}/policyRules/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaNetworkAccessForwardingPolicyRule |
| GET | `/networkAccess/forwardingProfiles/` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaNetworkAccessForwardingProfile |
| GET | `/networkAccess/forwardingProfiles/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaNetworkAccessForwardingProfile |
| GET | `/networkAccess/forwardingProfiles/{id}/policies/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaNetworkAccessForwardingProfilePolicy |
| GET | `/networkAccess/idpsPolicies` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/idpsPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/idpsPolicies/{id}/policyRules` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/idpsPolicies/{id}/policyRules/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/intelligentAppProtectPolicies` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/intelligentAppProtectPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/intelligentAppProtectPolicies/{id}/policyRules` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/intelligentAppProtectPolicies/{id}/policyRules/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/mcpPolicies` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/mcpPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/mcpPolicies/{id}/policyRules` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/mcpPolicies/{id}/policyRules/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkaccess/privateAccessConfigs/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/privateNetworks` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/privateNetworks/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/promptPolicies` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/promptPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/promptPolicies/{id}/policyRules` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/promptPolicies/{id}/policyRules/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/reports/getApplicationUsageAnalytics(startDateTime={id},endDateTime={id},aggregatedBy={id})` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaNetworkAccessReportApplicationUsageAnalytic |
| GET | `/networkAccess/reports/getConnectionSummaries(startDateTime='{id}',endDateTime='{id}')` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaNetworkAccessReportConnectionSummary |
| GET | `/networkAccess/reports/getDiscoveredApplicationSegmentReport(startDateTime={id},endDateTime={id})` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaNetworkAccessReportDiscoveredApplicationSegmentReport |
| GET | `/networkAccess/reports/getEnterpriseApplicationReport(startDateTime={id},endDateTime={id})` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaNetworkAccessReportEnterpriseApplicationReport |
| GET | `/networkAccess/reports/usageProfiling(startDateTime={id},endDateTime={id},aggregatedBy={id})` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/secureEnterpriseBrowserConfig` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/securityProviderPolicies` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/securityProviderPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/securityProviderPolicySchemas` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/securityProviderPolicySchemas/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/securityProviders` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/securityProviders/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/securityProviders/{id}/registration` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/settings/conditionalAccess` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaNetworkAccessSettingConditionalAccess |
| GET | `/networkAccess/settings/crossTenantAccess` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaNetworkAccessSettingCrossTenantAccess |
| GET | `/networkAccess/settings/customBlockPage` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaNetworkAccessSettingCustomBlockPage |
| GET | `/networkaccess/settings/enrichedAuditLogs` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/threatInspectionPolicies` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/threatIntelligencePolicies` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaNetworkAccessThreatIntelligencePolicy |
| GET | `/networkAccess/threatIntelligencePolicies/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaNetworkAccessThreatIntelligencePolicy |
| GET | `/networkAccess/threatIntelligencePolicies/{id}/policyRules` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaNetworkAccessThreatIntelligencePolicyRule |
| GET | `/networkAccess/threatIntelligencePolicies/{id}/policyRules/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaNetworkAccessThreatIntelligencePolicyRule |
| GET | `/networkAccess/tls/externalCertificateAuthorityCertificates` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaNetworkAccessTlExternalCertificateAuthorityCertificate |
| GET | `/networkAccess/tls/externalCertificateAuthorityCertificates/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaNetworkAccessTlExternalCertificateAuthorityCertificate |
| GET | `/networkaccess/tls/managedCertificateAuthorityCertificates` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkaccess/tls/managedCertificateAuthorityCertificates/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/tls/settings` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkaccess/tls/trustedCertificateAuthorities` | beta | Application, Delegated | Application | User.Read (Delegated) |  |
| GET | `/networkaccess/tls/trustedCertificateAuthorities/{id}` | beta | Application, Delegated | Application | User.Read (Delegated) |  |
| GET | `/networkAccess/tlsInspectionPolicies` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaNetworkAccessTlInspectionPolicy |
| GET | `/networkAccess/tlsInspectionPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaNetworkAccessTlInspectionPolicy |
| GET | `/networkAccess/tlsInspectionPolicies/{id}/policyRules` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaNetworkAccessTlInspectionPolicyRule |
| GET | `/networkAccess/tlsInspectionPolicies/{id}/policyRules/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaNetworkAccessTlInspectionPolicyRule |
| GET | `/networkAccess/tlsPolicies` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/webFilteringPolicies` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/webFilteringPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/webFilteringPolicies/{id}/policyRules` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/webFilteringPolicies/{id}/policyRules/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccessRoot/alerts/getAlertFrequencies(startDateTime={id},endDateTime={id})` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccessRoot/alerts/getAlertSummaries(startDateTime={id},endDateTime={id})` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [networkaccess-alert](https://learn.microsoft.com/graph/api/resources/networkaccess-alert?view=graph-rest-1.0)
- [alertFrequencyPoint](https://learn.microsoft.com/graph/api/resources/networkaccess-alertfrequencypoint?view=graph-rest-1.0)
- [alertSummary](https://learn.microsoft.com/graph/api/resources/networkaccess-alertsummary?view=graph-rest-1.0)
- [applicationAnalyticsUsagePoint](https://learn.microsoft.com/graph/api/resources/networkaccess-applicationanalyticsusagepoint?view=graph-rest-1.0)
- [networkaccess-branchconnectivityconfiguration](https://learn.microsoft.com/graph/api/resources/networkaccess-branchconnectivityconfiguration?view=graph-rest-1.0)
- [networkaccess-branchsite](https://learn.microsoft.com/graph/api/resources/networkaccess-branchsite?view=graph-rest-1.0)
- [cloudFirewallPolicy](https://learn.microsoft.com/graph/api/resources/networkaccess-cloudfirewallpolicy?view=graph-rest-1.0)
- [cloudFirewallRule](https://learn.microsoft.com/graph/api/resources/networkaccess-cloudfirewallrule?view=graph-rest-1.0)
- [conditionalAccessSettings](https://learn.microsoft.com/graph/api/resources/networkaccess-conditionalaccesssettings?view=graph-rest-1.0)
- [connectionSummary](https://learn.microsoft.com/graph/api/resources/networkaccess-connectionsummary?view=graph-rest-1.0)
- [crossTenantAccessSettings](https://learn.microsoft.com/graph/api/resources/networkaccess-crosstenantaccesssettings?view=graph-rest-1.0)
- [customBlockPage](https://learn.microsoft.com/graph/api/resources/networkaccess-customblockpage?view=graph-rest-1.0)
- [networkaccess-deployment](https://learn.microsoft.com/graph/api/resources/networkaccess-deployment?view=graph-rest-1.0)
- [deviceLink](https://learn.microsoft.com/graph/api/resources/networkaccess-devicelink?view=graph-rest-1.0)
- [discoveredApplicationSegmentReport](https://learn.microsoft.com/graph/api/resources/networkaccess-discoveredapplicationsegmentreport?view=graph-rest-1.0)
- [enterpriseApplicationReport](https://learn.microsoft.com/graph/api/resources/networkaccess-enterpriseapplicationreport?view=graph-rest-1.0)
- [externalCertificateAuthorityCertificate](https://learn.microsoft.com/graph/api/resources/networkaccess-externalcertificateauthoritycertificate?view=graph-rest-1.0)
- [filteringPolicy](https://learn.microsoft.com/graph/api/resources/networkaccess-filteringpolicy?view=graph-rest-1.0)
- [filteringProfile](https://learn.microsoft.com/graph/api/resources/networkaccess-filteringprofile?view=graph-rest-1.0)
- [filteringRule](https://learn.microsoft.com/graph/api/resources/networkaccess-filteringrule?view=graph-rest-1.0)
- [forwardingPolicy](https://learn.microsoft.com/graph/api/resources/networkaccess-forwardingpolicy?view=graph-rest-1.0)
- [forwardingPolicyLink](https://learn.microsoft.com/graph/api/resources/networkaccess-forwardingpolicylink?view=graph-rest-1.0)
- [forwardingProfile](https://learn.microsoft.com/graph/api/resources/networkaccess-forwardingprofile?view=graph-rest-1.0)
- [forwardingRule](https://learn.microsoft.com/graph/api/resources/networkaccess-forwardingrule?view=graph-rest-1.0)
- [fqdnFilteringRule](https://learn.microsoft.com/graph/api/resources/networkaccess-fqdnfilteringrule?view=graph-rest-1.0)
- [m365ForwardingRule](https://learn.microsoft.com/graph/api/resources/networkaccess-m365forwardingrule?view=graph-rest-1.0)
- [policyRule](https://learn.microsoft.com/graph/api/resources/networkaccess-policyrule?view=graph-rest-1.0)
- [privateAccessForwardingRule](https://learn.microsoft.com/graph/api/resources/networkaccess-privateaccessforwardingrule?view=graph-rest-1.0)
- [remoteNetwork](https://learn.microsoft.com/graph/api/resources/networkaccess-remotenetwork?view=graph-rest-1.0)
- [remoteNetworkConnectivityConfiguration](https://learn.microsoft.com/graph/api/resources/networkaccess-remotenetworkconnectivityconfiguration?view=graph-rest-1.0)
- [threatIntelligencePolicy](https://learn.microsoft.com/graph/api/resources/networkaccess-threatintelligencepolicy?view=graph-rest-1.0)
- [tlsInspectionPolicy](https://learn.microsoft.com/graph/api/resources/networkaccess-tlsinspectionpolicy?view=graph-rest-1.0)
- [tlsInspectionRule](https://learn.microsoft.com/graph/api/resources/networkaccess-tlsinspectionrule?view=graph-rest-1.0)
- [usageProfilingPoint](https://learn.microsoft.com/graph/api/resources/networkaccess-usageprofilingpoint?view=graph-rest-1.0)
- [webCategory](https://learn.microsoft.com/graph/api/resources/networkaccess-webcategory?view=graph-rest-1.0)
- [webCategoryFilteringRule](https://learn.microsoft.com/graph/api/resources/networkaccess-webcategoryfilteringrule?view=graph-rest-1.0)
- [webFilteringPolicy](https://learn.microsoft.com/graph/api/resources/networkaccess-webfilteringpolicy?view=graph-rest-1.0)
- [webFilteringPolicyLink](https://learn.microsoft.com/graph/api/resources/networkaccess-webfilteringpolicylink?view=graph-rest-1.0)
