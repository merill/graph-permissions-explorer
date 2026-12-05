# Calls.ReportSyntheticMedia.All

> Allows the app to report synthetic media detections for participants in calls, without a signed-in user.

Source: https://graphpermissions.merill.net/permission/Calls.ReportSyntheticMedia.All.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Report synthetic media detections in calls
- Description: Allows the app to report synthetic media detections for participants in calls, without a signed-in user.
- ID: 050b0d28-840a-4ff6-bdf9-cc6221acbc1f
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/app/calls/{id}/participants/{id}/reportSyntheticMedia` | beta | Application | Application |  |  |
| POST | `/communications/calls/{id}/participants/{id}/reportSyntheticMedia` | beta | Application | Application |  | Invoke-MgBetaReportCommunicationCallParticipantSyntheticMedium |

## Data it exposes

- [call](https://learn.microsoft.com/graph/api/resources/call?view=graph-rest-1.0)
- [communications-api-overview](https://learn.microsoft.com/graph/api/resources/communications-api-overview?view=graph-rest-1.0)
- [mediaMetadata](https://learn.microsoft.com/graph/api/resources/mediametadata?view=graph-rest-1.0)
- [participant](https://learn.microsoft.com/graph/api/resources/participant?view=graph-rest-1.0)
- [syntheticMediaDetectionDetail](https://learn.microsoft.com/graph/api/resources/syntheticmediadetectiondetail?view=graph-rest-1.0)
- [syntheticMediaDetectionInfo](https://learn.microsoft.com/graph/api/resources/syntheticmediadetectioninfo?view=graph-rest-1.0)
