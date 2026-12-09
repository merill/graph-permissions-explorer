# ConfigurationMonitoring.ReadWrite.All

> Allows the app to read and write all Configuration Monitoring entities on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/ConfigurationMonitoring.ReadWrite.All.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Read and write all Configuration Monitoring entities
- Description: Allows the app to read and write all Configuration Monitoring entities, without a signed-in user.
- ID: cfa85bfb-2ee8-4e13-8e7f-489e57a015a1
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write all Configuration Monitoring entities
- Description: Allows the app to read and write all Configuration Monitoring entities on behalf of the signed-in user.
- ID: 54505ce9-e719-41f7-a7cc-dbe114e1d811
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (59)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/admin/configurationManagement/configurationApplications` | beta | Delegated |  | ConfigurationMonitoring.Read.All (Delegated) |  |
| POST | `/admin/configurationManagement/configurationApplications` | beta | Delegated | Delegated |  |  |
| GET | `/admin/configurationManagement/configurationApplications/{id}` | beta | Delegated |  | ConfigurationMonitoring.Read.All (Delegated) |  |
| PATCH | `/admin/configurationManagement/configurationApplications/{id}` | beta | Delegated | Delegated |  |  |
| DELETE | `/admin/configurationManagement/configurationApplications/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/admin/configurationManagement/configurationDrifts` | v1.0, beta | Application, Delegated |  | ConfigurationMonitoring.Read.All (Application) | Get-MgAdminConfigurationManagementConfigurationDrift, Get-MgBetaAdminConfigurationManagementConfigurationDrift |
| GET | `/admin/configurationManagement/configurationDrifts/{id}` | v1.0, beta | Application, Delegated |  | ConfigurationMonitoring.Read.All (Application) | Get-MgAdminConfigurationManagementConfigurationDrift, Get-MgBetaAdminConfigurationManagementConfigurationDrift |
| POST | `/admin/configurationManagement/configurationDrifts/{id}/remediate` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/configurationManagement/configurationMonitoringResults` | v1.0, beta | Application, Delegated |  | ConfigurationMonitoring.Read.All (Application) | Get-MgAdminConfigurationManagementConfigurationMonitoringResult, Get-MgBetaAdminConfigurationManagementConfigurationMonitoringResult |
| GET | `/admin/configurationManagement/configurationMonitoringResults/{id}` | v1.0, beta | Application, Delegated |  | ConfigurationMonitoring.Read.All (Application) | Get-MgAdminConfigurationManagementConfigurationMonitoringResult, Get-MgBetaAdminConfigurationManagementConfigurationMonitoringResult |
| GET | `/admin/configurationManagement/configurationMonitors` | v1.0, beta | Application, Delegated |  | ConfigurationMonitoring.Read.All (Application) | Get-MgAdminConfigurationManagementConfigurationMonitor, Get-MgBetaAdminConfigurationManagementConfigurationMonitor |
| POST | `/admin/configurationManagement/configurationMonitors` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgAdminConfigurationManagementConfigurationMonitor, New-MgBetaAdminConfigurationManagementConfigurationMonitor |
| GET | `/admin/configurationManagement/configurationMonitors/{id}` | v1.0, beta | Application, Delegated |  | ConfigurationMonitoring.Read.All (Application) | Get-MgAdminConfigurationManagementConfigurationMonitor, Get-MgBetaAdminConfigurationManagementConfigurationMonitor |
| PATCH | `/admin/configurationManagement/configurationMonitors/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgAdminConfigurationManagementConfigurationMonitor, Update-MgBetaAdminConfigurationManagementConfigurationMonitor |
| DELETE | `/admin/configurationManagement/configurationMonitors/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgAdminConfigurationManagementConfigurationMonitor, Remove-MgBetaAdminConfigurationManagementConfigurationMonitor |
| GET | `/admin/configurationManagement/configurationMonitors/{id}/baseline` | v1.0, beta | Application, Delegated |  | ConfigurationMonitoring.Read.All (Application) | Get-MgAdminConfigurationManagementConfigurationMonitorBaseline, Get-MgBetaAdminConfigurationManagementConfigurationMonitorBaseline |
| GET | `/admin/configurationManagement/configurationMonitors/{id}/configurationBaseline` | v1.0, beta | Application, Delegated |  | ConfigurationMonitoring.Read.All (Application) |  |
| POST | `/admin/configurationManagement/configurationMonitors/{id}/validate` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/configurationManagement/configurationSnapshotJobs` | v1.0, beta | Application, Delegated |  | ConfigurationMonitoring.Read.All (Application) | Get-MgAdminConfigurationManagementConfigurationSnapshotJob, Get-MgBetaAdminConfigurationManagementConfigurationSnapshotJob |
| GET | `/admin/configurationManagement/configurationSnapshotJobs/{id}` | v1.0, beta | Application, Delegated |  | ConfigurationMonitoring.Read.All (Application) | Get-MgAdminConfigurationManagementConfigurationSnapshotJob, Get-MgBetaAdminConfigurationManagementConfigurationSnapshotJob |
| DELETE | `/admin/configurationManagement/configurationSnapshotJobs/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgAdminConfigurationManagementConfigurationSnapshotJob, Remove-MgBetaAdminConfigurationManagementConfigurationSnapshotJob |
| GET | `/admin/configurationManagement/configurationSnapshots` | beta | Application, Delegated |  | ConfigurationMonitoring.Read.All (Application) | Get-MgBetaAdminConfigurationManagementConfigurationSnapshot |
| GET | `/admin/configurationManagement/configurationSnapshots/{id}` | v1.0, beta | Application, Delegated |  | ConfigurationMonitoring.Read.All (Application) | Get-MgAdminConfigurationManagementConfigurationSnapshot, Get-MgBetaAdminConfigurationManagementConfigurationSnapshot |
| POST | `/admin/configurationManagement/configurationSnapshots/createSnapshot` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/configurationManagement/configurationTemplates` | beta | Application, Delegated |  | ConfigurationMonitoring.Read.All (Application) |  |
| POST | `/admin/configurationManagement/configurationTemplates` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/configurationManagement/configurationTemplates/{id}` | beta | Application, Delegated |  | ConfigurationMonitoring.Read.All (Application) |  |
| PATCH | `/admin/configurationManagement/configurationTemplates/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/admin/configurationManagement/configurationTemplates/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/configurationManagement/configurationTemplates/{id}/versions` | beta | Application, Delegated |  | ConfigurationMonitoring.Read.All (Application) |  |
| POST | `/admin/configurationManagement/configurationTemplates/{id}/versions` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/configurationManagement/configurationTemplates/{id}/versions/{id}` | beta | Application, Delegated |  | ConfigurationMonitoring.Read.All (Application) |  |
| DELETE | `/admin/configurationManagement/configurationTemplates/{id}/versions/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/configurationManagement/configurationTemplates/{id}/versions/{id}/baseline` | beta | Application, Delegated |  | ConfigurationMonitoring.Read.All (Application) |  |
| GET | `/admin/configurationManagement/configurationTemplates/{id}/versions/{id}/referencedExternalMonitors/{id}` | beta | Application, Delegated |  | ConfigurationMonitoring.Read.All (Application) |  |
| DELETE | `/admin/configurationManagement/configurationTemplates/{id}/versions/{id}/referencedExternalMonitors/{id}/monitors/{id}/$ref` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/admin/configurationManagement/configurationTemplates/{id}/versions/{id}/referencedExternalMonitors/{id}/monitors/$ref` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/configurationManagement/configurationTemplates/{id}/versions/{id}/referencedInternalMonitors` | beta | Application, Delegated |  | ConfigurationMonitoring.Read.All (Application) |  |
| GET | `/admin/configurationManagement/externalTenants/configurationDriftFetchJobs` | beta | Application, Delegated |  | ConfigurationMonitoring.Read.All (Application) |  |
| POST | `/admin/configurationManagement/externalTenants/configurationDriftFetchJobs` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/configurationManagement/externalTenants/configurationDriftFetchJobs/{id}` | beta | Application, Delegated |  | ConfigurationMonitoring.Read.All (Application) |  |
| GET | `/admin/configurationManagement/externalTenants/configurationDriftFetchJobs/{id}/results` | beta | Application, Delegated |  | ConfigurationMonitoring.Read.All (Application) |  |
| GET | `/admin/configurationManagement/externalTenants/configurationDrifts` | beta | Application, Delegated |  | ConfigurationMonitoring.Read.All (Application) |  |
| GET | `/admin/configurationManagement/externalTenants/configurationDrifts/{id}` | beta | Application, Delegated |  | ConfigurationMonitoring.Read.All (Application) |  |
| GET | `/admin/configurationManagement/externalTenants/configurationMonitorFetchJobs` | beta | Application, Delegated |  | ConfigurationMonitoring.Read.All (Application) |  |
| POST | `/admin/configurationManagement/externalTenants/configurationMonitorFetchJobs` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/configurationManagement/externalTenants/configurationMonitorFetchJobs/{id}` | beta | Application, Delegated |  | ConfigurationMonitoring.Read.All (Application) |  |
| GET | `/admin/configurationManagement/externalTenants/configurationMonitorFetchJobs/{id}/results` | beta | Application, Delegated |  | ConfigurationMonitoring.Read.All (Application) |  |
| GET | `/admin/configurationManagement/externalTenants/configurationMonitoringResultFetchJobs` | beta | Application, Delegated |  | ConfigurationMonitoring.Read.All (Application) |  |
| POST | `/admin/configurationManagement/externalTenants/configurationMonitoringResultFetchJobs` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/configurationManagement/externalTenants/configurationMonitoringResultFetchJobs/{id}` | beta | Application, Delegated |  | ConfigurationMonitoring.Read.All (Application) |  |
| GET | `/admin/configurationManagement/externalTenants/configurationMonitoringResultFetchJobs/{id}/results` | beta | Application, Delegated |  | ConfigurationMonitoring.Read.All (Application) |  |
| GET | `/admin/configurationManagement/externalTenants/configurationMonitoringResults` | beta | Application, Delegated |  | ConfigurationMonitoring.Read.All (Application) |  |
| GET | `/admin/configurationManagement/externalTenants/configurationMonitoringResults/{id}` | beta | Application, Delegated |  | ConfigurationMonitoring.Read.All (Application) |  |
| GET | `/admin/configurationManagement/externalTenants/configurationMonitors` | beta | Application, Delegated |  | ConfigurationMonitoring.Read.All (Application) |  |
| POST | `/admin/configurationManagement/externalTenants/configurationMonitors` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/configurationManagement/externalTenants/configurationMonitors/{id}` | beta | Application, Delegated |  | ConfigurationMonitoring.Read.All (Application) |  |
| PATCH | `/admin/configurationManagement/externalTenants/configurationMonitors/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/admin/configurationManagement/externalTenants/configurationMonitors/{id}` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [configurationBaseline](https://learn.microsoft.com/graph/api/resources/configurationbaseline?view=graph-rest-1.0)
- [configurationDrift](https://learn.microsoft.com/graph/api/resources/configurationdrift?view=graph-rest-1.0)
- [configurationDriftRemediationResult](https://learn.microsoft.com/graph/api/resources/configurationdriftremediationresult?view=graph-rest-1.0)
- [configurationMonitor](https://learn.microsoft.com/graph/api/resources/configurationmonitor?view=graph-rest-1.0)
- [configurationMonitoringResult](https://learn.microsoft.com/graph/api/resources/configurationmonitoringresult?view=graph-rest-1.0)
- [configurationSnapshotJob](https://learn.microsoft.com/graph/api/resources/configurationsnapshotjob?view=graph-rest-1.0)
- [configurationTemplate](https://learn.microsoft.com/graph/api/resources/configurationtemplate?view=graph-rest-1.0)
- [configurationTemplateVersion](https://learn.microsoft.com/graph/api/resources/configurationtemplateversion?view=graph-rest-1.0)
- [openComplexDictionaryType](https://learn.microsoft.com/graph/api/resources/opencomplexdictionarytype?view=graph-rest-1.0)
