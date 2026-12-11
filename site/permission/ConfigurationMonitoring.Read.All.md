# ConfigurationMonitoring.Read.All

> Allows the app to read all Configuration Monitoring entities on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/ConfigurationMonitoring.Read.All.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Read all Configuration Monitoring entities
- Description: Allows the app to read all Configuration Monitoring entities, without a signed-in user.
- ID: aca929ec-9830-44dc-bda1-85cf938aaa95
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read all Configuration Monitoring entities
- Description: Allows the app to read all Configuration Monitoring entities on behalf of the signed-in user.
- ID: c645bb69-adc4-4242-b620-02e635f03bf6
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (39)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/admin/configurationManagement/configurationApplications` | beta | Delegated | Delegated |  |  |
| GET | `/admin/configurationManagement/configurationApplications/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/admin/configurationManagement/configurationDrifts` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgAdminConfigurationManagementConfigurationDrift, Get-MgBetaAdminConfigurationManagementConfigurationDrift |
| GET | `/admin/configurationManagement/configurationDrifts/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgAdminConfigurationManagementConfigurationDrift, Get-MgBetaAdminConfigurationManagementConfigurationDrift |
| GET | `/admin/configurationManagement/configurationMonitoringResults` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgAdminConfigurationManagementConfigurationMonitoringResult, Get-MgBetaAdminConfigurationManagementConfigurationMonitoringResult |
| GET | `/admin/configurationManagement/configurationMonitoringResults/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgAdminConfigurationManagementConfigurationMonitoringResult, Get-MgBetaAdminConfigurationManagementConfigurationMonitoringResult |
| GET | `/admin/configurationManagement/configurationMonitors` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgAdminConfigurationManagementConfigurationMonitor, Get-MgBetaAdminConfigurationManagementConfigurationMonitor |
| GET | `/admin/configurationManagement/configurationMonitors/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgAdminConfigurationManagementConfigurationMonitor, Get-MgBetaAdminConfigurationManagementConfigurationMonitor |
| GET | `/admin/configurationManagement/configurationMonitors/{id}/baseline` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgAdminConfigurationManagementConfigurationMonitorBaseline, Get-MgBetaAdminConfigurationManagementConfigurationMonitorBaseline |
| GET | `/admin/configurationManagement/configurationMonitors/{id}/configurationBaseline` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/configurationManagement/configurationSnapshotJobs` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgAdminConfigurationManagementConfigurationSnapshotJob, Get-MgBetaAdminConfigurationManagementConfigurationSnapshotJob |
| GET | `/admin/configurationManagement/configurationSnapshotJobs/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgAdminConfigurationManagementConfigurationSnapshotJob, Get-MgBetaAdminConfigurationManagementConfigurationSnapshotJob |
| GET | `/admin/configurationManagement/configurationSnapshots` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaAdminConfigurationManagementConfigurationSnapshot |
| GET | `/admin/configurationManagement/configurationSnapshots/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgAdminConfigurationManagementConfigurationSnapshot, Get-MgBetaAdminConfigurationManagementConfigurationSnapshot |
| GET | `/admin/configurationManagement/configurationTemplates` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/configurationManagement/configurationTemplates/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/configurationManagement/configurationTemplates/{id}/versions` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/configurationManagement/configurationTemplates/{id}/versions/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/configurationManagement/configurationTemplates/{id}/versions/{id}/baseline` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/configurationManagement/configurationTemplates/{id}/versions/{id}/referencedExternalMonitors/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/configurationManagement/configurationTemplates/{id}/versions/{id}/referencedInternalMonitors` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/configurationManagement/externalTenants/configurationDriftFetchJobs` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/admin/configurationManagement/externalTenants/configurationDriftFetchJobs` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/configurationManagement/externalTenants/configurationDriftFetchJobs/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/configurationManagement/externalTenants/configurationDriftFetchJobs/{id}/results` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/configurationManagement/externalTenants/configurationDrifts` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/configurationManagement/externalTenants/configurationDrifts/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/configurationManagement/externalTenants/configurationMonitorFetchJobs` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/admin/configurationManagement/externalTenants/configurationMonitorFetchJobs` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/configurationManagement/externalTenants/configurationMonitorFetchJobs/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/configurationManagement/externalTenants/configurationMonitorFetchJobs/{id}/results` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/configurationManagement/externalTenants/configurationMonitoringResultFetchJobs` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/admin/configurationManagement/externalTenants/configurationMonitoringResultFetchJobs` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/configurationManagement/externalTenants/configurationMonitoringResultFetchJobs/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/configurationManagement/externalTenants/configurationMonitoringResultFetchJobs/{id}/results` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/configurationManagement/externalTenants/configurationMonitoringResults` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/configurationManagement/externalTenants/configurationMonitoringResults/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/configurationManagement/externalTenants/configurationMonitors` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/configurationManagement/externalTenants/configurationMonitors/{id}` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [configurationBaseline](https://learn.microsoft.com/graph/api/resources/configurationbaseline?view=graph-rest-1.0)
- [configurationDrift](https://learn.microsoft.com/graph/api/resources/configurationdrift?view=graph-rest-1.0)
- [configurationMonitor](https://learn.microsoft.com/graph/api/resources/configurationmonitor?view=graph-rest-1.0)
- [configurationMonitoringResult](https://learn.microsoft.com/graph/api/resources/configurationmonitoringresult?view=graph-rest-1.0)
- [configurationSnapshotJob](https://learn.microsoft.com/graph/api/resources/configurationsnapshotjob?view=graph-rest-1.0)
- [configurationTemplate](https://learn.microsoft.com/graph/api/resources/configurationtemplate?view=graph-rest-1.0)
- [configurationTemplateVersion](https://learn.microsoft.com/graph/api/resources/configurationtemplateversion?view=graph-rest-1.0)
