# Calls.AccessMedia.All

> Allows the app to get direct access to media streams in a call, without a signed-in user.

Source: https://graphpermissions.merill.net/permission/Calls.AccessMedia.All.html
Data checked: 2026-12-06

## Permission types

### Application

- Display name: Access media streams in a call as an app
- Description: Allows the app to get direct access to media streams in a call, without a signed-in user.
- ID: a7a681dc-756e-4909-b988-f160edc6655f
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (28)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/app/calls/{id}` | beta | Application |  | Calls.Initiate.All (Application) |  |
| DELETE | `/app/calls/{id}` | beta | Application |  | Calls.Initiate.All (Application) |  |
| POST | `/app/calls/{id}/cancelMediaProcessing` | beta | Application |  | Calls.Initiate.All (Application) |  |
| POST | `/app/calls/{id}/changeScreenSharingRole` | beta | Application | Application |  |  |
| POST | `/app/calls/{id}/mute` | beta | Application |  | Calls.Initiate.All (Application) |  |
| GET | `/app/calls/{id}/participants` | beta | Application |  | Calls.Initiate.All (Application) |  |
| POST | `/app/calls/{id}/playPrompt` | beta | Application |  | Calls.Initiate.All (Application) |  |
| POST | `/app/calls/{id}/recordResponse` | beta | Application | Application |  |  |
| POST | `/app/calls/{id}/sendDtmfTones` | v1.0, beta | Application |  | Calls.Initiate.All (Application) |  |
| POST | `/app/calls/{id}/subscribeToTone` | beta | Application | Application |  |  |
| POST | `/app/calls/{id}/unmute` | beta | Application |  | Calls.Initiate.All (Application) |  |
| POST | `/app/calls/{id}/updateRecordingStatus` | beta | Application | Application |  |  |
| GET | `/communications/calls/{id}` | v1.0, beta | Application |  | Calls.Initiate.All (Application) | Get-MgCommunicationCall, Get-MgBetaCommunicationCall |
| DELETE | `/communications/calls/{id}` | v1.0, beta | Application |  | Calls.Initiate.All (Application) | Remove-MgCommunicationCall, Remove-MgBetaCommunicationCall |
| POST | `/communications/calls/{id}/cancelMediaProcessing` | v1.0, beta | Application |  | Calls.Initiate.All (Application) | Stop-MgCommunicationCallMediaProcessing, Stop-MgBetaCommunicationCallMediaProcessing |
| POST | `/communications/calls/{id}/changeScreenSharingRole` | v1.0, beta | Application | Application |  | Rename-MgCommunicationCallScreenSharingRole, Rename-MgBetaCommunicationCallScreenSharingRole |
| POST | `/communications/calls/{id}/joincontentsharingaudiogroup` | v1.0, beta | Application | Application |  |  |
| POST | `/communications/calls/{id}/keepAlive` | v1.0, beta | Application |  | Calls.Initiate.All (Application) | Invoke-MgKeepCommunicationCallAlive, Invoke-MgBetaKeepCommunicationCallAlive |
| POST | `/communications/calls/{id}/leavecontentsharingaudiogroup` | v1.0, beta | Application | Application |  |  |
| POST | `/communications/calls/{id}/mute` | v1.0, beta | Application |  | Calls.Initiate.All (Application) | Invoke-MgMuteCommunicationCall, Invoke-MgBetaMuteCommunicationCall |
| GET | `/communications/calls/{id}/participants` | v1.0, beta | Application |  | Calls.Initiate.All (Application) | Get-MgCommunicationCallParticipant, Get-MgBetaCommunicationCallParticipant |
| POST | `/communications/calls/{id}/playPrompt` | v1.0, beta | Application |  | Calls.Initiate.All (Application) | Invoke-MgPlayCommunicationCallPrompt, Invoke-MgBetaPlayCommunicationCallPrompt |
| POST | `/communications/calls/{id}/recordResponse` | v1.0, beta | Application | Application |  | Invoke-MgRecordCommunicationCallResponse, Invoke-MgBetaRecordCommunicationCallResponse |
| POST | `/communications/calls/{id}/sendDtmfTones` | v1.0, beta | Application | Application |  | Send-MgCommunicationCallDtmfTone, Send-MgBetaCommunicationCallDtmfTone |
| POST | `/communications/calls/{id}/subscribeToTone` | v1.0, beta | Application | Application |  | Invoke-MgSubscribeCommunicationCallToTone, Invoke-MgBetaSubscribeCommunicationCallToTone |
| POST | `/communications/calls/{id}/unmute` | v1.0, beta | Application |  | Calls.Initiate.All (Application) | Invoke-MgUnmuteCommunicationCall, Invoke-MgBetaUnmuteCommunicationCall |
| POST | `/communications/calls/{id}/updateRecordingStatus` | v1.0, beta | Application | Application |  | Update-MgCommunicationCallRecordingStatus, Update-MgBetaCommunicationCallRecordingStatus |
| POST | `/communications/calls/logTeleconferenceDeviceQuality` | v1.0, beta | Application | Application |  | Invoke-MgLogCommunicationCallTeleconferenceDeviceQuality, Invoke-MgBetaLogCommunicationCallTeleconferenceDeviceQuality |

## Data it exposes

- [call](https://learn.microsoft.com/graph/api/resources/call?view=graph-rest-1.0)
- [commsOperation](https://learn.microsoft.com/graph/api/resources/commsoperation?view=graph-rest-1.0)
- [mediaPrompt](https://learn.microsoft.com/graph/api/resources/mediaprompt?view=graph-rest-1.0)
- [MuteParticipantOperation](https://learn.microsoft.com/graph/api/resources/muteparticipantoperation?view=graph-rest-1.0)
- [participant](https://learn.microsoft.com/graph/api/resources/participant?view=graph-rest-1.0)
- [playPromptOperation](https://learn.microsoft.com/graph/api/resources/playpromptoperation?view=graph-rest-1.0)
- [recordOperation](https://learn.microsoft.com/graph/api/resources/recordoperation?view=graph-rest-1.0)
- [sendDtmfTonesOperation](https://learn.microsoft.com/graph/api/resources/senddtmftonesoperation?view=graph-rest-1.0)
- [serviceHostedMediaConfig](https://learn.microsoft.com/graph/api/resources/servicehostedmediaconfig?view=graph-rest-1.0)
- [teleconferenceDeviceQuality](https://learn.microsoft.com/graph/api/resources/teleconferencedevicequality?view=graph-rest-1.0)
- [toneInfo](https://learn.microsoft.com/graph/api/resources/toneinfo?view=graph-rest-1.0)
- [updateRecordingStatusOperation](https://learn.microsoft.com/graph/api/resources/updaterecordingstatusoperation?view=graph-rest-1.0)
