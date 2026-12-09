# ServiceActivity-Teams.Read.All

> Allows the app to read all Teams service activity, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/ServiceActivity-Teams.Read.All.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Read all Teams service activity
- Description: Allows the app to read all Teams service activity, without a signed-in user.
- ID: 4dfee10b-fa4a-41b5-b34d-ccf54cc0c394
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read all Teams service activity
- Description: Allows the app to read all Teams service activity, on behalf of the signed-in user.
- ID: 404d76f0-e10e-460a-92be-ef19600c54d1
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (10)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/reports/serviceActivity/getAudioStreamQoEMetricsForTeams` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/reports/serviceActivity/getAudioStreamQoEMetricsForTeams(inclusiveStartDateTime={id},exclusiveEndDateTime={id},aggregationIntervalInMinutes={id})` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportServiceActivityAudioStreamQoEMetricForTeam |
| GET | `/reports/serviceActivity/getAudioStreamsOverUdpMetricsForTeams` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/reports/serviceActivity/getAudioStreamsOverUdpMetricsForTeams(inclusiveStartDateTime={id},exclusiveEndDateTime={id},aggregationIntervalInMinutes={id})` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportServiceActivityAudioStreamOverUdpMetricForTeam |
| GET | `/reports/serviceActivity/getMessageVolumeMetricsForTeamsChat` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/reports/serviceActivity/getMessageVolumeMetricsForTeamsChat(inclusiveStartDateTime={id},exclusiveEndDateTime={id},aggregationIntervalInMinutes={id})` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportServiceActivityMessageVolumeMetricForTeamChat |
| GET | `/reports/serviceActivity/getUsageMetricsForTeamsByLaunch` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/reports/serviceActivity/getUsageMetricsForTeamsByLaunch(inclusiveStartDateTime={id},exclusiveEndDateTime={id},aggregationIntervalInMinutes={id})` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportServiceActivityUsageMetricForTeamByLaunch |
| GET | `/reports/serviceActivity/getUsageMetricsForTeamsByMeetingsJoined` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/reports/serviceActivity/getUsageMetricsForTeamsByMeetingsJoined(inclusiveStartDateTime={id},exclusiveEndDateTime={id},aggregationIntervalInMinutes={id})` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportServiceActivityUsageMetricForTeamByMeetingJoined |

## Data it exposes

- [serviceActivityPerformanceMetric](https://learn.microsoft.com/graph/api/resources/serviceactivityperformancemetric?view=graph-rest-1.0)
- [serviceActivityValueMetric](https://learn.microsoft.com/graph/api/resources/serviceactivityvaluemetric?view=graph-rest-1.0)
