# NetworkAccess.ReadWrite.All

> Allows the app to read and write all network access information and configuration settings on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/NetworkAccess.ReadWrite.All.html
Last changed: 2026-12-25 (1 API added)
Data checked: 2026-12-25

## Permission types

### Application

- Display name: Read and write all network access information
- Description: Allows the app to read and write all network access information and configuration settings without a signed-in user.
- ID: b10642fc-a6cf-4c46-87f9-e1f96c2a18aa
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

### Delegated

- Display name: Read and write all network access information
- Description: Allows the app to read and write all network access information and configuration settings on behalf of the signed-in user.
- ID: ae2df9c5-f18d-4ec4-a51b-bdeb807f177b
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

## APIs (272)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| PATCH | `/networkAccess` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaNetworkAccessRootNetworkAccessRoot |
| GET | `/networkAccess/alerts` | beta | Application, Delegated |  | NetworkAccess-Reports.Read.All (Application) | Get-MgBetaNetworkAccessAlert |
| GET | `/networkaccess/alerts/getAlertFrequencies` | beta | Application, Delegated |  | NetworkAccess-Reports.Read.All (Application) |  |
| GET | `/networkaccess/alerts/getAlertSeveritySummaries` | beta | Application, Delegated |  | NetworkAccess-Reports.Read.All (Application) |  |
| GET | `/networkaccess/alerts/getAlertSummaries` | beta | Application, Delegated |  | NetworkAccess-Reports.Read.All (Application) |  |
| GET | `/networkAccess/antiMalwarePolicies` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) |  |
| POST | `/networkAccess/antiMalwarePolicies` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/antiMalwarePolicies/{id}` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) |  |
| PATCH | `/networkAccess/antiMalwarePolicies/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/networkAccess/antiMalwarePolicies/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/antiMalwarePolicies/{id}/policyRules` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) |  |
| POST | `/networkAccess/antiMalwarePolicies/{id}/policyRules` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/antiMalwarePolicies/{id}/policyRules/{id}` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) |  |
| PATCH | `/networkAccess/antiMalwarePolicies/{id}/policyRules/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/networkAccess/antiMalwarePolicies/{id}/policyRules/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/networkAccess/classifyMcpTools` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) |  |
| GET | `/networkAccess/cloudFirewallPolicies` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) | Get-MgBetaNetworkAccessCloudFirewallPolicy |
| POST | `/networkAccess/cloudFirewallPolicies` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaNetworkAccessCloudFirewallPolicy |
| GET | `/networkAccess/cloudFirewallPolicies/{id}` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) | Get-MgBetaNetworkAccessCloudFirewallPolicy |
| PATCH | `/networkAccess/cloudFirewallPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaNetworkAccessCloudFirewallPolicy |
| DELETE | `/networkAccess/cloudFirewallPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaNetworkAccessCloudFirewallPolicy |
| POST | `/networkAccess/cloudFirewallPolicies/{id}/createDraft` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/cloudFirewallPolicies/{id}/policyDraft` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) |  |
| PATCH | `/networkAccess/cloudFirewallPolicies/{id}/policyDraft` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/networkAccess/cloudFirewallPolicies/{id}/policyDraft` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/cloudFirewallPolicies/{id}/policyDraft/policyRules` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) |  |
| POST | `/networkAccess/cloudFirewallPolicies/{id}/policyDraft/policyRules` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/cloudFirewallPolicies/{id}/policyDraft/policyRules/{id}` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) |  |
| PATCH | `/networkAccess/cloudFirewallPolicies/{id}/policyDraft/policyRules/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/networkAccess/cloudFirewallPolicies/{id}/policyDraft/policyRules/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/networkAccess/cloudFirewallPolicies/{id}/policyDraft/publish` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/cloudFirewallPolicies/{id}/policyRules` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) | Get-MgBetaNetworkAccessCloudFirewallPolicyRule |
| POST | `/networkAccess/cloudFirewallPolicies/{id}/policyRules` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaNetworkAccessCloudFirewallPolicyRule |
| GET | `/networkAccess/cloudFirewallPolicies/{id}/policyRules/{id}` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) | Get-MgBetaNetworkAccessCloudFirewallPolicyRule |
| PATCH | `/networkAccess/cloudFirewallPolicies/{id}/policyRules/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaNetworkAccessCloudFirewallPolicyRule |
| DELETE | `/networkAccess/cloudFirewallPolicies/{id}/policyRules/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaNetworkAccessCloudFirewallPolicyRule |
| GET | `/networkAccess/connectivity/branches` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) | Get-MgBetaNetworkAccessConnectivityBranch |
| POST | `/networkAccess/connectivity/branches` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaNetworkAccessConnectivityBranch |
| GET | `/networkAccess/connectivity/branches/{id}` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) | Get-MgBetaNetworkAccessConnectivityBranch |
| PATCH | `/networkAccess/connectivity/branches/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaNetworkAccessConnectivityBranch |
| DELETE | `/networkAccess/connectivity/branches/{id}/` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaNetworkAccessConnectivityBranch |
| GET | `/networkAccess/connectivity/branches/{id}/connectivityConfiguration` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) | Get-MgBetaNetworkAccessConnectivityBranchConnectivityConfiguration |
| GET | `/networkAccess/connectivity/branches/{id}/deviceLinks` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) | Get-MgBetaNetworkAccessConnectivityBranchDeviceLink |
| POST | `/networkAccess/connectivity/branches/{id}/deviceLinks` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaNetworkAccessConnectivityBranchDeviceLink |
| GET | `/networkAccess/connectivity/branches/{id}/deviceLinks/{id}` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) | Get-MgBetaNetworkAccessConnectivityBranchDeviceLink |
| PATCH | `/networkAccess/connectivity/branches/{id}/deviceLinks/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaNetworkAccessConnectivityBranchDeviceLink |
| DELETE | `/networkAccess/connectivity/branches/{id}/deviceLinks/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaNetworkAccessConnectivityBranchDeviceLink |
| PATCH | `/networkAccess/connectivity/branches/{id}/forwardingProfiles` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/networkAccess/connectivity/remotenetworks/{id}/deviceLinks/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaNetworkAccessConnectivityRemoteNetworkDeviceLink |
| GET | `/networkAccess/connectivity/remoteNetworks/{id}/deviceLinks/{id}` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) | Get-MgBetaNetworkAccessConnectivityRemoteNetworkDeviceLink |
| GET | `/networkAccess/connectivity/remoteNetworks/{id}/microsoft.graph.networkaccess.getRemoteNetworkLinkHealth` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) |  |
| POST | `/networkAccess/connectivity/remoteNetworks/microsoft.graph.networkaccess.getRemoteNetworksHealth` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) |  |
| GET | `/networkAccess/connectivity/webCategories` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) |  |
| GET | `/networkAccess/contentPolicies` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) |  |
| POST | `/networkAccess/contentPolicies` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/contentPolicies/{id}/policyRules` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) |  |
| POST | `/networkAccess/contentPolicies/{id}/policyRules` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/contentPolicies/{id}/policyRules/{id}` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) |  |
| PATCH | `/networkAccess/contentPolicies/{id}/policyRules/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/networkAccess/contentPolicies/{id}/policyRules/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/contentTypePolicies` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) |  |
| POST | `/networkAccess/contentTypePolicies` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/contentTypePolicies/{id}` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) |  |
| PATCH | `/networkAccess/contentTypePolicies/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/networkAccess/contentTypePolicies/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/contentTypePolicies/{id}/policyRules` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) |  |
| POST | `/networkAccess/contentTypePolicies/{id}/policyRules` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/contentTypePolicies/{id}/policyRules/{id}` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) |  |
| PATCH | `/networkAccess/contentTypePolicies/{id}/policyRules/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/networkAccess/contentTypePolicies/{id}/policyRules/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/deployments('id')` | beta | Application, Delegated |  | NetworkAccess-Reports.Read.All (Application) |  |
| POST | `/networkAccess/discoverMcpTools` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) |  |
| GET | `/networkaccess/discovery/discoveredApplicationSegments` | beta | Application, Delegated |  | NetworkAccess-Reports.Read.All (Application) |  |
| GET | `/networkAccess/explicitForwardProxyConfig` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) |  |
| PATCH | `/networkAccess/explicitForwardProxyConfig` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/explicitForwardProxyConfig/proxyAutoConfigurationFiles` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) |  |
| POST | `/networkAccess/explicitForwardProxyConfig/proxyAutoConfigurationFiles` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/explicitForwardProxyConfig/proxyAutoConfigurationFiles/{id}` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) |  |
| PATCH | `/networkAccess/explicitForwardProxyConfig/proxyAutoConfigurationFiles/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/networkAccess/explicitForwardProxyConfig/proxyAutoConfigurationFiles/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/featureSettings` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) |  |
| GET | `/networkAccess/featureSettings/settings` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) |  |
| GET | `/networkAccess/featureSettings/settings/{id}` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) |  |
| PATCH | `/networkAccess/featureSettings/settings/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/fileDlpPolicies` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) |  |
| POST | `/networkAccess/fileDlpPolicies` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/networkAccess/fileDlpPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/networkAccess/fileDlpPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/filePolicies` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) |  |
| POST | `/networkAccess/filePolicies` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/filePolicies/{id}` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) |  |
| PATCH | `/networkAccess/filePolicies/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/networkAccess/filePolicies/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/filePolicies/{id}/policyRules` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) |  |
| POST | `/networkAccess/filePolicies/{id}/policyRules` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/filePolicies/{id}/policyRules/{id}` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) |  |
| PATCH | `/networkAccess/filePolicies/{id}/policyRules/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/networkAccess/filePolicies/{id}/policyRules/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/networkaccess/filteringPolicies` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaNetworkAccessFilteringPolicy |
| GET | `/networkAccess/filteringPolicies` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) | Get-MgBetaNetworkAccessFilteringPolicy |
| POST | `/networkaccess/filteringPolicies/{id}/policyRules` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaNetworkAccessFilteringPolicyRule |
| GET | `/networkAccess/filteringPolicies/{id}/policyRules` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) | Get-MgBetaNetworkAccessFilteringPolicyRule |
| GET | `/networkaccess/filteringPolicies/{id}/policyRules/{id}` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) | Get-MgBetaNetworkAccessFilteringPolicyRule |
| PATCH | `/networkaccess/filteringPolicies/{id}/policyRules/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaNetworkAccessFilteringPolicyRule |
| DELETE | `/networkaccess/filteringPolicies/{id}/policyRules/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaNetworkAccessFilteringPolicyRule |
| GET | `/networkAccess/filteringProfiles` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) | Get-MgBetaNetworkAccessFilteringProfile |
| POST | `/networkAccess/filteringProfiles` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaNetworkAccessFilteringProfile |
| GET | `/networkAccess/filteringProfiles/{id}` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) | Get-MgBetaNetworkAccessFilteringProfile |
| PATCH | `/networkAccess/filteringProfiles/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaNetworkAccessFilteringProfile |
| DELETE | `/networkAccess/filteringProfiles/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaNetworkAccessFilteringProfile |
| GET | `/networkAccess/filteringProfiles/{id}/policies` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) | Get-MgBetaNetworkAccessFilteringProfilePolicy |
| POST | `/networkAccess/filteringProfiles/{id}/policies` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaNetworkAccessFilteringProfilePolicy |
| DELETE | `/networkaccess/filteringProfiles/{id}/policies/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaNetworkAccessFilteringProfilePolicy |
| GET | `/networkAccess/filteringProfiles/{id}/policies/{id}` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) | Get-MgBetaNetworkAccessFilteringProfilePolicy |
| PATCH | `/networkAccess/filteringProfiles/{id}/policies/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaNetworkAccessFilteringProfilePolicy |
| GET | `/networkAccess/forwardingPolicies` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) | Get-MgBetaNetworkAccessForwardingPolicy |
| GET | `/networkAccess/forwardingPolicies/{id}` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) | Get-MgBetaNetworkAccessForwardingPolicy |
| POST | `/networkAccess/forwardingPolicies/{id}/policyRules` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaNetworkAccessForwardingPolicyRule |
| GET | `/networkaccess/forwardingPolicies/{id}/policyRules/` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) | Get-MgBetaNetworkAccessForwardingPolicyRule |
| GET | `/networkaccess/forwardingPolicies/{id}/policyRules/{id}` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) | Get-MgBetaNetworkAccessForwardingPolicyRule |
| PATCH | `/networkAccess/forwardingPolicies/{id}/policyRules/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/networkAccess/forwardingPolicies/{id}/policyRules/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaNetworkAccessForwardingPolicyRule |
| GET | `/networkAccess/forwardingProfiles/` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) | Get-MgBetaNetworkAccessForwardingProfile |
| GET | `/networkAccess/forwardingProfiles/{id}` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) | Get-MgBetaNetworkAccessForwardingProfile |
| PATCH | `/networkAccess/forwardingProfiles/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaNetworkAccessForwardingProfile |
| POST | `/networkAccess/forwardingProfiles/{id}/policies` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaNetworkAccessForwardingProfilePolicy |
| DELETE | `/networkaccess/forwardingProfiles/{id}/policies/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaNetworkAccessForwardingProfilePolicy |
| GET | `/networkAccess/forwardingProfiles/{id}/policies/{id}` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) | Get-MgBetaNetworkAccessForwardingProfilePolicy |
| PATCH | `/networkAccess/forwardingProfiles/{id}/policies/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaNetworkAccessForwardingProfilePolicy |
| GET | `/networkAccess/idpsPolicies` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) |  |
| POST | `/networkAccess/idpsPolicies` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/idpsPolicies/{id}` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) |  |
| PATCH | `/networkAccess/idpsPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/networkAccess/idpsPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/idpsPolicies/{id}/policyRules` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) |  |
| GET | `/networkAccess/idpsPolicies/{id}/policyRules/{id}` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) |  |
| GET | `/networkAccess/intelligentAppProtectPolicies` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) |  |
| POST | `/networkAccess/intelligentAppProtectPolicies` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/intelligentAppProtectPolicies/{id}` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) |  |
| PATCH | `/networkAccess/intelligentAppProtectPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/networkAccess/intelligentAppProtectPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/intelligentAppProtectPolicies/{id}/policyRules` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) |  |
| POST | `/networkAccess/intelligentAppProtectPolicies/{id}/policyRules` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/intelligentAppProtectPolicies/{id}/policyRules/{id}` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) |  |
| PATCH | `/networkAccess/intelligentAppProtectPolicies/{id}/policyRules/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/networkAccess/intelligentAppProtectPolicies/{id}/policyRules/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/logs/connections` | beta | Application, Delegated |  | NetworkAccess-Reports.Read.All (Application) | Get-MgBetaNetworkAccessLogConnection |
| GET | `/networkAccess/logs/connections/{id}` | beta | Application, Delegated |  | NetworkAccess-Reports.Read.All (Application) | Get-MgBetaNetworkAccessLogConnection |
| GET | `/networkAccess/logs/generativeAiInsights` | beta | Application, Delegated |  | NetworkAccess-Reports.Read.All (Application) | Get-MgBetaNetworkAccessLogGenerativeAiInsight |
| GET | `/networkaccess/logs/generativeAIInsights/{id}` | beta | Application, Delegated |  | NetworkAccess-Reports.Read.All (Application) | Get-MgBetaNetworkAccessLogGenerativeAiInsight |
| GET | `/networkAccess/logs/remoteNetworks` | beta | Application, Delegated |  | NetworkAccess-Reports.Read.All (Application) | Get-MgBetaNetworkAccessLogRemoteNetwork |
| GET | `/networkAccess/logs/traffic` | beta | Application, Delegated |  | NetworkAccess-Reports.Read.All (Application) | Get-MgBetaNetworkAccessLogTraffic |
| GET | `/networkAccess/logs/traffic/{id}` | beta | Application, Delegated |  | NetworkAccess-Reports.Read.All (Application) | Get-MgBetaNetworkAccessLogTraffic |
| GET | `/networkAccess/mcpPolicies` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) |  |
| POST | `/networkAccess/mcpPolicies` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/mcpPolicies/{id}` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) |  |
| PATCH | `/networkAccess/mcpPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/networkAccess/mcpPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/mcpPolicies/{id}/policyRules` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) |  |
| POST | `/networkAccess/mcpPolicies/{id}/policyRules` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/mcpPolicies/{id}/policyRules/{id}` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) |  |
| PATCH | `/networkAccess/mcpPolicies/{id}/policyRules/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/networkAccess/mcpPolicies/{id}/policyRules/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/networkAccess/microsoft.graph.networkaccess.generateClientDisablementCode` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/networkAccess/microsoft.graph.networkaccess.migrateFilteringPolicies` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkaccess/privateAccessConfigs/{id}` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) |  |
| POST | `/networkaccess/privateAccessConfigs/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/networkaccess/privateAccessConfigs/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/networkaccess/privateAccessConfigs/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/privateNetworks` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) |  |
| POST | `/networkAccess/privateNetworks` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/privateNetworks/{id}` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) |  |
| PATCH | `/networkAccess/privateNetworks/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/networkAccess/privateNetworks/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkaccess/reports/clientTrafficActivity(startDateTime={id},endDateTime={id})` | beta | Application, Delegated |  | NetworkAccess-Reports.Read.All (Application) |  |
| GET | `/networkaccess/reports/entitiesSummaries` | beta | Application, Delegated |  | NetworkAccess-Reports.Read.All (Application) |  |
| GET | `/networkAccess/reports/getApplicationUsageAnalytics(startDateTime={id},endDateTime={id},aggregatedBy={id})` | beta | Delegated |  | NetworkAccess.Read.All (Delegated) | Get-MgBetaNetworkAccessReportApplicationUsageAnalytic |
| GET | `/networkaccess/reports/getClientVersionsByOperatingSystem(startDateTime={id},endDateTime={id})` | beta | Application, Delegated |  | NetworkAccess-Reports.Read.All (Application) |  |
| GET | `/networkaccess/reports/getCloudApplicationReport(startDateTime={id},endDateTime={id})` | beta | Application, Delegated |  | NetworkAccess-Reports.Read.All (Application) | Get-MgBetaNetworkAccessReportCloudApplicationReport |
| GET | `/networkAccess/reports/getConnectionSummaries(startDateTime='{id}',endDateTime='{id}')` | beta | Delegated |  | NetworkAccess.Read.All (Delegated) | Get-MgBetaNetworkAccessReportConnectionSummary |
| GET | `/networkaccess/reports/getCrossTenantSummary` | beta | Application, Delegated |  | NetworkAccess-Reports.Read.All (Application) |  |
| GET | `/networkaccess/reports/getDestinationSummaries` | beta | Application, Delegated |  | NetworkAccess-Reports.Read.All (Application) |  |
| GET | `/networkaccess/reports/getDeviceOperatingSystemVersions(startDateTime={id},endDateTime={id})` | beta | Application, Delegated |  | NetworkAccess-Reports.Read.All (Application) |  |
| GET | `/networkaccess/reports/getDeviceUsageSummary` | beta | Application, Delegated |  | NetworkAccess-Reports.Read.All (Application) |  |
| GET | `/networkaccess/reports/getDiscoveredAIAgentReport(startDateTime={id},endDateTime={id})` | beta | Application, Delegated |  | NetworkAccess-Reports.Read.All (Application) |  |
| GET | `/networkaccess/reports/getDiscoveredApplicationSegmentGroupingRecommendationsReport(period={id})` | beta | Application, Delegated |  | NetworkAccess-Reports.Read.All (Application) |  |
| GET | `/networkaccess/reports/getDiscoveredApplicationSegmentGroupingRecommendationsSummary(period={id})` | beta | Application, Delegated |  | NetworkAccess-Reports.Read.All (Application) |  |
| GET | `/networkAccess/reports/getDiscoveredApplicationSegmentReport(startDateTime={id},endDateTime={id})` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) | Get-MgBetaNetworkAccessReportDiscoveredApplicationSegmentReport |
| GET | `/networkaccess/reports/getDomainControllerDiscovery(startDateTime={id},endDateTime={id})` | beta | Application, Delegated |  | NetworkAccess-Reports.Read.All (Application) |  |
| GET | `/networkaccess/reports/getDomainControllerDiscoveryDevices(startDateTime={id},endDateTime={id},hostFqdn={id})` | beta | Application, Delegated |  | NetworkAccess-Reports.Read.All (Application) |  |
| GET | `/networkaccess/reports/getDomainControllerDiscoveryOnPremisesAccounts(startDateTime={id},endDateTime={id},hostFqdn={id})` | beta | Application, Delegated |  | NetworkAccess-Reports.Read.All (Application) |  |
| GET | `/networkaccess/reports/getDomainControllerDiscoveryServicePrincipals(startDateTime={id},endDateTime={id},hostFqdn={id})` | beta | Application, Delegated |  | NetworkAccess-Reports.Read.All (Application) |  |
| GET | `/networkaccess/reports/getDomainControllerDiscoveryUsage(startDateTime={id},endDateTime={id},hostFqdn={id},aggregatedBy={id})` | beta | Application, Delegated |  | NetworkAccess-Reports.Read.All (Application) |  |
| GET | `/networkaccess/reports/getDomainControllerDiscoveryUsers(startDateTime={id},endDateTime={id},hostFqdn={id})` | beta | Application, Delegated |  | NetworkAccess-Reports.Read.All (Application) |  |
| GET | `/networkAccess/reports/getEnterpriseApplicationReport(startDateTime={id},endDateTime={id})` | beta | Delegated |  | NetworkAccess.Read.All (Delegated) | Get-MgBetaNetworkAccessReportEnterpriseApplicationReport |
| GET | `/networkaccess/reports/getMcpDiscovery(startDateTime={id},endDateTime={id})` | beta | Application, Delegated |  | NetworkAccess-Reports.Read.All (Application) |  |
| GET | `/networkaccess/reports/getMcpDiscoverySummary(startDateTime={id},endDateTime={id})` | beta | Application, Delegated |  | NetworkAccess-Reports.Read.All (Application) |  |
| GET | `/networkaccess/reports/getUserThreatReport` | beta | Application, Delegated |  | NetworkAccess-Reports.Read.All (Application) |  |
| GET | `/networkaccess/reports/getUserThreatSummaryReport` | beta | Application, Delegated |  | NetworkAccess-Reports.Read.All (Application) |  |
| GET | `/networkaccess/reports/transactionSummaries` | beta | Application, Delegated |  | NetworkAccess-Reports.Read.All (Application) |  |
| GET | `/networkAccess/reports/usageProfiling(startDateTime={id},endDateTime={id},aggregatedBy={id})` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) |  |
| GET | `/networkAccess/secureEnterpriseBrowserConfig` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) |  |
| PATCH | `/networkAccess/secureEnterpriseBrowserConfig` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/securityProviderPolicies` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) |  |
| POST | `/networkAccess/securityProviderPolicies` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/securityProviderPolicies/{id}` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) |  |
| PATCH | `/networkAccess/securityProviderPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/networkAccess/securityProviderPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/securityProviderPolicySchemas` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) |  |
| GET | `/networkAccess/securityProviderPolicySchemas/{id}` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) |  |
| GET | `/networkAccess/securityProviders` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) |  |
| GET | `/networkAccess/securityProviders/{id}` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) |  |
| GET | `/networkAccess/securityProviders/{id}/registration` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) |  |
| POST | `/networkAccess/securityProviders/{id}/registration` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/settings/conditionalAccess` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) | Get-MgBetaNetworkAccessSettingConditionalAccess |
| PATCH | `/networkAccess/settings/conditionalAccess` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaNetworkAccessSettingConditionalAccess |
| GET | `/networkAccess/settings/crossTenantAccess` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) | Get-MgBetaNetworkAccessSettingCrossTenantAccess |
| PATCH | `/networkAccess/settings/crossTenantAccess` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaNetworkAccessSettingCrossTenantAccess |
| GET | `/networkAccess/settings/customBlockPage` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) | Get-MgBetaNetworkAccessSettingCustomBlockPage |
| PATCH | `/networkAccess/settings/customBlockPage` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaNetworkAccessSettingCustomBlockPage |
| GET | `/networkaccess/settings/enrichedAuditLogs` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) |  |
| PATCH | `/networkaccess/settings/enrichedAuditLogs` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/threatInspectionPolicies` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) |  |
| POST | `/networkAccess/threatInspectionPolicies` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/networkAccess/threatInspectionPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/networkAccess/threatInspectionPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/threatIntelligencePolicies` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) | Get-MgBetaNetworkAccessThreatIntelligencePolicy |
| POST | `/networkAccess/threatIntelligencePolicies` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaNetworkAccessThreatIntelligencePolicy |
| GET | `/networkAccess/threatIntelligencePolicies/{id}` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) | Get-MgBetaNetworkAccessThreatIntelligencePolicy |
| PATCH | `/networkAccess/threatIntelligencePolicies/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaNetworkAccessThreatIntelligencePolicy |
| DELETE | `/networkAccess/threatIntelligencePolicies/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaNetworkAccessThreatIntelligencePolicy |
| GET | `/networkAccess/threatIntelligencePolicies/{id}/policyRules` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) | Get-MgBetaNetworkAccessThreatIntelligencePolicyRule |
| POST | `/networkAccess/threatIntelligencePolicies/{id}/policyRules` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaNetworkAccessThreatIntelligencePolicyRule |
| GET | `/networkAccess/threatIntelligencePolicies/{id}/policyRules/{id}` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) | Get-MgBetaNetworkAccessThreatIntelligencePolicyRule |
| PATCH | `/networkAccess/threatIntelligencePolicies/{id}/policyRules/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaNetworkAccessThreatIntelligencePolicyRule |
| DELETE | `/networkAccess/threatIntelligencePolicies/{id}/policyRules/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaNetworkAccessThreatIntelligencePolicyRule |
| POST | `/networkAccess/tls/externalCertificateAuthorityCertificates` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaNetworkAccessTlExternalCertificateAuthorityCertificate |
| GET | `/networkAccess/tls/externalCertificateAuthorityCertificates/{id}` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) | Get-MgBetaNetworkAccessTlExternalCertificateAuthorityCertificate |
| PATCH | `/networkAccess/tls/externalCertificateAuthorityCertificates/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaNetworkAccessTlExternalCertificateAuthorityCertificate |
| DELETE | `/networkAccess/tls/externalCertificateAuthorityCertificates/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaNetworkAccessTlExternalCertificateAuthorityCertificate |
| POST | `/networkaccess/tls/managedCertificateAuthorityCertificates` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkaccess/tls/managedCertificateAuthorityCertificates/{id}` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) |  |
| DELETE | `/networkaccess/tls/managedCertificateAuthorityCertificates/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/networkaccess/tls/managedCertificateAuthorityCertificates/{id}/microsoft.graph.networkaccess.revoke` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/tls/settings` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) |  |
| PATCH | `/networkAccess/tls/settings` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkaccess/tls/trustedCertificateAuthorities` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application), User.Read (Delegated) |  |
| GET | `/networkaccess/tls/trustedCertificateAuthorities/{id}` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application), User.Read (Delegated) |  |
| GET | `/networkAccess/tlsInspectionPolicies` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) | Get-MgBetaNetworkAccessTlInspectionPolicy |
| POST | `/networkAccess/tlsInspectionPolicies` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaNetworkAccessTlInspectionPolicy |
| GET | `/networkAccess/tlsInspectionPolicies/{id}` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) | Get-MgBetaNetworkAccessTlInspectionPolicy |
| PATCH | `/networkAccess/tlsInspectionPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaNetworkAccessTlInspectionPolicy |
| DELETE | `/networkAccess/tlsInspectionPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaNetworkAccessTlInspectionPolicy |
| GET | `/networkAccess/tlsInspectionPolicies/{id}/policyRules` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) | Get-MgBetaNetworkAccessTlInspectionPolicyRule |
| POST | `/networkAccess/tlsInspectionPolicies/{id}/policyRules` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaNetworkAccessTlInspectionPolicyRule |
| GET | `/networkAccess/tlsInspectionPolicies/{id}/policyRules/{id}` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) | Get-MgBetaNetworkAccessTlInspectionPolicyRule |
| PATCH | `/networkAccess/tlsInspectionPolicies/{id}/policyRules/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaNetworkAccessTlInspectionPolicyRule |
| DELETE | `/networkAccess/tlsInspectionPolicies/{id}/policyRules/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaNetworkAccessTlInspectionPolicyRule |
| GET | `/networkAccess/tlsPolicies` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) |  |
| POST | `/networkAccess/tlsPolicies` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/networkAccess/tlsPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/networkAccess/tlsPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/webFilteringPolicies` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) |  |
| POST | `/networkAccess/webFilteringPolicies` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/webFilteringPolicies/{id}` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) |  |
| PATCH | `/networkAccess/webFilteringPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/networkAccess/webFilteringPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/webFilteringPolicies/{id}/policyRules` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) |  |
| POST | `/networkAccess/webFilteringPolicies/{id}/policyRules` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/webFilteringPolicies/{id}/policyRules/{id}` | beta | Application, Delegated |  | NetworkAccess.Read.All (Application) |  |
| PATCH | `/networkAccess/webFilteringPolicies/{id}/policyRules/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/networkAccess/webFilteringPolicies/{id}/policyRules/{id}` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [alert](https://learn.microsoft.com/graph/api/resources/alert?view=graph-rest-1.0)
- [enums-networkaccess](https://learn.microsoft.com/graph/api/resources/enums-networkaccess?view=graph-rest-1.0)
- [networkaccess-alert](https://learn.microsoft.com/graph/api/resources/networkaccess-alert?view=graph-rest-1.0)
- [applicationAnalyticsUsagePoint](https://learn.microsoft.com/graph/api/resources/networkaccess-applicationanalyticsusagepoint?view=graph-rest-1.0)
- [association](https://learn.microsoft.com/graph/api/resources/networkaccess-association?view=graph-rest-1.0)
- [bgpConfiguration](https://learn.microsoft.com/graph/api/resources/networkaccess-bgpconfiguration?view=graph-rest-1.0)
- [blockPageConfigurationBase](https://learn.microsoft.com/graph/api/resources/networkaccess-blockpageconfigurationbase?view=graph-rest-1.0)
- [networkaccess-branchconnectivityconfiguration](https://learn.microsoft.com/graph/api/resources/networkaccess-branchconnectivityconfiguration?view=graph-rest-1.0)
- [networkaccess-branchsite](https://learn.microsoft.com/graph/api/resources/networkaccess-branchsite?view=graph-rest-1.0)
- [cloudFirewallMatchingConditions](https://learn.microsoft.com/graph/api/resources/networkaccess-cloudfirewallmatchingconditions?view=graph-rest-1.0)
- [cloudFirewallPolicy](https://learn.microsoft.com/graph/api/resources/networkaccess-cloudfirewallpolicy?view=graph-rest-1.0)
- [cloudFirewallPolicyLink](https://learn.microsoft.com/graph/api/resources/networkaccess-cloudfirewallpolicylink?view=graph-rest-1.0)
- [cloudFirewallPolicySettings](https://learn.microsoft.com/graph/api/resources/networkaccess-cloudfirewallpolicysettings?view=graph-rest-1.0)
- [cloudFirewallRule](https://learn.microsoft.com/graph/api/resources/networkaccess-cloudfirewallrule?view=graph-rest-1.0)
- [cloudFirewallRuleSettings](https://learn.microsoft.com/graph/api/resources/networkaccess-cloudfirewallrulesettings?view=graph-rest-1.0)
- [conditionalAccessSettings](https://learn.microsoft.com/graph/api/resources/networkaccess-conditionalaccesssettings?view=graph-rest-1.0)
- [connection](https://learn.microsoft.com/graph/api/resources/networkaccess-connection?view=graph-rest-1.0)
- [connectionSummary](https://learn.microsoft.com/graph/api/resources/networkaccess-connectionsummary?view=graph-rest-1.0)
- [crossTenantAccessSettings](https://learn.microsoft.com/graph/api/resources/networkaccess-crosstenantaccesssettings?view=graph-rest-1.0)
- [customBlockPage](https://learn.microsoft.com/graph/api/resources/networkaccess-customblockpage?view=graph-rest-1.0)
- [networkaccess-deployment](https://learn.microsoft.com/graph/api/resources/networkaccess-deployment?view=graph-rest-1.0)
- [deviceLink](https://learn.microsoft.com/graph/api/resources/networkaccess-devicelink?view=graph-rest-1.0)
- [discoveredApplicationSegmentReport](https://learn.microsoft.com/graph/api/resources/networkaccess-discoveredapplicationsegmentreport?view=graph-rest-1.0)
- [enterpriseApplicationReport](https://learn.microsoft.com/graph/api/resources/networkaccess-enterpriseapplicationreport?view=graph-rest-1.0)
- [externalCertificateAuthorityCertificate](https://learn.microsoft.com/graph/api/resources/networkaccess-externalcertificateauthoritycertificate?view=graph-rest-1.0)
- [filteringPolicy](https://learn.microsoft.com/graph/api/resources/networkaccess-filteringpolicy?view=graph-rest-1.0)
- [filteringPolicyLink](https://learn.microsoft.com/graph/api/resources/networkaccess-filteringpolicylink?view=graph-rest-1.0)
- [filteringProfile](https://learn.microsoft.com/graph/api/resources/networkaccess-filteringprofile?view=graph-rest-1.0)
- [filteringRule](https://learn.microsoft.com/graph/api/resources/networkaccess-filteringrule?view=graph-rest-1.0)
- [forwardingPolicy](https://learn.microsoft.com/graph/api/resources/networkaccess-forwardingpolicy?view=graph-rest-1.0)
- [forwardingPolicyLink](https://learn.microsoft.com/graph/api/resources/networkaccess-forwardingpolicylink?view=graph-rest-1.0)
- [forwardingProfile](https://learn.microsoft.com/graph/api/resources/networkaccess-forwardingprofile?view=graph-rest-1.0)
- [forwardingRule](https://learn.microsoft.com/graph/api/resources/networkaccess-forwardingrule?view=graph-rest-1.0)
- [fqdnFilteringRule](https://learn.microsoft.com/graph/api/resources/networkaccess-fqdnfilteringrule?view=graph-rest-1.0)
- [generativeAIInsight](https://learn.microsoft.com/graph/api/resources/networkaccess-generativeaiinsight?view=graph-rest-1.0)
- [logs](https://learn.microsoft.com/graph/api/resources/networkaccess-logs?view=graph-rest-1.0)
- [m365ForwardingRule](https://learn.microsoft.com/graph/api/resources/networkaccess-m365forwardingrule?view=graph-rest-1.0)
- [networkAccessTraffic](https://learn.microsoft.com/graph/api/resources/networkaccess-networkaccesstraffic?view=graph-rest-1.0)
- [policy](https://learn.microsoft.com/graph/api/resources/networkaccess-policy?view=graph-rest-1.0)
- [policyLink](https://learn.microsoft.com/graph/api/resources/networkaccess-policylink?view=graph-rest-1.0)
- [policyRule](https://learn.microsoft.com/graph/api/resources/networkaccess-policyrule?view=graph-rest-1.0)
- [privateAccessForwardingRule](https://learn.microsoft.com/graph/api/resources/networkaccess-privateaccessforwardingrule?view=graph-rest-1.0)
- [remoteNetwork](https://learn.microsoft.com/graph/api/resources/networkaccess-remotenetwork?view=graph-rest-1.0)
- [remoteNetworkConnectivityConfiguration](https://learn.microsoft.com/graph/api/resources/networkaccess-remotenetworkconnectivityconfiguration?view=graph-rest-1.0)
- [remoteNetworkHealthEvent](https://learn.microsoft.com/graph/api/resources/networkaccess-remotenetworkhealthevent?view=graph-rest-1.0)
- [ruleDestination](https://learn.microsoft.com/graph/api/resources/networkaccess-ruledestination?view=graph-rest-1.0)
- [threatIntelligencePolicy](https://learn.microsoft.com/graph/api/resources/networkaccess-threatintelligencepolicy?view=graph-rest-1.0)
- [threatIntelligencePolicyLink](https://learn.microsoft.com/graph/api/resources/networkaccess-threatintelligencepolicylink?view=graph-rest-1.0)
- [threatIntelligencePolicySettings](https://learn.microsoft.com/graph/api/resources/networkaccess-threatintelligencepolicysettings?view=graph-rest-1.0)
- [tlsInspectionMatchingConditions](https://learn.microsoft.com/graph/api/resources/networkaccess-tlsinspectionmatchingconditions?view=graph-rest-1.0)
- [tlsInspectionPolicy](https://learn.microsoft.com/graph/api/resources/networkaccess-tlsinspectionpolicy?view=graph-rest-1.0)
- [tlsInspectionPolicyLink](https://learn.microsoft.com/graph/api/resources/networkaccess-tlsinspectionpolicylink?view=graph-rest-1.0)
- [tlsInspectionPolicySettings](https://learn.microsoft.com/graph/api/resources/networkaccess-tlsinspectionpolicysettings?view=graph-rest-1.0)
- [tlsInspectionRule](https://learn.microsoft.com/graph/api/resources/networkaccess-tlsinspectionrule?view=graph-rest-1.0)
- [tlsInspectionRuleSettings](https://learn.microsoft.com/graph/api/resources/networkaccess-tlsinspectionrulesettings?view=graph-rest-1.0)
- [tunnelConfiguration](https://learn.microsoft.com/graph/api/resources/networkaccess-tunnelconfiguration?view=graph-rest-1.0)
- [usageProfilingPoint](https://learn.microsoft.com/graph/api/resources/networkaccess-usageprofilingpoint?view=graph-rest-1.0)
- [webCategoryFilteringRule](https://learn.microsoft.com/graph/api/resources/networkaccess-webcategoryfilteringrule?view=graph-rest-1.0)
- [webFilteringPolicy](https://learn.microsoft.com/graph/api/resources/networkaccess-webfilteringpolicy?view=graph-rest-1.0)
- [webFilteringPolicyLink](https://learn.microsoft.com/graph/api/resources/networkaccess-webfilteringpolicylink?view=graph-rest-1.0)
- [webFilteringPolicySettings](https://learn.microsoft.com/graph/api/resources/networkaccess-webfilteringpolicysettings?view=graph-rest-1.0)
