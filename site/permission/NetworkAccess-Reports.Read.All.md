# NetworkAccess-Reports.Read.All

> Allows the app to read all network access reports on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/NetworkAccess-Reports.Read.All.html
Last changed: 2026-12-25 (1 API added)
Data checked: 2026-12-25

## Permission types

### Application

- Display name: Read all network access reports
- Description: Allows the app to read all network access reports without a signed-in user.
- ID: 40049381-3cc1-42af-94ec-5ce755db4b0d
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read all network access reports
- Description: Allows the app to read all network access reports on behalf of the signed-in user.
- ID: b0c61509-cfc3-42bd-9bd4-66d81785fee4
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (41)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/networkAccess/alerts` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaNetworkAccessAlert |
| GET | `/networkaccess/alerts/getAlertFrequencies` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkaccess/alerts/getAlertSeveritySummaries` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkaccess/alerts/getAlertSummaries` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/deployments('id')` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkaccess/discovery/discoveredApplicationSegments` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccess/logs/connections` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaNetworkAccessLogConnection |
| GET | `/networkAccess/logs/connections/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaNetworkAccessLogConnection |
| GET | `/networkAccess/logs/generativeAiInsights` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaNetworkAccessLogGenerativeAiInsight |
| GET | `/networkaccess/logs/generativeAIInsights/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaNetworkAccessLogGenerativeAiInsight |
| GET | `/networkAccess/logs/remoteNetworks` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaNetworkAccessLogRemoteNetwork |
| GET | `/networkAccess/logs/traffic` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaNetworkAccessLogTraffic |
| GET | `/networkAccess/logs/traffic/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaNetworkAccessLogTraffic |
| GET | `/networkaccess/reports/clientTrafficActivity(startDateTime={id},endDateTime={id})` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkaccess/reports/entitiesSummaries` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkaccess/reports/getApplicationUsageAnalytics(startDateTime={id},endDateTime={id},aggregatedBy={id})` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaNetworkAccessReportApplicationUsageAnalytic |
| GET | `/networkaccess/reports/getClientVersionsByOperatingSystem(startDateTime={id},endDateTime={id})` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkaccess/reports/getCloudApplicationReport(startDateTime={id},endDateTime={id})` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaNetworkAccessReportCloudApplicationReport |
| GET | `/networkaccess/reports/getConnectionSummaries(startDateTime={id},endDateTime={id})` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaNetworkAccessReportConnectionSummary |
| GET | `/networkaccess/reports/getCrossTenantSummary` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkaccess/reports/getDestinationSummaries` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkaccess/reports/getDeviceOperatingSystemVersions(startDateTime={id},endDateTime={id})` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkaccess/reports/getDeviceUsageSummary` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkaccess/reports/getDiscoveredAIAgentReport(startDateTime={id},endDateTime={id})` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkaccess/reports/getDiscoveredApplicationSegmentGroupingRecommendationsReport(period={id})` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkaccess/reports/getDiscoveredApplicationSegmentGroupingRecommendationsSummary(period={id})` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkaccess/reports/getDiscoveredApplicationSegmentReport(startDateTime={id},endDateTime={id})` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaNetworkAccessReportDiscoveredApplicationSegmentReport |
| GET | `/networkaccess/reports/getDomainControllerDiscovery(startDateTime={id},endDateTime={id})` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkaccess/reports/getDomainControllerDiscoveryDevices(startDateTime={id},endDateTime={id},hostFqdn={id})` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkaccess/reports/getDomainControllerDiscoveryOnPremisesAccounts(startDateTime={id},endDateTime={id},hostFqdn={id})` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkaccess/reports/getDomainControllerDiscoveryServicePrincipals(startDateTime={id},endDateTime={id},hostFqdn={id})` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkaccess/reports/getDomainControllerDiscoveryUsage(startDateTime={id},endDateTime={id},hostFqdn={id},aggregatedBy={id})` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkaccess/reports/getDomainControllerDiscoveryUsers(startDateTime={id},endDateTime={id},hostFqdn={id})` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkaccess/reports/getEnterpriseApplicationReport(startDateTime={id},endDateTime={id})` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaNetworkAccessReportEnterpriseApplicationReport |
| GET | `/networkaccess/reports/getMcpDiscovery(startDateTime={id},endDateTime={id})` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkaccess/reports/getMcpDiscoverySummary(startDateTime={id},endDateTime={id})` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkaccess/reports/getUserThreatReport` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkaccess/reports/getUserThreatSummaryReport` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkaccess/reports/transactionSummaries` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkaccess/reports/usageProfiling(startDateTime={id},endDateTime={id},aggregatedBy={id})` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/networkAccessRoot/alerts/getAlertSeveritySummaries(startDateTime={id},endDateTime={id})` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [alert](https://learn.microsoft.com/graph/api/resources/alert?view=graph-rest-1.0)
- [networkaccess-alert](https://learn.microsoft.com/graph/api/resources/networkaccess-alert?view=graph-rest-1.0)
- [alertSeveritySummary](https://learn.microsoft.com/graph/api/resources/networkaccess-alertseveritysummary?view=graph-rest-1.0)
- [connection](https://learn.microsoft.com/graph/api/resources/networkaccess-connection?view=graph-rest-1.0)
- [networkaccess-deployment](https://learn.microsoft.com/graph/api/resources/networkaccess-deployment?view=graph-rest-1.0)
- [generativeAIInsight](https://learn.microsoft.com/graph/api/resources/networkaccess-generativeaiinsight?view=graph-rest-1.0)
- [logs](https://learn.microsoft.com/graph/api/resources/networkaccess-logs?view=graph-rest-1.0)
- [networkAccessTraffic](https://learn.microsoft.com/graph/api/resources/networkaccess-networkaccesstraffic?view=graph-rest-1.0)
- [remoteNetworkHealthEvent](https://learn.microsoft.com/graph/api/resources/networkaccess-remotenetworkhealthevent?view=graph-rest-1.0)
